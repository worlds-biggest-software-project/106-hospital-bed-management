# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Hospital Bed Management · Created: 2026-05-19

## Philosophy

This model follows classical relational database design with full normalization (3NF/BCNF). Every concept in the hospital bed management domain gets its own table with explicit foreign key relationships. Reference data tables enforce standard vocabularies (HL7 v2 Table 0116 bed statuses, FHIR Location types, ISO 3166 jurisdictions). The schema is optimized for data integrity, complex cross-entity queries, and regulatory compliance.

The normalized approach mirrors how standards bodies (HL7, IHE) define their data models: discrete, well-typed entities with explicit relationships. This makes it straightforward to map FHIR Location, Encounter, and MeasureReport resources directly to relational tables, and to generate HL7 v2 ADT messages from table state changes.

This design is best suited for organizations that value strict data integrity, have a mature DBA team, and need to support complex ad-hoc reporting across all operational dimensions simultaneously.

**Best for:** Hospitals or health systems with strong data governance requirements, complex reporting needs, and teams experienced with relational database administration.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys and constraints
- (+) Standard SQL joins enable any ad-hoc query without denormalization
- (+) Direct mapping to HL7 FHIR and v2 data structures
- (+) Straightforward schema migration as standards evolve
- (-) High table count increases schema complexity and JOIN depth
- (-) Write-heavy operations (frequent bed status changes) may bottleneck on FK checks
- (-) Schema changes require migrations; adding a new bed attribute means ALTER TABLE
- (-) More complex ORM mapping in application code

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| HL7 FHIR R4/R5 Location | `locations` table maps directly to FHIR Location resource; `location_type` uses FHIR Location.type vocabulary; hierarchy modeled via `parent_location_id` |
| HL7 v2 Table 0116 (Bed Status) | `bed_status_codes` reference table contains the canonical bed status vocabulary (O, U, C, H, K, I) |
| HL7 v2 ADT Messages | `adt_messages` table stores raw inbound ADT events; `encounters` table reflects state derived from A01/A02/A03 processing |
| HL7 FHIR SANER / US SAFR | `capacity_reports` and `capacity_measures` tables structure data for NHSN submission using MeasureReport semantics |
| IHE BED Profile | Workflow tables (`bed_requests`, `bed_assignments`) align with IHE BED actor transactions |
| CDC/NHSN Reporting | `capacity_measures` captures required metrics: total beds, occupied beds, ICU beds by type |
| ISO 3166 | `jurisdictions` reference table for multi-region deployments |
| HIPAA | `audit_log` table captures all PHI access; `user_sessions` tracks authentication |

---

## Facility Hierarchy

```sql
-- Facility hierarchy: Organization → Facility → Building → Wing → Unit → Room → Bed
-- Maps directly to FHIR Location resource with partOf references

CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    identifier VARCHAR(100), -- e.g., NPI or OID
    identifier_system VARCHAR(255), -- e.g., 'http://hl7.org/fhir/sid/us-npi'
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE locations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    parent_location_id UUID REFERENCES locations(id),
    location_type VARCHAR(50) NOT NULL, -- 'facility','building','wing','unit','room','bed'
    name VARCHAR(255) NOT NULL,
    description TEXT,
    fhir_identifier VARCHAR(255), -- FHIR Location.identifier
    status VARCHAR(20) NOT NULL DEFAULT 'active', -- active | suspended | inactive (FHIR)
    mode VARCHAR(20) NOT NULL DEFAULT 'instance', -- instance | kind (FHIR)
    physical_type VARCHAR(50), -- FHIR Location.physicalType: si (site), bu (building), wi (wing), wa (ward), ro (room), bd (bed)
    latitude DECIMAL(10, 7),
    longitude DECIMAL(10, 7),
    floor_number INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_location_type CHECK (location_type IN ('facility','building','wing','unit','room','bed'))
);

CREATE INDEX idx_locations_parent ON locations(parent_location_id);
CREATE INDEX idx_locations_org ON locations(organization_id);
CREATE INDEX idx_locations_type ON locations(location_type);
CREATE INDEX idx_locations_status ON locations(status);
```

## Bed Status & Attributes

```sql
-- Reference table for HL7 v2 Table 0116 bed status codes
CREATE TABLE bed_status_codes (
    code VARCHAR(10) PRIMARY KEY,
    display VARCHAR(100) NOT NULL,
    description TEXT
);

-- Seed data:
-- C = Closed, H = Housekeeping, I = Isolated, K = Contaminated, O = Occupied, U = Unoccupied

CREATE TABLE beds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id UUID NOT NULL REFERENCES locations(id), -- must be a location of type 'bed'
    bed_number VARCHAR(20) NOT NULL,
    operational_status VARCHAR(10) NOT NULL DEFAULT 'U' REFERENCES bed_status_codes(code),
    is_isolation_capable BOOLEAN NOT NULL DEFAULT false,
    isolation_type VARCHAR(50), -- 'airborne','contact','droplet','protective'
    acuity_level VARCHAR(20), -- 'icu','stepdown','medsurg','observation','pediatric'
    has_telemetry BOOLEAN NOT NULL DEFAULT false,
    has_oxygen BOOLEAN NOT NULL DEFAULT false,
    has_suction BOOLEAN NOT NULL DEFAULT false,
    gender_assignment VARCHAR(20), -- 'male','female','any'
    max_weight_kg DECIMAL(6,1),
    is_bariatric BOOLEAN NOT NULL DEFAULT false,
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(location_id)
);

CREATE INDEX idx_beds_status ON beds(operational_status);
CREATE INDEX idx_beds_acuity ON beds(acuity_level);
CREATE INDEX idx_beds_active ON beds(active) WHERE active = true;

CREATE TABLE bed_status_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bed_id UUID NOT NULL REFERENCES beds(id),
    previous_status VARCHAR(10) REFERENCES bed_status_codes(code),
    new_status VARCHAR(10) NOT NULL REFERENCES bed_status_codes(code),
    changed_by UUID, -- user who changed it, or NULL for system/ADT
    change_source VARCHAR(50) NOT NULL, -- 'adt','manual','rtls','housekeeping','system'
    adt_message_id UUID, -- link to triggering ADT message if applicable
    changed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bed_status_history_bed ON bed_status_history(bed_id, changed_at DESC);
```

## Patient & Encounter Management

```sql
CREATE TABLE patients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mrn VARCHAR(50) NOT NULL, -- Medical Record Number
    mrn_assigning_authority VARCHAR(100),
    fhir_patient_id VARCHAR(255),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    date_of_birth DATE,
    gender VARCHAR(20),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_patients_mrn ON patients(mrn, mrn_assigning_authority);

CREATE TABLE encounters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    encounter_number VARCHAR(50) NOT NULL, -- visit/account number
    encounter_class VARCHAR(20) NOT NULL, -- 'inpatient','observation','emergency','outpatient'
    status VARCHAR(30) NOT NULL, -- 'planned','in-progress','on-hold','discharged','cancelled'
    admit_datetime TIMESTAMPTZ,
    discharge_datetime TIMESTAMPTZ,
    expected_discharge_datetime TIMESTAMPTZ, -- AI-predicted or clinician-entered
    admitting_diagnosis_code VARCHAR(20), -- ICD-10
    admitting_diagnosis_text TEXT,
    attending_provider_id UUID,
    admit_source VARCHAR(50), -- 'ed','direct','transfer','or'
    discharge_disposition VARCHAR(50), -- 'home','snf','rehab','ama','expired'
    acuity_score INTEGER, -- patient acuity 1-5
    isolation_required BOOLEAN NOT NULL DEFAULT false,
    isolation_type VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_encounters_patient ON encounters(patient_id);
CREATE INDEX idx_encounters_status ON encounters(status);
CREATE INDEX idx_encounters_admit ON encounters(admit_datetime);

CREATE TABLE bed_assignments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    bed_id UUID NOT NULL REFERENCES beds(id),
    assignment_status VARCHAR(30) NOT NULL, -- 'requested','assigned','accepted','active','completed','cancelled'
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    accepted_at TIMESTAMPTZ,
    patient_arrived_at TIMESTAMPTZ,
    patient_departed_at TIMESTAMPTZ,
    assigned_by UUID, -- user or system
    assignment_reason VARCHAR(50), -- 'admission','transfer','swap','upgrade','downgrade'
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bed_assignments_encounter ON bed_assignments(encounter_id);
CREATE INDEX idx_bed_assignments_bed ON bed_assignments(bed_id);
CREATE INDEX idx_bed_assignments_status ON bed_assignments(assignment_status);
CREATE INDEX idx_bed_assignments_active ON bed_assignments(bed_id, assignment_status) 
    WHERE assignment_status IN ('assigned','accepted','active');
```

## Bed Request Workflow (IHE BED Profile)

```sql
CREATE TABLE bed_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID REFERENCES encounters(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    requesting_unit_id UUID REFERENCES locations(id), -- source unit (e.g., ED)
    target_unit_id UUID REFERENCES locations(id), -- preferred destination unit
    request_status VARCHAR(30) NOT NULL, -- 'pending','searching','offered','accepted','fulfilled','cancelled','expired'
    priority VARCHAR(20) NOT NULL DEFAULT 'routine', -- 'stat','urgent','routine'
    required_acuity VARCHAR(20), -- 'icu','stepdown','medsurg','observation'
    requires_isolation BOOLEAN NOT NULL DEFAULT false,
    isolation_type VARCHAR(50),
    requires_telemetry BOOLEAN NOT NULL DEFAULT false,
    gender_preference VARCHAR(20),
    special_requirements TEXT,
    requested_by UUID NOT NULL,
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    fulfilled_at TIMESTAMPTZ,
    assigned_bed_id UUID REFERENCES beds(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bed_requests_status ON bed_requests(request_status);
CREATE INDEX idx_bed_requests_encounter ON bed_requests(encounter_id);
CREATE INDEX idx_bed_requests_pending ON bed_requests(request_status, priority, requested_at)
    WHERE request_status IN ('pending','searching');
```

## Housekeeping & Environmental Services

```sql
CREATE TABLE housekeeping_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bed_id UUID NOT NULL REFERENCES beds(id),
    task_type VARCHAR(30) NOT NULL, -- 'standard_clean','terminal_clean','isolation_clean','quick_turn'
    task_status VARCHAR(30) NOT NULL DEFAULT 'pending', -- 'pending','dispatched','in_progress','completed','cancelled'
    priority VARCHAR(20) NOT NULL DEFAULT 'routine', -- 'stat','urgent','routine'
    dispatched_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    assigned_to UUID, -- EVS staff member
    turnaround_minutes INTEGER, -- calculated on completion
    triggered_by VARCHAR(50), -- 'discharge','transfer','adt','manual','predictive'
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_housekeeping_status ON housekeeping_tasks(task_status);
CREATE INDEX idx_housekeeping_bed ON housekeeping_tasks(bed_id);
CREATE INDEX idx_housekeeping_assigned ON housekeeping_tasks(assigned_to, task_status)
    WHERE task_status IN ('dispatched','in_progress');
```

## ADT Message Processing

```sql
CREATE TABLE adt_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_type VARCHAR(10) NOT NULL, -- 'A01','A02','A03','A04','A08','A11','A12','A13'
    message_control_id VARCHAR(100) NOT NULL,
    sending_facility VARCHAR(100),
    sending_application VARCHAR(100),
    raw_message TEXT NOT NULL,
    patient_id UUID REFERENCES patients(id),
    encounter_id UUID REFERENCES encounters(id),
    processing_status VARCHAR(20) NOT NULL DEFAULT 'received', -- 'received','processing','processed','error'
    error_message TEXT,
    received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_adt_messages_type ON adt_messages(message_type);
CREATE INDEX idx_adt_messages_status ON adt_messages(processing_status);
CREATE INDEX idx_adt_messages_received ON adt_messages(received_at);
CREATE INDEX idx_adt_messages_control ON adt_messages(message_control_id);
```

## Capacity Reporting (FHIR SANER / US SAFR)

```sql
CREATE TABLE capacity_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id UUID NOT NULL REFERENCES locations(id),
    report_period_start TIMESTAMPTZ NOT NULL,
    report_period_end TIMESTAMPTZ NOT NULL,
    report_type VARCHAR(50) NOT NULL, -- 'nhsn_weekly','saner_daily','internal_hourly'
    submission_status VARCHAR(30) NOT NULL DEFAULT 'draft', -- 'draft','submitted','accepted','rejected'
    submitted_at TIMESTAMPTZ,
    submitted_by UUID,
    fhir_measure_report_id VARCHAR(255), -- FHIR MeasureReport.id if submitted via FHIR
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE capacity_measures (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id UUID NOT NULL REFERENCES capacity_reports(id),
    measure_code VARCHAR(100) NOT NULL, -- e.g., 'numTotBeds','numBedsOcc','numICUBeds','numICUBedsOcc'
    measure_display VARCHAR(255),
    unit_id UUID REFERENCES locations(id), -- specific unit, or NULL for facility-wide
    bed_type VARCHAR(50), -- 'adult','pediatric','icu','nicu','burn','psychiatric'
    value_integer INTEGER NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_capacity_measures_report ON capacity_measures(report_id);
CREATE INDEX idx_capacity_reports_facility ON capacity_reports(facility_id, report_period_start);
```

## AI Predictions

```sql
CREATE TABLE discharge_predictions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    predicted_discharge_time TIMESTAMPTZ NOT NULL,
    confidence_score DECIMAL(4,3), -- 0.000 to 1.000
    prediction_window_hours INTEGER NOT NULL DEFAULT 4, -- prediction within N-hour window
    model_version VARCHAR(50) NOT NULL,
    feature_snapshot JSONB, -- snapshot of input features used
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_discharge_predictions_encounter ON discharge_predictions(encounter_id, created_at DESC);

CREATE TABLE demand_forecasts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id UUID NOT NULL REFERENCES locations(id),
    forecast_datetime TIMESTAMPTZ NOT NULL,
    forecast_horizon_hours INTEGER NOT NULL, -- 24, 48, or 72
    predicted_demand INTEGER NOT NULL,
    confidence_lower INTEGER,
    confidence_upper INTEGER,
    model_version VARCHAR(50) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_demand_forecasts_unit ON demand_forecasts(unit_id, forecast_datetime);
```

## RTLS & IoT Integration

```sql
CREATE TABLE rtls_devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_type VARCHAR(30) NOT NULL, -- 'bed_sensor','patient_badge','staff_badge','asset_tag'
    device_identifier VARCHAR(100) NOT NULL UNIQUE,
    technology VARCHAR(30), -- 'ble','uwb','wifi','rfid','ultrasound'
    associated_bed_id UUID REFERENCES beds(id),
    associated_patient_id UUID REFERENCES patients(id),
    battery_level_pct INTEGER,
    last_seen_at TIMESTAMPTZ,
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rtls_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES rtls_devices(id),
    location_id UUID REFERENCES locations(id),
    event_type VARCHAR(30) NOT NULL, -- 'presence_detected','presence_lost','button_press','low_battery'
    detected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    signal_strength INTEGER,
    raw_payload JSONB
);

CREATE INDEX idx_rtls_events_device ON rtls_events(device_id, detected_at DESC);
CREATE INDEX idx_rtls_events_location ON rtls_events(location_id, detected_at DESC);
```

## Users & Access Control

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role VARCHAR(50) NOT NULL, -- 'bed_coordinator','charge_nurse','house_supervisor','evs_staff','admin','physician'
    organization_id UUID NOT NULL REFERENCES organizations(id),
    primary_unit_id UUID REFERENCES locations(id),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL, -- 'bed_status_change','bed_assignment','patient_view','report_submit'
    resource_type VARCHAR(50) NOT NULL, -- 'bed','encounter','patient','report'
    resource_id UUID,
    details JSONB,
    ip_address INET,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_user ON audit_log(user_id, occurred_at DESC);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_log_occurred ON audit_log(occurred_at);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Facility Hierarchy | 2 | organizations, locations (self-referencing hierarchy) |
| Bed Management | 3 | beds, bed_status_codes, bed_status_history |
| Patient & Encounters | 3 | patients, encounters, bed_assignments |
| Workflow | 2 | bed_requests, housekeeping_tasks |
| ADT Integration | 1 | adt_messages |
| Capacity Reporting | 2 | capacity_reports, capacity_measures |
| AI Predictions | 2 | discharge_predictions, demand_forecasts |
| RTLS / IoT | 2 | rtls_devices, rtls_events |
| Users & Audit | 2 | users, audit_log |
| **Total** | **19** | |

---

## Key Design Decisions

1. **Self-referencing `locations` table for facility hierarchy.** Rather than separate tables for facility, building, wing, unit, room, and bed, a single `locations` table with `parent_location_id` supports arbitrary hierarchy depth. This aligns directly with FHIR Location.partOf and enables recursive CTE queries to traverse the tree.

2. **Separate `beds` table from `locations`.** While beds are locations, they have many bed-specific attributes (acuity, isolation capability, telemetry). A dedicated `beds` table with a 1:1 relationship to the bed-level `locations` row avoids NULL columns on non-bed locations.

3. **HL7 v2 Table 0116 as the canonical bed status vocabulary.** Using the standard code system ensures interoperability with any HL7-compliant system and simplifies FHIR Location.operationalStatus mapping.

4. **`bed_status_history` for change tracking.** Every status change is recorded with who/what triggered it, enabling turnaround time calculations and operational analytics without full event sourcing overhead.

5. **`adt_messages` stores raw HL7 v2 messages.** Preserving the original message text enables reprocessing, debugging, and compliance auditing. The table links processed ADT events to the patients and encounters they affected.

6. **FHIR SANER/US SAFR-aligned capacity reporting.** The `capacity_reports` and `capacity_measures` tables mirror MeasureReport structure, making it straightforward to serialize to FHIR for NHSN submission.

7. **AI predictions stored in separate tables.** Discharge predictions and demand forecasts are append-only with model version tracking, supporting A/B testing and accuracy measurement without polluting operational tables.

8. **UUID primary keys throughout.** Supports multi-facility deployments, FHIR resource identity, and distributed system architectures without central ID coordination.

9. **Explicit foreign keys enforce referential integrity.** Every relationship is enforced at the database level, preventing orphaned records at the cost of slightly slower writes.

10. **Partial indexes for active/pending queries.** Indexes like `idx_bed_assignments_active` use WHERE clauses to index only the rows that matter for real-time operations, improving query performance on hot paths.
