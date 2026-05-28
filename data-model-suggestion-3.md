# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Hospital Bed Management · Created: 2026-05-19

## Philosophy

This model uses PostgreSQL relational tables for core entities and relationships that are universal across all hospital deployments, combined with JSONB columns for attributes that vary by facility type, jurisdiction, specialty, or regulatory context. The "fixed core, flexible periphery" pattern enables a single schema to serve a children's hospital, a VA medical center, a rural critical-access hospital, and a large academic medical center -- without requiring schema changes for each.

The JSONB approach is well-suited for hospital bed management because bed attributes, unit configurations, regulatory requirements, and workflow rules vary significantly across facilities. A pediatric ICU bed has different attributes than a psych unit bed. UK NHS reporting requirements differ from US NHSN requirements. Rather than creating hundreds of nullable columns or dozens of subtype tables, JSONB columns absorb this variation while relational columns enforce the universal structure.

This hybrid pattern is widely used in modern SaaS healthcare platforms. FHIR itself uses a similar philosophy: standardized resource fields plus `extension` arrays for profile-specific data.

**Best for:** Multi-tenant SaaS deployments serving diverse hospital types, rapid MVP development with iterative schema evolution, and products that need to accommodate jurisdiction-specific regulatory requirements without forking the schema.

**Trade-offs:**
- (+) Single schema serves diverse hospital types without modifications
- (+) New bed attributes, custom fields, and jurisdiction-specific data added without migrations
- (+) Faster initial development: fewer tables, simpler ORM mapping
- (+) JSONB supports GIN indexing for efficient queries on variable fields
- (+) Natural fit for FHIR extension data that doesn't map to a fixed column
- (-) JSONB fields are harder to enforce with database-level constraints
- (-) Application code must validate JSONB structure (schema-on-write)
- (-) Reporting queries on JSONB fields are more complex than on flat columns
- (-) JSONB storage is less space-efficient than typed columns for frequently-used fields
- (-) Migration from JSONB to typed columns is needed if a field proves universally used

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| HL7 FHIR R4/R5 Location | Core Location fields map to relational columns; FHIR extensions and profile-specific data stored in `fhir_extensions` JSONB column |
| HL7 v2 Table 0116 (Bed Status) | `operational_status` is a relational column with CHECK constraint; extended status metadata in JSONB |
| HL7 v2 ADT Messages | `adt_messages` table with relational fields for routing + JSONB `parsed_segments` for full PID/PV1/EVN segment data |
| HL7 FHIR SANER / US SAFR | Capacity reporting uses relational structure for standard NHSN measures + JSONB `additional_measures` for jurisdiction-specific metrics |
| CDC/NHSN Reporting | Standard NHSN metrics in typed columns; respiratory pathogen breakdowns in JSONB |
| IHE BED Profile | Bed request workflow in relational tables; custom matching criteria in JSONB |
| HIPAA | Audit log with relational metadata + JSONB details for flexible event capture |
| ISO 3166 / Regional regulations | `jurisdiction_config` JSONB on facility for region-specific rules |

---

## Facility & Location Hierarchy

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    org_type VARCHAR(50) NOT NULL DEFAULT 'health_system', -- 'health_system','hospital','clinic'
    identifier VARCHAR(100),
    identifier_system VARCHAR(255),
    active BOOLEAN NOT NULL DEFAULT true,
    -- JSONB for org-level configuration that varies
    config JSONB NOT NULL DEFAULT '{}',
    -- config example: {
    --   "timezone": "America/Chicago",
    --   "locale": "en-US",
    --   "bed_status_workflow": "standard",
    --   "nhsn_facility_id": "12345",
    --   "jurisdiction": "US-IL",
    --   "regulatory_framework": "cms_cop",
    --   "custom_acuity_scale": {"levels": 5, "labels": ["Critical","Acute","Moderate","Low","Observation"]}
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE locations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    parent_id UUID REFERENCES locations(id),
    location_type VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    code VARCHAR(50), -- short code used in HL7 messages (e.g., '3A', 'ICU-1')
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    physical_type VARCHAR(50),
    -- JSONB for location-type-specific attributes
    attributes JSONB NOT NULL DEFAULT '{}',
    -- For a facility: {
    --   "address": {"line": ["123 Main St"], "city": "Chicago", "state": "IL", "postalCode": "60601"},
    --   "latitude": 41.8781, "longitude": -87.6298,
    --   "license_number": "H-12345",
    --   "trauma_level": "Level I",
    --   "teaching_status": "academic"
    -- }
    -- For a unit: {
    --   "specialty": "cardiac",
    --   "target_nurse_ratio": "1:4",
    --   "max_capacity": 32,
    --   "overflow_allowed": true,
    --   "isolation_rooms": 4,
    --   "charge_nurse_phone": "x5432"
    -- }
    -- For a room: {
    --   "room_type": "semi_private",
    --   "max_beds": 2,
    --   "has_negative_pressure": true,
    --   "has_window": true,
    --   "square_feet": 280
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_location_type CHECK (location_type IN ('facility','building','wing','unit','room','bed'))
);

CREATE INDEX idx_locations_parent ON locations(parent_id);
CREATE INDEX idx_locations_org ON locations(organization_id);
CREATE INDEX idx_locations_type ON locations(location_type);
-- GIN index for querying JSONB attributes
CREATE INDEX idx_locations_attributes ON locations USING GIN (attributes);
```

## Beds

```sql
CREATE TABLE beds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id UUID NOT NULL REFERENCES locations(id) UNIQUE,
    bed_number VARCHAR(20) NOT NULL,
    operational_status VARCHAR(10) NOT NULL DEFAULT 'U',
    -- Universal relational columns (used in every deployment)
    acuity_level VARCHAR(20),
    is_isolation_capable BOOLEAN NOT NULL DEFAULT false,
    has_telemetry BOOLEAN NOT NULL DEFAULT false,
    gender_assignment VARCHAR(20) DEFAULT 'any',
    active BOOLEAN NOT NULL DEFAULT true,
    -- JSONB for deployment-specific bed attributes
    attributes JSONB NOT NULL DEFAULT '{}',
    -- Example for a pediatric hospital: {
    --   "crib_capable": true,
    --   "max_patient_age_years": 18,
    --   "has_parent_bed": true,
    --   "toy_sanitization_required": true
    -- }
    -- Example for a psych unit: {
    --   "is_ligature_safe": true,
    --   "has_camera_monitoring": true,
    --   "seclusion_room": false,
    --   "elopement_risk_zone": "high"
    -- }
    -- Example for a bariatric unit: {
    --   "max_weight_kg": 350,
    --   "is_bariatric": true,
    --   "bed_width_cm": 120,
    --   "ceiling_lift": true
    -- }
    -- Example for an ICU: {
    --   "ventilator_equipped": true,
    --   "has_hemodynamic_monitoring": true,
    --   "ecmo_capable": false,
    --   "has_dialysis_hookup": true
    -- }
    status_changed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_bed_status CHECK (operational_status IN ('C','H','I','K','O','U'))
);

CREATE INDEX idx_beds_status ON beds(operational_status);
CREATE INDEX idx_beds_acuity ON beds(acuity_level);
CREATE INDEX idx_beds_active ON beds(active) WHERE active = true;
CREATE INDEX idx_beds_attributes ON beds USING GIN (attributes);
```

## Patients & Encounters

```sql
CREATE TABLE patients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mrn VARCHAR(50) NOT NULL,
    mrn_authority VARCHAR(100) NOT NULL DEFAULT 'local',
    fhir_id VARCHAR(255),
    demographics JSONB NOT NULL DEFAULT '{}',
    -- demographics: {
    --   "first_name": "Jane",
    --   "last_name": "Doe",
    --   "date_of_birth": "1955-03-15",
    --   "gender": "female",
    --   "language": "en",
    --   "contact_phone": "555-0123"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(mrn, mrn_authority)
);

CREATE TABLE encounters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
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
    -- JSONB for variable clinical/administrative context
    clinical_context JSONB NOT NULL DEFAULT '{}',
    -- clinical_context: {
    --   "admitting_diagnosis": {"code": "J18.9", "system": "ICD-10", "display": "Pneumonia, unspecified"},
    --   "attending_provider": {"id": "uuid", "name": "Dr. Smith", "npi": "1234567890"},
    --   "admit_source": "ed",
    --   "discharge_disposition": null,
    --   "discharge_barriers": [
    --     {"type": "pending_lab", "description": "Awaiting blood culture", "since": "2026-05-19T08:00:00Z"},
    --     {"type": "home_care", "description": "Home health referral pending", "since": "2026-05-19T10:00:00Z"}
    --   ],
    --   "code_status": "full",
    --   "fall_risk": "high",
    --   "mobility": "bed_only"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_encounters_patient ON encounters(patient_id);
CREATE INDEX idx_encounters_status ON encounters(status);
CREATE INDEX idx_encounters_bed ON encounters(current_bed_id);
CREATE INDEX idx_encounters_clinical ON encounters USING GIN (clinical_context);
```

## Bed Requests & Assignments

```sql
CREATE TABLE bed_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID REFERENCES encounters(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    requesting_unit_id UUID REFERENCES locations(id),
    target_unit_id UUID REFERENCES locations(id),
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    priority VARCHAR(20) NOT NULL DEFAULT 'routine',
    -- Universal matching criteria as relational columns
    required_acuity VARCHAR(20),
    requires_isolation BOOLEAN NOT NULL DEFAULT false,
    isolation_type VARCHAR(50),
    requires_telemetry BOOLEAN NOT NULL DEFAULT false,
    -- Deployment-specific matching criteria in JSONB
    custom_criteria JSONB NOT NULL DEFAULT '{}',
    -- custom_criteria: {
    --   "gender_preference": "female",
    --   "max_patient_age_years": 18,     -- pediatric
    --   "requires_bariatric": true,
    --   "requires_negative_pressure": true,
    --   "preferred_floor": 3,
    --   "language_preference": "es",
    --   "requires_camera_monitoring": false
    -- }
    requested_by UUID NOT NULL,
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    fulfilled_at TIMESTAMPTZ,
    assigned_bed_id UUID REFERENCES beds(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bed_requests_status ON bed_requests(status, priority, requested_at);
CREATE INDEX idx_bed_requests_criteria ON bed_requests USING GIN (custom_criteria);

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

CREATE INDEX idx_bed_assignments_encounter ON bed_assignments(encounter_id);
CREATE INDEX idx_bed_assignments_bed ON bed_assignments(bed_id);
CREATE INDEX idx_bed_assignments_active ON bed_assignments(status)
    WHERE status IN ('assigned','accepted','active');
```

## Housekeeping

```sql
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
    -- JSONB for task-specific details
    task_details JSONB NOT NULL DEFAULT '{}',
    -- task_details: {
    --   "cleaning_protocol": "c_diff",
    --   "uv_disinfection_required": true,
    --   "linen_change": true,
    --   "equipment_to_remove": ["iv_pump", "sequential_compression"],
    --   "notes": "Patient had MRSA, full terminal clean per protocol"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_housekeeping_status ON housekeeping_tasks(status, priority);
CREATE INDEX idx_housekeeping_bed ON housekeeping_tasks(bed_id);
```

## ADT Integration

```sql
CREATE TABLE adt_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_type VARCHAR(10) NOT NULL,
    message_control_id VARCHAR(100) NOT NULL,
    sending_facility VARCHAR(100),
    sending_application VARCHAR(100),
    processing_status VARCHAR(20) NOT NULL DEFAULT 'received',
    error_message TEXT,
    -- Store parsed HL7 segments as JSONB instead of raw text
    -- This enables querying on any segment/field without parsing
    parsed_segments JSONB NOT NULL,
    -- parsed_segments: {
    --   "MSH": {"sending_facility": "EPIC", "message_type": "ADT^A01", "message_control_id": "MSG00001"},
    --   "EVN": {"event_type": "A01", "recorded_datetime": "20260519143000"},
    --   "PID": {"patient_id": "MRN123456", "last_name": "DOE", "first_name": "JANE", "dob": "19550315", "gender": "F"},
    --   "PV1": {"patient_class": "I", "assigned_location": "3A^301^A", "attending_doctor": "1234567890^SMITH^JOHN"}
    -- }
    patient_id UUID REFERENCES patients(id),
    encounter_id UUID REFERENCES encounters(id),
    received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_adt_type ON adt_messages(message_type);
CREATE INDEX idx_adt_status ON adt_messages(processing_status);
CREATE INDEX idx_adt_received ON adt_messages(received_at);
CREATE INDEX idx_adt_segments ON adt_messages USING GIN (parsed_segments);
```

## Capacity Reporting

```sql
CREATE TABLE capacity_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    facility_id UUID NOT NULL REFERENCES locations(id),
    snapshot_at TIMESTAMPTZ NOT NULL,
    report_type VARCHAR(50) NOT NULL DEFAULT 'internal',
    -- Standard NHSN metrics as relational columns
    total_inpatient_beds INTEGER NOT NULL,
    occupied_inpatient_beds INTEGER NOT NULL,
    total_icu_beds INTEGER NOT NULL,
    occupied_icu_beds INTEGER NOT NULL,
    -- Jurisdiction-specific or extended metrics in JSONB
    extended_metrics JSONB NOT NULL DEFAULT '{}',
    -- US NHSN example: {
    --   "total_pediatric_beds": 40,
    --   "occupied_pediatric_beds": 28,
    --   "total_nicu_beds": 20,
    --   "occupied_nicu_beds": 15,
    --   "covid_admissions_adult": 3,
    --   "covid_admissions_pediatric": 0,
    --   "influenza_admissions": 7,
    --   "rsv_admissions": 2,
    --   "staffed_beds_adult": 380,
    --   "surge_beds_available": 20
    -- }
    -- UK NHS example: {
    --   "general_acute_beds": 400,
    --   "occupied_general_acute": 380,
    --   "maternity_beds": 30,
    --   "occupied_maternity": 22,
    --   "mental_health_beds": 60,
    --   "occupied_mental_health": 55,
    --   "delayed_transfers_of_care": 12,
    --   "dtoc_reasons": {"awaiting_social_care": 5, "awaiting_nursing_home": 4, "other": 3}
    -- }
    submission_status VARCHAR(30) DEFAULT 'draft',
    submitted_at TIMESTAMPTZ,
    fhir_measure_report_id VARCHAR(255),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_capacity_facility_time ON capacity_snapshots(facility_id, snapshot_at DESC);
CREATE INDEX idx_capacity_extended ON capacity_snapshots USING GIN (extended_metrics);
```

## AI Predictions

```sql
CREATE TABLE discharge_predictions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    predicted_discharge TIMESTAMPTZ NOT NULL,
    confidence DECIMAL(4,3),
    window_hours INTEGER NOT NULL DEFAULT 4,
    model_version VARCHAR(50) NOT NULL,
    -- Feature importance and model details in JSONB
    model_output JSONB NOT NULL DEFAULT '{}',
    -- model_output: {
    --   "features_used": ["diagnosis", "los_so_far", "pending_orders", "age", "comorbidity_score"],
    --   "feature_importance": {"diagnosis": 0.35, "los_so_far": 0.25, "pending_orders": 0.20},
    --   "barriers_detected": ["pending_consult", "pending_home_health"],
    --   "similar_patients_median_los_hours": 72,
    --   "recommended_actions": ["expedite cardiology consult", "initiate home health referral"]
    -- }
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
    model_output JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_forecasts_unit ON demand_forecasts(unit_id, forecast_for);
```

## RTLS Integration

```sql
CREATE TABLE rtls_devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_identifier VARCHAR(100) NOT NULL UNIQUE,
    device_type VARCHAR(30) NOT NULL,
    technology VARCHAR(30),
    associated_bed_id UUID REFERENCES beds(id),
    active BOOLEAN NOT NULL DEFAULT true,
    -- Device-specific attributes in JSONB (vary by vendor and technology)
    device_config JSONB NOT NULL DEFAULT '{}',
    -- device_config: {
    --   "vendor": "sonitor",
    --   "firmware_version": "4.2.1",
    --   "battery_type": "CR2032",
    --   "transmission_interval_sec": 10,
    --   "sensitivity": "high"
    -- }
    last_seen_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- RTLS events stored in a time-partitioned structure for high-volume sensor data
CREATE TABLE rtls_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES rtls_devices(id),
    location_id UUID REFERENCES locations(id),
    event_type VARCHAR(30) NOT NULL,
    detected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    event_data JSONB NOT NULL DEFAULT '{}'
    -- event_data: {"signal_strength": -45, "confidence": 0.95, "zone": "bed_area"}
);

CREATE INDEX idx_rtls_events_device ON rtls_events(device_id, detected_at DESC);
CREATE INDEX idx_rtls_events_time ON rtls_events(detected_at);
```

## Users, Roles & Audit

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255),
    display_name VARCHAR(200),
    role VARCHAR(50) NOT NULL,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    primary_unit_id UUID REFERENCES locations(id),
    active BOOLEAN NOT NULL DEFAULT true,
    -- Role-specific and user-specific settings in JSONB
    preferences JSONB NOT NULL DEFAULT '{}',
    -- preferences: {
    --   "default_view": "unit_board",
    --   "notification_channels": ["push", "sms"],
    --   "units_visible": ["uuid1", "uuid2"],
    --   "color_scheme": "high_contrast"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id UUID,
    ip_address INET,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Flexible detail capture for any action type
    details JSONB NOT NULL DEFAULT '{}'
    -- details: {
    --   "previous_status": "O",
    --   "new_status": "H",
    --   "reason": "patient_discharged",
    --   "encounter_id": "uuid",
    --   "patient_mrn": "MRN123456"
    -- }
);

CREATE INDEX idx_audit_user ON audit_log(user_id, occurred_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_time ON audit_log(occurred_at);
CREATE INDEX idx_audit_details ON audit_log USING GIN (details);
```

## Example Queries

```sql
-- Find all available ICU beds with ventilator capability
SELECT b.id, b.bed_number, l.name AS unit_name
FROM beds b
JOIN locations l ON b.location_id = l.id
WHERE b.operational_status = 'U'
  AND b.acuity_level = 'icu'
  AND b.active = true
  AND b.attributes @> '{"ventilator_equipped": true}';

-- Find beds matching custom request criteria (bariatric + negative pressure room)
SELECT b.id, b.bed_number
FROM beds b
JOIN locations room ON b.location_id = room.id
WHERE b.operational_status = 'U'
  AND b.active = true
  AND b.attributes @> '{"is_bariatric": true}'
  AND room.attributes @> '{"has_negative_pressure": true}';

-- Encounters with pending discharge barriers
SELECT e.id, e.encounter_number,
       p.demographics->>'last_name' AS patient_name,
       jsonb_array_length(e.clinical_context->'discharge_barriers') AS barrier_count
FROM encounters e
JOIN patients p ON e.patient_id = p.id
WHERE e.status = 'in-progress'
  AND e.clinical_context ? 'discharge_barriers'
  AND jsonb_array_length(e.clinical_context->'discharge_barriers') > 0
ORDER BY e.expected_discharge ASC;

-- UK NHS-specific: delayed transfers of care count
SELECT cs.facility_id, l.name,
       (cs.extended_metrics->>'delayed_transfers_of_care')::INTEGER AS dtoc_count
FROM capacity_snapshots cs
JOIN locations l ON cs.facility_id = l.id
WHERE cs.report_type = 'nhs_daily'
  AND cs.snapshot_at >= now() - INTERVAL '7 days'
ORDER BY cs.snapshot_at DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Facility & Hierarchy | 2 | organizations, locations |
| Bed Management | 1 | beds (attributes in JSONB) |
| Patient & Encounters | 2 | patients, encounters |
| Workflow | 3 | bed_requests, bed_assignments, housekeeping_tasks |
| ADT Integration | 1 | adt_messages (parsed segments in JSONB) |
| Capacity Reporting | 1 | capacity_snapshots (extended metrics in JSONB) |
| AI Predictions | 2 | discharge_predictions, demand_forecasts |
| RTLS / IoT | 2 | rtls_devices, rtls_events |
| Users & Audit | 2 | users, audit_log |
| **Total** | **16** | Fewer tables than normalized; JSONB absorbs variation |

---

## Key Design Decisions

1. **JSONB `attributes` on beds and locations absorbs deployment-specific variation.** A pediatric hospital, a psych unit, and a bariatric center all use the same `beds` table but store their specialty-specific attributes in JSONB. No schema forks required.

2. **Universal fields stay relational; variable fields go to JSONB.** `operational_status`, `acuity_level`, and `is_isolation_capable` are queried in every deployment and remain typed columns with indexes. Specialty-specific fields like `ventilator_equipped` or `is_ligature_safe` live in JSONB.

3. **GIN indexes on JSONB columns enable efficient containment queries.** The `@>` operator with GIN indexing allows fast queries like "find all beds where attributes contains ventilator_equipped=true" without scanning every row.

4. **Patient demographics in JSONB.** Demographic fields vary by jurisdiction (NHS number vs. SSN, different name formats). Storing demographics as JSONB avoids a wide table of nullable columns while still allowing queries via GIN index.

5. **Parsed ADT segments in JSONB instead of raw text.** Storing HL7 v2 segments as structured JSONB enables direct SQL queries on any segment/field without runtime parsing, while preserving the full message content.

6. **Capacity snapshots with `extended_metrics` JSONB.** Standard NHSN metrics (total beds, occupied beds, ICU beds) are relational columns. Jurisdiction-specific metrics (NHS DTOC counts, respiratory pathogen breakdowns) go to JSONB, allowing one table to serve US NHSN, UK NHS, and other reporting regimes.

7. **Discharge barrier tracking in encounter `clinical_context`.** Rather than a separate `discharge_barriers` table, barriers are an array in the encounter's JSONB. This keeps the barrier lifecycle tightly coupled to the encounter and simplifies queries.

8. **RTLS device configuration in JSONB.** RTLS vendors (Sonitor, Stanley, Kontakt.io) have completely different device attributes. JSONB `device_config` absorbs this vendor variation without creating vendor-specific tables.

9. **User preferences in JSONB.** UI preferences, notification settings, and visible units are user-specific and change frequently. JSONB avoids a separate preferences table and supports arbitrarily complex settings.

10. **Fewer tables overall (16 vs. 19 in normalized model).** JSONB columns eliminate the need for separate reference tables, subtype tables, and configuration tables, reducing schema complexity and JOIN depth.
