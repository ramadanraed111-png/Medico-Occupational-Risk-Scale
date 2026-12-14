# IOFI — Cross-Family Job Library Consistency Audit
**Document ID:** IOFI-QA-LIB-001  
**Version:** 0.1 — proposed controlled standard  
**Prepared:** 2026-12-14  
**Status:** Draft for multidisciplinary review; not an approved operational taxonomy  
**Baseline:** repository `main` at `9f4e3217bfe371dc6f01cdbd29e91b4f68a46b88`. The detailed family supplements in PRs #49, #107 and #108 were inspected as separate, unmerged review artifacts.

> This document normalises the library design; it does not certify that every listed task exists at every site, validate exposure, define medical criteria, or authorise database import. It is a proposed controlled vocabulary and QA plan. No Supabase migration or application integration is included.

## 1. Audit result and repository state

### 1.1 Evidence inspected
- PR #49: parent IOFI architecture, family catalogue and detailed family 09–10 / 13–14 material. Its base SHA is older than current main; it must not be treated as a current merge-ready branch without reconciliation.
- PR #107: Family 11 Engineering & Technical Support and Family 12 Administration & Management. Base SHA at inspection: `9f4e3217bfe371dc6f01cdbd29e91b4f68a46b88`.
- PR #108: Family 15 Warehousing & Materials Handling. Same base SHA at inspection.
- Detailed supplements #107 and #108 are still open drafts; they are not yet part of main. PR #49 is also open and has an older base. Therefore the statement “all 15 families are present in main” is not established by this audit.

### 1.2 Controlled family register
| Family ID | Family name | Scope boundary / interface |
|---|---|---|
| IOFI-F01 | Drilling & Well Services | Drilling, well intervention, cementing, wireline, well testing and related service crews |
| IOFI-F02 | Production Operations | Well pads, gathering, separation, production facilities and routine operations |
| IOFI-F03 | Processing & Refinery | Gas processing, LNG, refining, petrochemical and process-unit operation |
| IOFI-F04 | Mechanical Maintenance | Static/rotating equipment, mechanical repair and maintenance execution |
| IOFI-F05 | Electrical Maintenance | Electrical inspection, isolation, testing and repair execution |
| IOFI-F06 | Instrumentation & Control Maintenance | Instrument, control-loop, analyser and automation maintenance |
| IOFI-F07 | HSE & Occupational Health | HSE practice, industrial hygiene, occupational health and surveillance coordination |
| IOFI-F08 | Laboratory & Quality Control | Sampling, preparation, laboratory analysis, QC and calibration |
| IOFI-F09 | Logistics & Transportation | Road transport, fleet, dispatch, cargo movement and transport coordination |
| IOFI-F10 | Security & Emergency Response | Security operations and formally assigned emergency response |
| IOFI-F11 | Engineering & Technical Support | Engineering design, technical authority, reliability, inspection and commissioning support |
| IOFI-F12 | Administration & Management | Corporate/site administration, HR, finance, procurement, legal, IT and management |
| IOFI-F13 | Marine & Offshore Operations | Vessels, marine transfer, offshore support, helideck and diving where present |
| IOFI-F14 | Construction & Projects | Civil, structural, E&I, mechanical construction, project installation and commissioning execution |
| IOFI-F15 | Warehousing & Materials Handling | Stores, warehouses, laydown yards, material handling and specialist stores |

Family IDs are stable identifiers, not risk rankings. A worker can have assignments across more than one family; do not force a single-family choice when the real work crosses boundaries.

## 2. Canonical record model

Use separate entities. Do not encode a job, task, hazard, evidence item and control as one wide repeated row.

| Entity | Proposed key | Required meaning |
|---|---|---|
| Job family | `family_id` | Controlled family and version |
| Position | `job_id` | Role/profile; not proof of task assignment |
| Task | `task_id` | Atomic work activity with a defined start/end or work product |
| Job-task link | `job_task_id` | Candidate/approved relationship between position and task |
| Worker-task assignment | `assignment_id` | Actual time-bounded assignment at a worksite |
| Worksite | `site_id` | Specific installation, vessel, yard, building or office |
| Hazard agent | `hazard_id` | Defined health hazard or agent in the hazard ontology |
| Task-hazard applicability | `task_hazard_id` | Conditional link; not a confirmed exposure measurement |
| Exposure evidence | `evidence_id` | One measurement, observation, document or reported item |
| Operational hazard | `op_hazard_id` | Accident/event hazard for TRA and Critical Safety Gate |
| Control | `control_id` | Specific control with owner and verification evidence |
| Task demand | `demand_id` | Essential physical/sensory/cognitive/psychosocial demand |
| Emergency assignment | `emergency_assignment_id` | Formal role, training, equipment and authorisation |
| Site context | `context_id` | Access, climate, remoteness, evacuation, care and communications |
| Medical review trigger | `review_trigger_id` | Task-specific reason for confidential physician review |
| Source record | `source_id` | Reference, issuer, edition, date, jurisdiction and claim supported |

### 2.1 Proposed ID conventions
These are new proposed identifiers; first check uniqueness against the existing catalogue before adoption.
- Family: `IOFI-F01` … `IOFI-F15`.
- Position: `IOFI-J-F09-001` (family-scoped, immutable).
- Task: `IOFI-T-F09-001` (family-scoped, immutable).
- Hazard: `IOFI-H-PHY-NOI`, `IOFI-H-CHE-H2S`, etc.; use a controlled agent ontology.
- Operational hazard: `IOFI-OH-TRAFFIC`, `IOFI-OH-SUSPENDED-LOAD`.
- Evidence: generated opaque ID; never derive from worker name or diagnosis.
- Version: semantic document/profile version plus effective-from date. Never recycle a retired ID.

Do not assume existing job IDs in the supplements follow one consistent convention. For example, Family 15 uses `WH-###`, while the Family 11–12 supplement uses role-oriented codes such as `ENG-...`. Preserve source IDs as aliases during migration and map them to a canonical ID only after collision and meaning checks.

## 3. Controlled vocabularies

### 3.1 Applicability
Use one value per relationship:
- `CANDIDATE` — suggested by a role description; not verified.
- `CONFIRMED_ASSIGNED` — task assignment confirmed for the worker and period.
- `SITE_NOT_APPLICABLE` — task/hazard explicitly absent at this site, with rationale.
- `NOT_ASSESSED` — no assessment yet.
- `SUSPENDED` — temporarily not performed.
- `RETIRED` — obsolete profile; preserve history.

Never infer `CONFIRMED_ASSIGNED` from job title, family membership, training record alone or generic procedure.

### 3.2 Evidence status
| Code | Meaning | Minimum provenance |
|---|---|---|
| `MEASURED` | Instrument/lab measurement | Value, unit, method, sampling dates, duration basis, instrument/lab and calibration |
| `DOCUMENT_REVIEW` | SDS, permit, roster, maintenance log, survey or other record | Document ID, issuer, revision/date, relevant section |
| `TASK_OBSERVED` | Direct observation | Observer, date/time, task and conditions observed |
| `WORKER_REPORTED` | Worker account | Interview date, task context and limitations |
| `ESTIMATED` | Explicit professional estimate | Estimator, method, assumptions and reason measurement unavailable |
| `NOT_AVAILABLE` | Evidence not held | Reason, owner and next action |
| `NOT_APPLICABLE` | Evidence not relevant to the confirmed task | Rationale and reviewer |

A numeric value is not automatically a measurement. A value transcribed from a generic table or old survey must retain its source and representativeness limitations.

### 3.3 Confidence and quality
Use a narrative evidence-quality assessment or a controlled qualitative label only after governance approval. Keep distinct:
- source authority;
- measurement/method quality;
- representativeness for this worker/task/site/shift;
- recency;
- completeness.

Confidence is not exposure severity, medical vulnerability, risk score or a substitute for uncertainty. Do not average these dimensions into one number.

### 3.4 Exposure dimensions
Store intensity/value/unit, route, frequency, duration and time basis as separate fields. For measured exposure preserve averaging period (e.g. TWA, STEL, ceiling/peak, task-based sample) and sampling strategy. Do not multiply severity × frequency × duration × probability as a default formula. Do not compare unlike units or agents without a validated method.

## 4. Health hazards and operational safety hazards — strict separation

### 4.1 Health-exposure ontology (OERI evidence)
Suggested top-level classes:
- Physical agents: noise, vibration, heat, cold, ionising/non-ionising radiation, lighting where health-relevant.
- Chemical agents: named substances/mixtures, fumes, dusts, vapours, gases and aerosols.
- Biological agents: bacteria, viruses, fungi, parasites and contaminated materials where evidenced.
- Ergonomic exposures: manual handling, force, repetition, posture, whole-body/hand-arm vibration.
- Psychosocial/work-organisation exposures: fatigue, shift/night work, workload, isolation, traumatic exposure and work stress, described without pathologising normal work demands.

Every agent needs an exposure route (inhalation, dermal, ingestion, injection, physical energy or work-organisation pathway as appropriate), source/task, conditions and evidence. Do not make a diagnosis the hazard ID.

### 4.2 Operational accident/event ontology (TRA / Critical Safety Gate)
Examples: vehicle collision, dropped/suspended load, fall from height, confined-space engulfment/asphyxiation, fire/explosion, electrical contact/arc, pressure release, rotating machinery entanglement, diving/barotrauma event controls, marine transfer/fall overboard, structural collapse, security threat and emergency-response capability failure.

Some agents can appear in both domains for different reasons. Example: H2S inhalation is an occupational health exposure record; uncontrolled release, ignition, oxygen-deficient entry or unsafe rescue are separate operational hazards. Link records with a common event/agent reference where useful, but never merge the evidence tables or units.

## 5. Cross-family overlap register

The following are likely interfaces requiring one canonical task definition with family-specific variants, rather than duplicate unlinked records. This is a review queue, not a declaration that duplicates already exist.

| Shared activity | Families to reconcile | Canonical treatment |
|---|---|---|
| Lifting / rigging / banksman | F01, F02, F04–06, F09, F10, F13–15 | Shared task archetype plus equipment/site-specific variant; separate assigned role and lift plan |
| Working at height / scaffolds | F01–06, F10, F13–15 | Shared task archetype; access system, rescue plan and work environment are attributes |
| Confined-space entry | F01–08, F10, F13–15 | One entry task model with distinct process, atmosphere, rescue and permit context |
| Gas testing / atmospheric monitoring | F01–03, F07–08, F10, F13–15 | Separate gas-tester task from person merely working in monitored area |
| Welding / hot work | F01, F04–06, F08, F13–14 | Distinguish welder, fire watch, inspector, supervisor and nearby worker |
| Chemical receipt / transfer / storage | F01–03, F07–09, F13–15 | Shared material-handling archetype; chemical identity/SDS and task determine applicability |
| Forklift / mobile equipment | F02, F09–10, F13–15 | Equipment-specific operator task; do not infer from warehouse/logistics title |
| Driving / journey management | F07, F09–10, F11–14 | Driver task distinct from passenger, dispatcher, journey approver or site visitor |
| Emergency response / firefighting | F07, F10, F13–15 and site roles across F01–06 | Formal role-based task with competence, equipment, medical review and site plan |
| Sampling / testing / inspection | F02–03, F07–08, F11, F13–15 | Distinguish sample collector, lab analyst, inspector and engineering witness |
| Isolation / LOTO / electrical testing | F01–06, F11, F13–15 | Distinguish authorised isolator, executor, verifier and affected worker |
| Shift work / fatigue | All families where roster/call-out exists | Record actual roster and hours as work-organisation evidence, not assumed hazard by family |

### 5.1 De-duplication rule
A shared task archetype may be reused only if the essential activity is genuinely equivalent. Create a variant when equipment, process, exposure pathway, competence, emergency response or work environment changes materially. Retain family-to-task many-to-many links. Do not delete historical source records; mark superseded and preserve a crosswalk.

## 6. Task profile minimum fields

Every approved task profile should contain:
1. Stable task ID, title, concise definition and task boundary.
2. Candidate job links and conditions for applicability.
3. Worksite type, indoor/outdoor, onshore/offshore, vessel/installation/yard/office, process state and shift context.
4. Equipment/materials and worker role in the task.
5. Potential health agents, exposure route and applicability condition.
6. Operational accident hazards in a separate section.
7. Evidence status, measurement value/unit/method/averaging period/sampling dates/source, or explicit missing-data state.
8. Frequency/duration only when observed or documented; identify basis and period.
9. Controls actually present, hierarchy level, owner, verification method/date and unresolved deficiencies.
10. Essential physical, sensory, cognitive and psychosocial demands.
11. Emergency duties only when formally assigned; training, authorisation and equipment.
12. Task criticality rationale (narrative, not arbitrary numeric score).
13. Physician-review trigger and rationale, without diagnostic penalty or disclosure to operational users.
14. WORM context: remoteness, transport, communications, evacuation, access to medical care, weather and response capability.
15. Source register, reviewer, version, effective date, review due date and change history.

## 7. Measurement and limit register rules

A measurement/limit record must identify:
- agent and fraction/speciation where relevant;
- value and unit;
- metric (TWA, STEL, ceiling, peak, dose, task sample, personal/environmental);
- method and sampling strategy;
- date, shift, task and representative conditions;
- instrument/laboratory and calibration/QA;
- source and edition;
- jurisdiction and legal status;
- limit type: `EGYPTIAN_LEGAL`, `COMPANY_STANDARD`, `INTERNATIONAL_GUIDANCE`, `OTHER_JURISDICTION`;
- effective dates and applicability conditions.

Never label OSHA/NIOSH/ACGIH/HSE/ILO/IMO/IOGP guidance as an Egyptian legal limit. Do not assume a foreign limit is legally applicable to an Egyptian workplace. If official Egyptian text or applicability is unresolved, record `LEGAL_REVIEW_REQUIRED`; do not populate a legal threshold by inference.

## 8. Controls and verification

For every control record:
- control type: elimination, substitution, engineering, administrative or PPE;
- whether existing, planned or recommended;
- owner and implementation date;
- task/site scope;
- verification evidence and date;
- observed performance/deficiency;
- effectiveness conclusion and reviewer rationale.

A procedure, toolbox talk, PPE issue record or permit alone does not prove control effectiveness. Prefer direct inspection, functional tests, maintenance records, representative exposure measurements and observed task compliance as appropriate. PPE does not replace feasible higher-order controls.

## 9. Privacy, medical review and decision boundaries

- IHVI remains in a restricted physician-controlled medical record, not in the general job library.
- The library stores a review trigger and required task context, not diagnoses or individual medical histories.
- HSE/operations receive only the functional restriction, accommodation or control information necessary for their role.
- JTCI compares demonstrated capacity with essential task demands; unrelated abilities cannot compensate for an unmet critical requirement.
- WORM describes site and operational context; remoteness or offshore location is not a personal medical penalty.
- Critical Safety Gate concerns uncontrolled operational hazards and response capability; it is not a medical score.
- Missing evidence produces pending/unknown status, never zero exposure or assumed fitness.
- The IODE layer requires authorised occupational-physician review; no automated final fit/unfit decision, permanent exclusion or weighted composite is defined here.

## 10. Proposed logical relational model (not a migration)

| Table | Key relationships / core fields |
|---|---|
| `iofi_family` | family_id, name, version, status |
| `iofi_position` | job_id, family_id, title, scope, version |
| `iofi_task` | task_id, definition, setting, boundary, version, status |
| `iofi_position_task` | job_id, task_id, applicability_status, validation_source |
| `iofi_worker_task_assignment` | assignment_id, worker_ref, task_id, site_id, valid_from/to, confirmed_by |
| `iofi_site` | site_id, site_type, location_class, version |
| `iofi_task_hazard` | task_hazard_id, task_id, hazard_id, applicability_status, route |
| `iofi_hazard` | hazard_id, domain=HEALTH, agent, route, ontology_version |
| `iofi_operational_hazard` | op_hazard_id, event_type, task_id, critical_gate_relevance |
| `iofi_evidence` | evidence_id, target_type/id, status, value, unit, method, dates, source_id, quality_rationale |
| `iofi_limit_reference` | agent, value, unit, limit_type, jurisdiction, source_id, edition, effective dates |
| `iofi_control` | control_id, hierarchy, description, owner |
| `iofi_task_control` | task_id, control_id, verification_status, evidence_id |
| `iofi_task_demand` | task_id, domain, demand, essentiality_basis |
| `iofi_emergency_assignment` | assignment_id, task_id, role, competence, equipment, authorisation |
| `iofi_site_context` | site_id, medical_access, evacuation, communications, transport, environmental context |
| `iofi_source` | source_id, publisher, title, edition, issue_date, jurisdiction, URL, accessed_at |
| `iofi_review_trigger` | task_id, trigger, specialty, rationale, confidentiality_class |
| `iofi_change_log` | entity_type/id, old_version, new_version, reviewer, reason, timestamp |

All names are proposed logical names. This model is not SQL, not approved physical schema and must not be executed against Supabase. Medical assessment tables and decision records require a separate privacy/RLS design.

## 11. Data quality and validation rules

| Rule ID | Validation | Failure disposition |
|---|---|---|
| QA-001 | Every task has one stable task ID and version | Reject publication |
| QA-002 | Every job-task link has applicability status and validation source | Keep candidate; do not assign to worker |
| QA-003 | Measurement value has unit, method, date and evidence source | Mark incomplete; exclude from quantitative interpretation |
| QA-004 | Missing value is NULL plus explicit status, never zero | Reject record |
| QA-005 | Health exposure and operational hazard use separate domain fields/tables | Reject mixed record |
| QA-006 | Frequency/duration has period and evidence basis | Retain as unknown if unsupported |
| QA-007 | Control effectiveness has verification evidence and reviewer | Mark unverified |
| QA-008 | Emergency role has training, authorisation and equipment evidence | Do not treat as assigned/competent |
| QA-009 | Medical trigger contains rationale but no diagnosis in operational catalogue | Restrict and return for privacy review |
| QA-010 | Legal limit cites official jurisdiction, text, edition and effective date | Mark LEGAL_REVIEW_REQUIRED |
| QA-011 | Shared task candidate checked against overlap register | Add crosswalk or document variant rationale |
| QA-012 | Every published profile has owner, review date and status | Keep draft |

## 12. Cross-family validation backlog

| Priority | Work item | Required reviewers | Output |
|---|---|---|---|
| P1 | Reconcile PR #49 stale base and file-path collisions with current main | Repository maintainer | Clean, current PR or split PRs |
| P1 | Confirm family 01–08 canonical IDs against source library and detailed files | Drilling, production, process, maintenance, HSE, lab SMEs | Master position/task crosswalk |
| P1 | Map all source position/task IDs in PR #49/#107/#108 to canonical IDs | Data steward + family owners | Alias/canonical mapping with collision report |
| P1 | Review shared lifting, height, confined-space, hot-work, gas-testing, driving and emergency task archetypes | Operations/HSE specialists | De-duplication register and variants |
| P1 | Validate health-vs-operational hazard separation | Industrial hygienist + process/operations safety | Approved hazard ontology |
| P1 | Approve evidence status, measurement provenance and legal-limit register | Industrial hygienist + legal reviewer | Controlled evidence dictionary |
| P2 | Review office/engineering task demands and work-organisation evidence | HR/facilities/occupational physician | Task-demand crosswalk |
| P2 | Validate marine/diving/helideck and NORM specialist conditions | Marine master, diving/radiation specialists | Conditional specialist annexes |
| P2 | Verify warehouse chemical/cylinder/racking/forklift applicability | Warehouse and materials specialists | Site validation checklist |
| P2 | Approve medical-review triggers and restricted-data boundary | Occupational physician + privacy/security | Physician review protocol |
| P3 | Build versioned master catalogue export and referential-integrity tests | Data steward/developer | CSV/JSON staging package; no production import |

## 13. Required field-validation package

For each selected pilot site, collect only the evidence relevant to its actual work:
- organisation chart and current job descriptions;
- worker-task assignment and contractor scope;
- work packs, permits, JSAs/TRA and operating procedures;
- equipment, chemical and material inventories; current SDS;
- representative exposure surveys and raw sampling reports;
- rosters, overtime, call-outs and travel/transfer records;
- control inspection, maintenance, calibration and training records;
- emergency plans, muster/evacuation arrangements and medical response capability;
- worker/supervisor interviews and structured task observations;
- applicable Egyptian official legal texts and company standards.

Record the date, site, shift, process state, sampling method and limitations. A site sample is not automatically representative of another site, season, task or contractor.

## 14. Release gates

Do not move the library into production use or database import until:
1. all 15 family IDs and source aliases are reconciled;
2. every task has a stable ID, clear boundary, applicability status and owner;
3. cross-family duplicate candidates are resolved;
4. health exposure and operational safety ontologies are approved;
5. evidence and measurement provenance rules pass validation tests;
6. occupational physicians approve medical-review triggers and privacy boundaries;
7. site SMEs validate actual assignments, controls and emergency duties;
8. Egyptian legal reviewers confirm any claimed statutory duty/limit from official texts;
9. a separate versioning, security, RLS, backup and rollback design is approved.

**Current release status: DRAFT — NOT VALIDATED FOR FIELD-WIDE USE, DATABASE IMPORT OR FITNESS DECISIONS.**
