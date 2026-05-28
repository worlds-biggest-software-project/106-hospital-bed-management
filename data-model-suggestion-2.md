# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Hospital Bed Management · Created: 2026-05-19

## Philosophy

In this model, the single source of truth is an append-only event store. Every state change in the system -- a bed becoming dirty, a patient being admitted, a housekeeping task being dispatched -- is captured as an immutable event. The current state of any entity is derived by replaying its event stream. Read-optimized materialized views (projections) are built from the event stream to serve dashboards, API queries, and reports.

This approach is a natural fit for hospital bed management because the domain is inherently event-driven: HL7 v2 ADT messages are already events (A01=PatientAdmitted, A02=PatientTransferred, A03=PatientDischarged). HIPAA and Joint Commission standards require comprehensive audit trails of all patient location changes. Event sourcing delivers this by design rather than as an afterthought. The pattern also enables powerful temporal queries: "What was the bed census at 3 AM last Tuesday?" or "Show me all bed status changes during the flu surge."

The CQRS (Command Query Responsibility Segregation) complement means writes go through command handlers that validate business rules and emit events, while reads come from purpose-built projections optimized for each use case (bed board, capacity dashboard, NHSN report).

**Best for:** Health systems that require complete, tamper-evident audit trails, need temporal queries for retrospective analysis, or plan to build AI/ML models on historical bed flow patterns.

**Trade-offs:**
- (+) Complete, immutable audit trail satisfying HIPAA, Joint Commission, and CMS requirements
- (+) Temporal queries are trivial: replay events to any point in time
- (+) Natural fit for ADT message processing -- events map 1:1 to ADT messages
- (+) AI/ML training data is a byproduct: the event store IS the training dataset
- (+) Independent scaling of read and write paths
- (-) Higher implementation complexity: event handlers, projections, eventual consistency
- (-) Projection rebuild time can be significant for large event stores
- (-) Eventual consistency between event store and read models requires careful UX design
- (-) Debugging requires understanding event replay, not just current state
- (-) Storage grows continuously; requires archival/compaction strategy

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| HL7 v2 ADT Messages | ADT messages map directly to domain events: A01→PatientAdmitted, A02→PatientTransferred, A03→PatientDischarged. The event store is the canonical record of all ADT processing |
| HL7 FHIR R4/R5 Location | Read-model projections reconstruct current FHIR Location state from events; FHIR responses are generated from projections, not the event store |
| HL7 FHIR SANER / US SAFR | Capacity report projections aggregate events over reporting periods to produce MeasureReport-compatible data |
| IHE BED Profile | Bed request workflow events (BedRequested, BedOffered, BedAccepted, BedAssigned) model IHE BED actor transactions |
| CDC/NHSN Reporting | NHSN projection replays capacity-relevant events within reporting windows to compute required metrics |
| HIPAA | The event store itself IS the audit trail; no separate audit log needed |
| ISO/IEC 24730 (RTLS) | RTLS sensor readings are ingested as events, triggering bed status change events via event handlers |

---

## Event Store

```sql
-- The single source of truth: an append-only event store
-- All state is derived from replaying events in this table

CREATE TABLE events (
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id UUID NOT NULL,          -- aggregate root ID (bed_id, encounter_id, request_id, etc.)
    stream_type VARCHAR(50) NOT NULL, -- 'Bed','Encounter','BedRequest','HousekeepingTask','Facility'
    event_type VARCHAR(100) NOT NULL, -- e.g., 'BedStatusChanged','PatientAdmitted','BedRequested'
    event_version INTEGER NOT NULL,   -- optimistic concurrency: sequential version per stream
    event_data JSONB NOT NULL,        -- event payload (see examples below)
    metadata JSONB,                   -- correlation IDs, user context, source system
    -- metadata example: {"user_id":"...","source":"adt","adt_message_id":"...","correlation_id":"...","ip":"10.0.1.5"}
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, event_version)  -- ensures ordering within a stream
);

-- Primary query path: replay events for a specific aggregate
CREATE INDEX idx_events_stream ON events(stream_id, event_version);

-- Secondary: query events by type across all streams (for projections)
CREATE INDEX idx_events_type ON events(event_type, occurred_at);

-- Tertiary: time-range queries for analytics and reporting
CREATE INDEX idx_events_occurred ON events(occurred_at);

-- Projection checkpoint: tracks which event each projection has processed
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id UUID REFERENCES events(event_id),
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status VARCHAR(20) NOT NULL DEFAULT 'running' -- 'running','paused','rebuilding','error'
);
```

## Event Type Catalog

```sql
-- Reference table documenting all known event types and their schemas
-- Not enforced at DB level; serves as documentation and validation reference

CREATE TABLE event_type_catalog (
    event_type VARCHAR(100) PRIMARY KEY,
    stream_type VARCHAR(50) NOT NULL,
    description TEXT NOT NULL,
    schema_version INTEGER NOT NULL DEFAULT 1,
    example_payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Key event types and their payloads:

-- BedStatusChanged
-- stream_type: Bed
-- event_data: {
--   "bed_id": "uuid",
--   "previous_status": "O",
--   "new_status": "H",
--   "change_source": "adt",
--   "adt_message_type": "A03",
--   "adt_message_id": "uuid"
-- }

-- PatientAdmitted (from ADT A01)
-- stream_type: Encounter
-- event_data: {
--   "encounter_id": "uuid",
--   "patient_id": "uuid",
--   "mrn": "MRN123456",
--   "encounter_number": "V20260519001",
--   "encounter_class": "inpatient",
--   "admit_source": "ed",
--   "admitting_diagnosis": "J18.9",
--   "acuity_score": 3,
--   "isolation_required": true,
--   "isolation_type": "droplet"
-- }

-- PatientTransferred (from ADT A02)
-- stream_type: Encounter
-- event_data: {
--   "encounter_id": "uuid",
--   "from_bed_id": "uuid",
--   "to_bed_id": "uuid",
--   "transfer_reason": "upgrade",
--   "ordered_by": "uuid"
-- }

-- PatientDischarged (from ADT A03)
-- stream_type: Encounter
-- event_data: {
--   "encounter_id": "uuid",
--   "discharge_disposition": "home",
--   "discharge_datetime": "2026-05-19T14:30:00Z"
-- }

-- BedRequested
-- stream_type: BedRequest
-- event_data: {
--   "request_id": "uuid",
--   "patient_id": "uuid",
--   "encounter_id": "uuid",
--   "requesting_unit_id": "uuid",
--   "target_unit_id": "uuid",
--   "priority": "urgent",
--   "required_acuity": "icu",
--   "requires_isolation": true,
--   "isolation_type": "airborne"
-- }

-- BedAssigned
-- stream_type: BedRequest
-- event_data: {
--   "request_id": "uuid",
--   "bed_id": "uuid",
--   "assigned_by": "uuid",
--   "assignment_reason": "admission"
-- }

-- HousekeepingDispatched
-- stream_type: HousekeepingTask
-- event_data: {
--   "task_id": "uuid",
--   "bed_id": "uuid",
--   "task_type": "terminal_clean",
--   "priority": "stat",
--   "assigned_to": "uuid",
--   "triggered_by": "discharge"
-- }

-- HousekeepingCompleted
-- stream_type: HousekeepingTask
-- event_data: {
--   "task_id": "uuid",
--   "bed_id": "uuid",
--   "completed_by": "uuid",
--   "turnaround_minutes": 42
-- }

-- DischargePredicted
-- stream_type: Encounter
-- event_data: {
--   "encounter_id": "uuid",
--   "predicted_discharge_time": "2026-05-20T10:00:00Z",
--   "confidence_score": 0.89,
--   "model_version": "lostv3.2",
--   "prediction_window_hours": 4
-- }

-- CapacityReportSubmitted
-- stream_type: Facility
-- event_data: {
--   "facility_id": "uuid",
--   "report_type": "nhsn_weekly",
--   "period_start": "2026-05-12",
--   "period_end": "2026-05-18",
--   "measures": {
--     "numTotBeds": 450,
--     "numBedsOcc": 412,
--     "numICUBeds": 48,
--     "numICUBedsOcc": 41
--   }
-- }

-- RtlsPresenceDetected
-- stream_type: Bed
-- event_data: {
--   "bed_id": "uuid",
--   "device_id": "uuid",
--   "device_type": "bed_sensor",
--   "signal_strength": -45,
--   "technology": "ble"
-- }
```

## Read-Model Projections

```sql
-- ============================================================
-- PROJECTION: Current Bed Board (the real-time bed status view)
-- ============================================================
-- Rebuilt by replaying BedStatusChanged, BedAssigned, PatientAdmitted,
-- PatientDischarged, HousekeepingCompleted events

CREATE TABLE proj_bed_board (
    bed_id UUID PRIMARY KEY,
    location_path TEXT NOT NULL,       -- 'Main Hospital > Floor 3 > Unit 3A > Room 301 > Bed A'
    unit_id UUID NOT NULL,
    unit_name VARCHAR(255) NOT NULL,
    bed_number VARCHAR(20) NOT NULL,
    operational_status VARCHAR(10) NOT NULL, -- HL7 v2 Table 0116 codes
    status_since TIMESTAMPTZ NOT NULL,
    current_patient_id UUID,
    current_patient_mrn VARCHAR(50),
    current_encounter_id UUID,
    encounter_class VARCHAR(20),
    admit_datetime TIMESTAMPTZ,
    expected_discharge TIMESTAMPTZ,
    acuity_level VARCHAR(20),
    isolation_type VARCHAR(50),
    attending_provider VARCHAR(200),
    housekeeping_task_id UUID,
    housekeeping_status VARCHAR(30),
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_bed_board_unit ON proj_bed_board(unit_id);
CREATE INDEX idx_proj_bed_board_status ON proj_bed_board(operational_status);

-- ============================================================
-- PROJECTION: Unit Census Summary
-- ============================================================
-- Rebuilt from bed board events, aggregated per unit

CREATE TABLE proj_unit_census (
    unit_id UUID PRIMARY KEY,
    unit_name VARCHAR(255) NOT NULL,
    facility_id UUID NOT NULL,
    total_beds INTEGER NOT NULL DEFAULT 0,
    occupied_beds INTEGER NOT NULL DEFAULT 0,
    available_beds INTEGER NOT NULL DEFAULT 0,
    dirty_beds INTEGER NOT NULL DEFAULT 0,
    housekeeping_beds INTEGER NOT NULL DEFAULT 0,
    isolation_beds_in_use INTEGER NOT NULL DEFAULT 0,
    occupancy_rate DECIMAL(5,2),
    pending_admissions INTEGER NOT NULL DEFAULT 0,
    expected_discharges_next_4h INTEGER NOT NULL DEFAULT 0,
    expected_discharges_next_8h INTEGER NOT NULL DEFAULT 0,
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_unit_census_facility ON proj_unit_census(facility_id);

-- ============================================================
-- PROJECTION: Pending Bed Requests
-- ============================================================

CREATE TABLE proj_pending_requests (
    request_id UUID PRIMARY KEY,
    patient_id UUID NOT NULL,
    patient_mrn VARCHAR(50),
    encounter_id UUID,
    requesting_unit VARCHAR(255),
    target_unit VARCHAR(255),
    priority VARCHAR(20) NOT NULL,
    required_acuity VARCHAR(20),
    requires_isolation BOOLEAN,
    isolation_type VARCHAR(50),
    requested_at TIMESTAMPTZ NOT NULL,
    wait_time_minutes INTEGER, -- calculated
    status VARCHAR(30) NOT NULL,
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_pending_requests_status ON proj_pending_requests(status, priority, requested_at);

-- ============================================================
-- PROJECTION: NHSN Capacity Report (for FHIR SANER / US SAFR)
-- ============================================================

CREATE TABLE proj_capacity_snapshot (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id UUID NOT NULL,
    snapshot_datetime TIMESTAMPTZ NOT NULL,
    total_inpatient_beds INTEGER NOT NULL,
    occupied_inpatient_beds INTEGER NOT NULL,
    available_inpatient_beds INTEGER NOT NULL,
    total_icu_beds INTEGER NOT NULL,
    occupied_icu_beds INTEGER NOT NULL,
    available_icu_beds INTEGER NOT NULL,
    total_pediatric_beds INTEGER NOT NULL,
    occupied_pediatric_beds INTEGER NOT NULL,
    total_nicu_beds INTEGER NOT NULL,
    occupied_nicu_beds INTEGER NOT NULL,
    covid_admissions_current INTEGER DEFAULT 0,
    influenza_admissions_current INTEGER DEFAULT 0,
    rsv_admissions_current INTEGER DEFAULT 0,
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_capacity_facility ON proj_capacity_snapshot(facility_id, snapshot_datetime DESC);

-- ============================================================
-- PROJECTION: Housekeeping Active Tasks
-- ============================================================

CREATE TABLE proj_housekeeping_tasks (
    task_id UUID PRIMARY KEY,
    bed_id UUID NOT NULL,
    bed_number VARCHAR(20),
    unit_name VARCHAR(255),
    task_type VARCHAR(30) NOT NULL,
    task_status VARCHAR(30) NOT NULL,
    priority VARCHAR(20) NOT NULL,
    assigned_to UUID,
    assigned_to_name VARCHAR(200),
    dispatched_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    elapsed_minutes INTEGER,
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_housekeeping_status ON proj_housekeeping_tasks(task_status, priority);
```

## Reference Data (Non-Event Tables)

```sql
-- These tables store slowly-changing reference data that is NOT event-sourced
-- They are managed via standard CRUD and referenced by events

CREATE TABLE ref_organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    identifier VARCHAR(100),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_locations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES ref_organizations(id),
    parent_location_id UUID REFERENCES ref_locations(id),
    location_type VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    physical_type VARCHAR(50),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_beds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id UUID NOT NULL REFERENCES ref_locations(id),
    bed_number VARCHAR(20) NOT NULL,
    acuity_level VARCHAR(20),
    is_isolation_capable BOOLEAN NOT NULL DEFAULT false,
    isolation_type VARCHAR(50),
    has_telemetry BOOLEAN NOT NULL DEFAULT false,
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ref_users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) NOT NULL UNIQUE,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    role VARCHAR(50) NOT NULL,
    organization_id UUID NOT NULL REFERENCES ref_organizations(id),
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Example Queries

```sql
-- Temporal query: What was the bed board state at 3 AM last Tuesday?
-- Replay all events up to that timestamp for bed streams

SELECT
    e.stream_id AS bed_id,
    (e.event_data->>'new_status') AS status_at_time,
    e.occurred_at
FROM events e
INNER JOIN (
    SELECT stream_id, MAX(event_version) AS max_version
    FROM events
    WHERE stream_type = 'Bed'
      AND event_type = 'BedStatusChanged'
      AND occurred_at <= '2026-05-13 03:00:00-05'
    GROUP BY stream_id
) latest ON e.stream_id = latest.stream_id AND e.event_version = latest.max_version
WHERE e.stream_type = 'Bed' AND e.event_type = 'BedStatusChanged';

-- Average bed turnaround time for the past 7 days
-- Uses paired HousekeepingDispatched / HousekeepingCompleted events

SELECT
    AVG((completed.event_data->>'turnaround_minutes')::INTEGER) AS avg_turnaround_minutes,
    COUNT(*) AS completed_tasks
FROM events dispatched
JOIN events completed
    ON dispatched.stream_id = completed.stream_id
    AND completed.event_type = 'HousekeepingCompleted'
WHERE dispatched.event_type = 'HousekeepingDispatched'
  AND dispatched.occurred_at >= now() - INTERVAL '7 days';

-- Discharge prediction accuracy: compare predicted vs actual discharge times

SELECT
    p.stream_id AS encounter_id,
    (p.event_data->>'predicted_discharge_time')::TIMESTAMPTZ AS predicted,
    (d.event_data->>'discharge_datetime')::TIMESTAMPTZ AS actual,
    ABS(EXTRACT(EPOCH FROM (
        (d.event_data->>'discharge_datetime')::TIMESTAMPTZ -
        (p.event_data->>'predicted_discharge_time')::TIMESTAMPTZ
    )) / 3600) AS error_hours
FROM events p
JOIN events d ON p.stream_id = d.stream_id AND d.event_type = 'PatientDischarged'
WHERE p.event_type = 'DischargePredicted'
  AND p.occurred_at >= now() - INTERVAL '30 days';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | events, projection_checkpoints |
| Event Documentation | 1 | event_type_catalog |
| Read-Model Projections | 5 | proj_bed_board, proj_unit_census, proj_pending_requests, proj_capacity_snapshot, proj_housekeeping_tasks |
| Reference Data | 4 | ref_organizations, ref_locations, ref_beds, ref_users |
| **Total** | **12** | Plus additional projections as needed |

---

## Key Design Decisions

1. **Single `events` table as the sole source of truth.** All state changes flow through the event store. This provides a complete, tamper-evident audit trail that satisfies HIPAA and Joint Commission requirements without a separate audit log table.

2. **ADT messages map directly to domain events.** HL7 v2 ADT A01/A02/A03 messages are translated to PatientAdmitted/PatientTransferred/PatientDischarged events. The event store preserves the semantic meaning of each ADT message permanently.

3. **Optimistic concurrency via `(stream_id, event_version)`.** The unique constraint prevents concurrent writes to the same aggregate from creating conflicting state. Command handlers must read the current version before writing.

4. **JSONB event payloads for schema flexibility.** Different event types carry different data. JSONB allows event schemas to evolve (add fields) without ALTER TABLE. An event_type_catalog documents expected schemas.

5. **Projections are disposable and rebuildable.** Every `proj_*` table can be dropped and reconstructed by replaying the event store. This means read models can be refactored, new dashboards added, or bugs fixed by rebuilding projections.

6. **Reference data is NOT event-sourced.** Facility hierarchy, bed attributes, and user accounts change infrequently and don't benefit from event sourcing. They are managed via standard CRUD in `ref_*` tables.

7. **Projection checkpoints enable incremental processing.** Each projection tracks which event it last processed, enabling efficient catch-up without replaying the entire event store on every update.

8. **NHSN capacity projection is a time-series aggregate.** Rather than computing capacity metrics on demand, the projection maintains snapshots at regular intervals, making FHIR SANER/US SAFR report generation a simple SELECT.

9. **Event store doubles as AI/ML training data.** The complete history of bed status changes, patient flow events, and discharge outcomes is available for training discharge prediction and demand forecasting models without any ETL pipeline.

10. **Eventual consistency is acceptable for this domain.** Bed board updates can tolerate sub-second latency between event write and projection update. The UX should show "last updated" timestamps to set expectations.
