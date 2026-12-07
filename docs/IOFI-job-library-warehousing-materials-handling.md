# IOFI Job Library — Family 15: Warehousing & Materials Handling
**Status:** technical draft for field validation  
**Family ID:** IOFI-F15  
**Prepared:** 2026-12-07  
**Scope:** oil and gas warehouses, central stores, project laydown yards, chemical stores, cylinder compounds, spare-parts stores and site logistics interfaces. Applicability is assignment- and site-specific.

> This document is a task library, not an exposure assessment, medical standard or fitness decision. A job title does not prove that a worker performs every listed task. No exposure limit, score, weighting or automatic fitness outcome is established here.

## 1. Operating model and applicability

Record each worker's actual assignment, work location, shift pattern, equipment, materials and emergency role before selecting task records. Distinguish:
- enclosed warehouse from open laydown yard;
- ambient from refrigerated/cold storage;
- general goods from hazardous-chemical, flammable-liquid, gas-cylinder, radioactive-source or NORM-controlled stores;
- pedestrian picking from powered industrial truck operation;
- routine storage from abnormal receipt, damaged-package handling, spill response or emergency work.

A potential hazard is not a confirmed exposure. Confirm material identity from current inventory and Safety Data Sheet (SDS), task observation, process/area information and, where indicated, representative measurement. Record absent evidence as `NOT_AVAILABLE`; record required field verification as `FIELD_VERIFICATION_REQUIRED`.

## 2. Job catalogue

| Job ID | Job title | Typical scope (confirm locally) | Critical assignment caveat |
|---|---|---|---|
| WH-001 | Warehouse / Stores Manager | Warehouse organisation, staffing, inventory controls, contractor coordination | Usually supervisory; do not assume routine forklift or chemical handling |
| WH-002 | Warehouse Supervisor | Shift coordination, task allocation, inspections, dispatch oversight | Verify actual floor presence and emergency duties |
| WH-003 | Storekeeper / Materials Controller | Receipt, identification, location control, issue and records | Exposure depends on physical handling and store type |
| WH-004 | Receiving & Inspection Clerk | Delivery checks, quantity/condition verification, quarantine | Verify whether inspection includes opening packages or sampling |
| WH-005 | Materials Handler / General Store Worker | Picking, packing, staging, manual or aided handling | Actual load weights, frequency and aids required |
| WH-006 | Forklift Operator | Powered industrial truck operation and load movement | Equipment class, attachments, routes and authorisation required |
| WH-007 | Reach-Truck / Order-Picker Operator | High-rack retrieval and elevated order picking | Confirm machine design, fall protection and working height |
| WH-008 | Crane / Hoist / Yard-Lifting Operator | Operates designated lifting equipment in stores/yard | Only include if assigned and competent for that equipment |
| WH-009 | Banksman / Slinger / Load Handler | Directs vehicle or lifting movements; attaches and releases loads | Signal, line-of-fire and suspended-load tasks require specific assessment |
| WH-010 | Chemical Storekeeper | Receives, segregates, stores and issues chemicals | Chemical inventory, SDS, packaging and incompatibility map essential |
| WH-011 | Gas-Cylinder Store Attendant | Receives, segregates, secures and issues cylinders | Identify gas, pressure, condition, quantities and ventilation |
| WH-012 | Yard / Laydown Area Coordinator | Outdoor storage, preservation, traffic and material staging | Weather, terrain, mobile plant and remote location vary by site |
| WH-013 | Preservation / Packing Technician | Cleaning, corrosion protection, wrapping and packing equipment | Coatings, solvents, preservatives and methods must be identified |
| WH-014 | Inventory / Data-System Clerk | Barcode/RFID, ERP, cycle counts and documentation | Mostly screen-based unless floor duties are verified |
| WH-015 | Warehouse Equipment / Racking Inspector | Inspects racks, pallets, handling equipment and defects | Competence, inspection scope and access method must be documented |
| WH-016 | Waste & Returns Store Attendant | Segregates returned, damaged, obsolete and waste materials | Waste classification and contamination status must be confirmed |

## 3. Task register

The task IDs are stable library identifiers. Link a task to a worker only after confirming that it is part of their actual assignment.

| Task ID | Task | Typical setting / conditions | Potential health exposure and route (conditional) | Operational safety hazards (separate) |
|---|---|---|---|---|
| WH-T01 | Receive and unload deliveries | Dock, gate or laydown area; vehicle interface | Diesel exhaust where idling/poor dispersion; noise; weather exposure; dermal contact if leaking packages | Vehicle strike, reversing, falls from vehicle, dropped or shifting loads |
| WH-T02 | Verify, inspect and quarantine incoming materials | Receiving bay / inspection area | Contact with residues, dust or leaking contents only if package/material condition indicates | Unstable packages, sharp edges, unexpected contents, incompatible storage |
| WH-T03 | Identify, label and register materials | Desk or receiving floor | Usually low; dust/contact only where physical packages are handled | Misidentification leading to downstream incompatible storage or use |
| WH-T04 | Put away pallets and materials | Racking, shelving or yard | Diesel/LPG exhaust depending on truck and ventilation; noise; vibration; heat/cold | Falling objects, rack impact/collapse, truck-pedestrian collision, tip-over |
| WH-T05 | Manual picking, carrying and placing | Shelves, bins, stores | Ergonomic load: force, repetition, awkward posture, push/pull; dust depending on goods | Dropped loads, pinch/crush injuries, slips/trips |
| WH-T06 | Operate forklift / powered industrial truck | Indoor/outdoor routes and loading areas | Noise, whole-body vibration, exhaust where combustion equipment used indoors or poorly ventilated; heat | Collision, overturn, falling load, pedestrian strike, entrapment |
| WH-T07 | Operate reach truck / order picker | High-bay warehouse | Similar vehicle exposures; potential heat/noise; duration depends on actual operation | Fall from elevated platform, rack collision, falling objects, entrapment |
| WH-T08 | Use pallet truck, trolley or conveyor | Internal movement routes | Push/pull forces, repetition, noise near powered conveyors | Run-over/foot injury, pinch points, conveyor entanglement |
| WH-T09 | Sling, guide or move heavy/long materials | Yard, loading bay or lifting zone | Weather/heat, noise; task-specific dust or chemical contact | Suspended loads, struck-by, caught-between, dropped load, line-of-fire |
| WH-T10 | Store and issue chemicals | Designated chemical store | Inhalation, skin/eye contact or accidental ingestion depending on SDS and release; vapour/dust only where plausible | Fire, reaction from incompatibility, loss of containment, spill, container failure |
| WH-T11 | Store and issue compressed-gas cylinders | Secured, ventilated cylinder compound | Gas exposure only following leak; oxygen displacement/enrichment or toxic gas depending on cylinder contents | Cylinder fall/valve damage, projectile, fire, explosion, incompatible segregation |
| WH-T12 | Preserve, clean, coat or wrap equipment | Workshop or yard | Skin/eye contact and inhalation of identified solvents, oils, corrosion inhibitors, coatings or aerosols | Fire, pressure release from cleaning equipment, slips, machinery entanglement |
| WH-T13 | Inspect racks, pallets and storage systems | Aisles, elevated access only if designed | Usually no specific exposure; dust or outdoor weather may be relevant | Rack collapse, falling objects, falls from height, vehicle interface |
| WH-T14 | Conduct stock count / cycle count | Office and warehouse floor | Screen/visual strain; walking/standing; ergonomic handling if items moved | Vehicle-pedestrian interface, falls, access to unsafe storage |
| WH-T15 | Prepare, pack and dispatch orders | Packing bench, dock and staging zone | Repetition, posture, manual handling; adhesive/packaging dust where relevant | Cutting tools, strapping recoil, dropped loads, vehicle movement |
| WH-T16 | Handle damaged, leaking or unidentified packages | Quarantine zone under incident procedure | Unknown until identified; potential inhalation/dermal/eye exposure; do not open or sniff to identify | Fire, reaction, acute release, incompatible handling, uncontrolled spill |
| WH-T17 | Segregate returns, obsolete stock and waste | Returns / waste store | Contact with contaminated residues, dust, oils, chemicals or biological contamination if evidenced | Sharps, unstable waste, fire, incompatible waste, manual handling |
| WH-T18 | Respond to spill or loss of containment | Only trained and assigned response personnel | Agent-specific inhalation/skin/eye exposure; concentration and route unknown until assessed | Fire/explosion, reactive mixing, slip, confined/poorly ventilated atmosphere |
| WH-T19 | Perform routine equipment checks and minor maintenance | Vehicle, conveyor, racking or handling equipment | Noise, oils/grease/cleaners; vibration depending on tool | Unexpected movement, stored energy, electrical shock, crush/pinch |
| WH-T20 | Work in outdoor laydown yard | Open yard, variable weather and ground | Heat/cold, solar UV, windblown dust, noise; diesel exhaust depending on source | Uneven ground, mobile plant, falling/rolling materials, lightning/weather |
| WH-T21 | Handle NORM-contaminated or radioactive-source items | Only designated controlled area and authorised personnel | Ionising radiation or contamination only when material/source inventory and survey establish it | Source loss/damage, contamination spread, unauthorised access |
| WH-T22 | Handle refrigerated or temperature-controlled goods | Cold room / freezer if present | Cold stress; task duration and recovery conditions needed | Slips, entrapment, impaired dexterity, emergency egress failure |
| WH-T23 | Work with robotic or automated storage systems | Automated warehouse / conveyor zone | Noise and ergonomic exposure at human-machine interfaces; no assumed radiation/EMF hazard | Unexpected motion, crushing, trapping, access during operation |
| WH-T24 | Conduct emergency evacuation / muster | All store types | Smoke, heat, chemical release or weather exposure depending on event and assigned role | Delayed evacuation, blocked egress, vehicle conflict, unsafe rescue attempt |

## 4. Exposure evidence and measurement register

No measured values are supplied by this library. Select methods with an occupational hygienist based on agent, task, sampling objective and applicable jurisdiction.

| Exposure / factor | When to consider | Potential measurement / unit | Evidence needed |
|---|---|---|---|
| Noise | Powered trucks, conveyors, loading, impact tools | Personal/task noise dosimetry or sound level; dB(A), LAeq,T as appropriate | Representative task and shift, instrument/method, calibration, date |
| Whole-body vibration | Regular operation of mobile handling equipment | m/s² with stated frequency weighting and axis; method appropriate to seat/task | Vehicle type, seat, route, speed, surface, operating time |
| Heat stress | Outdoor yards, hot stores, high metabolic work | WBGT °C with workload, clothing and acclimatisation context | Representative location/time/season and task cycle |
| Cold exposure | Refrigerated stores or cold-weather yards | Air temperature °C, air speed and task duration; WBGT is not a cold index | Cold-room schedule, clothing, recovery and symptoms |
| Diesel exhaust | Combustion forklifts/vehicles, idling in enclosed or semi-enclosed areas | Task-specific marker(s), e.g. elemental carbon µg/m³ where justified; ventilation/CO may be contextual | Fuel type, engine condition, ventilation, traffic and sampling strategy |
| Chemical vapours / aerosols | Identified chemical handling, leaks, cleaning or preservation | Agent-specific ppm or mg/m³; method and averaging period stated | Current SDS, product identity, process, route and representative sampling |
| Dust / particulate | Bulk powders, dusty packaging, damaged goods, sweeping | Inhalable/respirable fraction mg/m³; agent-specific analysis if needed | Material composition, task observation, sampling fraction and method |
| Manual handling | Picking, lifting, carrying, pushing/pulling | Load kg; reach, lift height, frequency, distance, duration; ergonomic assessment method | Observed task cycle and variation, not job title alone |
| Ergonomic repetition | Packing, scanning, repetitive picking | Cycle time, repetitions, posture and recovery periods | Direct observation or validated task assessment |
| Lighting | Detailed picking, label reading, inspection | Illuminance lux at task plane | Measurement location, instrument and task requirement |
| Ionising radiation / NORM | Only where source/material inventory or survey identifies it | Dose mSv; dose rate µSv/h; contamination survey units/method as applicable | Source register, work permit, survey report, dosimetry and competent radiation protection input |
| Work organisation / fatigue | Shift work, overtime, night work, high dispatch peaks | Actual hours, overtime, shift sequence, breaks, call-outs | Rosters, time records and worker/task interview |

### Evidence status fields (required)

For each evidence record store:
- `evidence_status`: MEASURED / DOCUMENT_REVIEW / TASK_OBSERVED / WORKER_REPORTED / ESTIMATED / NOT_AVAILABLE.
- `measurement_value` and `unit`: nullable; never enter zero to mean missing.
- `sampling_start`, `sampling_end`, `recorded_at`, `season` and `shift`.
- `method_name`, `instrument_id`, `calibration_status`, `laboratory` and `report_reference`.
- `source_document`, `source_version`, `source_date`.
- `confidence_rationale`: narrative explaining representativeness, quality and limitations.
- `field_validation_required`: true/false with owner and due date.

Confidence is a statement about evidence quality, not a risk score. A source can be authoritative yet not representative of the worker's actual task.

## 5. Controls and verification

Apply the hierarchy of controls and record the control actually present, not merely the control recommended in a procedure.

| Task group | Controls to verify | Effectiveness evidence |
|---|---|---|
| Traffic / forklifts | Segregated pedestrian routes, barriers, one-way routes where suitable, marked crossings, speed management, visibility, reversing controls, authorised operators | Site traffic plan, observed compliance, incident/near-miss trends, vehicle inspection and authorisation records |
| Racking / stacking | Rated and identified capacity, suitable pallets, load distribution, upright protection, damage reporting, isolation of damaged bays, competent inspections | Rack register, inspection findings, repair closure, observed load configuration |
| Manual handling | Eliminate/reduce manual lifts, mechanical aids, adjustable pick heights, load weight information, task rotation only as supplementary control | Task observation, equipment availability/use, ergonomic reassessment |
| Chemicals | Current inventory/SDS, compatibility segregation, closed containers, suitable ventilation, secondary containment, controlled access, spill plan | Inventory reconciliation, inspection, ventilation verification, training and spill drill records |
| Gas cylinders | Correct identification, securing, valve protection, segregation by compatibility, ventilation, handling trolley, leak procedure | Cylinder register, inspection, segregation audit, leak response readiness |
| Noise / vibration | Lower-noise equipment, maintenance, route/seat improvements, exposure-time management where indicated | Representative measurements before/after and maintenance records |
| Outdoor heat/cold | Shade/shelter, drinking water, acclimatisation arrangements, work/rest planning based on conditions, cold recovery and clothing | Environmental records, task schedule, welfare checks |
| Preservation / cleaning | Substitution where feasible, closed application, local exhaust where needed, controlled decanting, suitable PPE based on SDS | Product substitution record, ventilation checks, observation and exposure reassessment |
| Robotics / conveyors | Fixed/interlocked guarding, safe access, isolation/LOTO, jam-clearing procedure and training | Guard/interlock tests, isolation audits, maintenance records |
| NORM / radioactive items | Inventory and authorisation, controlled area, time-distance-shielding, survey and dosimetry as applicable | Radiation protection survey, personal dosimetry, source inventory and competent review |

PPE does not replace feasible elimination, substitution or engineering controls. Do not mark a control effective solely because a procedure or PPE list exists.

## 6. Task demand profile

| Task family | Physical demands | Sensory / cognitive demands | Psychosocial / organisational demands | Emergency competence |
|---|---|---|---|---|
| Manual picking and packing | Variable lifting/carrying, standing, walking, reaching, grip and repetitive movement | Read labels, identify part numbers, count accurately, follow sequence | Pace/peak workload, accuracy pressure, shift work | Raise alarm, stop work, evacuate; no assumed spill response |
| Forklift / reach truck | Seated operation, repeated head/neck movement, mounting/dismounting; reach truck may require elevated observation | Visual scanning, depth/distance judgement, spatial awareness, attention and response | Traffic density, production pressure, lone/remote areas | Safe stop/park, alarm and evacuation; no firefighting/rescue unless separately assigned |
| Banksman / load handling | Walking, stable stance, possible manual handling of accessories | Continuous visual communication, standard signals/radio, hazard anticipation | Coordination with operator and lifting team; high consequence of communication failure | Stop-work authority, exclusion-zone discipline, emergency communication |
| Chemical / cylinder store | Standing/walking; handling only within defined safe systems | Read SDS/labels, compatibility recognition, gas identification and inventory accuracy | Strict procedural compliance; response to abnormal package condition | Alarm, isolate/withdraw, notify specialist response; do not approach unknown release |
| Yard coordinator | Walking over variable ground, outdoor exposure | Vehicle/material tracking, weather awareness, radio communication | Coordination across contractors and delivery peaks | Muster coordination only if formally assigned |
| Inventory clerk | Screen work, sitting/standing, occasional walking | Sustained attention, data accuracy, ERP/scanner use | Deadlines, interruptions, repetitive work | Account for records/personnel only if part of approved plan |
| Inspector / maintenance | Access to inspection points; occasional awkward posture or elevated access | Defect recognition, measurements, technical judgement | Independent stop/escalation decisions | Isolate area, report unsafe condition; no unauthorised repair |

These are task demands, not medical exclusion criteria. Compare an individual's functional capacity only with essential, evidenced task requirements and reasonable accommodations.

## 7. Medical-functional review triggers

Refer for occupational physician review when there is a specific, material question about safe performance or health protection, for example:
- recurrent or substantial manual handling where a functional limitation may affect safe task performance;
- regular mobile-equipment operation where vision, hearing, alertness, medication effects or episodic impairment may materially affect essential driving/operator duties;
- work in cold rooms or hot outdoor yards where an individual's health status may require task-specific controls;
- identified chemical exposure where a health surveillance programme is indicated by the agent, exposure assessment and applicable requirements;
- confirmed radiation/NORM assignment requiring radiation-protection medical arrangements under the applicable framework;
- emergency duties requiring a defined functional capability (e.g. wearing respiratory protective equipment or evacuation), only if the worker is actually assigned that duty;
- symptoms or incidents plausibly associated with work, requiring clinical evaluation.

Do not infer a contraindication from diagnosis alone. Consider stability, functional impact, treatment effects, exposure intensity and duration, task criticality, controls, emergency arrangements and reasonable adjustments. The treating/occupational physician retains clinical judgement. A library record must never automatically classify a worker as fit or unfit.

## 8. Operational critical-risk gate (separate from OERI)

Flag for task-level control verification and escalation when relevant:
- forklift/pedestrian interface with inadequate segregation;
- damaged or overloaded racking, unstable stacks or overhead storage;
- suspended loads or entry into a lifting exclusion zone;
- unidentified, leaking, incompatible or reactive chemical packages;
- damaged, unsecured or leaking gas cylinders;
- unplanned entry into a NORM/radiation-controlled area;
- conveyor/robot access without effective isolation and guarding;
- emergency response beyond the worker's training, authorisation or protective equipment.

This gate is not a numeric medical score and must not be offset by a low exposure value elsewhere.

## 9. Database-ready logical tables

Recommended relational structure; **not implemented in Supabase**.

| Table | Primary purpose | Key fields |
|---|---|---|
| `iofi_job_family` | Controlled family catalogue | family_id, name, version, status |
| `iofi_job` | Job definitions | job_id, family_id, title, scope, applicability_notes |
| `iofi_task` | Atomic task definitions | task_id, task_name, setting, conditions, criticality_basis |
| `iofi_job_task` | Many-to-many job/task mapping | job_id, task_id, applicability_status, validation_source |
| `iofi_worker_task_assignment` | Actual worker assignment history | worker_ref, task_id, site_ref, start_date, end_date, confirmed_by |
| `iofi_hazard` | Hazard ontology | hazard_id, hazard_type, agent, route, health_or_safety |
| `iofi_task_hazard` | Potential task/hazard relationship | task_id, hazard_id, applicability_condition, evidence_status |
| `iofi_exposure_evidence` | Measurements and other evidence | evidence_id, task_assignment_ref, value, unit, method, dates, source, confidence_rationale |
| `iofi_control` | Control register | control_id, hierarchy_level, description, owner |
| `iofi_task_control` | Control-task relationship | task_id, control_id, verification_status, evidence_ref |
| `iofi_task_demand` | Essential task demands | task_id, domain, demand, essentiality_basis |
| `iofi_emergency_role` | Emergency assignment | role_id, task_id, training, equipment, authorisation, review_date |
| `iofi_medical_review_trigger` | Referral rationale | task_id, trigger, required_specialty, confidentiality_class |
| `iofi_site_context` | Site and worksite modifiers | site_ref, ventilation, climate, access, evacuation, medical_response |

### Data integrity rules
1. A job-task mapping is a candidate relationship until validated by the supervisor/worker and site owner.
2. Missing measurements are NULL plus an explicit status; never encode missing as zero.
3. Store source, date, method, unit and task context for every measurement.
4. Keep health-exposure hazards separate from operational accident hazards.
5. Keep worker medical records outside operational warehouse tables; expose only necessary functional restrictions/controls to authorised roles.
6. Preserve version history and reviewer identity for changes to task definitions.
7. Do not implement weights, thresholds or automated fitness classifications in this library.

## 10. Field validation checklist

Before activating any task profile at a site, confirm:
- [ ] Site type, indoor/outdoor status, layout and traffic routes.
- [ ] Actual job titles and worker-task assignments.
- [ ] Equipment types, fuel, attachments, routes and operating hours.
- [ ] Inventory, SDS currency, chemical compatibility and cylinder gases.
- [ ] Racking design, rated capacity, inspection and damage history.
- [ ] Load weights, handling frequency, reach distances and mechanical aids.
- [ ] Ventilation, noise, heat/cold and relevant agent measurements.
- [ ] Shift pattern, overtime, breaks and peak workload.
- [ ] Control ownership and evidence of effectiveness.
- [ ] Emergency roles, training, equipment, evacuation and medical response.
- [ ] Medical-review triggers approved by occupational physician.
- [ ] Legal applicability checked against current Egyptian official texts and competent authority requirements.

## 11. Reference register

International technical guidance (not Egyptian law):
- OSHA, Warehousing overview and hazards/solutions: https://www.osha.gov/warehousing and https://www.osha.gov/warehousing/hazards-solutions
- OSHA, Powered Industrial Trucks — load handling: https://www.osha.gov/etools/powered-industrial-trucks/operating-forklift/load-handling
- OSHA, 29 CFR 1910.101 — compressed gases (US regulatory text; use as technical comparator only unless independently applicable): https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.101
- HSE, Warehousing: https://www.hse.gov.uk/logistics/warehousing.htm
- HSE, INDG412 — Warehousing and storage: Keep it safe: https://www.hse.gov.uk/pubns/indg412.pdf
- HSE, Workplace transport: https://www.hse.gov.uk/workplacetransport/about.htm

Egyptian legal register:
- Verify applicable provisions of Egyptian Labour Law No. 14 of 2025 and current official implementing decisions using the Official Gazette / competent Egyptian authorities before stating a legal duty, limit or surveillance requirement. This document does not substitute for that legal review. Do not import OSHA or HSE legal thresholds as Egyptian legal limits.

## 12. Review and release status

| Review domain | Required reviewer | Status |
|---|---|---|
| Warehouse operations and inventory | Warehouse manager / materials manager | Pending |
| Forklift, lifting and traffic | Competent plant/lifting/transport specialist | Pending |
| Chemical and cylinder stores | Industrial hygienist / chemical safety specialist | Pending |
| NORM/radiation items | Radiation protection specialist, if applicable | Conditional / pending |
| Occupational health and functional requirements | Occupational physician | Pending |
| Egyptian legal applicability | Egyptian legal/HSE compliance reviewer | Pending |
| Site evidence and measurements | Site HSE and industrial hygiene team | Pending |

**Release status: DRAFT — NOT FOR AUTOMATED FITNESS DECISIONS.**