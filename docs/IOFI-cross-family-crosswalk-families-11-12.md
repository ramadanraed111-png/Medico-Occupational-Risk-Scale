# IOFI Cross-Family Crosswalk — Families 11 and 12
**Document ID:** IOFI-QA-XW-002  
**Version:** 0.1 — proposed, not approved  
**Prepared:** 2026-12-28  
**Baseline:** main at `9f4e3217bfe371dc6f01cdbd29e91b4f68a46b88`  
**Source:** `docs/IOFI-job-library-engineering-administration-task-profiles.md`, branch `feature/iofi-job-library-engineering-admin`, source blob `1fc9dbd63c9ecc5971b3d6ee55b816789fa576ed`.

> This is a source-ID crosswalk, not an approved role catalogue, exposure assessment, medical standard, legal opinion or database migration. Source IDs and task descriptions are preserved. Proposed canonical IDs must not be used as worker assignments until reviewed.

## 1. Reconciliation method

The complete source supplement was inspected, including all 15 Engineering positions, 18 Engineering tasks, 13 Administration positions and 15 Administration tasks, and the position-to-task candidate link tables. Canonical IDs below are deterministic proposals based on family-local numbering. They are not approvals that positions are equivalent across employers or sites.

Rules:
1. Preserve the source ID, source document, version and source blob.
2. Keep the position-to-task relation many-to-many.
3. Candidate position/task links are not actual worker assignments.
4. Do not merge task records solely because they share words such as inspection, review, travel, screen work or emergency.
5. Keep occupational health exposures, operational hazards, functional demands and emergency duties in separate domains.
6. Do not create exposure values, frequency, duration, weights, thresholds or fitness outcomes from this crosswalk.

## 2. Family 11 — Engineering & Technical Support

### 2.1 Position crosswalk

| Source ID | Source position | Proposed canonical ID | Mapping note |
|---|---|---|---|
| ENG-P01 | Process / Petroleum Engineer | IOFI-J-F11-001 | Retain; process design and unit support scope must be confirmed |
| ENG-P02 | Mechanical Engineer | IOFI-J-F11-002 | Retain; workshop/plant execution is not implied |
| ENG-P03 | Electrical Engineer | IOFI-J-F11-003 | Retain; switching/testing authority requires confirmation |
| ENG-P04 | Instrumentation & Control Engineer | IOFI-J-F11-004 | Retain; distinguish design, calibration and field execution |
| ENG-P05 | Civil / Structural Engineer | IOFI-J-F11-005 | Retain; height/site access is task-specific |
| ENG-P06 | Pipeline / Facilities Engineer | IOFI-J-F11-006 | Retain; route travel and pressure-test interfaces are conditional |
| ENG-P07 | Corrosion / Materials Engineer | IOFI-J-F11-007 | Retain; chemical handling is not implied by technical review |
| ENG-P08 | Inspection / Integrity Engineer | IOFI-J-F11-008 | Retain; distinguish report review from personal NDT or plant entry |
| ENG-P09 | Reliability / Maintenance Engineer | IOFI-J-F11-009 | Retain; equipment access and shift support need confirmation |
| ENG-P10 | Project / Package Engineer | IOFI-J-F11-010 | Retain; office/site/vendor split is assignment-specific |
| ENG-P11 | Commissioning / Start-up Engineer | IOFI-J-F11-011 | Retain; energisation and pressure-test roles need explicit authority |
| ENG-P12 | Process Safety / Technical Safety Engineer | IOFI-J-F11-012 | Retain; study facilitation differs from field response |
| ENG-P13 | Telecom / IT-OT / Automation Engineer | IOFI-J-F11-013 | Retain; office/server-room/control-room/field contexts differ |
| ENG-P14 | CAD / Design / BIM Engineer | IOFI-J-F11-014 | Retain; site verification is occasional unless assigned |
| ENG-P15 | Technical Services / Applications Specialist | IOFI-J-F11-015 | Retain; vendor travel and equipment demonstrations need confirmation |

### 2.2 Task crosswalk

| Source task ID | Proposed canonical task ID | Core task | Cross-family decision |
|---|---|---|---|
| ENG-T01 | IOFI-TA-F11-001 | Office/home engineering calculations, drawings, simulation and technical review | Keep distinct from generic office tasks; technical outputs and design-control context differ |
| ENG-T02 | IOFI-TA-F11-002 | Plant/wellsite/terminal/workshop/offshore walkdown | Candidate relationship to field inspection archetypes; no merge until access, process and role are compared |
| ENG-T03 | IOFI-TA-F11-003 | Process design, PFD/P&ID, simulation and operating-envelope review | Retain as engineering design task |
| ENG-T04 | IOFI-TA-F11-004 | MOC, technical query, deviation and design-change review | Retain; engineering governance task, not the physical work changed by MOC |
| ENG-T05 | IOFI-TA-F11-005 | Mechanical equipment inspection and maintenance engineering support | Candidate relationship to maintenance inspection; preserve engineering witness/review variant |
| ENG-T06 | IOFI-TA-F11-006 | Vibration analysis, alignment, thermography and condition monitoring | Retain; sensor process readings are not personal exposure measurements |
| ENG-T07 | IOFI-TA-F11-007 | Corrosion, coating, chemical-injection review and materials investigation | Candidate relationship to sampling/coating tasks; material and handling scope must be compared |
| ENG-T08 | IOFI-TA-F11-008 | Electrical survey, protection review, inspection and testing witness | Retain; separate authorised tester/switcher from design reviewer |
| ENG-T09 | IOFI-TA-F11-009 | Instrument calibration, loop checks, analyser and field-device verification | Candidate relationship to instrument maintenance; preserve engineer/technician role distinction |
| ENG-T10 | IOFI-TA-F11-010 | PLC/DCS/network/OT configuration and support | Retain; separate cyber/operational consequences from occupational exposure |
| ENG-T11 | IOFI-TA-F11-011 | Civil/structural inspection | Candidate relationship to construction inspection; distinguish engineer assessment from construction execution |
| ENG-T12 | IOFI-TA-F11-012 | Pipeline, right-of-way, well pad and remote facility inspection | Candidate relationship to field walkdown; route/remote context is a variant |
| ENG-T13 | IOFI-TA-F11-013 | Pre-commissioning, flushing, pressure/leak testing and handover | Retain; test medium/pressure are process parameters, not worker exposure limits |
| ENG-T14 | IOFI-TA-F11-014 | Start-up, shutdown and process troubleshooting support | Retain; actual shift/call-out and unit access must be evidenced |
| ENG-T15 | IOFI-TA-F11-015 | FAT/SAT, vendor workshop inspection and equipment demonstration | Retain; distinguish witness, hands-on test and vendor operation |
| ENG-T16 | IOFI-TA-F11-016 | HAZID/HAZOP/LOPA/SIL and barrier-review workshops | Retain; workshop participation is not exposure to the process hazard |
| ENG-T17 | IOFI-TA-F11-017 | Technical incident investigation and failure analysis | Retain; report review differs from incident-scene entry |
| ENG-T18 | IOFI-TA-F11-018 | Technical standards, model, drawing and engineering-record management | Retain; archive/manual handling only if actual |

### 2.3 Candidate position-to-task links

| Position | Source task IDs | Canonical task IDs |
|---|---|---|
| ENG-P01 | T01,T02,T03,T04,T14,T16,T17 | F11-001,F11-002,F11-003,F11-004,F11-014,F11-016,F11-017 |
| ENG-P02 | T01,T02,T04,T05,T06,T15,T17 | F11-001,F11-002,F11-004,F11-005,F11-006,F11-015,F11-017 |
| ENG-P03 | T01,T02,T04,T08,T13,T15,T17 | F11-001,F11-002,F11-004,F11-008,F11-013,F11-015,F11-017 |
| ENG-P04 | T01,T02,T04,T09,T10,T13,T15 | F11-001,F11-002,F11-004,F11-009,F11-010,F11-013,F11-015 |
| ENG-P05 | T01,T02,T04,T11,T17 | F11-001,F11-002,F11-004,F11-011,F11-017 |
| ENG-P06 | T01,T02,T04,T12,T13,T17 | F11-001,F11-002,F11-004,F11-012,F11-013,F11-017 |
| ENG-P07 | T01,T02,T04,T07,T05,T17 | F11-001,F11-002,F11-004,F11-007,F11-005,F11-017 |
| ENG-P08 | T01,T02,T04,T05,T07,T11,T15,T17 | F11-001,F11-002,F11-004,F11-005,F11-007,F11-011,F11-015,F11-017 |
| ENG-P09 | T01,T02,T04,T05,T06,T14,T17 | F11-001,F11-002,F11-004,F11-005,F11-006,F11-014,F11-017 |
| ENG-P10 | T01,T02,T04,T13,T15,T17,T18 | F11-001,F11-002,F11-004,F11-013,F11-015,F11-017,F11-018 |
| ENG-P11 | T02,T04,T05,T08,T09,T13,T14,T15 | F11-002,F11-004,F11-005,F11-008,F11-009,F11-013,F11-014,F11-015 |
| ENG-P12 | T01,T02,T03,T04,T13,T16,T17 | F11-001,F11-002,F11-003,F11-004,F11-013,F11-016,F11-017 |
| ENG-P13 | T01,T02,T04,T09,T10,T15,T18 | F11-001,F11-002,F11-004,F11-009,F11-010,F11-015,F11-018 |
| ENG-P14 | T01,T03,T04,T18; T02 only if site verification is assigned | F11-001,F11-003,F11-004,F11-018; F11-002 conditional |
| ENG-P15 | T01,T02,T03,T15,T17,T18 | F11-001,F11-002,F11-003,F11-015,F11-017,F11-018 |

All links above remain candidates from the source supplement, not confirmed assignments.

## 3. Family 12 — Administration & Management

### 3.1 Position crosswalk

| Source ID | Source position | Proposed canonical ID | Mapping note |
|---|---|---|---|
| ADM-P01 | Executive / Department Manager | IOFI-J-F12-001 | Retain; office, travel, site and incident duties vary |
| ADM-P02 | Administrative Assistant / Secretary | IOFI-J-F12-002 | Retain |
| ADM-P03 | Human Resources Specialist / Manager | IOFI-J-F12-003 | Retain; confidential case work and field visits are conditional |
| ADM-P04 | Finance / Accounting / Payroll Officer | IOFI-J-F12-004 | Retain; month-end peaks require actual work records |
| ADM-P05 | Procurement / Supply Chain / Expediting Officer | IOFI-J-F12-005 | Retain; office sourcing differs from port/warehouse visits |
| ADM-P06 | Contracts / Legal / Compliance Specialist | IOFI-J-F12-006 | Retain |
| ADM-P07 | Document Controller / Records Officer | IOFI-J-F12-007 | Retain; physical archive handling is conditional |
| ADM-P08 | Planning / Reporting / Business Analyst | IOFI-J-F12-008 | Retain |
| ADM-P09 | Corporate IT / Service Desk / Business Systems Officer | IOFI-J-F12-009 | Retain; separate desk support from server-room/site work |
| ADM-P10 | Reception / Customer Service / Corporate Communications | IOFI-J-F12-010 | Retain |
| ADM-P11 | Training / Learning & Development Coordinator | IOFI-J-F12-011 | Retain |
| ADM-P12 | Office / Facilities / General Services Coordinator | IOFI-J-F12-012 | Retain; coordination does not imply hands-on maintenance |
| ADM-P13 | Travel / Fleet / Visitor Logistics Coordinator | IOFI-J-F12-013 | Retain; booking-only work does not imply driving |

### 3.2 Task crosswalk

| Source task ID | Proposed canonical task ID | Core task | Cross-family decision |
|---|---|---|---|
| ADM-T01 | IOFI-TA-F12-001 | Routine computer, email, ERP, HRIS and business-system work | Retain as administration workflow; do not equate with CCTV or OT control-room work |
| ADM-T02 | IOFI-TA-F12-002 | Meetings, video conferences and workshops | Retain; meeting exposure and work product differ by role |
| ADM-T03 | IOFI-TA-F12-003 | Repetitive data entry, scanning and transaction processing | Candidate relationship to document control; preserve transaction-specific variant |
| ADM-T04 | IOFI-TA-F12-004 | Payroll, accounting close, reconciliation and financial reporting | Retain |
| ADM-T05 | IOFI-TA-F12-005 | Procurement, tender evaluation, purchase orders and expediting | Candidate relationship to logistics planning; no merge with dispatch or onboard cargo execution |
| ADM-T06 | IOFI-TA-F12-006 | Contract/legal/compliance review and case handling | Retain |
| ADM-T07 | IOFI-TA-F12-007 | Document control, archive retrieval and records retention | Candidate relationship to ENG-T18 and warehouse inventory records; distinguish controlled engineering documents from physical stock |
| ADM-T08 | IOFI-TA-F12-008 | Planning, scheduling, dashboard and KPI analysis | Retain |
| ADM-T09 | IOFI-TA-F12-009 | IT service desk, business applications and access administration | Candidate relationship to ENG-T10; retain corporate IT vs industrial OT variants |
| ADM-T10 | IOFI-TA-F12-010 | Reception, switchboard, visitors and public interface | Retain |
| ADM-T11 | IOFI-TA-F12-011 | Training design, classroom/virtual delivery and course administration | Candidate relationship to HSE training; retain subject/competence-specific variants |
| ADM-T12 | IOFI-TA-F12-012 | Facilities coordination, contractor meetings and building walkdowns | Candidate relationship to engineering walkdown; retain office-facility context |
| ADM-T13 | IOFI-TA-F12-013 | Business travel, site visits, visitor escort and travel coordination | Candidate relationship to LOG journey management; distinguish booking, escort, passenger and driver roles |
| ADM-T14 | IOFI-TA-F12-014 | Remote/hybrid work | Retain; WORM context is the actual remote work arrangement |
| ADM-T15 | IOFI-TA-F12-015 | Business continuity and emergency administration | Candidate relationship to incident coordination; distinguish administrative support from incident command/field response |

### 3.3 Candidate position-to-task links

| Position | Source task IDs | Canonical task IDs |
|---|---|---|
| ADM-P01 | T01,T02,T04,T05,T06,T08,T13,T15 | F12-001,F12-002,F12-004,F12-005,F12-006,F12-008,F12-013,F12-015 |
| ADM-P02 | T01,T02,T03,T07,T10,T11 | F12-001,F12-002,F12-003,F12-007,F12-010,F12-011 |
| ADM-P03 | T01,T02,T03,T04,T06,T10,T15 | F12-001,F12-002,F12-003,F12-004,F12-006,F12-010,F12-015 |
| ADM-P04 | T01,T02,T03,T04,T08 | F12-001,F12-002,F12-003,F12-004,F12-008 |
| ADM-P05 | T01,T02,T05,T06,T13 | F12-001,F12-002,F12-005,F12-006,F12-013 |
| ADM-P06 | T01,T02,T06,T07,T08 | F12-001,F12-002,F12-006,F12-007,F12-008 |
| ADM-P07 | T01,T03,T07,T08 | F12-001,F12-003,F12-007,F12-008 |
| ADM-P08 | T01,T02,T03,T04,T08,T15 | F12-001,F12-002,F12-003,F12-004,F12-008,F12-015 |
| ADM-P09 | T01,T02,T03,T09,T14,T15 | F12-001,F12-002,F12-003,F12-009,F12-014,F12-015 |
| ADM-P10 | T02,T03,T10,T11,T15 | F12-002,F12-003,F12-010,F12-011,F12-015 |
| ADM-P11 | T01,T02,T11,T13 | F12-001,F12-002,F12-011,F12-013 |
| ADM-P12 | T01,T02,T12,T15 | F12-001,F12-002,F12-012,F12-015 |
| ADM-P13 | T01,T02,T05,T10,T13,T15 | F12-001,F12-002,F12-005,F12-010,F12-013,F12-015 |

## 4. Cross-family duplicate-candidate register

| Candidate pair | Decision in this pass | Reason / evidence still required |
|---|---|---|
| ENG-T01 ↔ ADM-T01 | Do not merge | Both involve DSE, but engineering calculation/design output differs from general administrative transaction work |
| ENG-T18 ↔ ADM-T07 | Related, not equivalent | Engineering configuration/technical records differ from corporate records and archive operations |
| ENG-T10 ↔ ADM-T09 | Keep variants | Industrial OT/PLC/DCS change and corporate IT/service desk have different systems, access, operational consequence and task controls |
| ENG-T02 ↔ ADM-T12 | Related, not equivalent | Plant/process walkdown differs from office-building/facilities coordination walkdown |
| ENG-T16 ↔ ADM-T02 | Do not merge | HAZID/HAZOP/LOPA/SIL is a defined technical safety study; generic meetings are not equivalent |
| ENG-T17 ↔ ADM-T15 | Do not merge | Technical scene/failure investigation differs from business-continuity administration |
| ENG-T15 ↔ ADM-T11 | Do not merge | FAT/SAT equipment testing differs from classroom/virtual training |
| ADM-T05 ↔ LOG-T11 | Related, not equivalent | Procurement/expediting differs from journey dispatch; compare actual workflow before any variant link |
| ADM-T13 ↔ LOG-T01/T11 | Related, not equivalent | Travel booking/visitor escort is not driving or dispatching a journey |
| ADM-T12 ↔ WH/CON inspection tasks | Related, not equivalent | Facilities coordination does not imply physical inspection or materials handling |

## 5. Evidence and safety interpretation preserved

- No measured exposure data, actual task frequency/duration, site measurements, control-effectiveness evidence, or worker assignment records were supplied by this source.
- Screen time, meeting hours, overtime and call-outs must come from actual logs/rosters or documented observation.
- Engineering process readings (e.g., vibration condition, pressure, test medium) are not worker exposure measurements.
- A site walkdown creates only conditional exposure applicability; identify the actual unit, route, time, source and evidence.
- Office roles do not inherit process-unit hazards by employer affiliation.
- WORM must describe the actual building/site, access, transport, communications, medical capability and emergency arrangements.
- IHVI remains physician-restricted. The job catalogue contains no worker diagnosis or clinical note.
- Criticality of an engineering approval or business process is not a medical score and does not replace competence/independent verification.
- No weights, exposure limits, thresholds, fitness categories or automatic final decisions are introduced.

## 6. Validation queue

| Priority | Required action | Reviewer |
|---|---|---|
| P1 | Confirm all ENG/ADM position titles and actual authority against organisation charts and job descriptions | Engineering and HR data stewards |
| P1 | Confirm position-task links and essentiality; distinguish candidate from assigned | Job holders and line managers |
| P1 | Review OT vs IT, technical document control vs corporate records, and facilities walkdown variants | Engineering, IT/OT and facilities leads |
| P1 | Verify site attendance, travel, roster, overtime and call-out records | Operations, HR and travel coordinators |
| P2 | Confirm whether any role is formally assigned emergency or safety-critical duties | HSE, process safety and business continuity |
| P2 | Verify office/field exposures and controls with actual measurements/observations | Occupational hygienist and ergonomist |
| P2 | Approve task-specific medical-review triggers and confidentiality boundary | Occupational physician and privacy/security reviewer |
| P2 | Verify Egyptian statutory applicability for the actual employer and worker category | Egyptian legal adviser / competent authority |

## 7. Source and jurisdiction references

1. **IOGP–IPIECA Report 384, Health Risk Assessment and Management** — active industry guidance for integrating health risk assessment across oil and gas activities, including projects, midstream/downstream and office contexts: https://www.iogp.org/bookstore/product/health-risk-assessment-and-management/
2. **IOGP Health Risk Assessment and Management Framework announcement, 29 April 2026** — tools/templates covering chemical, physical, biological, ergonomic and psychological risks: https://www.iogp.org/blog/news/new-iogp-webpage-supports-effective-health-risk-management-across-the-industry/
3. **Egypt Labour Law No. 14 of 2025**, Official Gazette Issue 18 (supplement), 3 May 2025. The official-gazette text is the legal reference; the Ministry of Finance page lists the law as in force and explicitly notes that the Official Gazette is the sole legal reference: https://eta.gov.eg/sites/default/files/2026-03/law.no_.14.of_.2025.pdf and https://mof.gov.eg/ar/legislation/legislation-685d7737f83cdb000833356e
4. **Egypt Ministry of Labour legislation portal** lists Labour Law No. 14 of 2025: https://www.labour.gov.eg/en/laws-and-legislations

International and industry guidance is not automatically Egyptian law. No Egyptian legal duty, statutory exposure limit or medical criterion is assigned to a specific role by this crosswalk.

**Release status:** DRAFT — proposed crosswalk for Families 11 and 12. It completes source-ID extraction for those two families only. Families 01–08 remain outside this pass. Not approved for database import, field-wide use or fitness decisions.
