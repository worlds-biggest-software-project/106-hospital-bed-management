# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Hospital Bed Management · Created: 2026-05-19

## Philosophy

This model combines relational tables for operational CRUD (bed status, encounters, housekeeping) with a property graph layer for relationship-intensive queries. The graph layer models the hospital as a network of connected entities: facilities contain units, units contain rooms, rooms contain beds, beds host patients, patients have encounters, encounters involve providers, providers belong to teams, and all of these relationships change over time.

Hospital bed management involves several inherently graph-shaped problems. The facility hierarchy is a tree. Patient flow is a directed graph through locations over time. Bed assignment optimization requires traversing relationships between patient needs, bed capabilities, unit staffing, and isolation constraints simultaneously. Infection control contact tracing follows chains of "was in the same room as" relationships. Capacity rebalancing across a multi-facility health system is a network flow problem.

The implementation uses PostgreSQL with an adjacency-table pattern (`graph_nodes` and `graph_edges`) rather than a dedicated graph database. This keeps the operational data in one RDBMS while enabling graph-style queries via recursive CTEs and, optionally, the Apache AGE extension for Cypher queries within PostgreSQL. For deployments that outgrow PostgreSQL's graph capabilities, the graph tables can be migrated to Neo4j while the relational tables remain in PostgreSQL.

**Best for:** Multi-facility health systems with complex patient flow patterns, organizations that need infection control contact tracing, systems performing AI-driven bed assignment optimization across many constraints, and deployments where facility hierarchy traversal and cross-entity relationship queries are core use cases.

**Trade-offs:**
- (+) Natural model for facility hierarchies, patient flow paths, and contact tracing
- (+) Graph traversal queries (shortest path, reachability) are elegant and efficient
- (+) Multi-facility capacity rebalancing modeled as network flow
- (+) Constraint-satisfaction bed matching leverages graph adjacency
- (+) Single PostgreSQL deployment (no separate graph DB required)
- (-) Graph tables add abstraction; developers must understand both relational and graph paradigms
- (-) Recursive CTEs can be expensive on deep graphs without careful optimization
- (-) More complex than pure relational for simple CRUD operations
- (-) Graph edge proliferation requires pruning/archival strategy
- (-) Fewer developers are familiar with graph-relational patterns than pure relational

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| HL7 FHIR R4/R5 Location | Facility hierarchy modeled as graph nodes with CONTAINS edges; FHIR Location.partOf maps to CONTAINS edge traversal |
| HL7 v2 ADT Messages | ADT events create ADMITTED_TO, TRANSFERRED_TO, and DISCHARGED_FROM edges between encounter and bed nodes |
| HL7 FHIR SANER / US SAFR | Capacity aggregation traverses CONTAINS edges from facility through units to beds, summing status |
| IHE BED Profile | Bed request matching traverses REQUIRES/PROVIDES edges between request nodes and bed capability nodes |
| CDC/NHSN Reporting | Facility-scoped capacity computed via graph traversal rather than JOIN queries |
| HIPAA | All edge creations are timestamped, providing a natural audit trail of relationships |
| ISO/IEC 24730 (RTLS) | RTLS devices linked to beds via MONITORS edge; presence events create DETECTED_AT edges |

---

## Graph Layer

```sql
-- ============================================================
-- GRAPH NODES: Every important entity is also a graph node
-- ============================================================

CREATE TABLE graph_nodes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type VARCHAR(50) NOT NULL,
    -- node_type values: 'Organization','Facility','Building','Wing','Unit','Room','Bed',
    --                   'Patient','Encounter','Provider','Team','BedRequest',
    --                   'HousekeepingTask','RtlsDevice','BedCapability'
    label VARCHAR(255) NOT NULL,          -- human-readable label
    entity_id UUID,                       -- FK to the relational table row (beds.id, encounters.id, etc.)
    entity_table VARCHAR(100),            -- which relational table this node represents
    properties JSONB NOT NULL DEFAULT '{}', -- node-specific properties
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_nodes_type ON graph_nodes(node_type);
CREATE INDEX idx_graph_nodes_entity ON graph_nodes(entity_id);
CREATE INDEX idx_graph_nodes_properties ON graph_nodes USING GIN (properties);

-- ============================================================
-- GRAPH EDGES: Typed, directed, temporal relationships
-- ============================================================

CREATE TABLE graph_edges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_node_id UUID NOT NULL REFERENCES graph_nodes(id),
    to_node_id UUID NOT NULL REFERENCES graph_nodes(id),
    edge_type VARCHAR(100) NOT NULL,
    -- edge_type values:
    --   Hierarchy: CONTAINS (facility→unit→room→bed)
    --   Patient flow: ADMITTED_TO, TRANSFERRED_TO, DISCHARGED_FROM
    --   Assignment: ASSIGNED_TO, REQUESTED_FOR
    --   Staffing: WORKS_IN, RESPONSIBLE_FOR
    --   Capability: PROVIDES (bed→capability), REQUIRES (request→capability)
    --   Proximity: ADJACENT_TO, SAME_UNIT_AS
    --   Contact: COLOCATED_WITH (infection control contact tracing)
    --   IoT: MONITORS (device→bed), DETECTED_AT (device→location)
    properties JSONB NOT NULL DEFAULT '{}',
    -- properties: {"weight": 1.0, "reason": "admission", "adt_message_type": "A01"}
    valid_from TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to TIMESTAMPTZ,                 -- NULL = currently active
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_edges_from ON graph_edges(from_node_id, edge_type);
CREATE INDEX idx_graph_edges_to ON graph_edges(to_node_id, edge_type);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_active ON graph_edges(from_node_id, edge_type, valid_to)
    WHERE valid_to IS NULL;
CREATE INDEX idx_graph_edges_temporal ON graph_edges(valid_from, valid_to);
```

## Relational Operational Tables

```sql
-- ============================================================
-- These tables store the operational state for fast CRUD
-- Each row has a corresponding graph_node for relationship queries
-- ============================================================

CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    name VARCHAR(255) NOT NULL,
    identifier VARCHAR(100),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE locations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    parent_location_id UUID REFERENCES locations(id), -- kept for simple parent lookups
    location_type VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    code VARCHAR(50),
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    physical_type VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_locations_parent ON locations(parent_location_id);
CREATE INDEX idx_locations_type ON locations(location_type);

CREATE TABLE beds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    location_id UUID NOT NULL REFERENCES locations(id) UNIQUE,
    bed_number VARCHAR(20) NOT NULL,
    operational_status VARCHAR(10) NOT NULL DEFAULT 'U',
    acuity_level VARCHAR(20),
    is_isolation_capable BOOLEAN NOT NULL DEFAULT false,
    has_telemetry BOOLEAN NOT NULL DEFAULT false,
    gender_assignment VARCHAR(20) DEFAULT 'any',
    active BOOLEAN NOT NULL DEFAULT true,
    status_changed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_bed_status CHECK (operational_status IN ('C','H','I','K','O','U'))
);

CREATE INDEX idx_beds_status ON beds(operational_status);
CREATE INDEX idx_beds_acuity ON beds(acuity_level);

CREATE TABLE patients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    mrn VARCHAR(50) NOT NULL,
    mrn_authority VARCHAR(100) NOT NULL DEFAULT 'local',
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    date_of_birth DATE,
    gender VARCHAR(20),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(mrn, mrn_authority)
);

CREATE TABLE encounters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    encounter_number VARCHAR(50) NOT NULL,
    encounter_class VARCHAR(20) NOT NULL,
    status VARCHAR(30) NOT NULL,
    current_bed_id UUID REFERENCES beds(id),
    admit_datetime TIMESTAMPTZ,
    discharge_datetime TIMESTAMPTZ,
    expected_discharge TIMESTAMPTZ,
    acuity_score INTEGER,
    isolation_required BOOLEAN NOT NULL DEFAULT false,
    isolation_type VARCHAR(50),
    admitting_diagnosis_code VARCHAR(20),
    admitting_diagnosis_text TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_encounters_patient ON encounters(patient_id);
CREATE INDEX idx_encounters_status ON encounters(status);
CREATE INDEX idx_encounters_bed ON encounters(current_bed_id);

CREATE TABLE providers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    npi VARCHAR(20),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role VARCHAR(50) NOT NULL,
    organization_id UUID REFERENCES organizations(id),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Bed Capabilities (Graph-Native Matching)

```sql
-- ============================================================
-- Bed capabilities modeled as graph nodes with PROVIDES edges
-- Bed requests create REQUIRES edges to the same capability nodes
-- Matching = finding beds where PROVIDES edges cover all REQUIRES edges
-- ============================================================

CREATE TABLE bed_capabilities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    capability_type VARCHAR(50) NOT NULL, -- 'acuity','isolation','equipment','specialty'
    capability_value VARCHAR(100) NOT NULL, -- 'icu','airborne_isolation','ventilator','cardiac'
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(capability_type, capability_value)
);

-- Seed examples:
-- ('acuity', 'icu', 'ICU-level monitoring and staffing')
-- ('acuity', 'stepdown', 'Step-down / intermediate care')
-- ('isolation', 'airborne', 'Negative pressure airborne isolation')
-- ('isolation', 'contact', 'Contact isolation capable')
-- ('equipment', 'ventilator', 'Mechanical ventilator equipped')
-- ('equipment', 'telemetry', 'Cardiac telemetry monitoring')
-- ('equipment', 'dialysis', 'Dialysis hookup available')
-- ('specialty', 'bariatric', 'Bariatric-rated bed and room')
-- ('specialty', 'pediatric', 'Pediatric-appropriate room')

-- Beds link to capabilities via PROVIDES edges in graph_edges
-- Requests link to capabilities via REQUIRES edges in graph_edges
```

## Workflow Tables

```sql
CREATE TABLE bed_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    encounter_id UUID REFERENCES encounters(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    requesting_unit_id UUID REFERENCES locations(id),
    target_unit_id UUID REFERENCES locations(id),
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    priority VARCHAR(20) NOT NULL DEFAULT 'routine',
    requested_by UUID NOT NULL,
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    fulfilled_at TIMESTAMPTZ,
    assigned_bed_id UUID REFERENCES beds(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bed_requests_status ON bed_requests(status, priority);

CREATE TABLE bed_assignments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    bed_id UUID NOT NULL REFERENCES beds(id),
    status VARCHAR(30) NOT NULL,
    reason VARCHAR(50),
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    patient_arrived_at TIMESTAMPTZ,
    patient_departed_at TIMESTAMPTZ,
    assigned_by UUID,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assignments_encounter ON bed_assignments(encounter_id);
CREATE INDEX idx_assignments_bed ON bed_assignments(bed_id);

CREATE TABLE housekeeping_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bed_id UUID NOT NULL REFERENCES beds(id),
    task_type VARCHAR(30) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    priority VARCHAR(20) NOT NULL DEFAULT 'routine',
    assigned_to UUID,
    dispatched_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    turnaround_minutes INTEGER,
    triggered_by VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_housekeeping_status ON housekeeping_tasks(status, priority);
```

## ADT & Integration

```sql
CREATE TABLE adt_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_type VARCHAR(10) NOT NULL,
    message_control_id VARCHAR(100) NOT NULL,
    sending_facility VARCHAR(100),
    raw_message TEXT NOT NULL,
    patient_id UUID REFERENCES patients(id),
    encounter_id UUID REFERENCES encounters(id),
    processing_status VARCHAR(20) NOT NULL DEFAULT 'received',
    error_message TEXT,
    received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_adt_type ON adt_messages(message_type);
CREATE INDEX idx_adt_status ON adt_messages(processing_status);

CREATE TABLE rtls_devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    device_identifier VARCHAR(100) NOT NULL UNIQUE,
    device_type VARCHAR(30) NOT NULL,
    technology VARCHAR(30),
    associated_bed_id UUID REFERENCES beds(id),
    active BOOLEAN NOT NULL DEFAULT true,
    last_seen_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rtls_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES rtls_devices(id),
    location_id UUID REFERENCES locations(id),
    event_type VARCHAR(30) NOT NULL,
    detected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    signal_strength INTEGER,
    raw_payload JSONB
);

CREATE INDEX idx_rtls_events_device ON rtls_events(device_id, detected_at DESC);
```

## Capacity & AI

```sql
CREATE TABLE capacity_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id UUID NOT NULL REFERENCES locations(id),
    snapshot_at TIMESTAMPTZ NOT NULL,
    report_type VARCHAR(50) NOT NULL,
    total_inpatient_beds INTEGER NOT NULL,
    occupied_inpatient_beds INTEGER NOT NULL,
    total_icu_beds INTEGER NOT NULL,
    occupied_icu_beds INTEGER NOT NULL,
    submission_status VARCHAR(30) DEFAULT 'draft',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_capacity_facility ON capacity_snapshots(facility_id, snapshot_at DESC);

CREATE TABLE discharge_predictions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    predicted_discharge TIMESTAMPTZ NOT NULL,
    confidence DECIMAL(4,3),
    window_hours INTEGER NOT NULL DEFAULT 4,
    model_version VARCHAR(50) NOT NULL,
    feature_snapshot JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_predictions_encounter ON discharge_predictions(encounter_id, created_at DESC);

CREATE TABLE demand_forecasts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id UUID NOT NULL REFERENCES locations(id),
    forecast_for TIMESTAMPTZ NOT NULL,
    horizon_hours INTEGER NOT NULL,
    predicted_demand INTEGER NOT NULL,
    confidence_lower INTEGER,
    confidence_upper INTEGER,
    model_version VARCHAR(50) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_forecasts_unit ON demand_forecasts(unit_id, forecast_for);
```

## Users & Audit

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    graph_node_id UUID REFERENCES graph_nodes(id),
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255),
    display_name VARCHAR(200),
    role VARCHAR(50) NOT NULL,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id UUID,
    details JSONB,
    ip_address INET,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_user ON audit_log(user_id, occurred_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

## Example Graph Queries

```sql
-- ============================================================
-- QUERY 1: Traverse facility hierarchy (all beds in a unit)
-- Equivalent to FHIR Location.partOf chain
-- ============================================================

WITH RECURSIVE hierarchy AS (
    -- Start from a specific unit
    SELECT gn.id, gn.node_type, gn.label, gn.entity_id, 0 AS depth
    FROM graph_nodes gn
    WHERE gn.entity_id = 'unit-uuid-here' AND gn.node_type = 'Unit'

    UNION ALL

    -- Traverse CONTAINS edges downward
    SELECT child.id, child.node_type, child.label, child.entity_id, h.depth + 1
    FROM hierarchy h
    JOIN graph_edges ge ON ge.from_node_id = h.id
        AND ge.edge_type = 'CONTAINS'
        AND ge.valid_to IS NULL
    JOIN graph_nodes child ON ge.to_node_id = child.id
)
SELECT h.*, b.operational_status, b.bed_number
FROM hierarchy h
LEFT JOIN beds b ON h.entity_id = b.id
WHERE h.node_type = 'Bed';

-- ============================================================
-- QUERY 2: Patient flow path (all locations a patient visited)
-- ============================================================

SELECT
    ge.edge_type,
    bed_node.label AS bed,
    ge.valid_from AS arrived,
    ge.valid_to AS departed,
    ge.properties->>'reason' AS reason
FROM graph_nodes enc_node
JOIN graph_edges ge ON ge.from_node_id = enc_node.id
    AND ge.edge_type IN ('ADMITTED_TO', 'TRANSFERRED_TO')
JOIN graph_nodes bed_node ON ge.to_node_id = bed_node.id
WHERE enc_node.entity_id = 'encounter-uuid-here'
ORDER BY ge.valid_from;

-- ============================================================
-- QUERY 3: Bed matching via capability graph
-- Find beds that PROVIDE all capabilities a request REQUIRES
-- ============================================================

WITH required_capabilities AS (
    -- Get all capabilities this request requires
    SELECT ge.to_node_id AS capability_node_id
    FROM graph_nodes req_node
    JOIN graph_edges ge ON ge.from_node_id = req_node.id
        AND ge.edge_type = 'REQUIRES'
        AND ge.valid_to IS NULL
    WHERE req_node.entity_id = 'request-uuid-here'
),
candidate_beds AS (
    -- Find beds that provide at least one required capability
    SELECT DISTINCT ge.from_node_id AS bed_node_id
    FROM graph_edges ge
    JOIN required_capabilities rc ON ge.to_node_id = rc.capability_node_id
    WHERE ge.edge_type = 'PROVIDES' AND ge.valid_to IS NULL
),
bed_capability_coverage AS (
    -- For each candidate bed, count how many required capabilities it provides
    SELECT cb.bed_node_id,
           COUNT(DISTINCT rc.capability_node_id) AS capabilities_met,
           (SELECT COUNT(*) FROM required_capabilities) AS capabilities_needed
    FROM candidate_beds cb
    JOIN graph_edges ge ON ge.from_node_id = cb.bed_node_id
        AND ge.edge_type = 'PROVIDES' AND ge.valid_to IS NULL
    JOIN required_capabilities rc ON ge.to_node_id = rc.capability_node_id
    GROUP BY cb.bed_node_id
)
-- Return only beds that meet ALL required capabilities
SELECT gn.label, b.bed_number, b.operational_status, bcc.capabilities_met
FROM bed_capability_coverage bcc
JOIN graph_nodes gn ON bcc.bed_node_id = gn.id
JOIN beds b ON gn.entity_id = b.id
WHERE bcc.capabilities_met = bcc.capabilities_needed
  AND b.operational_status = 'U';

-- ============================================================
-- QUERY 4: Infection control contact tracing
-- Find all patients who shared a room with a given patient
-- within the last 14 days
-- ============================================================

WITH index_patient_locations AS (
    -- Find all rooms the index patient occupied
    SELECT DISTINCT room_node.id AS room_node_id,
           ge.valid_from, COALESCE(ge.valid_to, now()) AS valid_to
    FROM graph_nodes pat_node
    JOIN graph_edges ge ON ge.from_node_id = pat_node.id
        AND ge.edge_type IN ('ADMITTED_TO', 'TRANSFERRED_TO')
    JOIN graph_nodes bed_node ON ge.to_node_id = bed_node.id
    JOIN graph_edges room_edge ON room_edge.to_node_id = bed_node.id
        AND room_edge.edge_type = 'CONTAINS'
    JOIN graph_nodes room_node ON room_edge.from_node_id = room_node.id
        AND room_node.node_type = 'Room'
    WHERE pat_node.entity_id = 'patient-uuid-here'
      AND ge.valid_from >= now() - INTERVAL '14 days'
),
colocated_patients AS (
    -- Find other patients in those rooms during overlapping time windows
    SELECT DISTINCT other_pat.entity_id AS patient_id,
           ipl.room_node_id
    FROM index_patient_locations ipl
    JOIN graph_edges room_edge ON room_edge.from_node_id = ipl.room_node_id
        AND room_edge.edge_type = 'CONTAINS'
    JOIN graph_nodes other_bed ON room_edge.to_node_id = other_bed.id
    JOIN graph_edges other_assign ON other_assign.to_node_id = other_bed.id
        AND other_assign.edge_type IN ('ADMITTED_TO', 'TRANSFERRED_TO')
        AND other_assign.valid_from < ipl.valid_to
        AND COALESCE(other_assign.valid_to, now()) > ipl.valid_from
    JOIN graph_nodes other_enc ON other_assign.from_node_id = other_enc.id
    JOIN encounters e ON other_enc.entity_id = e.id
    JOIN graph_nodes other_pat ON other_pat.entity_id = e.patient_id
        AND other_pat.node_type = 'Patient'
    WHERE other_pat.entity_id != 'patient-uuid-here'
)
SELECT p.mrn, p.first_name, p.last_name
FROM colocated_patients cp
JOIN patients p ON cp.patient_id = p.id;

-- ============================================================
-- QUERY 5: Multi-facility capacity rebalancing
-- Find which facilities have available capacity for a given acuity
-- ============================================================

SELECT
    fac_node.label AS facility_name,
    COUNT(*) FILTER (WHERE b.operational_status = 'U') AS available_beds,
    COUNT(*) FILTER (WHERE b.operational_status = 'O') AS occupied_beds,
    COUNT(*) AS total_beds
FROM graph_nodes fac_node
JOIN graph_edges e1 ON e1.from_node_id = fac_node.id
    AND e1.edge_type = 'CONTAINS' AND e1.valid_to IS NULL
JOIN graph_nodes unit_node ON e1.to_node_id = unit_node.id
JOIN graph_edges e2 ON e2.from_node_id = unit_node.id
    AND e2.edge_type = 'CONTAINS' AND e2.valid_to IS NULL
JOIN graph_nodes room_node ON e2.to_node_id = room_node.id
JOIN graph_edges e3 ON e3.from_node_id = room_node.id
    AND e3.edge_type = 'CONTAINS' AND e3.valid_to IS NULL
JOIN graph_nodes bed_node ON e3.to_node_id = bed_node.id
JOIN beds b ON bed_node.entity_id = b.id
WHERE fac_node.node_type = 'Facility'
  AND b.acuity_level = 'icu'
  AND b.active = true
GROUP BY fac_node.label
HAVING COUNT(*) FILTER (WHERE b.operational_status = 'U') > 0
ORDER BY available_beds DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_nodes, graph_edges (core graph infrastructure) |
| Facility & Hierarchy | 2 | organizations, locations |
| Bed Management | 2 | beds, bed_capabilities |
| Patient & Encounters | 3 | patients, encounters, providers |
| Workflow | 3 | bed_requests, bed_assignments, housekeeping_tasks |
| ADT & RTLS | 3 | adt_messages, rtls_devices, rtls_events |
| Capacity & AI | 3 | capacity_snapshots, discharge_predictions, demand_forecasts |
| Users & Audit | 2 | users, audit_log |
| **Total** | **20** | 2 graph + 18 relational |

---

## Key Design Decisions

1. **Dual representation: relational tables + graph nodes.** Every major entity has both a relational table row (for fast CRUD) and a graph node (for relationship traversal). The `graph_node_id` column links them. This avoids forcing simple operations through the graph layer.

2. **Temporal edges with `valid_from` / `valid_to`.** Graph edges are not deleted; they are closed by setting `valid_to`. This provides a complete history of all relationships: which patient was in which bed, when, and why. Time-windowed queries are natural.

3. **Bed capabilities as graph nodes with PROVIDES/REQUIRES edges.** Instead of matching bed attributes with SQL WHERE clauses, bed capabilities are modeled as nodes. Beds connect to capability nodes via PROVIDES edges; requests connect via REQUIRES edges. Matching is a graph coverage problem: find beds where all REQUIRES are covered by PROVIDES.

4. **Infection control contact tracing via graph traversal.** Finding all patients who shared a room with an index patient within a time window is a temporal graph traversal query. This would require complex self-joins in a pure relational model but is natural in the graph.

5. **Facility hierarchy traversal via recursive CTEs on CONTAINS edges.** The graph naturally models the facility→building→wing→unit→room→bed hierarchy. Capacity aggregation at any level is a downward traversal summing bed statuses.

6. **Patient flow path as a directed graph.** An encounter's journey through the hospital (ED→ICU→stepdown→medsurg→discharge) is a sequence of ADMITTED_TO and TRANSFERRED_TO edges with timestamps. Visualizing flow patterns across many patients enables bottleneck identification.

7. **PostgreSQL-native implementation (no separate graph DB).** Using `graph_nodes` and `graph_edges` tables with recursive CTEs keeps everything in one database. The Apache AGE extension can be added later for Cypher query syntax if needed.

8. **Relational tables retain `parent_location_id` for simple lookups.** While the graph layer handles complex hierarchy traversal, the relational `locations` table keeps a direct `parent_location_id` for the common case of "get this location's parent" without touching the graph.

9. **Graph edges store properties as JSONB.** Edge metadata (reason for transfer, ADT message type, weight for optimization) is stored in the edge's `properties` JSONB column, keeping the graph layer flexible.

10. **Active edge index for current-state queries.** The partial index on `graph_edges` where `valid_to IS NULL` ensures that queries for current relationships (current bed occupancy, current staffing) are fast despite the growing volume of historical edges.
