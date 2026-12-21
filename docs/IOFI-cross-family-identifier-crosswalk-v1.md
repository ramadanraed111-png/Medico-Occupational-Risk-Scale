# IOFI — Cross-Family Identifier Crosswalk (Pilot v1)
**Document ID:** IOFI-QA-XW-001  
**Version:** 0.1 — proposed, not approved  
**Prepared:** 2026-12-21  
**Status:** Draft for data-steward and family-SME review  
**Baseline:** current repository `main`; source supplements inspected on their respective feature branches. This document does not merge those branches or certify their contents.

> This is a source-ID crosswalk and de-duplication pilot. It is not a complete inventory of all 15 families, not an exposure assessment, not a medical standard, and not an instruction to import data. All canonical IDs below are proposed aliases. Preserve every source ID and source document version.

## 1. Scope and evidence inspected

| Source document | Source branch | Content SHA |
|---|---|---|
| `docs/IOFI-job-library-logistics-emergency.md` | `feature/iofi-job-library-families-01-06-09-10` | `5732fdb65a2f2d45b2913d6a0111d626889a58fa` |
| `docs/IOFI-job-library-marine-construction-task-profiles.md` | `feature/iofi-job-library-families-01-06-09-10` | `cfd150f4a32ea86a5a3d320a6d777a84baae3459` |
| `docs/IOFI-job-library-engineering-administration-task-profiles.md` | `feature/iofi-job-library-engineering-admin` | `fetched from source branch; verify SHA at reconciliation` |
| `docs/IOFI-job-library-warehousing-materials-handling.md` | `feature/iofi-warehouse-materials-library` | `a4d154d66f6b6c71073ff23f6882c9e475ae5e2a` |
| `docs/IOFI-cross-family-library-consistency-audit.md` | `feature/iofi-library-consistency-audit` | `235b3cdd53ab27df6bce1eb2c9537da9bb63a511` |

The default `main` README currently describes the POFRI application and does not establish that these IOFI supplements have been merged. The crosswalk therefore treats each source document as a separate, versioned draft.

## 2. Identifier rules for the pilot

1. A source identifier is immutable provenance, not a canonical key.
2. Canonical task archetypes use `IOFI-TA-<DOMAIN>-<NNN>`; canonical positions use `IOFI-J-<FAMILY>-<NNN>`.
3. A canonical archetype is reusable only when the essential activity, role, equipment/process interface, exposure pathway, competence and emergency duty are materially equivalent.
4. Where those features differ, create a family-specific variant linked by `derived_from_task_id`; do not force a false merge.
5. Job-to-task links remain many-to-many. A job title never confirms a worker assignment.
6. Task IDs such as `LOG-T01`, `SEC-T01`, `MAR-T01` and `WH-T01` are only unique when paired with their source document/family namespace. Never strip the prefix and retain only the numeric suffix.
7. No exposure, risk, fitness or criticality score is created by this crosswalk.

## 3. Source-position crosswalk

| Source position ID | Source role | Proposed canonical position | Decision |
|---|---|---|---|
| LOG-DRV-LV | Light Vehicle / Pickup Driver | IOFI-J-F09-001 | Retain as distinct light-vehicle driver role |
| LOG-DRV-BUS | Crew Bus / Personnel Transport Driver | IOFI-J-F09-002 | Retain; passenger duty differentiates role |
| LOG-DRV-HGV | Heavy Goods / Tanker Driver | IOFI-J-F09-003 | Retain; product transfer is conditional, not implied |
| LOG-FLT | Fleet / Journey Management Coordinator | IOFI-J-F09-004 | Retain as coordination role, not driver |
| LOG-RIG | Forklift / Industrial Truck Operator | IOFI-J-F09-005 | Candidate overlap with WH-006; reconcile equipment class and site assignment |
| LOG-LIFT | Mobile Crane / Lifting Equipment Operator | IOFI-J-F09-006 | Candidate overlap with MAR-CRANE / CON lifting roles; equipment-specific variants required |
| LOG-WH | Warehouse / Materials Controller | IOFI-J-F09-007 | Candidate overlap with WH-003; likely role alias only after scope comparison |
| LOG-LOAD | Loading / Unloading Operative | IOFI-J-F09-008 | Retain; distinguish manual handler, slinger and vehicle interface |
| LOG-DIS | Dispatch / Logistics Planner | IOFI-J-F09-009 | Candidate overlap with ADM procurement/logistics and MAR-COORD; preserve shore/port/vessel variants |
| LOG-MAR | Marine Logistics / Deck Cargo Coordinator | IOFI-J-F09-010 | Candidate overlap with MAR-COORD; distinguish shore coordinator from onboard deck cargo role |
| SEC-GUARD | Security Guard / Gate Officer | IOFI-J-F10-001 | Retain |
| SEC-PATROL | Mobile Security Patrol Officer | IOFI-J-F10-002 | Retain; driving assignment linked separately |
| SEC-CTRL | Security Control Room Operator | IOFI-J-F10-003 | Retain |
| SEC-SUP | Security Supervisor | IOFI-J-F10-004 | Retain |
| ER-FIRE | Industrial Firefighter | IOFI-J-F10-005 | Retain; response competence and medical review protocol separate |
| ER-RESC | Rescue Technician / Rescue Team Member | IOFI-J-F10-006 | Retain; rescue discipline-specific variants may be needed |
| ER-HAZMAT | HazMat / Spill Response Technician | IOFI-J-F10-007 | Retain; agent-specific task assignment |
| ER-MED | Emergency Medical Responder / First Aider | IOFI-J-F10-008 | Retain; scope of practice must be recorded |
| ER-COORD | Emergency Response Coordinator | IOFI-J-F10-009 | Retain; command/coordination is not field entry |
| ER-DRILL | Emergency Preparedness / Drill Coordinator | IOFI-J-F10-010 | Retain |
| MAR-MASTER | Vessel Master / Captain | IOFI-J-F13-001 | Retain |
| MAR-DECK-OFF | Deck Officer / Watchkeeper | IOFI-J-F13-002 | Retain |
| MAR-AB | Able Seafarer / Deckhand | IOFI-J-F13-003 | Retain |
| MAR-ENG | Marine Engineer | IOFI-J-F13-004 | Retain |
| MAR-ER-RATING | Engine Room Rating / Motorman | IOFI-J-F13-005 | Retain |
| MAR-CRANE | Offshore Crane Operator | IOFI-J-F13-006 | Candidate overlap with LOG-LIFT; marine motion/sea-state context remains a distinct variant |
| MAR-RIG | Rigger / Banksman / Deck Cargo Handler | IOFI-J-F13-007 | Candidate overlap with LOG-LOAD and WH-009; retain role-specific signal/lift variant |
| MAR-ROV | ROV Pilot / Subsea Technician | IOFI-J-F13-008 | Retain |
| MAR-HELIDECK | Helideck Operations Crew | IOFI-J-F13-009 | Retain |
| MAR-COORD | Marine Logistics Coordinator | IOFI-J-F13-010 | Candidate overlap with LOG-MAR and LOG-DIS; role/location must determine mapping |
| MAR-DIVE | Diving Supervisor / Commercial or Saturation Diver / Dive Technician | IOFI-J-F13-011 | Split into separate positions at implementation; combined source label is too broad |
| MAR-CATER | Offshore Catering / Steward | IOFI-J-F13-012 | Retain |
| CON-PM | Project / Construction Manager | IOFI-J-F14-001 | Retain; distinguish office and workfront attendance |
| CON-SUP | Construction Supervisor / Foreman | IOFI-J-F14-002 | Retain |
| CON-CIVIL | Civil Construction Worker | IOFI-J-F14-003 | Retain; trade variants as required |
| CON-EXCAV | Excavation / Earthworks Operator or Crew | IOFI-J-F14-004 | Split operator, banksman/spotter and ground worker |
| CON-REBAR | Rebar / Formwork Worker | IOFI-J-F14-005 | Retain |
| CON-STEEL | Steel Erector / Structural Fitter | IOFI-J-F14-006 | Retain |
| CON-WELD | Welder / Thermal Cutter | IOFI-J-F14-007 | Split process/material-specific variants where exposure differs |
| CON-SCAF | Scaffolder | IOFI-J-F14-008 | Retain; erection, inspection and dismantling tasks distinct |
| WH-001 | Warehouse / Stores Manager | IOFI-J-F15-001 | Retain |
| WH-002 | Warehouse Supervisor | IOFI-J-F15-002 | Retain |
| WH-003 | Storekeeper / Materials Controller | IOFI-J-F15-003 | Candidate alias of LOG-WH; compare authority and scope before merge |
| WH-004 | Receiving & Inspection Clerk | IOFI-J-F15-004 | Retain |
| WH-005 | Materials Handler / General Store Worker | IOFI-J-F15-005 | Retain |
| WH-006 | Forklift Operator | IOFI-J-F15-006 | Candidate overlap with LOG-RIG; retain site/equipment variant |
| WH-007 | Reach-Truck / Order-Picker Operator | IOFI-J-F15-007 | Retain as equipment-specific role |
| WH-008 | Crane / Hoist / Yard-Lifting Operator | IOFI-J-F15-008 | Candidate overlap with LOG-LIFT; distinguish hoist/yard equipment |
| WH-009 | Banksman / Slinger / Load Handler | IOFI-J-F15-009 | Candidate overlap with MAR-RIG and LOG-LOAD; split where role differs |
| WH-010 | Chemical Storekeeper | IOFI-J-F15-010 | Retain |
| WH-011 | Gas-Cylinder Store Attendant | IOFI-J-F15-011 | Retain |
| WH-012 | Yard / Laydown Area Coordinator | IOFI-J-F15-012 | Retain |
| WH-013 | Preservation / Packing Technician | IOFI-J-F15-013 | Retain |
| WH-014 | Inventory / Data-System Clerk | IOFI-J-F15-014 | Retain |
| WH-015 | Warehouse Equipment / Racking Inspector | IOFI-J-F15-015 | Retain |
| WH-016 | Waste & Returns Store Attendant | IOFI-J-F15-016 | Retain |

The Family 11–12 supplement uses `ENG-...` and `ADM-...` source identifiers. Its complete role table must be re-extracted during the next reconciliation pass before issuing canonical position numbers. Do not infer IDs from job titles or assign numbers from the truncated review excerpt.

## 4. Task archetype crosswalk — high-confidence semantic candidates

These are candidate equivalence groups, not approved merges. Source task IDs remain in the source register.

| Proposed archetype ID | Candidate source task IDs | Common core | Required family-specific variant attributes |
|---|---|---|---|
| IOFI-TA-DRIVE-001 | LOG-T01, LOG-T02, LOG-T03, SEC-T03 | Driving on public/site/remote routes | Vehicle class, passenger/cargo duty, product transfer, route, shift, trip and rest evidence |
| IOFI-TA-VEHICLE-INSPECT-001 | LOG-T04 | Pre/post-use vehicle inspection | Vehicle class, inspection location, engine state, products handled |
| IOFI-TA-LOAD-HANDLE-001 | LOG-T05, LOG-T08, LOG-T09, MAR-T03, WH-T01, WH-T05, WH-T09, CON lifting/handling tasks | Prepare, handle, secure or move a load | Manual vs mechanical handling, role, load type/mass, lift plan, suspended-load zone, deck/yard/warehouse |
| IOFI-TA-FORKLIFT-001 | LOG-T06, WH-T06 | Operate powered industrial truck | Truck type, fuel/power, cabin, ventilation, route, attachments, rack/yard context |
| IOFI-TA-CRANE-OP-001 | LOG-T07, MAR-T04, WH-T08 | Operate lifting machine | Crane/hoist type, land/marine dynamics, cab/remote mode, lift category and authorisation |
| IOFI-TA-JOURNEY-DISPATCH-001 | LOG-T11, SEC-T04 (partial only), ADM logistics coordination tasks (verify source ID) | Monitor/coordinate information and dispatch | Do not merge CCTV monitoring with journey dispatch; retain separate task variants |
| IOFI-TA-GATE-ACCESS-001 | SEC-T01 | Access control and visitor screening | Site security model, indoor/outdoor post, lone work and emergency role |
| IOFI-TA-FOOT-PATROL-001 | SEC-T02 | Foot patrol/perimeter inspection | Route, terrain, distance, night duty, weather and lone-worker controls |
| IOFI-TA-FIRE-RESPONSE-001 | SEC-T06, relevant MAR/CON emergency task variants only after exact ID review | Fire response by trained personnel | Fire type, agent, structure/process/vessel, SCBA, entry duration, command and rehabilitation |
| IOFI-TA-TOXIC-ATMOSPHERE-RESPONSE-001 | SEC-T07, SEC-T08 (partial), relevant process/site response tasks | Response to hazardous atmosphere | H2S vs other agent, entry vs standby, oxygen/flammability, rescue method, PPE and monitoring |
| IOFI-TA-SPILL-RESPONSE-001 | SEC-T09, WH-T18 | Spill containment/decontamination by assigned responders | Substance, quantity/state, indoor/outdoor, containment method, responder competence |
| IOFI-TA-MUSTER-EVAC-001 | SEC-T11, MAR-T11, WH-T24 | Muster/evacuation duties | Vessel abandon-ship vs installation/warehouse muster, role, route and equipment |
| IOFI-TA-EMERGENCY-DRILL-001 | SEC-T12, relevant MAR-T11 drill component | Controlled emergency exercise | Scenario, exertion, exposure controls, participant role and stop criteria |
| IOFI-TA-POST-INCIDENT-DECON-001 | SEC-T13, WH-T17 (partial) | Post-event handling/decontamination or contaminated returns | Distinguish personnel decontamination from waste segregation and returns handling |
| IOFI-TA-MARINE-WATCH-001 | MAR-T01 | Bridge/navigation watch | Vessel class, watch authority, roster, bridge environment |
| IOFI-TA-MOORING-001 | MAR-T02 | Mooring/unmooring/line handling | Vessel/jetty interface, line system, snap-back zone and sea state |
| IOFI-TA-ROV-OPS-001 | MAR-T06 | ROV control/launch/recovery | Control-room vs deck role, hydraulics, electrical work and shift |
| IOFI-TA-HELIDECK-001 | MAR-T07 | Helideck readiness/aircraft ground interface | Passenger handling, fire role, aircraft type and operator procedure |
| IOFI-TA-PERSONNEL-TRANSFER-001 | MAR-T08, MAR-T09 | Personnel transfer interface | Crew boat vs helicopter; passenger vs transfer crew; distinct hazard and emergency profiles |
| IOFI-TA-DIVING-001 | MAR-T10 | Diving/hyperbaric operation | Must split diver, supervisor, tender/technician and saturation support; specialist framework applies |
| IOFI-TA-ENGINE-ROOM-ROUND-001 | MAR-T05 | Engine-room rounds/machinery operation | Vessel/installation, machinery, watch, ventilation and chemical inventory |
| IOFI-TA-STORE-RECEIVE-001 | WH-T01, WH-T02 | Receipt, unloading and inspection | Receiving clerk vs unloading operative; package opening/sampling and quarantine |
| IOFI-TA-STORE-PUTAWAY-001 | WH-T04 | Put-away/stacking | Rack type, forklift/reach truck/manual placement, material and height |
| IOFI-TA-MANUAL-PICK-001 | WH-T05, WH-T15 (partial) | Manual pick/pack/dispatch handling | Cycle, load, reach, repetition, strapping/cutting tools |
| IOFI-TA-CHEMICAL-STORE-001 | WH-T10 | Chemical receipt/storage/issue | Chemical identity, SDS, compatibility, packaging, ventilation and quantities |
| IOFI-TA-CYLINDER-STORE-001 | WH-T11 | Gas-cylinder receipt/storage/issue | Gas identity, segregation, securing, ventilation and handling method |
| IOFI-TA-RACK-INSPECT-001 | WH-T13 | Rack/pallet/storage inspection | Access method, inspection competence and isolation of damaged bays |
| IOFI-TA-NORM-HANDLING-001 | WH-T21 | Controlled handling of NORM/radioactive items | Source/material identity, radiation protection programme, survey and authorisation |
| IOFI-TA-COLD-STORE-001 | WH-T22 | Work in refrigerated storage | Actual temperature, task duration, recovery, clothing and egress |
| IOFI-TA-AUTOMATED-STORE-001 | WH-T23 | Work around automated storage/robotics | System type, access, isolation, human-machine interface and maintenance role |

### Important non-merge decisions
- SEC-T04 CCTV/alarm monitoring is not equivalent to LOG-T11 journey dispatch. Both may involve screens and shift work, but their essential work products and emergency responsibilities differ.
- MAR-T08 crew-boat transfer and MAR-T09 helicopter passenger transit are related transfer contexts, not one task record.
- MAR-T10 diving is not a generic marine task and must not be merged with ordinary vessel deck work.
- WH-T10 chemical store and WH-T11 gas-cylinder store are separate because material identity, containment and emergency arrangements differ.
- WH-T18 spill response is not equivalent to ordinary chemical storage/issue (WH-T10).
- A welder, fire watch, inspector and supervisor are distinct roles even when linked to the same hot-work permit.

## 5. Task ID collision and alias controls

The following source-ID patterns collide if imported without family/source namespace:
- `LOG-T01` and `SEC-T01` are different tasks.
- `MAR-T01` and `LOG-T01` are different tasks.
- `WH-T01` and `LOG-T01` are different tasks.
- `ENG-T01` / `ADM-T01` and other family-local IDs must retain their source family/document namespace.
- `MAR-T11` is used for muster/drill-related scope in the marine supplement; do not merge it with `SEC-T11` or `SEC-T12` without reviewing task definitions.

Recommended source key: `source_document_id + source_task_id + source_version`. Recommended canonical key: immutable `canonical_task_id`. Store mapping in a separate alias table:
`iofi_task_alias(alias_id, source_document_id, source_task_id, source_version, canonical_task_id, mapping_status, rationale, reviewer, reviewed_at)`.

Allowed mapping statuses: `PROPOSED`, `APPROVED_EQUIVALENT`, `APPROVED_VARIANT`, `REJECTED_NOT_EQUIVALENT`, `SUPERSEDED`. No mapping is approved by this draft.

## 6. Priority validation queue

| Priority | Item | Why it matters | Required evidence / reviewer |
|---|---|---|---|
| P1 | Re-extract all ENG/ADM position and task IDs | Avoid inventing or truncating identifiers | Full source document; Engineering and Administration SMEs |
| P1 | Split combined positions MAR-DIVE and CON-EXCAV | Current source labels combine materially different roles | Actual job descriptions, competency matrix, marine/diving and construction SMEs |
| P1 | Resolve LOG-WH vs WH-003 and LOG-RIG vs WH-006 | Potential role alias or different authority/scope | Organisation chart, job descriptions, equipment authorisations |
| P1 | Resolve LOG-MAR vs MAR-COORD vs LOG-DIS | Shore-based coordination and onboard cargo execution differ | Port/vessel workflow and assignment records |
| P1 | Review all task archetype candidates | Similar labels may conceal different exposure/operational contexts | Work packs, direct observation, permits, equipment and site SME review |
| P1 | Add source aliases for Families 01–08 | Not included in this pilot extraction | Current source catalogue and family documents |
| P2 | Reconcile all shared lifting, height, confined-space, gas-test, hot-work and LOTO tasks | High risk of duplicate records and role confusion | Canonical task definitions and role-specific variants |
| P2 | Validate health-agent ontology separately from operational hazard ontology | Prevent mixing OERI evidence and TRA/Critical Gate | Occupational hygienist and process-safety review |
| P2 | Validate evidence provenance and exposure-limit jurisdiction fields | Prevent estimates being misrepresented as measurements or foreign guidance as Egyptian law | IH specialist and Egyptian legal reviewer |
| P2 | Confirm medical-review triggers and confidentiality boundary | Protect workers and prevent diagnosis-based scoring | Occupational physician and privacy/security reviewer |

## 7. Database staging contract — proposal only

Do not implement this in Supabase yet. A future staging export should contain:
- `source_document_id`, `source_version`, `source_position_id`, `source_task_id`;
- `canonical_position_id`, `canonical_task_id` (nullable until reviewed);
- `mapping_status`, `mapping_rationale`, `reviewer`, `reviewed_at`;
- `family_id`, `site_id`, `applicability_status`;
- distinct links to health hazards, operational hazards, evidence and controls.

Reject import if:
- source namespace is missing;
- a source ID is duplicated within the same source document/version;
- a canonical ID has conflicting definitions;
- a measurement lacks unit/method/date/source;
- missing data is encoded as zero;
- diagnosis or clinical notes appear in the operational catalogue;
- health exposure and operational event hazards are stored in the same domain field.

## 8. Next extraction pass

1. Extract the complete ENG/ADM job and task tables from the full source document and map every source ID.
2. Obtain and reconcile the source catalogues for Families 01–08.
3. Build the master alias register across all 15 families.
4. Run duplicate-candidate checks on exact definitions, task verbs, role and equipment—not title similarity alone.
5. Produce a reviewed CSV/JSON staging package only after SME sign-off; no production import.

**Release status: DRAFT — partial crosswalk for Families 09, 10, 13, 14 and 15; Families 11–12 pending complete ID extraction; Families 01–08 not yet reconciled. Not approved for field-wide use, database import or fitness decisions.**
