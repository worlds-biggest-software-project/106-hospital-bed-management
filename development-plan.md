# Hospital Bed Management — Phased Development Plan

> Project: Hospital Bed Management · Candidate #106
> Created: 2026-05-25

---

## Table of Contents

1. [Technology Decisions](#technology-decisions)
2. [Project Structure](#project-structure)
3. [Phase Dependency Graph](#phase-dependency-graph)
4. [Phase 1: Foundation & Data Layer](#phase-1-foundation--data-layer)
5. [Phase 2: ADT Integration Engine](#phase-2-adt-integration-engine)
6. [Phase 3: Real-Time Bed Board & Status Management](#phase-3-real-time-bed-board--status-management)
7. [Phase 4: Bed Request & Assignment Workflow](#phase-4-bed-request--assignment-workflow)
8. [Phase 5: Housekeeping Dispatch & Turnaround Tracking](#phase-5-housekeeping-dispatch--turnaround-tracking)
9. [Phase 6: Throughput Analytics & Dashboards](#phase-6-throughput-analytics--dashboards)
10. [Phase 7: FHIR API & Capacity Reporting (SANER/US SAFR)](#phase-7-fhir-api--capacity-reporting-sanerus-safr)
11. [Phase 8: AI Discharge Prediction](#phase-8-ai-discharge-prediction)
12. [Phase 9: AI Demand Forecasting & Proactive Bed Reservation](#phase-9-ai-demand-forecasting--proactive-bed-reservation)
13. [Phase 10: Multi-Facility Capacity Command Centre](#phase-10-multi-facility-capacity-command-centre)
14. [Phase 11: RTLS & IoT Integration Layer](#phase-11-rtls--iot-integration-layer)
15. [Phase 12: Advanced AI — Autonomous Bed Assignment & Surge Management](#phase-12-advanced-ai--autonomous-bed-assignment--surge-management)
16. [Definition of Done](#definition-of-done)

---

## Technology Decisions

### Database: PostgreSQL 16+ with Hybrid Relational + JSONB Model

**Rationale:** Data Model Suggestion 3 (Hybrid Relational + JSONB) is selected as the primary schema approach. This decision is driven by:

- **Multi-tenant flexibility.** A single schema serves diverse hospital types (academic medical centres, community hospitals, VA facilities, critical-access hospitals) without schema forks. JSONB `attributes` columns absorb specialty-specific variation (pediatric crib fields, psych ligature-safe flags, bariatric weight limits) without ALTER TABLE migrations.
- **Standards alignment without over-engineering.** Universal fields (operational_status, acuity_level, isolation flags) remain typed relational columns with indexes for fast queries. FHIR extension data and jurisdiction-specific regulatory fields (US NHSN vs. UK NHS DTOC) go into JSONB.
- **Lower table count (16 vs. 19 or 20).** Reduces schema complexity and JOIN depth compared to the fully normalized or graph-relational alternatives, which accelerates MVP development.
- **Audit trail via append-only tables.** Rather than full event sourcing (Suggestion 2), we adopt selective audit logging with a bed_status_history table and a general audit_log table. This provides HIPAA-compliant change tracking without the complexity of event replay, projection rebuilds, and eventual consistency.
- **PostgreSQL GIN indexes.** The `@>` containment operator with GIN indexing enables efficient queries on JSONB attributes (e.g., "find all beds where attributes contains ventilator_equipped=true") without scanning every row.
- **Graph capabilities deferred.** Contact tracing and constraint-satisfaction bed matching (Suggestion 4) are backlog features. If needed, PostgreSQL recursive CTEs or the Apache AGE extension can be added later without changing the core schema.

### Backend: Node.js (TypeScript) with Fastify

**Rationale:**
- TypeScript provides type safety across the full stack and strong FHIR typing via `@types/fhir`.
- Fastify outperforms Express for high-throughput ADT message processing (critical for real-time bed status updates).
- Extensive HL7 v2 parsing libraries exist in the Node ecosystem (`node-hl7-complete`, `hl7-standard`).
- HAPI FHIR client libraries and Medplum SDK (TypeScript-native) align with the open-source FHIR strategy.
- Event-driven I/O model suits the WebSocket/SSE real-time bed board push pattern.

### Frontend: Next.js 15 (App Router) with React 19

**Rationale:**
- Server Components reduce client bundle size for the data-heavy bed board.
- App Router supports streaming SSR for large unit census views.
- React 19 concurrent features enable smooth updates to the bed board without blocking UI interaction.
- Shared TypeScript types between backend and frontend eliminate API contract drift.
- Tailwind CSS + shadcn/ui for rapid, accessible component development.

### Real-Time Transport: WebSocket (Socket.IO) + Server-Sent Events

**Rationale:**
- The bed board requires sub-second push updates when bed status changes (discharge, housekeeping completion, new admission).
- Socket.IO provides WebSocket with automatic fallback, reconnection, and room-based namespacing (one room per nursing unit).
- SSE used as a lighter alternative for read-only dashboards (capacity command centre, analytics).

### Message Queue: Redis Streams (graduating to Apache Kafka)

**Rationale:**
- Redis Streams handles ADT message ingestion at the throughput needed for single-facility deployments (hundreds of messages/minute).
- Provides pub/sub for real-time bed status change fan-out to WebSocket connections.
- Kafka can replace Redis Streams for multi-facility health system deployments processing thousands of ADT messages/minute, without changing the application-level consumer interface.

### AI/ML: Python microservices via FastAPI

**Rationale:**
- Discharge prediction and demand forecasting models use scikit-learn, XGBoost, or PyTorch -- Python-native libraries with no mature TypeScript equivalents.
- FastAPI microservices expose prediction endpoints consumed by the Node.js backend.
- Model training pipelines use the same Python stack.
- gRPC or REST communication between Node.js backend and Python ML services.

### Authentication: SMART on FHIR (OAuth 2.0) + local RBAC

**Rationale:**
- SMART on FHIR is the mandatory authentication layer for any FHIR app deployed within Epic, Oracle Health, or other EHR environments.
- For standalone deployments, local OAuth 2.0 + RBAC covers bed coordinator, charge nurse, house supervisor, EVS staff, and admin roles.
- Keycloak or Auth0 as the identity provider, with SMART on FHIR as a downstream integration pattern.

### Infrastructure: Docker Compose (dev) / Kubernetes (prod)

**Rationale:**
- Docker Compose enables single-command local development with PostgreSQL, Redis, Node.js, and Python services.
- Kubernetes supports production deployment for hospitals with on-premise requirements (data residency, HIPAA).
- Helm charts for managed cloud deployment targeting smaller facilities.

---

## Project Structure

```
hospital-bed-management/
├── apps/
│   ├── api/                          # Fastify backend (TypeScript)
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── beds/             # Bed CRUD, status management
│   │   │   │   ├── encounters/       # Patient encounter management
│   │   │   │   ├── requests/         # Bed request workflow
│   │   │   │   ├── housekeeping/     # EVS dispatch and tracking
│   │   │   │   ├── adt/              # HL7 v2 ADT message processing
│   │   │   │   ├── fhir/            # FHIR R4 API (Location, Encounter, MeasureReport)
│   │   │   │   ├── capacity/         # Capacity reporting (SANER/US SAFR)
│   │   │   │   ├── auth/             # Authentication & RBAC
│   │   │   │   ├── realtime/         # WebSocket/SSE handlers
│   │   │   │   └── audit/            # Audit logging
│   │   │   ├── integrations/
│   │   │   │   ├── hl7v2/            # HL7 v2 parser and message handlers
│   │   │   │   ├── fhir-client/      # Outbound FHIR API calls
│   │   │   │   ├── rtls/             # RTLS device integration adapters
│   │   │   │   └── redis/            # Redis Streams producer/consumer
│   │   │   ├── db/
│   │   │   │   ├── migrations/       # Schema migrations (node-pg-migrate)
│   │   │   │   ├── seeds/            # Reference data seeds
│   │   │   │   └── queries/          # Typed SQL queries (pgtyped or kysely)
│   │   │   └── shared/
│   │   │       ├── types/            # Shared TypeScript types
│   │   │       ├── validators/       # Zod schemas for request validation
│   │   │       └── constants/        # HL7 code tables, status enums
│   │   └── tests/
│   ├── web/                          # Next.js frontend
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── (auth)/           # Login, SMART launch
│   │   │   │   ├── bed-board/        # Real-time bed status board
│   │   │   │   ├── requests/         # Bed request management
│   │   │   │   ├── housekeeping/     # EVS task board
│   │   │   │   ├── capacity/         # Capacity command centre
│   │   │   │   ├── analytics/        # Throughput dashboards
│   │   │   │   ├── predictions/      # AI discharge predictions view
│   │   │   │   └── admin/            # Facility, unit, bed configuration
│   │   │   ├── components/
│   │   │   │   ├── bed-board/        # BedCard, UnitGrid, StatusBadge
│   │   │   │   ├── charts/           # Occupancy, LOS, turnaround charts
│   │   │   │   └── shared/           # Layout, navigation, notifications
│   │   │   └── hooks/
│   │   │       ├── useWebSocket.ts   # Real-time bed status hook
│   │   │       └── useBedBoard.ts    # Bed board state management
│   │   └── tests/
│   └── ml/                           # Python ML microservices
│       ├── discharge_prediction/
│       │   ├── model/                # Model training scripts
│       │   ├── api/                  # FastAPI prediction endpoint
│       │   └── tests/
│       └── demand_forecasting/
│           ├── model/
│           ├── api/
│           └── tests/
├── packages/
│   ├── shared-types/                 # Cross-app TypeScript types
│   ├── hl7-utils/                    # HL7 v2 parsing utilities
│   └── fhir-models/                  # FHIR resource type definitions
├── infra/
│   ├── docker/                       # Dockerfiles per service
│   ├── docker-compose.yml            # Local development stack
│   ├── k8s/                          # Kubernetes manifests
│   └── helm/                         # Helm chart
├── docs/
│   ├── architecture/                 # Architecture decision records
│   ├── api/                          # OpenAPI specs
│   └── deployment/                   # Deployment guides
└── turbo.json                        # Turborepo monorepo config
```

---

## Phase Dependency Graph

```
Phase 1: Foundation & Data Layer
    │
    ├──→ Phase 2: ADT Integration Engine
    │        │
    │        ├──→ Phase 3: Real-Time Bed Board ──→ Phase 6: Analytics
    │        │        │
    │        │        ├──→ Phase 4: Bed Request & Assignment
    │        │        │        │
    │        │        │        └──→ Phase 5: Housekeeping Dispatch
    │        │        │
    │        │        └──→ Phase 7: FHIR API & Capacity Reporting
    │        │
    │        └──→ Phase 8: AI Discharge Prediction
    │                 │
    │                 └──→ Phase 9: AI Demand Forecasting
    │                          │
    │                          └──→ Phase 12: Autonomous Bed Assignment
    │
    ├──→ Phase 10: Multi-Facility Command Centre
    │        (requires Phase 3 + Phase 6 + Phase 7)
    │
    └──→ Phase 11: RTLS & IoT Integration
             (requires Phase 3)
```

**Critical Path:** Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 (MVP complete)

**Parallel Tracks (after Phase 3):**
- Track A: Phase 4 → Phase 5 (operational workflows)
- Track B: Phase 6 (analytics)
- Track C: Phase 7 (FHIR/regulatory)
- Track D: Phase 8 → Phase 9 → Phase 12 (AI pipeline)
- Track E: Phase 10 (multi-facility, after Phase 3 + 6 + 7)
- Track F: Phase 11 (IoT, after Phase 3)

---

## Phase 1: Foundation & Data Layer

**Goal:** Establish the monorepo structure, database schema, authentication, and core API skeleton. All subsequent phases build on this foundation.

**Duration estimate:** 3-4 weeks

### Task 1.1: Monorepo Scaffold & Toolchain

**What:** Initialize the Turborepo monorepo with the three apps (api, web, ml), shared packages, and infrastructure configurations.

**Design:**

```bash
# Root package.json with Turborepo
npx create-turbo@latest hospital-bed-management --package-manager pnpm
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".next/**"] },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "db:migrate": { "cache": false }
  }
}
```

```typescript
// apps/api/src/server.ts
import Fastify from 'fastify';
import cors from '@fastify/cors';
import websocket from '@fastify/websocket';

const app = Fastify({ logger: true });

await app.register(cors, { origin: process.env.WEB_URL });
await app.register(websocket);

app.get('/health', async () => ({ status: 'ok', timestamp: new Date().toISOString() }));

await app.listen({ port: 3001, host: '0.0.0.0' });
```

```yaml
# infra/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bedmgmt
      POSTGRES_USER: bedmgmt
      POSTGRES_PASSWORD: localdev
    ports: ["5432:5432"]
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  api:
    build: { context: ., dockerfile: infra/docker/api.Dockerfile }
    depends_on: [postgres, redis]
    environment:
      DATABASE_URL: postgresql://bedmgmt:localdev@postgres:5432/bedmgmt
      REDIS_URL: redis://redis:6379
    ports: ["3001:3001"]

  web:
    build: { context: ., dockerfile: infra/docker/web.Dockerfile }
    depends_on: [api]
    ports: ["3000:3000"]

volumes:
  pgdata:
```

**Testing:**
- [ ] `pnpm install` completes without errors
- [ ] `pnpm dev` starts all services (api, web) concurrently
- [ ] `docker compose up` starts PostgreSQL, Redis, API, and web containers
- [ ] `/health` endpoint returns 200 with JSON body
- [ ] Turborepo `build` pipeline completes for all packages

### Task 1.2: Database Schema — Core Tables

**What:** Create the initial database migration with the hybrid relational + JSONB schema covering organizations, locations, beds, patients, encounters, and users.

**Design:**

```typescript
// apps/api/src/db/migrations/001_core_schema.ts
import { MigrationBuilder } from 'node-pg-migrate';

export async function up(pgm: MigrationBuilder): Promise<void> {
  pgm.sql('CREATE EXTENSION IF NOT EXISTS "pgcrypto"');

  pgm.createTable('organizations', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    name: { type: 'varchar(255)', notNull: true },
    org_type: { type: 'varchar(50)', notNull: true, default: "'health_system'" },
    identifier: { type: 'varchar(100)' },
    identifier_system: { type: 'varchar(255)' },
    active: { type: 'boolean', notNull: true, default: true },
    config: { type: 'jsonb', notNull: true, default: "'{}'" },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.createTable('locations', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    organization_id: { type: 'uuid', notNull: true, references: 'organizations' },
    parent_id: { type: 'uuid', references: 'locations' },
    location_type: { type: 'varchar(50)', notNull: true },
    name: { type: 'varchar(255)', notNull: true },
    code: { type: 'varchar(50)' },
    status: { type: 'varchar(20)', notNull: true, default: "'active'" },
    physical_type: { type: 'varchar(50)' },
    attributes: { type: 'jsonb', notNull: true, default: "'{}'" },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.addConstraint('locations', 'chk_location_type',
    "CHECK (location_type IN ('facility','building','wing','unit','room','bed'))");
  pgm.createIndex('locations', 'parent_id');
  pgm.createIndex('locations', 'organization_id');
  pgm.createIndex('locations', 'location_type');
  pgm.createIndex('locations', 'attributes', { method: 'gin' });

  pgm.createTable('beds', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    location_id: { type: 'uuid', notNull: true, references: 'locations', unique: true },
    bed_number: { type: 'varchar(20)', notNull: true },
    operational_status: { type: 'varchar(10)', notNull: true, default: "'U'" },
    acuity_level: { type: 'varchar(20)' },
    is_isolation_capable: { type: 'boolean', notNull: true, default: false },
    has_telemetry: { type: 'boolean', notNull: true, default: false },
    gender_assignment: { type: 'varchar(20)', default: "'any'" },
    active: { type: 'boolean', notNull: true, default: true },
    attributes: { type: 'jsonb', notNull: true, default: "'{}'" },
    status_changed_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.addConstraint('beds', 'chk_bed_status',
    "CHECK (operational_status IN ('C','H','I','K','O','U'))");
  pgm.createIndex('beds', 'operational_status');
  pgm.createIndex('beds', 'acuity_level');
  pgm.createIndex('beds', 'active', { where: 'active = true' });
  pgm.createIndex('beds', 'attributes', { method: 'gin' });

  // bed_status_history for audit trail
  pgm.createTable('bed_status_history', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    bed_id: { type: 'uuid', notNull: true, references: 'beds' },
    previous_status: { type: 'varchar(10)' },
    new_status: { type: 'varchar(10)', notNull: true },
    changed_by: { type: 'uuid' },
    change_source: { type: 'varchar(50)', notNull: true },
    adt_message_id: { type: 'uuid' },
    changed_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.createIndex('bed_status_history', ['bed_id', { name: 'changed_at', sort: 'DESC' }]);
}
```

**Testing:**
- [ ] Migration runs successfully: `pnpm db:migrate up`
- [ ] Rollback works: `pnpm db:migrate down`
- [ ] All tables exist with correct columns, types, and constraints
- [ ] CHECK constraint on `beds.operational_status` rejects invalid values (e.g., 'X')
- [ ] CHECK constraint on `locations.location_type` rejects invalid values
- [ ] GIN indexes exist on JSONB columns (verify via `\di` in psql)
- [ ] Foreign key from `locations.parent_id` → `locations.id` allows self-referencing
- [ ] `bed_status_history` records are created correctly when bed status changes
- [ ] UNIQUE constraint on `beds.location_id` prevents duplicate bed-location mappings

### Task 1.3: Database Schema — Patients, Encounters, Users, Audit

**What:** Add tables for patients, encounters, users, and audit logging.

**Design:**

```typescript
// apps/api/src/db/migrations/002_patients_users.ts
export async function up(pgm: MigrationBuilder): Promise<void> {
  pgm.createTable('patients', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    mrn: { type: 'varchar(50)', notNull: true },
    mrn_authority: { type: 'varchar(100)', notNull: true, default: "'local'" },
    fhir_id: { type: 'varchar(255)' },
    demographics: { type: 'jsonb', notNull: true, default: "'{}'" },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.addConstraint('patients', 'uq_patients_mrn', { unique: ['mrn', 'mrn_authority'] });

  pgm.createTable('encounters', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    patient_id: { type: 'uuid', notNull: true, references: 'patients' },
    encounter_number: { type: 'varchar(50)', notNull: true },
    encounter_class: { type: 'varchar(20)', notNull: true },
    status: { type: 'varchar(30)', notNull: true },
    current_bed_id: { type: 'uuid', references: 'beds' },
    admit_datetime: { type: 'timestamptz' },
    discharge_datetime: { type: 'timestamptz' },
    expected_discharge: { type: 'timestamptz' },
    acuity_score: { type: 'integer' },
    isolation_required: { type: 'boolean', notNull: true, default: false },
    isolation_type: { type: 'varchar(50)' },
    clinical_context: { type: 'jsonb', notNull: true, default: "'{}'" },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.createIndex('encounters', 'patient_id');
  pgm.createIndex('encounters', 'status');
  pgm.createIndex('encounters', 'current_bed_id');
  pgm.createIndex('encounters', 'clinical_context', { method: 'gin' });

  pgm.createTable('users', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    username: { type: 'varchar(100)', notNull: true, unique: true },
    email: { type: 'varchar(255)' },
    display_name: { type: 'varchar(200)' },
    role: { type: 'varchar(50)', notNull: true },
    organization_id: { type: 'uuid', notNull: true, references: 'organizations' },
    primary_unit_id: { type: 'uuid', references: 'locations' },
    active: { type: 'boolean', notNull: true, default: true },
    preferences: { type: 'jsonb', notNull: true, default: "'{}'" },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.createTable('audit_log', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    user_id: { type: 'uuid', references: 'users' },
    action: { type: 'varchar(100)', notNull: true },
    resource_type: { type: 'varchar(50)', notNull: true },
    resource_id: { type: 'uuid' },
    ip_address: { type: 'inet' },
    occurred_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    details: { type: 'jsonb', notNull: true, default: "'{}'" },
  });

  pgm.createIndex('audit_log', ['user_id', { name: 'occurred_at', sort: 'DESC' }]);
  pgm.createIndex('audit_log', ['resource_type', 'resource_id']);
  pgm.createIndex('audit_log', 'occurred_at');
  pgm.createIndex('audit_log', 'details', { method: 'gin' });
}
```

**Testing:**
- [ ] Migration applies cleanly on top of 001
- [ ] UNIQUE constraint on `(mrn, mrn_authority)` prevents duplicate patient records
- [ ] Encounter with `status = 'in-progress'` and a valid `current_bed_id` inserts correctly
- [ ] Encounter with invalid `patient_id` FK is rejected
- [ ] Audit log entries can be queried by `resource_type` and `resource_id`
- [ ] GIN index on `encounters.clinical_context` supports `@>` containment queries
- [ ] User roles are validated at the application layer (no CHECK constraint, validated by Zod)

### Task 1.4: Authentication & RBAC Middleware

**What:** Implement JWT-based authentication with role-based access control for six roles: admin, bed_coordinator, charge_nurse, house_supervisor, evs_staff, physician.

**Design:**

```typescript
// apps/api/src/modules/auth/roles.ts
export const ROLES = {
  ADMIN: 'admin',
  BED_COORDINATOR: 'bed_coordinator',
  CHARGE_NURSE: 'charge_nurse',
  HOUSE_SUPERVISOR: 'house_supervisor',
  EVS_STAFF: 'evs_staff',
  PHYSICIAN: 'physician',
} as const;

export type Role = typeof ROLES[keyof typeof ROLES];

export const PERMISSIONS: Record<string, Role[]> = {
  'beds:read':        Object.values(ROLES),
  'beds:update':      ['admin', 'bed_coordinator', 'charge_nurse', 'house_supervisor'],
  'requests:create':  ['admin', 'bed_coordinator', 'charge_nurse', 'house_supervisor', 'physician'],
  'requests:assign':  ['admin', 'bed_coordinator', 'house_supervisor'],
  'housekeeping:dispatch': ['admin', 'bed_coordinator', 'charge_nurse', 'house_supervisor'],
  'housekeeping:complete': ['admin', 'evs_staff'],
  'patients:read':    ['admin', 'bed_coordinator', 'charge_nurse', 'house_supervisor', 'physician'],
  'reports:submit':   ['admin', 'house_supervisor'],
  'admin:manage':     ['admin'],
};

// apps/api/src/modules/auth/middleware.ts
import { FastifyRequest, FastifyReply } from 'fastify';
import { verifyJwt } from './jwt';
import { PERMISSIONS, Role } from './roles';

export function requirePermission(permission: string) {
  return async (request: FastifyRequest, reply: FastifyReply) => {
    const token = request.headers.authorization?.replace('Bearer ', '');
    if (!token) return reply.status(401).send({ error: 'Authentication required' });

    const payload = await verifyJwt(token);
    if (!payload) return reply.status(401).send({ error: 'Invalid token' });

    const allowedRoles = PERMISSIONS[permission];
    if (!allowedRoles?.includes(payload.role as Role)) {
      return reply.status(403).send({ error: 'Insufficient permissions' });
    }

    request.user = payload;
  };
}
```

**Testing:**
- [ ] Unauthenticated requests to protected endpoints return 401
- [ ] Requests with expired JWT return 401
- [ ] `evs_staff` role can access `housekeeping:complete` but not `requests:assign`
- [ ] `bed_coordinator` role can access `beds:update` and `requests:assign`
- [ ] `physician` role can create bed requests but cannot assign beds
- [ ] `admin` role can access all endpoints
- [ ] JWT payload includes user_id, role, and organization_id
- [ ] Audit log entry is created for every authenticated request that modifies data

### Task 1.5: Seed Data & Facility Hierarchy Builder

**What:** Create a seeding script that populates a realistic test hospital: 1 organization, 1 facility, 4 units (ICU, Med/Surg, ED Obs, Stepdown), 20 rooms, 40 beds with varied attributes.

**Design:**

```typescript
// apps/api/src/db/seeds/001_test_hospital.ts
export async function seed(db: Pool): Promise<void> {
  const orgId = await db.query(`
    INSERT INTO organizations (name, org_type, identifier, config)
    VALUES ('Metro Health System', 'health_system', '1234567890',
            '{"timezone":"America/Chicago","regulatory_framework":"cms_cop"}')
    RETURNING id
  `);

  const facilityId = await insertLocation(db, {
    organizationId: orgId, parentId: null,
    locationType: 'facility', name: 'Metro General Hospital',
    code: 'MGH',
    attributes: { address: { city: 'Chicago', state: 'IL' }, trauma_level: 'Level II' },
  });

  // ICU: 8 beds, all telemetry, isolation capable
  const icuUnitId = await insertLocation(db, {
    organizationId: orgId, parentId: facilityId,
    locationType: 'unit', name: 'Intensive Care Unit',
    code: 'ICU',
    attributes: { specialty: 'critical_care', target_nurse_ratio: '1:2', max_capacity: 8 },
  });

  for (let room = 1; room <= 4; room++) {
    const roomId = await insertLocation(db, { /* ... room details ... */ });
    for (let bed = 0; bed < 2; bed++) {
      await insertBed(db, {
        locationId: roomId, bedNumber: `ICU-${room}${bed === 0 ? 'A' : 'B'}`,
        acuityLevel: 'icu', isIsolationCapable: room <= 2,
        hasTelemetry: true,
        attributes: { ventilator_equipped: true, has_hemodynamic_monitoring: true },
      });
    }
  }

  // Med/Surg: 20 beds, mixed attributes
  // ED Observation: 8 beds
  // Stepdown: 4 beds
  // ... (similar patterns for each unit)
}
```

**Testing:**
- [ ] Seed script completes without errors on a fresh database
- [ ] Location hierarchy is correct: organization → facility → units → rooms → beds
- [ ] `SELECT * FROM locations WHERE location_type = 'unit'` returns 4 rows
- [ ] `SELECT * FROM beds WHERE acuity_level = 'icu'` returns 8 rows
- [ ] ICU beds have `attributes @> '{"ventilator_equipped": true}'`
- [ ] Isolation-capable beds are correctly flagged
- [ ] Seed is idempotent (running twice does not create duplicates)
- [ ] Recursive CTE to fetch full hierarchy from facility to beds returns correct tree

---

## Phase 2: ADT Integration Engine

**Goal:** Build the HL7 v2 ADT message receiver, parser, and processor that translates admit/discharge/transfer events into bed status updates and encounter changes. This is the primary data input pipeline for the system.

**Duration estimate:** 3-4 weeks

### Task 2.1: HL7 v2 MLLP Listener

**What:** Implement a Minimal Lower Layer Protocol (MLLP) TCP listener that receives HL7 v2 messages from EHR systems, wraps them in the message envelope, and places them onto a Redis Stream for processing.

**Design:**

```typescript
// apps/api/src/integrations/hl7v2/mllp-server.ts
import net from 'net';
import { Redis } from 'ioredis';

const START_BLOCK = '\x0b';
const END_BLOCK = '\x1c';
const CARRIAGE_RETURN = '\r';

export function createMllpServer(redis: Redis, port: number = 2575) {
  const server = net.createServer((socket) => {
    let buffer = '';

    socket.on('data', (data) => {
      buffer += data.toString();

      while (buffer.includes(END_BLOCK)) {
        const endIdx = buffer.indexOf(END_BLOCK);
        const message = buffer.substring(
          buffer.indexOf(START_BLOCK) + 1,
          endIdx
        ).trim();

        buffer = buffer.substring(endIdx + 2); // skip END_BLOCK + CR

        // Enqueue to Redis Stream
        redis.xadd('adt:inbound', '*',
          'raw_message', message,
          'received_at', new Date().toISOString(),
          'source_ip', socket.remoteAddress ?? 'unknown'
        );

        // Send ACK
        const ack = buildAck(message);
        socket.write(`${START_BLOCK}${ack}${END_BLOCK}${CARRIAGE_RETURN}`);
      }
    });
  });

  server.listen(port, () => console.log(`MLLP listener on port ${port}`));
  return server;
}
```

**Testing:**
- [ ] MLLP server starts and listens on configured port (default 2575)
- [ ] Sending a valid ADT A01 message via TCP with MLLP framing results in the message appearing on the Redis Stream `adt:inbound`
- [ ] Server sends back an HL7 ACK (MSA segment with AA acknowledgment code)
- [ ] Partial message delivery (split across TCP packets) is handled correctly via buffering
- [ ] Multiple messages sent in rapid succession are all enqueued
- [ ] Malformed messages (missing START_BLOCK/END_BLOCK) are logged and NACKed (AE code)
- [ ] Connection from multiple concurrent EHR sources is handled

### Task 2.2: HL7 v2 Message Parser

**What:** Parse raw HL7 v2 ADT messages into structured TypeScript objects, extracting the MSH, EVN, PID, and PV1 segments that drive bed management logic.

**Design:**

```typescript
// packages/hl7-utils/src/parser.ts
export interface ParsedAdtMessage {
  messageType: string;         // 'A01' | 'A02' | 'A03' | 'A04' | 'A08' | 'A11' | 'A12' | 'A13'
  messageControlId: string;
  sendingFacility: string;
  sendingApplication: string;
  eventDateTime: Date;
  patient: {
    mrn: string;
    mrnAuthority: string;
    lastName: string;
    firstName: string;
    dateOfBirth: string;
    gender: string;
  };
  visit: {
    patientClass: string;      // 'I' (inpatient), 'O' (outpatient), 'E' (emergency)
    assignedLocation: {
      unit: string;            // PV1.3.1 - nursing unit
      room: string;            // PV1.3.2 - room
      bed: string;             // PV1.3.3 - bed
      facility: string;        // PV1.3.4 - facility
    };
    priorLocation?: {          // PV1.6 for transfers
      unit: string;
      room: string;
      bed: string;
    };
    attendingDoctor: {
      id: string;
      lastName: string;
      firstName: string;
    };
    admitDateTime?: Date;
    dischargeDateTime?: Date;
    visitNumber: string;       // PV1.19 - encounter number
  };
  rawSegments: Record<string, string>;
}

export function parseAdtMessage(raw: string): ParsedAdtMessage {
  const segments = raw.split('\r').filter(Boolean);
  const parsed: Record<string, string[][]> = {};

  for (const segment of segments) {
    const fields = segment.split('|');
    const segmentId = fields[0];
    parsed[segmentId] = fields.map(f => f.split('^'));
  }

  // Extract MSH
  const msh = parsed['MSH'];
  const messageType = msh[8]?.[1] ?? '';  // MSH.9.2
  const messageControlId = msh[9]?.[0] ?? '';

  // Extract PID
  const pid = parsed['PID'];
  const mrn = pid[3]?.[0] ?? '';

  // Extract PV1
  const pv1 = parsed['PV1'];
  const assignedLocation = {
    unit: pv1[3]?.[0] ?? '',
    room: pv1[3]?.[1] ?? '',
    bed: pv1[3]?.[2] ?? '',
    facility: pv1[3]?.[3] ?? '',
  };

  // ... (complete extraction for all fields)
  return { messageType, messageControlId, /* ... */ } as ParsedAdtMessage;
}
```

**Testing:**
- [ ] Correctly parses A01 (admit) message with all PID and PV1 fields populated
- [ ] Correctly parses A02 (transfer) message, extracting both assigned and prior location
- [ ] Correctly parses A03 (discharge) message with discharge date/time
- [ ] Handles A11 (cancel admit), A12 (cancel transfer), A13 (cancel discharge)
- [ ] Handles missing optional segments gracefully (no crash on absent EVN)
- [ ] Handles field repetitions (PID.3 with multiple identifiers)
- [ ] Handles component separators (^) and subcomponent separators (&)
- [ ] Returns `rawSegments` for downstream processing of non-standard segments
- [ ] Performance: parses 1,000 messages in under 100ms

### Task 2.3: ADT Message Processor (State Machine)

**What:** Consume messages from the Redis Stream, apply business logic to update bed status, patient records, and encounter state based on message type.

**Design:**

```typescript
// apps/api/src/modules/adt/processor.ts
import { Pool } from 'pg';
import { ParsedAdtMessage } from '@hospital-bed-management/hl7-utils';

export class AdtMessageProcessor {
  constructor(
    private db: Pool,
    private eventBus: EventEmitter,
  ) {}

  async process(parsed: ParsedAdtMessage): Promise<void> {
    const handler = this.handlers[parsed.messageType];
    if (!handler) throw new Error(`Unsupported ADT message type: ${parsed.messageType}`);
    await handler.call(this, parsed);
  }

  private handlers: Record<string, (msg: ParsedAdtMessage) => Promise<void>> = {
    'A01': this.handleAdmit,
    'A02': this.handleTransfer,
    'A03': this.handleDischarge,
    'A11': this.handleCancelAdmit,
    'A12': this.handleCancelTransfer,
    'A13': this.handleCancelDischarge,
  };

  private async handleAdmit(msg: ParsedAdtMessage): Promise<void> {
    await this.db.query('BEGIN');
    try {
      // 1. Upsert patient
      const patient = await this.upsertPatient(msg.patient);

      // 2. Create encounter
      const encounter = await this.db.query(`
        INSERT INTO encounters (patient_id, encounter_number, encounter_class, status,
                                admit_datetime, acuity_score, clinical_context)
        VALUES ($1, $2, $3, 'in-progress', $4, $5, $6)
        RETURNING id
      `, [patient.id, msg.visit.visitNumber, mapPatientClass(msg.visit.patientClass),
          msg.visit.admitDateTime, /* ... */]);

      // 3. Find bed by location code and assign
      const bed = await this.findBedByLocation(msg.visit.assignedLocation);
      if (bed) {
        await this.updateBedStatus(bed.id, 'O', 'adt', msg.messageControlId);
        await this.createBedAssignment(encounter.rows[0].id, bed.id, 'admission');
        await this.db.query(
          'UPDATE encounters SET current_bed_id = $1 WHERE id = $2',
          [bed.id, encounter.rows[0].id]
        );
      }

      // 4. Store raw ADT message
      await this.storeAdtMessage(msg, patient.id, encounter.rows[0].id);

      await this.db.query('COMMIT');

      // 5. Emit event for real-time updates
      this.eventBus.emit('bed:status_changed', {
        bedId: bed?.id,
        newStatus: 'O',
        encounterClass: msg.visit.patientClass,
      });
    } catch (err) {
      await this.db.query('ROLLBACK');
      throw err;
    }
  }

  private async handleDischarge(msg: ParsedAdtMessage): Promise<void> {
    await this.db.query('BEGIN');
    try {
      // 1. Update encounter status
      const encounter = await this.db.query(`
        UPDATE encounters SET status = 'discharged',
          discharge_datetime = $1,
          clinical_context = clinical_context || $2
        WHERE encounter_number = $3 AND status = 'in-progress'
        RETURNING id, current_bed_id
      `, [msg.visit.dischargeDateTime,
          JSON.stringify({ discharge_disposition: msg.visit.dischargeDisposition }),
          msg.visit.visitNumber]);

      // 2. Update bed status to Housekeeping
      if (encounter.rows[0]?.current_bed_id) {
        await this.updateBedStatus(encounter.rows[0].current_bed_id, 'H', 'adt');
        // 3. Auto-create housekeeping task
        await this.createHousekeepingTask(encounter.rows[0].current_bed_id, 'discharge');
      }

      await this.db.query('COMMIT');
      this.eventBus.emit('bed:status_changed', { /* ... */ });
    } catch (err) {
      await this.db.query('ROLLBACK');
      throw err;
    }
  }

  // handleTransfer, handleCancelAdmit, etc. follow similar patterns
}
```

**Testing:**
- [ ] A01 message creates patient record, encounter, bed assignment, and changes bed status to Occupied (O)
- [ ] A01 for an existing patient (same MRN) reuses the patient record (upsert)
- [ ] A02 message creates a new bed assignment, updates encounter's current_bed_id, marks old bed as Housekeeping (H), new bed as Occupied (O)
- [ ] A03 message updates encounter status to `discharged`, marks bed as Housekeeping (H), auto-creates a housekeeping task
- [ ] A11 (cancel admit) reverses the A01: encounter status reverts, bed status changes back to Unoccupied (U)
- [ ] A12 (cancel transfer) reverses the A02: patient returns to previous bed
- [ ] All operations are transactional: a failure mid-process rolls back all changes
- [ ] `bed_status_history` records are created for every bed status change
- [ ] Events are emitted on the event bus for real-time WebSocket push
- [ ] Unknown message types are logged and stored in `adt_messages` with `processing_status = 'error'`
- [ ] Duplicate message (same `message_control_id`) is detected and idempotently skipped

### Task 2.4: Redis Stream Consumer & Dead Letter Queue

**What:** Implement the reliable consumer group that reads ADT messages from the Redis Stream, processes them via the ADT processor, and handles failures with retry logic and a dead letter queue.

**Design:**

```typescript
// apps/api/src/integrations/redis/adt-consumer.ts
export class AdtStreamConsumer {
  private consumerGroup = 'adt-processors';
  private consumerName: string;
  private maxRetries = 3;

  constructor(
    private redis: Redis,
    private processor: AdtMessageProcessor,
  ) {
    this.consumerName = `processor-${process.pid}`;
  }

  async start(): Promise<void> {
    // Create consumer group if it doesn't exist
    try {
      await this.redis.xgroup('CREATE', 'adt:inbound', this.consumerGroup, '0', 'MKSTREAM');
    } catch { /* group already exists */ }

    while (true) {
      const messages = await this.redis.xreadgroup(
        'GROUP', this.consumerGroup, this.consumerName,
        'COUNT', 10, 'BLOCK', 5000,
        'STREAMS', 'adt:inbound', '>'
      );

      if (!messages) continue;

      for (const [, entries] of messages) {
        for (const [id, fields] of entries) {
          try {
            const parsed = parseAdtMessage(fields[1]); // fields[1] = raw_message value
            await this.processor.process(parsed);
            await this.redis.xack('adt:inbound', this.consumerGroup, id);
          } catch (err) {
            await this.handleFailure(id, fields, err);
          }
        }
      }
    }
  }

  private async handleFailure(id: string, fields: string[], err: unknown): Promise<void> {
    const retryCount = await this.getRetryCount(id);
    if (retryCount >= this.maxRetries) {
      // Move to dead letter queue
      await this.redis.xadd('adt:dead-letter', '*',
        ...fields,
        'error', String(err),
        'original_id', id,
        'failed_at', new Date().toISOString()
      );
      await this.redis.xack('adt:inbound', this.consumerGroup, id);
    }
    // Message remains pending for retry on next XREADGROUP with pending entries
  }
}
```

**Testing:**
- [ ] Consumer processes messages from the Redis Stream in order
- [ ] Successfully processed messages are ACKed and removed from the pending entries list
- [ ] Failed messages are retried up to 3 times
- [ ] Messages that fail 3 times are moved to the `adt:dead-letter` stream with error details
- [ ] Multiple consumer instances (consumer group) process messages without duplication
- [ ] Consumer reconnects automatically after a Redis connection drop
- [ ] Pending messages from a crashed consumer are claimed by another consumer after timeout
- [ ] Throughput: sustains processing of 500+ messages/minute on a single consumer

---

## Phase 3: Real-Time Bed Board & Status Management

**Goal:** Build the core user-facing bed board -- the colour-coded, real-time view of all beds in a unit or facility that charge nurses and bed coordinators use throughout their shift.

**Duration estimate:** 3-4 weeks

### Task 3.1: Bed Status API Endpoints

**What:** Create REST API endpoints for reading bed status by unit, facility, or individual bed, and for manually updating bed status.

**Design:**

```typescript
// apps/api/src/modules/beds/routes.ts
import { FastifyInstance } from 'fastify';
import { requirePermission } from '../auth/middleware';

export async function bedRoutes(app: FastifyInstance) {
  // GET /api/beds?unit_id=xxx — bed board for a unit
  app.get('/api/beds', {
    preHandler: [requirePermission('beds:read')],
    schema: {
      querystring: {
        type: 'object',
        properties: {
          unit_id: { type: 'string', format: 'uuid' },
          facility_id: { type: 'string', format: 'uuid' },
          status: { type: 'string', enum: ['C','H','I','K','O','U'] },
        },
      },
    },
    handler: async (request) => {
      const { unit_id, facility_id, status } = request.query as any;

      const result = await request.db.query(`
        SELECT b.id, b.bed_number, b.operational_status, b.acuity_level,
               b.is_isolation_capable, b.has_telemetry, b.gender_assignment,
               b.attributes, b.status_changed_at,
               l_room.name AS room_name, l_unit.name AS unit_name, l_unit.id AS unit_id,
               e.id AS encounter_id, e.encounter_class, e.admit_datetime,
               e.expected_discharge, e.acuity_score, e.isolation_type,
               p.demographics->>'last_name' AS patient_last_name,
               p.demographics->>'first_name' AS patient_first_name,
               p.mrn
        FROM beds b
        JOIN locations l_bed ON b.location_id = l_bed.id
        JOIN locations l_room ON l_bed.parent_id = l_room.id
        JOIN locations l_unit ON l_room.parent_id = l_unit.id
        LEFT JOIN encounters e ON e.current_bed_id = b.id AND e.status = 'in-progress'
        LEFT JOIN patients p ON e.patient_id = p.id
        WHERE b.active = true
          AND ($1::uuid IS NULL OR l_unit.id = $1)
          AND ($2::uuid IS NULL OR l_unit.parent_id IN (
            SELECT id FROM locations WHERE parent_id = $2
            UNION SELECT $2
          ))
          AND ($3::varchar IS NULL OR b.operational_status = $3)
        ORDER BY l_unit.name, l_room.name, b.bed_number
      `, [unit_id, facility_id, status]);

      return { beds: result.rows };
    },
  });

  // PATCH /api/beds/:id/status — manual status update
  app.patch('/api/beds/:id/status', {
    preHandler: [requirePermission('beds:update')],
    handler: async (request) => {
      const { id } = request.params as { id: string };
      const { status, reason } = request.body as { status: string; reason?: string };

      // Update bed status with history tracking
      await request.db.query('BEGIN');
      const prev = await request.db.query('SELECT operational_status FROM beds WHERE id = $1', [id]);
      await request.db.query(
        'UPDATE beds SET operational_status = $1, status_changed_at = now(), updated_at = now() WHERE id = $2',
        [status, id]
      );
      await request.db.query(`
        INSERT INTO bed_status_history (bed_id, previous_status, new_status, changed_by, change_source)
        VALUES ($1, $2, $3, $4, 'manual')
      `, [id, prev.rows[0].operational_status, status, request.user.id]);
      await request.db.query('COMMIT');

      request.server.eventBus.emit('bed:status_changed', { bedId: id, newStatus: status });
      return { success: true };
    },
  });
}
```

**Testing:**
- [ ] `GET /api/beds?unit_id=xxx` returns all beds in the unit with patient details for occupied beds
- [ ] `GET /api/beds?facility_id=xxx` returns all beds across all units in the facility
- [ ] `GET /api/beds?status=U` returns only unoccupied beds
- [ ] Response includes room name, unit name, patient demographics (for occupied beds), and bed attributes
- [ ] `PATCH /api/beds/:id/status` with `{"status":"H"}` updates the bed and creates a history record
- [ ] `PATCH` with an invalid status value returns 400
- [ ] Only users with `beds:update` permission can PATCH
- [ ] Manual status change emits `bed:status_changed` event

### Task 3.2: WebSocket Real-Time Push

**What:** Implement WebSocket server that pushes bed status changes to connected clients in real time, with namespace-based room subscriptions (one room per nursing unit).

**Design:**

```typescript
// apps/api/src/modules/realtime/websocket.ts
import { Server as SocketIOServer } from 'socket.io';
import { FastifyInstance } from 'fastify';

export function setupWebSocket(app: FastifyInstance) {
  const io = new SocketIOServer(app.server, {
    cors: { origin: process.env.WEB_URL },
    path: '/ws',
  });

  io.use(async (socket, next) => {
    const token = socket.handshake.auth.token;
    const user = await verifyJwt(token);
    if (!user) return next(new Error('Authentication failed'));
    socket.data.user = user;
    next();
  });

  io.on('connection', (socket) => {
    // Client subscribes to a unit's bed board
    socket.on('subscribe:unit', (unitId: string) => {
      socket.join(`unit:${unitId}`);
    });

    socket.on('unsubscribe:unit', (unitId: string) => {
      socket.leave(`unit:${unitId}`);
    });

    // Client subscribes to facility-wide updates
    socket.on('subscribe:facility', (facilityId: string) => {
      socket.join(`facility:${facilityId}`);
    });
  });

  // Listen for bed status changes and push to subscribers
  app.eventBus.on('bed:status_changed', async (event) => {
    const bedDetails = await getBedWithUnit(event.bedId);
    io.to(`unit:${bedDetails.unitId}`).emit('bed:updated', bedDetails);
    io.to(`facility:${bedDetails.facilityId}`).emit('bed:updated', bedDetails);
  });

  return io;
}
```

**Testing:**
- [ ] WebSocket connection requires a valid JWT in the handshake
- [ ] Client subscribing to `unit:xxx` receives bed status changes only for that unit
- [ ] Client subscribing to `facility:xxx` receives bed status changes for all units in the facility
- [ ] When a bed status changes (via ADT or manual update), all subscribed clients receive the update within 500ms
- [ ] Client that unsubscribes from a unit no longer receives updates for that unit
- [ ] Connection survives a brief network interruption (Socket.IO auto-reconnect)
- [ ] Multiple clients subscribed to the same unit all receive the same update
- [ ] WebSocket events include full bed detail payload (bed number, status, patient info, room, unit)

### Task 3.3: Bed Board Frontend

**What:** Build the interactive bed board UI using Next.js, showing a colour-coded grid of beds per unit with real-time updates.

**Design:**

```typescript
// apps/web/src/components/bed-board/BedCard.tsx
interface BedCardProps {
  bed: BedStatus;
  onClick: (bed: BedStatus) => void;
}

const STATUS_COLORS: Record<string, string> = {
  O: 'bg-red-100 border-red-400',        // Occupied - red
  U: 'bg-green-100 border-green-400',     // Unoccupied - green
  H: 'bg-yellow-100 border-yellow-400',   // Housekeeping - yellow
  C: 'bg-gray-200 border-gray-400',       // Closed - gray
  I: 'bg-purple-100 border-purple-400',   // Isolated - purple
  K: 'bg-orange-100 border-orange-400',   // Contaminated - orange
};

export function BedCard({ bed, onClick }: BedCardProps) {
  return (
    <button
      onClick={() => onClick(bed)}
      className={`
        rounded-lg border-2 p-3 w-full text-left transition-all
        ${STATUS_COLORS[bed.operationalStatus]}
        hover:shadow-md focus:ring-2 focus:ring-blue-500
      `}
      aria-label={`Bed ${bed.bedNumber}, status: ${STATUS_LABELS[bed.operationalStatus]}`}
    >
      <div className="flex justify-between items-start">
        <span className="font-bold text-sm">{bed.bedNumber}</span>
        <StatusBadge status={bed.operationalStatus} />
      </div>
      {bed.patient && (
        <div className="mt-2 text-xs space-y-1">
          <div className="font-medium">{bed.patient.lastName}, {bed.patient.firstName}</div>
          <div className="text-gray-600">MRN: {bed.patient.mrn}</div>
          <div className="text-gray-600">Admit: {formatRelativeTime(bed.admitDatetime)}</div>
          {bed.expectedDischarge && (
            <div className="text-blue-700">
              Est. DC: {formatDateTime(bed.expectedDischarge)}
            </div>
          )}
        </div>
      )}
      {bed.operationalStatus === 'I' && (
        <div className="mt-1 text-xs text-purple-700 font-medium">
          {bed.isolationType?.toUpperCase()} ISOLATION
        </div>
      )}
    </button>
  );
}

// apps/web/src/app/bed-board/page.tsx
'use client';

import { useWebSocket } from '@/hooks/useWebSocket';
import { useBedBoard } from '@/hooks/useBedBoard';

export default function BedBoardPage() {
  const { unitId } = useParams();
  const { beds, loading } = useBedBoard(unitId);

  useWebSocket({
    event: 'bed:updated',
    room: `unit:${unitId}`,
    onMessage: (updatedBed) => {
      // Optimistically update the bed in local state
      updateBedInState(updatedBed);
    },
  });

  return (
    <div className="p-4">
      <UnitHeader unit={unit} census={census} />
      <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-3 mt-4">
        {beds.map((bed) => (
          <BedCard key={bed.id} bed={bed} onClick={openBedDetail} />
        ))}
      </div>
      <BedDetailDrawer bed={selectedBed} onClose={closeBedDetail} />
    </div>
  );
}
```

**Testing:**
- [ ] Bed board displays all beds in the selected unit as colour-coded cards
- [ ] Occupied beds (red) show patient name, MRN, admit time, and expected discharge
- [ ] Unoccupied beds (green) show only bed number and status
- [ ] Housekeeping beds (yellow) show bed number and "Housekeeping" label
- [ ] Isolated beds (purple) show isolation type (AIRBORNE, CONTACT, etc.)
- [ ] Clicking a bed card opens a detail drawer with full bed and patient information
- [ ] When a bed status changes in real time (via WebSocket), the card colour updates without page refresh
- [ ] Unit header shows census summary: total beds, occupied, available, housekeeping
- [ ] Bed board is responsive: 6 columns on desktop, 2 columns on mobile
- [ ] Screen reader announces bed number and status for each card (aria-label)
- [ ] Loading state shows skeleton cards while data is fetching

### Task 3.4: Unit Selector & Navigation

**What:** Build the unit selector sidebar/dropdown that lets users navigate between units, with a facility-wide summary view.

**Design:**

```typescript
// apps/web/src/components/shared/UnitSelector.tsx
export function UnitSelector({ facilityId, currentUnitId, onChange }: UnitSelectorProps) {
  const { units } = useUnits(facilityId);

  return (
    <nav className="space-y-1" aria-label="Nursing units">
      <button
        onClick={() => onChange(null)} // facility-wide view
        className={`w-full text-left px-3 py-2 rounded ${!currentUnitId ? 'bg-blue-100' : ''}`}
      >
        All Units
        <span className="float-right text-sm text-gray-500">{totalCensus}</span>
      </button>
      {units.map((unit) => (
        <button
          key={unit.id}
          onClick={() => onChange(unit.id)}
          className={`w-full text-left px-3 py-2 rounded ${
            currentUnitId === unit.id ? 'bg-blue-100' : ''
          }`}
        >
          <div className="flex justify-between">
            <span>{unit.name}</span>
            <OccupancyBadge occupied={unit.occupied} total={unit.total} />
          </div>
        </button>
      ))}
    </nav>
  );
}
```

**Testing:**
- [ ] Unit selector lists all active units in the facility
- [ ] Each unit shows occupancy count (e.g., "24/32") with colour coding (green < 80%, yellow 80-90%, red > 90%)
- [ ] Clicking a unit navigates to that unit's bed board
- [ ] "All Units" view shows beds from every unit in a grouped layout
- [ ] URL updates when switching units (deep-linkable)
- [ ] Unit selector updates occupancy counts in real time via WebSocket

---

## Phase 4: Bed Request & Assignment Workflow

**Goal:** Build the workflow where ED physicians, charge nurses, and admitting staff request a bed, and bed coordinators search, assign, and confirm bed placements.

**Duration estimate:** 2-3 weeks

### Task 4.1: Bed Request API & Matching Engine

**What:** Create API endpoints for submitting bed requests with required criteria, and a matching engine that finds available beds satisfying those criteria.

**Design:**

```typescript
// apps/api/src/modules/requests/matcher.ts
export interface BedMatchCriteria {
  requiredAcuity: string;
  requiresIsolation: boolean;
  isolationType?: string;
  requiresTelemetry: boolean;
  genderPreference?: string;
  targetUnitId?: string;
  customCriteria?: Record<string, unknown>;  // JSONB @> matching
}

export async function findMatchingBeds(db: Pool, criteria: BedMatchCriteria): Promise<Bed[]> {
  const result = await db.query(`
    SELECT b.*, l_room.name AS room_name, l_unit.name AS unit_name, l_unit.id AS unit_id
    FROM beds b
    JOIN locations l_bed ON b.location_id = l_bed.id
    JOIN locations l_room ON l_bed.parent_id = l_room.id
    JOIN locations l_unit ON l_room.parent_id = l_unit.id
    WHERE b.operational_status = 'U'
      AND b.active = true
      AND ($1::varchar IS NULL OR b.acuity_level = $1)
      AND ($2::boolean = false OR b.is_isolation_capable = true)
      AND ($3::varchar IS NULL OR b.attributes @> jsonb_build_object('isolation_type', $3))
      AND ($4::boolean = false OR b.has_telemetry = true)
      AND ($5::varchar IS NULL OR b.gender_assignment IN ($5, 'any'))
      AND ($6::uuid IS NULL OR l_unit.id = $6)
      AND ($7::jsonb IS NULL OR b.attributes @> $7)
    ORDER BY
      CASE WHEN l_unit.id = $6 THEN 0 ELSE 1 END,  -- prefer target unit
      b.bed_number
  `, [
    criteria.requiredAcuity, criteria.requiresIsolation, criteria.isolationType,
    criteria.requiresTelemetry, criteria.genderPreference, criteria.targetUnitId,
    criteria.customCriteria ? JSON.stringify(criteria.customCriteria) : null,
  ]);

  return result.rows;
}
```

**Testing:**
- [ ] `POST /api/requests` creates a bed request with status `pending`
- [ ] `GET /api/requests?status=pending` returns all pending requests sorted by priority then time
- [ ] Matching engine returns only Unoccupied (U) beds
- [ ] Matching engine filters by acuity level correctly
- [ ] Matching engine filters by isolation capability and type
- [ ] Matching engine filters by telemetry requirement
- [ ] Matching engine filters by gender assignment (matching requested gender or 'any')
- [ ] Matching engine applies JSONB `@>` containment for custom criteria (e.g., bariatric)
- [ ] Matching engine prefers beds in the target unit when specified
- [ ] `POST /api/requests/:id/assign` assigns a specific bed, changes request status to `fulfilled`, and triggers bed status change to Occupied

### Task 4.2: Bed Request & Assignment UI

**What:** Build the request creation form, pending request queue, and assignment workflow UI.

**Design:**

```typescript
// apps/web/src/app/requests/page.tsx
export default function BedRequestsPage() {
  return (
    <div className="grid grid-cols-12 gap-4 p-4">
      {/* Pending requests queue */}
      <div className="col-span-4">
        <h2 className="text-lg font-bold mb-3">Pending Requests</h2>
        <RequestQueue
          requests={pendingRequests}
          onSelect={setSelectedRequest}
        />
      </div>

      {/* Matching beds panel */}
      <div className="col-span-8">
        {selectedRequest && (
          <>
            <h2 className="text-lg font-bold mb-3">Matching Beds</h2>
            <MatchingBedGrid
              criteria={selectedRequest.criteria}
              onAssign={handleAssign}
            />
          </>
        )}
      </div>
    </div>
  );
}
```

**Testing:**
- [ ] New request form collects: patient MRN, required acuity, isolation needs, priority, target unit
- [ ] Submitting the form creates a request and adds it to the pending queue
- [ ] Pending queue shows requests colour-coded by priority (stat = red, urgent = orange, routine = blue)
- [ ] Selecting a pending request shows matching available beds in the right panel
- [ ] Clicking "Assign" on a bed triggers the assignment workflow and removes the request from the queue
- [ ] Wait time (time since request creation) is displayed and updates live
- [ ] Stat requests are sorted to the top of the queue

---

## Phase 5: Housekeeping Dispatch & Turnaround Tracking

**Goal:** Build the housekeeping (EVS) dispatch workflow that tracks bed cleaning from dirty to clean, measures turnaround time, and notifies stakeholders when beds are ready.

**Duration estimate:** 2-3 weeks

### Task 5.1: Housekeeping Task API

**What:** Create API endpoints for managing housekeeping tasks: auto-creation on discharge, manual dispatch, status updates (in_progress, completed), and turnaround time calculation.

**Design:**

```typescript
// apps/api/src/modules/housekeeping/service.ts
export class HousekeepingService {
  async createTask(bedId: string, triggeredBy: string, priority: string = 'routine'): Promise<HousekeepingTask> {
    const taskType = await this.determineCleanType(bedId);
    const result = await this.db.query(`
      INSERT INTO housekeeping_tasks (bed_id, task_type, status, priority, triggered_by)
      VALUES ($1, $2, 'pending', $3, $4)
      RETURNING *
    `, [bedId, taskType, priority, triggeredBy]);

    this.eventBus.emit('housekeeping:created', result.rows[0]);
    return result.rows[0];
  }

  async completeTask(taskId: string, completedBy: string): Promise<void> {
    await this.db.query('BEGIN');

    const task = await this.db.query(`
      UPDATE housekeeping_tasks
      SET status = 'completed', completed_at = now(),
          turnaround_minutes = EXTRACT(EPOCH FROM (now() - dispatched_at)) / 60
      WHERE id = $1 RETURNING *
    `, [taskId]);

    // Mark bed as Unoccupied (clean)
    await this.db.query(
      "UPDATE beds SET operational_status = 'U', status_changed_at = now() WHERE id = $1",
      [task.rows[0].bed_id]
    );

    await this.db.query('COMMIT');

    this.eventBus.emit('bed:status_changed', {
      bedId: task.rows[0].bed_id,
      newStatus: 'U',
    });
    this.eventBus.emit('housekeeping:completed', task.rows[0]);
  }

  private async determineCleanType(bedId: string): Promise<string> {
    const encounter = await this.db.query(`
      SELECT isolation_type FROM encounters
      WHERE current_bed_id = $1 AND status = 'discharged'
      ORDER BY discharge_datetime DESC LIMIT 1
    `, [bedId]);

    if (encounter.rows[0]?.isolation_type) return 'terminal_clean';
    return 'standard_clean';
  }
}
```

**Testing:**
- [ ] Housekeeping task is auto-created when a patient is discharged (A03 ADT message)
- [ ] Task type is `terminal_clean` when the discharged patient had isolation precautions
- [ ] Task type is `standard_clean` for non-isolation discharges
- [ ] `PATCH /api/housekeeping/:id/start` changes status to `in_progress` and records `started_at`
- [ ] `PATCH /api/housekeeping/:id/complete` changes status to `completed`, calculates `turnaround_minutes`, and changes bed status to Unoccupied (U)
- [ ] Completing a housekeeping task emits a `bed:status_changed` event for real-time bed board update
- [ ] Only users with `housekeeping:complete` permission (EVS staff, admin) can complete tasks
- [ ] Turnaround time is calculated as minutes from dispatch to completion

### Task 5.2: EVS Task Board UI

**What:** Build a mobile-friendly task board for EVS staff showing pending and in-progress cleaning tasks, with tap-to-start and tap-to-complete actions.

**Design:**

```typescript
// apps/web/src/app/housekeeping/page.tsx
export default function HousekeepingBoard() {
  const { tasks } = useHousekeepingTasks();

  return (
    <div className="p-4 max-w-lg mx-auto"> {/* Mobile-optimized width */}
      <TaskList
        title="Pending"
        tasks={tasks.filter(t => t.status === 'pending')}
        action={{ label: 'Start Cleaning', handler: startTask }}
      />
      <TaskList
        title="In Progress"
        tasks={tasks.filter(t => t.status === 'in_progress')}
        action={{ label: 'Mark Complete', handler: completeTask }}
      />
    </div>
  );
}
```

**Testing:**
- [ ] EVS staff sees pending tasks sorted by priority (stat first)
- [ ] Each task card shows bed number, unit name, clean type, and time since dispatch
- [ ] "Start Cleaning" button transitions task to in-progress and updates the bed board
- [ ] "Mark Complete" button completes the task and changes bed status to clean (green on bed board)
- [ ] Task board updates in real time as new tasks are created (via WebSocket)
- [ ] UI is usable on a mobile phone (min-width 320px)
- [ ] Completed tasks are visible in a collapsible "Completed" section for the current shift

---

## Phase 6: Throughput Analytics & Dashboards

**Goal:** Build operational dashboards showing key bed management KPIs: occupancy rate, average LOS, bed turnaround time, and ED boarding time.

**Duration estimate:** 2-3 weeks

### Task 6.1: Analytics Query Layer

**What:** Create optimized SQL queries and API endpoints for computing KPIs from bed_status_history, encounters, and housekeeping_tasks tables.

**Design:**

```typescript
// apps/api/src/modules/analytics/queries.ts
export async function getOccupancyOverTime(
  db: Pool,
  unitId: string,
  startDate: Date,
  endDate: Date,
  intervalHours: number = 1
): Promise<OccupancyDataPoint[]> {
  const result = await db.query(`
    WITH time_series AS (
      SELECT generate_series($3::timestamptz, $4::timestamptz, ($5 || ' hours')::interval) AS ts
    ),
    bed_count AS (
      SELECT COUNT(*) AS total FROM beds b
      JOIN locations l ON b.location_id = l.id
      JOIN locations room ON l.parent_id = room.id
      WHERE room.parent_id = $1 AND b.active = true
    ),
    occupied_at_time AS (
      SELECT ts.ts,
        COUNT(DISTINCT bsh.bed_id) AS occupied
      FROM time_series ts
      JOIN bed_status_history bsh ON bsh.changed_at <= ts.ts
      JOIN beds b ON bsh.bed_id = b.id
      JOIN locations l ON b.location_id = l.id
      JOIN locations room ON l.parent_id = room.id
      WHERE room.parent_id = $1
        AND bsh.new_status = 'O'
        AND NOT EXISTS (
          SELECT 1 FROM bed_status_history bsh2
          WHERE bsh2.bed_id = bsh.bed_id
            AND bsh2.changed_at > bsh.changed_at
            AND bsh2.changed_at <= ts.ts
        )
      GROUP BY ts.ts
    )
    SELECT ts.ts AS timestamp,
           COALESCE(oat.occupied, 0) AS occupied_beds,
           bc.total AS total_beds,
           ROUND(COALESCE(oat.occupied, 0)::numeric / bc.total * 100, 1) AS occupancy_rate
    FROM time_series ts
    CROSS JOIN bed_count bc
    LEFT JOIN occupied_at_time oat ON ts.ts = oat.ts
    ORDER BY ts.ts
  `, [unitId, unitId, startDate, endDate, intervalHours]);

  return result.rows;
}

export async function getAvgTurnaroundTime(
  db: Pool,
  unitId: string,
  days: number = 7
): Promise<{ avgMinutes: number; count: number; byType: Record<string, number> }> {
  const result = await db.query(`
    SELECT
      AVG(ht.turnaround_minutes) AS avg_minutes,
      COUNT(*) AS task_count,
      ht.task_type,
      AVG(ht.turnaround_minutes) FILTER (WHERE ht.task_type = 'standard_clean') AS avg_standard,
      AVG(ht.turnaround_minutes) FILTER (WHERE ht.task_type = 'terminal_clean') AS avg_terminal
    FROM housekeeping_tasks ht
    JOIN beds b ON ht.bed_id = b.id
    JOIN locations l ON b.location_id = l.id
    JOIN locations room ON l.parent_id = room.id
    WHERE room.parent_id = $1
      AND ht.status = 'completed'
      AND ht.completed_at >= now() - ($2 || ' days')::interval
    GROUP BY ht.task_type
  `, [unitId, days]);

  return { /* structured result */ };
}
```

**Testing:**
- [ ] Occupancy over time returns data points at the requested interval (e.g., hourly for 24 hours)
- [ ] Occupancy rate is calculated correctly as occupied/total * 100
- [ ] Average turnaround time is broken down by clean type (standard vs. terminal)
- [ ] Average LOS query correctly computes days from admit to discharge for completed encounters
- [ ] Analytics endpoints support filtering by unit, facility, and date range
- [ ] Empty date ranges return zero-filled data points (not null)
- [ ] Queries complete in under 2 seconds for 30-day ranges with 500 beds

### Task 6.2: Dashboard UI with Charts

**What:** Build the analytics dashboard with occupancy trend line, turnaround time bar chart, LOS distribution, and key metric cards.

**Design:**

```typescript
// apps/web/src/app/analytics/page.tsx
import { OccupancyChart } from '@/components/charts/OccupancyChart';
import { TurnaroundChart } from '@/components/charts/TurnaroundChart';
import { MetricCard } from '@/components/charts/MetricCard';

export default function AnalyticsDashboard() {
  return (
    <div className="p-4 space-y-6">
      <div className="grid grid-cols-4 gap-4">
        <MetricCard title="Current Occupancy" value="87%" trend="+2%" />
        <MetricCard title="Avg Bed Turnaround" value="42 min" trend="-8 min" />
        <MetricCard title="Avg LOS" value="4.2 days" trend="-0.3 days" />
        <MetricCard title="Pending Requests" value="3" />
      </div>

      <OccupancyChart unitId={selectedUnit} dateRange={dateRange} />
      <TurnaroundChart unitId={selectedUnit} dateRange={dateRange} />
    </div>
  );
}
```

**Testing:**
- [ ] Dashboard loads within 3 seconds with all charts populated
- [ ] Metric cards show current values with trend arrows (up/down) compared to prior period
- [ ] Occupancy chart renders a smooth line chart with hourly data points
- [ ] Turnaround chart shows grouped bar chart by clean type
- [ ] Date range selector updates all charts simultaneously
- [ ] Unit filter updates all charts to show data for the selected unit
- [ ] Charts handle missing data gracefully (gaps in occupancy history)
- [ ] Dashboard is printable (print stylesheet for shift reports)

---

## Phase 7: FHIR API & Capacity Reporting (SANER/US SAFR)

**Goal:** Expose bed data as FHIR R4 resources (Location, Encounter) and implement automated NHSN capacity reporting using the US SAFR Implementation Guide.

**Duration estimate:** 3-4 weeks

### Task 7.1: FHIR R4 Resource Endpoints

**What:** Implement FHIR-compliant REST API endpoints for Location (beds, units, rooms) and Encounter resources, following the FHIR R4 specification.

**Design:**

```typescript
// apps/api/src/modules/fhir/location.ts
export function bedToFhirLocation(bed: Bed, locationPath: Location[]): fhir4.Location {
  return {
    resourceType: 'Location',
    id: bed.id,
    identifier: [{ system: 'urn:hospital:bed', value: bed.bed_number }],
    status: bed.active ? 'active' : 'inactive',
    operationalStatus: {
      system: 'http://terminology.hl7.org/CodeSystem/v2-0116',
      code: bed.operational_status,
      display: BED_STATUS_DISPLAY[bed.operational_status],
    },
    name: bed.bed_number,
    mode: 'instance',
    type: [{ coding: [{ system: 'http://terminology.hl7.org/CodeSystem/v3-RoleCode', code: 'HOSP' }] }],
    physicalType: { coding: [{ system: 'http://terminology.hl7.org/CodeSystem/location-physical-type', code: 'bd', display: 'Bed' }] },
    partOf: { reference: `Location/${locationPath[locationPath.length - 1].id}` },
  };
}

// GET /fhir/Location?_type=bd&operationalStatus=U
app.get('/fhir/Location', async (request, reply) => {
  const { _type, operationalStatus, partOf } = request.query;
  const beds = await findBedsFhir(db, { physicalType: _type, operationalStatus, partOf });
  const bundle: fhir4.Bundle = {
    resourceType: 'Bundle',
    type: 'searchset',
    total: beds.length,
    entry: beds.map(bed => ({
      resource: bedToFhirLocation(bed, bed.locationPath),
      fullUrl: `${baseUrl}/fhir/Location/${bed.id}`,
    })),
  };
  reply.header('Content-Type', 'application/fhir+json').send(bundle);
});
```

**Testing:**
- [ ] `GET /fhir/Location/:id` returns a valid FHIR R4 Location resource
- [ ] `GET /fhir/Location?_type=bd` returns all beds as a FHIR Bundle (searchset)
- [ ] `GET /fhir/Location?operationalStatus=U` filters by operational status
- [ ] `GET /fhir/Location?partOf=Location/:unitId` returns beds in a specific unit
- [ ] FHIR Location `operationalStatus` uses HL7 v2 Table 0116 code system
- [ ] Response Content-Type is `application/fhir+json`
- [ ] FHIR Bundle includes `total` count and `fullUrl` for each entry
- [ ] FHIR Encounter resource maps correctly from the encounters table
- [ ] Resources pass FHIR validation against R4 profiles (use fhir-validator)

### Task 7.2: NHSN Capacity Report Generation & Submission

**What:** Implement automated generation of NHSN-compliant capacity reports and submission via FHIR MeasureReport to the CDC/NHSN API.

**Design:**

```typescript
// apps/api/src/modules/capacity/nhsn-reporter.ts
export class NhsnReporter {
  async generateWeeklyReport(facilityId: string, weekEnding: Date): Promise<CapacitySnapshot> {
    const snapshot = await this.db.query(`
      SELECT
        COUNT(*) FILTER (WHERE b.active AND b.acuity_level != 'icu') AS total_inpatient_beds,
        COUNT(*) FILTER (WHERE b.operational_status = 'O' AND b.acuity_level != 'icu') AS occupied_inpatient_beds,
        COUNT(*) FILTER (WHERE b.active AND b.acuity_level = 'icu') AS total_icu_beds,
        COUNT(*) FILTER (WHERE b.operational_status = 'O' AND b.acuity_level = 'icu') AS occupied_icu_beds
      FROM beds b
      JOIN locations l ON b.location_id = l.id
      JOIN locations room ON l.parent_id = room.id
      JOIN locations unit ON room.parent_id = unit.id
      WHERE unit.parent_id IN (
        SELECT id FROM locations WHERE parent_id = $1 OR id = $1
      )
    `, [facilityId]);

    // Store snapshot
    const report = await this.db.query(`
      INSERT INTO capacity_snapshots (facility_id, snapshot_at, report_type,
        total_inpatient_beds, occupied_inpatient_beds, total_icu_beds, occupied_icu_beds,
        extended_metrics)
      VALUES ($1, $2, 'nhsn_weekly', $3, $4, $5, $6, $7)
      RETURNING *
    `, [facilityId, weekEnding, /* ...counts... */, JSON.stringify(extendedMetrics)]);

    return report.rows[0];
  }

  async submitToNhsn(snapshotId: string): Promise<void> {
    const snapshot = await this.getSnapshot(snapshotId);
    const measureReport = this.buildMeasureReport(snapshot);

    // Submit via FHIR API to NHSN
    const response = await fetch(process.env.NHSN_FHIR_ENDPOINT!, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/fhir+json',
        'Authorization': `Bearer ${await this.getNhsnToken()}`,
      },
      body: JSON.stringify(measureReport),
    });

    await this.db.query(
      "UPDATE capacity_snapshots SET submission_status = $1, submitted_at = now() WHERE id = $2",
      [response.ok ? 'submitted' : 'failed', snapshotId]
    );
  }
}
```

**Testing:**
- [ ] Weekly report correctly counts total and occupied beds by type (inpatient, ICU)
- [ ] Report includes extended metrics (pediatric beds, NICU, respiratory pathogen admissions)
- [ ] Generated FHIR MeasureReport validates against the US SAFR IG profile
- [ ] Report can be submitted to a mock NHSN FHIR endpoint
- [ ] Submission status is tracked (draft, submitted, accepted, failed)
- [ ] Automated weekly cron job generates and submits reports
- [ ] Historical snapshots are queryable for trend analysis
- [ ] Admin UI allows manual report generation and submission with review step

---

## Phase 8: AI Discharge Prediction

**Goal:** Build the first AI model: predict when each inpatient will be discharged, with 4-hour precision, enabling proactive bed planning.

**Duration estimate:** 4-5 weeks

### Task 8.1: Training Data Pipeline

**What:** Build an ETL pipeline that extracts historical encounter data (diagnosis, LOS, orders, discharge outcomes) from the encounters table and transforms it into ML training features.

**Design:**

```python
# apps/ml/discharge_prediction/model/features.py
import pandas as pd
from sqlalchemy import create_engine

def extract_training_data(db_url: str, lookback_months: int = 12) -> pd.DataFrame:
    engine = create_engine(db_url)
    query = """
    SELECT
        e.id AS encounter_id,
        e.encounter_class,
        e.acuity_score,
        e.isolation_required,
        EXTRACT(EPOCH FROM (e.discharge_datetime - e.admit_datetime)) / 3600 AS los_hours,
        e.clinical_context->>'admitting_diagnosis' AS diagnosis,
        e.clinical_context->>'admit_source' AS admit_source,
        e.clinical_context->>'discharge_disposition' AS discharge_disposition,
        p.demographics->>'date_of_birth' AS dob,
        p.demographics->>'gender' AS gender,
        EXTRACT(DOW FROM e.admit_datetime) AS admit_dow,
        EXTRACT(HOUR FROM e.admit_datetime) AS admit_hour
    FROM encounters e
    JOIN patients p ON e.patient_id = p.id
    WHERE e.status = 'discharged'
      AND e.discharge_datetime >= now() - interval '{lookback_months} months'
      AND e.encounter_class = 'inpatient'
    """
    return pd.read_sql(query, engine)

def engineer_features(df: pd.DataFrame) -> pd.DataFrame:
    df['age_years'] = (pd.Timestamp.now() - pd.to_datetime(df['dob'])).dt.days / 365.25
    df['is_weekend_admit'] = df['admit_dow'].isin([5, 6]).astype(int)
    df['diagnosis_category'] = df['diagnosis'].apply(extract_icd_category)
    # One-hot encode categorical features
    df = pd.get_dummies(df, columns=['encounter_class', 'admit_source', 'diagnosis_category'])
    return df
```

**Testing:**
- [ ] Pipeline extracts all discharged inpatient encounters from the last 12 months
- [ ] Feature engineering produces age, admit day-of-week, admit hour, diagnosis category
- [ ] ICD-10 codes are bucketed into major diagnostic categories (MDCs)
- [ ] Missing values are handled (imputation or exclusion with logging)
- [ ] Feature matrix has no data leakage (no post-discharge features in inputs)
- [ ] Pipeline runs in under 5 minutes for 50,000 encounters
- [ ] Output is a clean DataFrame ready for model training

### Task 8.2: Discharge Prediction Model

**What:** Train an XGBoost model to predict time-to-discharge (in hours) for active inpatients, targeting 87%+ accuracy within a 4-hour window.

**Design:**

```python
# apps/ml/discharge_prediction/model/train.py
import xgboost as xgb
from sklearn.model_selection import TimeSeriesSplit
from sklearn.metrics import mean_absolute_error
import mlflow

def train_discharge_model(X: pd.DataFrame, y: pd.Series) -> xgb.XGBRegressor:
    tscv = TimeSeriesSplit(n_splits=5)
    model = xgb.XGBRegressor(
        n_estimators=500,
        max_depth=6,
        learning_rate=0.05,
        subsample=0.8,
        colsample_bytree=0.8,
        objective='reg:squarederror',
    )

    with mlflow.start_run():
        scores = []
        for train_idx, val_idx in tscv.split(X):
            model.fit(X.iloc[train_idx], y.iloc[train_idx],
                      eval_set=[(X.iloc[val_idx], y.iloc[val_idx])],
                      early_stopping_rounds=50, verbose=False)
            preds = model.predict(X.iloc[val_idx])
            mae = mean_absolute_error(y.iloc[val_idx], preds)
            within_4h = (abs(preds - y.iloc[val_idx]) <= 4).mean()
            scores.append({'mae': mae, 'within_4h_accuracy': within_4h})

        mlflow.log_metrics({
            'avg_mae_hours': np.mean([s['mae'] for s in scores]),
            'avg_within_4h_accuracy': np.mean([s['within_4h_accuracy'] for s in scores]),
        })
        mlflow.xgboost.log_model(model, 'discharge_prediction')

    return model
```

**Testing:**
- [ ] Model trains to completion on historical data
- [ ] Cross-validation achieves MAE under 6 hours on test folds
- [ ] Within-4-hour accuracy exceeds 80% (target: 87%+ with sufficient data)
- [ ] Model artifacts (weights, feature list, hyperparameters) are logged to MLflow
- [ ] Feature importance ranking is generated and reviewed
- [ ] Model performs reasonably on different patient cohorts (ICU vs. med/surg)
- [ ] Retraining pipeline can run on new data without manual intervention

### Task 8.3: Prediction API Service

**What:** Deploy the trained model behind a FastAPI endpoint that accepts current encounter features and returns a predicted discharge time with confidence score.

**Design:**

```python
# apps/ml/discharge_prediction/api/main.py
from fastapi import FastAPI
import xgboost as xgb

app = FastAPI()
model = xgb.XGBRegressor()
model.load_model('models/discharge_v1.json')

@app.post('/predict/discharge')
async def predict_discharge(request: DischargePredictionRequest) -> DischargePredictionResponse:
    features = engineer_features_single(request)
    predicted_hours = float(model.predict(features.reshape(1, -1))[0])
    predicted_time = request.current_time + timedelta(hours=predicted_hours)
    confidence = calculate_confidence(model, features)

    return DischargePredictionResponse(
        encounter_id=request.encounter_id,
        predicted_discharge_time=predicted_time,
        confidence_score=confidence,
        prediction_window_hours=4,
        model_version='v1.0',
    )
```

**Testing:**
- [ ] `POST /predict/discharge` returns a prediction within 200ms
- [ ] Response includes predicted discharge time, confidence score, and model version
- [ ] Predictions for ICU patients have longer LOS than med/surg (face validity)
- [ ] Service handles concurrent requests (100 concurrent predictions without errors)
- [ ] Invalid input (missing required fields) returns 422 with validation error
- [ ] Model version is included in every response for tracking
- [ ] Predictions are stored in the `discharge_predictions` table for accuracy analysis

### Task 8.4: Prediction Integration & Display

**What:** Integrate the prediction API with the Node.js backend, trigger predictions on admission, and display predicted discharge times on the bed board.

**Design:**

```typescript
// apps/api/src/modules/adt/processor.ts (addition to handleAdmit)
private async handleAdmit(msg: ParsedAdtMessage): Promise<void> {
  // ... (existing admit logic) ...

  // Trigger discharge prediction
  const prediction = await this.mlClient.predictDischarge({
    encounterId: encounter.id,
    admitDatetime: msg.visit.admitDateTime,
    acuityScore: msg.visit.acuityScore,
    diagnosisCode: msg.visit.admittingDiagnosis,
    admitSource: msg.visit.admitSource,
    patientAge: calculateAge(msg.patient.dateOfBirth),
  });

  await this.db.query(`
    UPDATE encounters SET expected_discharge = $1 WHERE id = $2
  `, [prediction.predictedDischargeTime, encounter.id]);

  await this.db.query(`
    INSERT INTO discharge_predictions (encounter_id, predicted_discharge, confidence,
                                        window_hours, model_version, model_output)
    VALUES ($1, $2, $3, $4, $5, $6)
  `, [encounter.id, prediction.predictedDischargeTime, prediction.confidenceScore,
      prediction.predictionWindowHours, prediction.modelVersion,
      JSON.stringify(prediction)]);
}
```

**Testing:**
- [ ] Discharge prediction is triggered automatically on every new admission (A01)
- [ ] Predicted discharge time appears on the bed board's occupied bed card
- [ ] Predictions are re-run periodically (every 6 hours) to account for clinical changes
- [ ] Low-confidence predictions (< 0.6) are displayed with a warning indicator
- [ ] Prediction accuracy is tracked: compare predicted vs. actual discharge times for completed encounters
- [ ] Prediction errors do not block the ADT processing pipeline (graceful degradation)

---

## Phase 9: AI Demand Forecasting & Proactive Bed Reservation

**Goal:** Forecast bed demand 24-72 hours ahead by unit, and use discharge predictions to proactively reserve beds and schedule housekeeping before the patient leaves.

**Duration estimate:** 3-4 weeks

### Task 9.1: Demand Forecasting Model

**What:** Build a time-series model that predicts bed demand per unit for the next 24, 48, and 72 hours using historical ADT patterns, day-of-week, seasonality, and current occupancy.

**Design:**

```python
# apps/ml/demand_forecasting/model/train.py
from prophet import Prophet
import pandas as pd

def train_demand_model(unit_id: str, historical_data: pd.DataFrame) -> Prophet:
    # historical_data: columns ['ds' (datetime), 'y' (occupied_beds)]
    model = Prophet(
        changepoint_prior_scale=0.05,
        seasonality_mode='multiplicative',
        weekly_seasonality=True,
        daily_seasonality=True,
    )
    model.add_regressor('is_holiday')
    model.add_regressor('flu_season_indicator')
    model.fit(historical_data)
    return model

def forecast_demand(model: Prophet, hours_ahead: int = 72) -> pd.DataFrame:
    future = model.make_future_dataframe(periods=hours_ahead, freq='h')
    forecast = model.predict(future)
    return forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']].tail(hours_ahead)
```

**Testing:**
- [ ] Model captures weekly patterns (lower weekend occupancy, Monday surge)
- [ ] Model captures daily patterns (discharge peak at 11am-2pm)
- [ ] 24-hour forecast MAPE is under 10%
- [ ] 72-hour forecast MAPE is under 15%
- [ ] Forecast includes confidence intervals (upper/lower bounds)
- [ ] Model retrains weekly on updated data
- [ ] Forecasts are stored in the `demand_forecasts` table

### Task 9.2: Proactive Bed Reservation

**What:** When a discharge prediction indicates a patient will leave within 4 hours, automatically pre-reserve the bed for the highest-priority pending request that matches the bed's capabilities.

**Design:**

```typescript
// apps/api/src/modules/requests/proactive-reservation.ts
export class ProactiveBedReservation {
  async checkAndReserve(): Promise<void> {
    // Find encounters predicted to discharge within 4 hours
    const upcomingDischarges = await this.db.query(`
      SELECT e.current_bed_id, dp.predicted_discharge, dp.confidence
      FROM encounters e
      JOIN discharge_predictions dp ON e.id = dp.encounter_id
      WHERE e.status = 'in-progress'
        AND dp.predicted_discharge <= now() + interval '4 hours'
        AND dp.confidence >= 0.75
        AND dp.created_at = (
          SELECT MAX(created_at) FROM discharge_predictions WHERE encounter_id = e.id
        )
        AND NOT EXISTS (
          SELECT 1 FROM bed_requests br WHERE br.assigned_bed_id = e.current_bed_id
            AND br.status = 'reserved'
        )
    `);

    for (const discharge of upcomingDischarges.rows) {
      const matchingRequest = await this.findBestPendingRequest(discharge.current_bed_id);
      if (matchingRequest) {
        await this.reserveBed(matchingRequest.id, discharge.current_bed_id,
                              discharge.predicted_discharge);
      }
    }
  }
}
```

**Testing:**
- [ ] System identifies beds with high-confidence discharge predictions within 4 hours
- [ ] Bed is reserved for the highest-priority matching pending request
- [ ] Reserved beds show a "Reserved" indicator on the bed board (distinct from Occupied)
- [ ] If the predicted discharge does not occur within the window, the reservation expires
- [ ] Housekeeping is pre-notified when a proactive reservation is made
- [ ] Only predictions with confidence >= 0.75 trigger reservations
- [ ] Reservation logic runs on a 15-minute cron cycle

---

## Phase 10: Multi-Facility Capacity Command Centre

**Goal:** Build an executive-level view showing real-time capacity across all facilities in a health system, enabling load-balancing decisions across sites.

**Duration estimate:** 2-3 weeks

### Task 10.1: Cross-Facility Aggregation API

**What:** Create API endpoints that aggregate bed status, occupancy, and pending request data across multiple facilities in a health system.

**Design:**

```typescript
// apps/api/src/modules/capacity/command-centre.ts
app.get('/api/capacity/system-overview', {
  preHandler: [requirePermission('reports:submit')],
  handler: async (request) => {
    const orgId = request.user.organization_id;
    const result = await db.query(`
      SELECT
        fac.id AS facility_id, fac.name AS facility_name,
        COUNT(*) FILTER (WHERE b.active) AS total_beds,
        COUNT(*) FILTER (WHERE b.operational_status = 'O') AS occupied,
        COUNT(*) FILTER (WHERE b.operational_status = 'U') AS available,
        COUNT(*) FILTER (WHERE b.operational_status = 'H') AS housekeeping,
        COUNT(*) FILTER (WHERE b.acuity_level = 'icu' AND b.operational_status = 'U') AS icu_available,
        (SELECT COUNT(*) FROM bed_requests br
         JOIN locations req_unit ON br.requesting_unit_id = req_unit.id
         WHERE req_unit.parent_id IN (SELECT id FROM locations WHERE parent_id = fac.id)
           AND br.status = 'pending') AS pending_requests
      FROM locations fac
      JOIN locations unit ON unit.parent_id = fac.id OR unit.parent_id IN
           (SELECT id FROM locations WHERE parent_id = fac.id)
      JOIN locations room ON room.parent_id = unit.id
      JOIN locations bed_loc ON bed_loc.parent_id = room.id
      JOIN beds b ON b.location_id = bed_loc.id
      WHERE fac.organization_id = $1 AND fac.location_type = 'facility'
      GROUP BY fac.id, fac.name
      ORDER BY fac.name
    `, [orgId]);

    return { facilities: result.rows };
  },
});
```

**Testing:**
- [ ] System overview returns capacity data for all facilities in the organization
- [ ] Each facility shows total, occupied, available, and housekeeping bed counts
- [ ] ICU availability is broken out separately per facility
- [ ] Pending request count per facility is accurate
- [ ] Data refreshes in real time via WebSocket/SSE
- [ ] Only house supervisors and admins can access the command centre

### Task 10.2: Command Centre Dashboard UI

**What:** Build a map/grid view of all facilities with colour-coded capacity indicators and drill-down to individual facility bed boards.

**Testing:**
- [ ] Dashboard shows all facilities as cards or map pins
- [ ] Facility cards are colour-coded by occupancy (green < 80%, yellow 80-90%, red > 90%)
- [ ] Clicking a facility drills down to that facility's unit-by-unit bed board
- [ ] ICU availability is highlighted prominently (critical for transfer decisions)
- [ ] Dashboard updates in real time as capacity changes across the system
- [ ] Surge alert indicator appears when any facility exceeds 95% occupancy

---

## Phase 11: RTLS & IoT Integration Layer

**Goal:** Integrate real-time location system (RTLS) hardware to automatically detect bed occupancy changes, eliminating manual status updates.

**Duration estimate:** 3-4 weeks

### Task 11.1: RTLS Adapter Framework

**What:** Build a pluggable adapter framework that ingests RTLS events from different hardware vendors (BLE, UWB, ultrasound) and normalizes them into bed occupancy signals.

**Design:**

```typescript
// apps/api/src/integrations/rtls/adapter.ts
export interface RtlsAdapter {
  name: string;
  technology: string;
  connect(): Promise<void>;
  onPresenceEvent(callback: (event: RtlsPresenceEvent) => void): void;
  disconnect(): Promise<void>;
}

export interface RtlsPresenceEvent {
  deviceId: string;
  locationId: string;
  eventType: 'presence_detected' | 'presence_lost';
  timestamp: Date;
  signalStrength: number;
  rawPayload: unknown;
}

// apps/api/src/integrations/rtls/ble-adapter.ts
export class BleRtlsAdapter implements RtlsAdapter {
  name = 'Generic BLE';
  technology = 'ble';

  async connect(): Promise<void> {
    // Connect to BLE gateway MQTT broker
    this.mqtt = await mqtt.connectAsync(this.config.brokerUrl);
    this.mqtt.subscribe('rtls/presence/#');
  }

  onPresenceEvent(callback: (event: RtlsPresenceEvent) => void): void {
    this.mqtt.on('message', (topic, payload) => {
      const data = JSON.parse(payload.toString());
      callback({
        deviceId: data.tag_id,
        locationId: this.mapZoneToLocation(data.zone_id),
        eventType: data.event === 'enter' ? 'presence_detected' : 'presence_lost',
        timestamp: new Date(data.timestamp),
        signalStrength: data.rssi,
        rawPayload: data,
      });
    });
  }
}
```

**Testing:**
- [ ] BLE adapter connects to MQTT broker and receives presence events
- [ ] Presence events are normalized to the `RtlsPresenceEvent` interface
- [ ] `presence_detected` on a bed sensor triggers bed status change to Occupied
- [ ] `presence_lost` on a bed sensor (sustained for > 5 minutes) triggers potential discharge detection
- [ ] RTLS events are stored in the `rtls_events` table for analytics
- [ ] Adapter framework supports registration of multiple adapters (BLE + ultrasound simultaneously)
- [ ] Debouncing prevents false occupancy toggles from brief signal interruptions

### Task 11.2: Database Schema for RTLS

**What:** Create migration for rtls_devices and rtls_events tables.

**Design:**

```typescript
// apps/api/src/db/migrations/005_rtls.ts
export async function up(pgm: MigrationBuilder): Promise<void> {
  pgm.createTable('rtls_devices', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    device_identifier: { type: 'varchar(100)', notNull: true, unique: true },
    device_type: { type: 'varchar(30)', notNull: true },
    technology: { type: 'varchar(30)' },
    associated_bed_id: { type: 'uuid', references: 'beds' },
    active: { type: 'boolean', notNull: true, default: true },
    device_config: { type: 'jsonb', notNull: true, default: "'{}'" },
    last_seen_at: { type: 'timestamptz' },
    created_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    updated_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
  });

  pgm.createTable('rtls_events', {
    id: { type: 'uuid', primaryKey: true, default: pgm.func('gen_random_uuid()') },
    device_id: { type: 'uuid', notNull: true, references: 'rtls_devices' },
    location_id: { type: 'uuid', references: 'locations' },
    event_type: { type: 'varchar(30)', notNull: true },
    detected_at: { type: 'timestamptz', notNull: true, default: pgm.func('now()') },
    event_data: { type: 'jsonb', notNull: true, default: "'{}'" },
  });

  pgm.createIndex('rtls_events', ['device_id', { name: 'detected_at', sort: 'DESC' }]);
  pgm.createIndex('rtls_events', 'detected_at');
}
```

**Testing:**
- [ ] Migration creates both tables with correct constraints
- [ ] RTLS device can be associated with a bed via `associated_bed_id`
- [ ] RTLS events reference a valid device
- [ ] `event_data` JSONB stores vendor-specific payload without schema enforcement
- [ ] Index on `(device_id, detected_at DESC)` supports efficient "last event for device" queries
- [ ] Time-based queries on `detected_at` are performant for retention/cleanup jobs

---

## Phase 12: Advanced AI -- Autonomous Bed Assignment & Surge Management

**Goal:** Build the constraint-satisfaction bed assignment engine that optimally places patients considering acuity, isolation, gender, nurse-to-patient ratios, and proximity. Integrate external signals for surge forecasting.

**Duration estimate:** 4-5 weeks

### Task 12.1: Constraint-Satisfaction Bed Assignment Engine

**What:** Implement an optimization engine that frames bed assignment as a constraint-satisfaction problem, recommending the optimal bed for each pending request.

**Design:**

```python
# apps/ml/bed_assignment/solver.py
from ortools.sat.python import cp_model

class BedAssignmentSolver:
    def __init__(self, beds: list[Bed], requests: list[BedRequest], constraints: AssignmentConstraints):
        self.model = cp_model.CpModel()
        self.beds = beds
        self.requests = requests
        self.constraints = constraints

    def solve(self) -> list[Assignment]:
        # Decision variables: x[r][b] = 1 if request r is assigned to bed b
        x = {}
        for r in range(len(self.requests)):
            for b in range(len(self.beds)):
                x[r, b] = self.model.NewBoolVar(f'x_{r}_{b}')

        # Constraint: each request assigned to at most one bed
        for r in range(len(self.requests)):
            self.model.AddAtMostOne(x[r, b] for b in range(len(self.beds)))

        # Constraint: each bed assigned to at most one request
        for b in range(len(self.beds)):
            self.model.AddAtMostOne(x[r, b] for r in range(len(self.requests)))

        # Constraint: acuity match
        for r in range(len(self.requests)):
            for b in range(len(self.beds)):
                if not self.acuity_compatible(self.requests[r], self.beds[b]):
                    self.model.Add(x[r, b] == 0)

        # Constraint: isolation requirements
        for r in range(len(self.requests)):
            if self.requests[r].requires_isolation:
                for b in range(len(self.beds)):
                    if not self.beds[b].is_isolation_capable:
                        self.model.Add(x[r, b] == 0)

        # Constraint: gender assignment
        # Constraint: nurse-to-patient ratio (don't exceed unit staffing capacity)
        # ... (additional constraints)

        # Objective: maximize assignments weighted by priority and preference
        objective = []
        for r in range(len(self.requests)):
            for b in range(len(self.beds)):
                weight = self.calculate_weight(self.requests[r], self.beds[b])
                objective.append(weight * x[r, b])
        self.model.Maximize(sum(objective))

        solver = cp_model.CpSolver()
        solver.parameters.max_time_in_seconds = 10.0
        status = solver.Solve(self.model)

        assignments = []
        if status in (cp_model.OPTIMAL, cp_model.FEASIBLE):
            for r in range(len(self.requests)):
                for b in range(len(self.beds)):
                    if solver.Value(x[r, b]) == 1:
                        assignments.append(Assignment(
                            request_id=self.requests[r].id,
                            bed_id=self.beds[b].id,
                            score=self.calculate_weight(self.requests[r], self.beds[b]),
                        ))
        return assignments
```

**Testing:**
- [ ] Solver assigns stat-priority requests before routine requests
- [ ] Solver respects acuity constraints (ICU patients only go to ICU beds)
- [ ] Solver respects isolation constraints (airborne patients only go to isolation-capable beds)
- [ ] Solver respects gender constraints (female patients not assigned to male-designated rooms)
- [ ] Solver respects nurse-to-patient ratios (does not overload a unit beyond staffing capacity)
- [ ] Solver prefers the target unit when multiple options exist
- [ ] Solver runs within 10 seconds for 100 pending requests and 500 available beds
- [ ] When no feasible assignment exists, solver returns empty with explanation
- [ ] Recommendations are presented to bed coordinators for review, not auto-executed

### Task 12.2: External Signal Integration for Surge Forecasting

**What:** Integrate CDC flu surveillance data, weather forecasts, and ED arrival trends to predict capacity surges 24-72 hours before they occur.

**Design:**

```python
# apps/ml/demand_forecasting/external_signals.py
class ExternalSignalCollector:
    async def get_flu_surveillance(self, state: str) -> dict:
        """Fetch CDC FluView ILI activity level for the facility's state."""
        response = await httpx.get(
            f'https://gis.cdc.gov/grasp/fluview/flu_activity.json?state={state}'
        )
        return response.json()

    async def get_weather_forecast(self, lat: float, lon: float) -> dict:
        """Fetch NWS weather forecast for severe weather events."""
        response = await httpx.get(
            f'https://api.weather.gov/points/{lat},{lon}/forecast'
        )
        return response.json()

    async def get_ed_arrival_trend(self, facility_id: str, hours: int = 24) -> dict:
        """Calculate ED arrival rate trend from internal ADT data."""
        # Query ADT A04 (register outpatient/ED) messages
        # Return arrival rate and trend direction
        pass
```

**Testing:**
- [ ] CDC flu surveillance data is fetched and parsed correctly
- [ ] Weather data triggers surge warnings for severe events (ice storms, heat waves)
- [ ] ED arrival rate trend is calculated from A04 ADT messages
- [ ] External signals are incorporated into the demand forecasting model as regressors
- [ ] Surge alert is triggered when predicted occupancy exceeds 95% within 24 hours
- [ ] Surge alert notification is sent to house supervisors via WebSocket push
- [ ] External data fetch failures degrade gracefully (forecast runs without external signals)

---

## Definition of Done

### Per-Task Definition of Done

Every task is complete when ALL of the following are satisfied:

1. **Code complete.** All source code for the task is written, reviewed, and merged to the main branch.
2. **Tests passing.** All test cases listed in the task's Testing section pass in CI. This includes:
   - Unit tests (isolated function/module testing)
   - Integration tests (database queries, API endpoints with test database)
   - End-to-end tests (UI workflow tests via Playwright for frontend tasks)
3. **No regressions.** Full test suite passes; no previously passing tests broken.
4. **Documentation.** API endpoints have OpenAPI schema documentation. Complex logic has inline code comments.
5. **Security review.** PHI-handling code reviewed for HIPAA compliance (no PHI in logs, access-controlled endpoints, audit logging).
6. **Accessibility.** Frontend components meet WCAG 2.1 AA (keyboard navigable, screen reader compatible, sufficient contrast).

### Per-Phase Definition of Done

A phase is complete when ALL of the following are satisfied:

1. **All tasks in the phase meet the per-task DoD.**
2. **Integration verified.** The phase's features work correctly with all previously completed phases.
3. **Performance benchmarks met:**
   - API response time: p95 < 500ms for read endpoints, p95 < 1000ms for write endpoints
   - WebSocket latency: bed status changes propagate to clients within 500ms
   - Database queries: no query exceeds 2 seconds on a dataset of 500 beds and 10,000 encounters
4. **Load tested (Phases 2, 3, 7).** System sustains the expected message throughput:
   - ADT processing: 500+ messages/minute sustained
   - WebSocket: 200 concurrent connections without degradation
   - FHIR API: 100 concurrent requests without errors
5. **Deployment verified.** Docker Compose stack starts cleanly from scratch and all health checks pass.
6. **Stakeholder review.** Demo conducted; feedback captured and either addressed or added to backlog.

### MVP Definition of Done (Phases 1-5)

The MVP is complete when a hospital can:

1. Receive HL7 v2 ADT messages from an EHR and see bed status update in real time on the bed board
2. Manually update bed status (clean, dirty, closed, isolation) via the web UI
3. Create a bed request specifying patient needs (acuity, isolation, telemetry)
4. Search for and assign a matching available bed
5. Track housekeeping tasks from dispatch through completion with turnaround time
6. View basic occupancy and throughput metrics
7. All interactions are role-controlled and audit-logged

### Production Readiness Definition of Done (Phases 1-7)

The system is production-ready when, in addition to the MVP:

1. FHIR R4 API is validated against official FHIR profiles
2. NHSN capacity reports can be generated and submitted automatically
3. SMART on FHIR authentication is tested against Epic and Oracle Health sandbox environments
4. HIPAA compliance checklist is complete (encryption at rest, encryption in transit, access controls, audit logs, BAA-ready infrastructure)
5. Disaster recovery tested: database backup/restore, Redis failover
6. Monitoring and alerting configured (application metrics, error rates, ADT processing lag)
