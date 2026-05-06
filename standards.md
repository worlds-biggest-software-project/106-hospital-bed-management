# Standards & API Reference

> Project: Hospital Bed Management · Generated: 2026-05-06

## Industry Standards & Specifications

### HL7 Standards

**HL7 FHIR R4 / R5 — Location Resource**
- URL: https://www.hl7.org/fhir/location.html
- The `Location` resource models individual beds, rooms, wards, and facilities. The `operationalStatus` field tracks whether a bed is occupied, vacant, contaminated, housekeeping, or closed. The location hierarchy flows from facility → building → nursing unit → room → bed. FHIR R5 is the current published version; R6 is in ballot. Foundational standard for any bed-management system aiming for modern EHR interoperability.

**HL7 FHIR SANER — Situational Awareness for Novel Epidemic Response (v1.0.1)**
- URL: https://build.fhir.org/ig/HL7/fhir-saner/
- Implementation guide built on FHIR R4 that defines standardised, automated reporting of hospital bed capacity and occupancy to public health authorities. Uses `Location`, `Group`, and `MeasureReport` resources to count available and occupied beds by type (ICU, adult, pediatric). Directly maps to CDC/NHSN bed capacity definitions. Superseded for ongoing public health use by US SAFR (below), but remains the canonical technical reference for bed capacity measures.

**US Situational Awareness Framework for Reporting (US SAFR, v1.0.0 STU)**
- URL: https://build.fhir.org/ig/HL7/us-safr/ · GitHub: https://github.com/HL7/us-safr
- Published March 2026 (STU 1). Unified US-realm FHIR IG that replaces and generalises SANER and DEQM for ongoing hospital capacity and respiratory-disease reporting to CDC/NHSN. Defines standardised bed capacity metrics, profiles, and automated submission patterns. Directly relevant to any bed management system that must meet CMS/NHSN reporting mandates.

**HL7 v2.x — ADT Admit/Discharge/Transfer Messages**
- URL: https://www.medplum.com/docs/integration/hl7-interfacing/adt · Reference: https://www.interfaceware.com/hl7-adt
- HL7 v2 ADT messages (A01–A44) are the dominant trigger mechanism for bed status changes across legacy hospital systems. A01 (admit), A02 (transfer), A03 (discharge), A04 (register outpatient), A08 (update patient info), and A11/A12/A13 (cancel events) are the most operationally critical. HL7 v2 handles approximately 85% of live healthcare data exchange in production environments (versions 2.3–2.6 most prevalent). Any bed management system must consume and emit ADT events.

**ISO/HL7 10781 — EHR System Functional Model (EHR-S FM), AS.2.4 Manage Bed Assignment**
- URL: https://www.iso.org/standard/58102.html (ISO listing)
- The EHR-S Functional Model defines normative functional requirements for EHR systems. Section AS.2.4 specifies the capability to manage patient bed assignments within the broader patient administration context. Used by vendors to demonstrate standards-based compliance.

**ISO 13940:2015 — ContSys (System of Concepts to Support Continuity of Care)**
- URL: https://www.iso.org/standard/58102.html · Site: https://contsys.org/
- Defines a common conceptual framework for care processes, including care episodes, contacts, and actor roles. Provides the semantic foundation for inter-organisational patient flow coordination. Referenced by ISO/HL7 interoperability standards and useful for modelling the conceptual boundary between bed management and broader care coordination.

### IHE Integration Profiles

**IHE BED — Bed Management Profile (PCC Domain)**
- URL: https://wiki.ihe.net/index.php/Bed_Management
- IHE integration profile that augments the ITI Patient Administration Management (PAM) profile with bed-specific workflow transactions. Defines actors (Bed Manager, ADT/Patient Administration system, Housekeeping system), transactions, and message requirements for bed requests, assignments, confirmations, and status updates. Designed to improve coordination between the Emergency Department and inpatient systems. Key reference for any interoperable bed management implementation.

**IHE PAM — Patient Administration Management (ITI Domain)**
- URL: https://profiles.ihe.net/ITI/TF/Volume1/ch-14.html
- The foundational IHE profile for patient admission, discharge, transfer, and demographics management. Bed management (IHE BED) is built on top of PAM transactions. Defines HL7 v2 and FHIR transaction actors and message requirements used in multi-vendor deployments.

### CDC / CMS Regulatory Frameworks

**CDC/NHSN Hospital Bed Capacity Reporting — Mandatory Weekly Reporting (from Nov 2024)**
- URL: https://www.cdc.gov/nhsn/bed-capacity/index.html · Protocol: https://www.cdc.gov/nhsn/pdfs/pscmanual/HRD-Protocol-Final.pdf
- As of November 1, 2024, CMS requires all acute care and critical access hospitals to report weekly to NHSN: total inpatient and ICU beds, occupancy by bed type (adult/pediatric), and confirmed respiratory pathogen admissions (COVID-19, influenza, RSV). Reporting is accepted via NHSN web form, CSV upload, or FHIR API. This mandatory reporting framework defines the minimum data model any compliant bed management system must support.

**CMS Conditions of Participation (CoPs) — Electronic Patient Event Notifications**
- URL: https://www.cms.gov/priorities/burden-reduction/overview/interoperability/policies-regulations/cms-interoperability-patient-access-final-rule-cms-9115-f
- CMS CoP modifications require hospitals to send electronic patient event notifications (admit, discharge, transfer) to receiving facilities and community providers. Operationally, this mandates ADT-based or FHIR-based notification workflows as part of bed management and patient handoff processes.

**ONC 21st Century Cures Act — Information Blocking and FHIR API Mandate**
- URL: https://www.cms.gov/policies-and-technology-interoperability-and-burden-reduction
- Prohibits information blocking and mandates FHIR R4-based Patient Access APIs for CMS-regulated payers. Establishes the regulatory backdrop for open, standardised data exchange. Bed management systems deployed within payer-hospital ecosystems must ensure data flows comply with information-blocking provisions.

### Location & Asset Tracking Standards

**ISO/IEC 24730 — Real-Time Locating Systems (RTLS)**
- Reference: https://pmc.ncbi.nlm.nih.gov/articles/PMC3408320/
- Series of standards governing RTLS technology used to track assets (beds, equipment, patients, staff) in real time within hospital facilities. RTLS enables automatic bed-dirty/bed-clean detection via sensors, reducing manual housekeeping dispatch. Technology options covered include Wi-Fi, UWB, BLE, and RFID. Does not cover the full range of RTLS technologies in use; vendor implementations vary.

### Security & Compliance Standards

**SMART on FHIR — App Launch Framework (HL7 Implementation Guide)**
- URL: https://docs.smarthealthit.org/authorization/best-practices/ · Spec: https://build.fhir.org/security.html
- The standard authorisation layer for FHIR-based healthcare apps. Uses OAuth 2.0 for delegated authorisation combined with OpenID Connect for identity. Defines launch contexts (EHR launch, standalone launch), scopes, and token management patterns. Required for any FHIR app deployed within an Epic, Oracle Health, or other EHR-hosted environment. All bed management API access in modern EHR-integrated deployments uses SMART on FHIR.

**HIPAA Security Rule — Technical Safeguards for PHI**
- URL: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- Federal regulation mandating access control, audit controls, data integrity, authentication, and transmission security for systems that create, transmit, or store Protected Health Information (PHI). Bed occupancy and patient location data is PHI. All API transmissions must use TLS; access tokens must be short-lived; role-based access control is required.

**ISA/IEC 62443 — Security for Industrial Automation and Control Systems (applied to healthcare IoT)**
- URL: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
- Originally designed for industrial control systems; increasingly applied to hospital IoT and connected medical devices (including RTLS sensors and smart beds). IEC TR 60601-4-5 adapts this framework specifically for medical electrical equipment on hospital IT networks. Relevant for bed management systems that integrate IoT sensors for bed-status detection.

---

## Similar Products — Developer Documentation & APIs

### Epic on FHIR (Epic BedTracker / EHR Integration)
- **Description:** Epic's FHIR developer platform exposes Location, Encounter, and related resources for bed and patient management. Epic BedTracker functionality is accessible to SMART on FHIR apps through open.epic.com.
- **API Documentation:** https://fhir.epic.com/Documentation
- **Developer Sandbox:** https://open.epic.com/Home/InteroperabilityGuide
- **Specifications (resource list):** https://fhir.epic.com/Specifications
- **Standards:** FHIR R4, SMART on FHIR, OAuth 2.0
- **Authentication:** SMART on FHIR (OAuth 2.0, both EHR launch and backend services)
- **Notes:** Public sandbox available for development and testing. BedTracker-specific workflows are primarily surfaced through Location and Encounter resources; bed-board functionality is not fully exposed via public FHIR APIs and may require Epic-specific configurations.

### Oracle Health Millennium Platform (Cerner) FHIR APIs
- **Description:** Oracle Health exposes FHIR R4 APIs (branded "Ignite APIs") for the Millennium EHR platform, covering Location, Encounter, Patient, and ADT-related resources relevant to bed management.
- **API Documentation:** https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/r4_overview.html
- **Developer Portal (getting started):** https://www.oracle.com/health/developer/
- **SMART on FHIR App Guide:** https://docs.oracle.com/en/industries/health/millennium-platform-apis/build-smart-on-fhir-apps/
- **Standards:** FHIR R4, SMART on FHIR, HL7 v2 (via Cerner Open Interface), CDS Hooks
- **Authentication:** SMART on FHIR (OAuth 2.0); requires CernerCare account for sandbox access
- **Notes:** Also supports HL7 v2 ADT messaging via Cerner Open Interface (COI) for legacy integrations. Bed management is primarily accessed through Location resource queries.

### Google Cloud Healthcare API
- **Description:** Fully managed, HIPAA-compliant cloud API for storing and exchanging healthcare data in FHIR (R4/STU3/DSTU2), HL7v2, and DICOM formats. Bed occupancy data can be stored as FHIR Location resources and queried via REST or streamed to BigQuery for analytics.
- **API Documentation:** https://docs.cloud.google.com/healthcare-api/docs/concepts/fhir
- **REST Reference:** https://cloud.google.com/healthcare-api/docs/reference/rest
- **Getting Started:** https://docs.cloud.google.com/healthcare-api/docs/introduction
- **SDKs/Libraries:** Google Cloud client libraries available for Python, Java, Go, Node.js, and .NET
- **Standards:** FHIR R4, HL7v2, DICOM, OpenAPI, REST/JSON
- **Authentication:** OAuth 2.0 via Google Cloud IAM

### Microsoft Azure Health Data Services (FHIR Service)
- **Description:** Azure PaaS FHIR server (backed by open-source microsoft/fhir-server on GitHub) for storing and exchanging PHI. Supports FHIR R4 and R5. Suitable as the FHIR backend for a hospital bed management platform.
- **API Documentation:** https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/overview
- **REST API Reference:** https://learn.microsoft.com/en-us/rest/api/healthcareapis/
- **Open Source Server:** https://github.com/microsoft/fhir-server
- **SDKs:** Azure SDK available for Python, .NET, Java, JavaScript
- **Standards:** FHIR R4/R5, SMART on FHIR, OpenAPI
- **Authentication:** Azure Active Directory (OAuth 2.0 / OpenID Connect)

### Medplum (Open-Source FHIR Platform)
- **Description:** Open-source (Apache 2.0), FHIR-native healthcare platform for building compliant healthcare apps. Provides a FHIR R4 server, TypeScript/JavaScript SDK, React component library, workflow automation bots, and an admin console. Suitable as the open-source FHIR infrastructure layer for a hospital bed management project.
- **API Documentation:** https://www.medplum.com/docs/api/fhir
- **Getting Started / Docs:** https://www.medplum.com/docs
- **GitHub:** https://github.com/medplum/medplum
- **SDKs/Libraries:** TypeScript/JavaScript SDK (primary); REST API usable from any language
- **Standards:** FHIR R4, SMART on FHIR, OAuth 2.0
- **Authentication:** OAuth 2.0 / SMART on FHIR; supports both client credentials and user-facing flows

### Alcidion Miya Precision (FHIR Events Platform)
- **Description:** Commercial FHIR-events platform used in Australasia, UK, and North America for patient flow, capacity management, and bed management. Ingests ADT and other data, transforms to FHIR, and provides real-time capacity dashboards (Miya Access, Miya Central, Miya Command).
- **API Documentation:** Not publicly available; contact Alcidion via https://www.alcidion.com/platform/
- **Standards:** FHIR R4 (event-driven architecture), HL7 v2 ADT ingestion, OpenAPI (internal)
- **Authentication:** Not publicly documented
- **Notes:** Miya Precision exposes FHIR-compliant resources to partner applications, making it useful as an integration reference for what FHIR-native bed management looks like in production.

### Medplum ADT Integration (HL7 v2 Reference Implementation)
- **Description:** Medplum's open-source documentation provides detailed guidance on ingesting HL7 v2 ADT messages (A01, A02, A03, A04, A08, etc.) and mapping them to FHIR Encounter and Location resources — the core pattern for any bed management system integrating with legacy EHRs.
- **ADT Integration Guide:** https://www.medplum.com/docs/integration/hl7-interfacing/adt
- **GitHub:** https://github.com/medplum/medplum
- **Standards:** HL7 v2.x, FHIR R4
- **Authentication:** Per Medplum platform configuration

### NHSN FHIR Submission API (CDC)
- **Description:** CDC NHSN provides a FHIR-based API for submitting mandatory hospital bed capacity and respiratory disease data. Hospitals can submit weekly reports programmatically via FHIR rather than using the NHSN web form or CSV upload.
- **FHIR Implementation Guides:** https://www.cdc.gov/nhsn/fhirportal/dqm/implementation-guides.html
- **NHSN dQM Reporting IG:** https://build.fhir.org/ig/HL7/nhsn-dqm/
- **Standards:** FHIR R4, US SAFR IG, SANER IG
- **Authentication:** NHSN account credentials; API details available through NHSN enrollment

---

## Notes

**HL7 v2 remains dominant in practice.** Despite FHIR's growing adoption, the vast majority of live bed-status triggers in hospitals worldwide still flow as HL7 v2 ADT messages over MLLP connections. A production bed management system must support both ADT ingestion and FHIR R4 APIs.

**US SAFR supersedes SANER for ongoing reporting.** The SANER IG was developed for COVID-19 emergency reporting and remains technically sound, but the US SAFR IG (STU published March 2026) is the forward-looking standard for mandatory NHSN bed capacity reporting.

**No public APIs from major proprietary vendors.** TeleTracking, LeanTaaS iQueue, and Epic BedTracker do not publish public REST API documentation. Integration with these platforms requires enterprise agreements and access to vendor-gated developer portals. Open-source alternatives (Medplum + FHIR) represent the only publicly accessible API surface for bed management at this time.

**RTLS standards are fragmented.** ISO/IEC 24730 does not cover the full range of RTLS technologies in clinical use (BLE, UWB, Wi-Fi, active RFID). Vendor interoperability is limited; integrations with IoT-based bed sensors are typically proprietary.
