# IOFI – Task-Level Job Library Supplement
## Family 11: Engineering & Technical Support | Family 12: Administration & Management

**Document ID:** IOFI-JL-11-12-SUPP  
**Version:** 0.1 – working draft  
**Date:** 30 November 2026  
**Status:** Draft for engineering, occupational-hygiene, human-resources, operations, occupational-medicine and Egyptian legal review  
**Scope:** Onshore, offshore-support, processing, production, drilling-support, project and corporate-office functions in the petroleum and natural-gas sector.

> This document is a task-library specification, not a site exposure assessment, medical standard, legal opinion, risk score or fitness decision. Job titles do not prove task assignment or exposure. Confirm every task against the worker's actual role, work pack, site access, equipment, software, roster, work products and interview. A role may be office-based, field-based or mixed; do not infer the work mode from the department name.

---

# 1. IOFI evidence and decision safeguards

## 1.1 Independent indicators

- **OERI – Occupational Exposure Risk Index:** task-linked occupational health hazards, routes, measured or explicitly qualitative evidence, intensity, frequency, duration, controls and residual exposure.
- **IHVI – Individual Health Vulnerability Index:** confidential physician assessment of the relevance of a verified exposure or essential task to an individual's health and functional circumstances. A diagnosis is not a numeric penalty.
- **JTCI – Job & Task Compatibility Index:** comparison of demonstrated functional capacity with the essential physical, sensory, cognitive, psychological and emergency demands of the assigned task.
- **WORM – Worksite & Operational Risk Modifier:** actual context such as access, transport, work environment, remote support, medical capability, communications, evacuation and emergency response. WORM describes the worksite; it must not become a penalty attached to the worker.

The four indicators remain independent. The integrated decision engine may identify missing evidence, task-specific incompatibility, the need for controls or physician review, and a critical operational safety gate. It must not issue an automatic final fitness decision. Operational safety hazards remain in task risk assessment / Critical Safety Gate and are not converted into occupational-health exposure values or averaged with OERI.

## 1.2 Evidence states

| Field | Permitted state / meaning |
|---|---|
| Task applicability | Confirmed by observation / Confirmed by work record / Plausible but unverified / Not applicable with reason / Unknown |
| Evidence type | Personal measurement / Area measurement / Direct observation / Task or roster record / SDS or technical document / Worker or supervisor report / Other documented source |
| Measurement status | Measured / Qualitative estimate / Planned measurement / Not available / Not applicable |
| Frequency and duration | Actual value with unit and period, or Not supplied / Pending verification |
| Source confidence | Confidence that the cited source supports the general hazard relationship |
| Applicability confidence | Confidence that the task and hazard occur for this worker at this site |
| Measurement quality | Method, instrument, calibration, sampling strategy and representativeness; Unknown if not documented |
| Control status | Proposed / Implemented but not verified / Verified effective for stated conditions / Partly effective / Ineffective / Unknown |
| Review status | Draft / Field verification pending / Specialist review pending / Approved for controlled library use / Retired |

A source can support the plausibility of a hazard; it cannot establish an individual worker's exposure. A measurement from another site, building, unit or role must not be copied as the worker's result. Missing values remain missing and are never entered as zero. No generic exposure frequency, duration, intensity, limit, score, weight or decision cut-off is assigned here.

## 1.3 Minimum task record

Each task should carry: \`family_id\`; \`position_id\`; \`task_id\`; task definition; work mode; site/building/unit; process or system; equipment/software; task applicability state; hazard identifier; route; evidence type; measurement value/unit/averaging period/method/sampling duration; task and roster frequency/duration; measurement date; instrument and calibration; source/version; control hierarchy and verification; operational hazards; demands by domain; emergency role; criticality rationale; physician-review trigger; reviewer; review date; and record version.

---

# 2. Family 11 – Engineering & Technical Support

## 2.1 Position profiles

| Position ID | Position | Typical scope | Assignment confirmation |
|---|---|---|---|
| ENG-P01 | Process / Petroleum Engineer | Process calculations, operating-envelope review, process troubleshooting and technical support | Confirm process unit, office/field split, shift support and any control-room attendance |
| ENG-P02 | Mechanical Engineer | Static/rotating equipment design, inspection support, failure analysis and maintenance engineering | Confirm workshop, plant, lifting or equipment-opening duties |
| ENG-P03 | Electrical Engineer | Power distribution, motors, substations, protection and electrical design/testing support | Confirm voltage classes, energised/de-energised scope, switching authority and site access |
| ENG-P04 | Instrumentation & Control Engineer | Instrument, control-loop, analyser, PLC/DCS and automation engineering | Confirm calibration, panel, analyser-house, control-room and field work |
| ENG-P05 | Civil / Structural Engineer | Foundations, buildings, structures, access systems and structural integrity | Confirm inspection at height, temporary works and construction-site attendance |
| ENG-P06 | Pipeline / Facilities Engineer | Pipeline, flowline, terminal and facility design/integrity support | Confirm route visits, pigging/pressure-test interfaces and remote-site travel |
| ENG-P07 | Corrosion / Materials Engineer | Materials selection, corrosion control, coating and chemical-treatment technical support | Confirm chemical handling, sampling, coating inspection and field attendance |
| ENG-P08 | Inspection / Integrity Engineer | Inspection planning, NDT coordination, integrity assessment and defect disposition | Confirm whether the engineer personally enters plant, performs NDT or only reviews reports |
| ENG-P09 | Reliability / Maintenance Engineer | Reliability analysis, maintenance strategy, failure modes and equipment performance | Confirm access to operating equipment, workshops and maintenance execution |
| ENG-P10 | Project / Package Engineer | Technical scope, vendor interfaces, design reviews, site queries and package delivery | Confirm site presence, travel, contractor coordination and authority over work packs |
| ENG-P11 | Commissioning / Start-up Engineer | System completion, pre-commissioning, commissioning and start-up support | Confirm system boundaries, energisation, pressure testing, chemicals and shift/call-out pattern |
| ENG-P12 | Process Safety / Technical Safety Engineer | Process hazard studies, safety design, barrier assurance and technical risk review | Confirm site walkdowns, participation in operational reviews and decision authority |
| ENG-P13 | Telecom / IT-OT / Automation Engineer | Industrial networks, telecoms, control-system infrastructure and OT support | Distinguish office/server-room work from control-room, substation or field work |
| ENG-P14 | CAD / Design / BIM Engineer | Drawings, 3D models, calculations, design packages and revisions | Confirm workstation use, site verification and any model-room/plotter activities |
| ENG-P15 | Technical Services / Applications Specialist | Vendor technical support, software/model support, troubleshooting and user training | Confirm travel, customer/site visits, demonstrations and equipment handling |

## 2.2 Task-level profiles

| Task ID | Definition, location and conditions | Potential health exposures and routes | Operational safety hazards – separate from OERI | Evidence, units and missing data | Controls and verification evidence | Demands, emergency role, criticality and physician-review relevance |
|---|---|---|---|---|---|---|
| ENG-T01 | Engineering calculations, specifications, drawings, simulation, report writing and technical review at an office or home workstation | Prolonged static posture, repetitive keyboard/mouse use, visual demand, screen glare, sedentary work and work-organisation stress. Primarily ergonomic/psychosocial; indoor air or lighting issues only if identified | Office slips/trips, electrical leads, falling files/equipment, workstation electrical faults | DSE hours and task pattern from work records; workstation observation; lighting in lux if a lighting concern is reported; temperature °C, RH % and ventilation data if investigated. No personal exposure measurement supplied | Adjustable workstation, screen/keyboard/mouse positioning, task variation, movement opportunities, workload planning, equipment maintenance. Verify by workstation review and worker feedback | Fine motor input, sustained attention, calculation accuracy, visual review, prioritisation. Normally not an emergency-response role. Criticality depends on whether output is safety-critical design or routine support. Physician review only for a task-relevant functional issue or symptoms requiring assessment; no diagnosis-only exclusion |
| ENG-T02 | Plant, wellsite, terminal, workshop or offshore-installation walkdown to verify actual conditions, dimensions, access, equipment and interfaces | Noise, heat stress, solar/UV, cold, vibration, diesel exhaust, process chemicals, H₂S or other gases only where the unit inventory and monitoring support applicability. Routes may include inhalation, dermal contact, noise and heat | Moving equipment, vehicle interface, pressure release, falls, dropped objects, electrical hazards, restricted areas and SIMOPS | Personal/area noise dB(A); WBGT °C; agent-specific air sample ppm or mg/m³; route/visit duration; site access log; gas test records; weather data. No site values supplied | Pre-visit hazard briefing, access authorisation, escorted route where needed, safe distance, PPE selected from assessment, gas monitoring where required, stop-work authority. Verify through permit/access records, observations and monitoring | Walking on uneven surfaces, stairs, visual scanning, hearing alarms, communication, situational awareness. Emergency role normally muster/accountability unless separately assigned. Criticality is visit-dependent. Review if a verified exposure or functional concern affects safe access, mobility, hearing/vision or withdrawal |
| ENG-T03 | Process design, PFD/P&ID review, process simulation, relief/depressuring calculations and operating-envelope assessment | Mainly cognitive load, screen use and sedentary posture; field exposures only if the engineer attends the process unit | Design error or missed process hazard may contribute to downstream process events; this is an engineering/system risk, not a personal exposure | Design basis, calculation revision, P&ID revision, peer-review records, operating data and review duration. No exposure measurements inherently required for desk-only work | Independent verification, design review, document control, management-of-change workflow, process-safety review and traceable assumptions. Verify through signed review records and action closure | High sustained attention, numeracy, systems reasoning, uncertainty management and clear technical communication. High consequence where design controls hazardous process conditions; not automatically a worker-critical physical task. Physician review only if an individual functional issue demonstrably affects essential cognitive work, handled confidentially |
| ENG-T04 | Management of change (MOC), technical query, deviation, concession and design-change review; office and sometimes site verification | Screen/meeting exposure, prolonged sitting and psychosocial pressure from deadlines or conflicting priorities. Field exposure only during site verification | Unreviewed change can introduce process, electrical, mechanical or structural hazards; configuration error and incomplete handover | MOC records, change scope, review log, action close-out, site walkdown record and time allocation. No generic exposure value | Formal change screening, competent discipline review, independent check, updated drawings/procedures, training and pre-start-up review where applicable. Verify document revision and action closure | Analytical judgement, cross-discipline communication, challenge, prioritisation and decision traceability. High consequence for process integrity, but criticality attaches to the engineering control function, not a medical diagnosis. Review only where task-specific functional evidence warrants it |
| ENG-T05 | Mechanical equipment inspection, condition verification, equipment opening witness or maintenance engineering support in plant/workshop | Noise, heat, oil/grease mist, cleaning solvents, welding fumes or process residues only where actual task/material/source exists; skin and inhalation routes | Stored pressure/energy, rotating machinery, hot surfaces, dropped loads, pinch points and unexpected start-up | Noise dB(A), agent-specific ppm/mg/m³, WBGT °C, task/shift logs, SDS, equipment isolation and inspection records. No measurements supplied | Isolation/LOTO verification, remote inspection where practicable, ventilation, substitution/closed handling, suitable gloves and hygiene, controlled access. Verify permits, isolation certificates, sampling and field observation | Mobility, dexterity, close visual inspection, hearing/communication, safe positioning and hazard recognition. Emergency response only if assigned. Physician review if actual exposure, symptoms or function affects inspection access, PPE use or safe withdrawal |
| ENG-T06 | Vibration analysis, alignment checks, thermography or portable condition-monitoring using handheld instruments in field/workshop | Hand-arm vibration only if powered vibrating tools are used; noise, heat and awkward/static postures according to actual task; no vibration exposure inferred from merely reading a vibration sensor | Contact with moving machinery, electrical contact, hot surfaces, slips and unexpected equipment start-up | Tool-specific vibration m/s² and trigger time only for powered tools; noise dB(A); WBGT °C; task duration and equipment records. Sensor readings are process-condition data, not worker-exposure measurements | Prefer remote sensors and safe test points; isolation or guarded measurement procedure; tool maintenance; task rotation only where supported. Verify tool inventory, measurement method and safe-work records | Fine motor control, visual interpretation, sustained attention, balance/access where field work requires. Criticality depends on monitoring of safety-critical equipment. Physician review only where task demands and functional evidence justify |
| ENG-T07 | Corrosion inspection, coating assessment, chemical-injection technical review, sampling oversight or materials investigation | Chemical contact/inhalation from inhibitors, biocides, solvents, coatings or process fluids only where the engineer personally handles or enters the exposure zone; dermal/inhalation routes | Chemical splash, pressure release, line opening, falls, confined-space entry and incompatible chemical reaction | Current SDS, product/batch, sampling method, personal/area ppm or mg/m³ where indicated, skin-contact observation, task time, ventilation and work-pack records. No data supplied | Avoid direct handling where possible; closed sampling; isolation; engineering containment; SDS-based PPE; hygiene/decontamination; competent sampling. Verify chemical inventory, procedure, PPE inspection and exposure monitoring | Dexterity, visual inspection, chemical identification, communication and safe movement. Emergency role limited to assigned spill/evacuation function. Physician review if documented exposure, symptoms or task-specific PPE/function concern |
| ENG-T08 | Electrical system survey, protection review, inspection, testing or witness of electrical work | Usually no occupational exposure solely from reviewing drawings. Field tasks may involve noise, heat, outdoor weather and ergonomic postures. EMF is not assumed without a source-specific assessment | Electric shock, arc flash, stored energy, induced voltage, fire, unexpected energisation and falls | Voltage/system classification, task/permit record, switching/isolation record, arc-flash study as engineering information, noise dB(A) and WBGT °C only if relevant. No worker exposure measurement supplied | De-energise where practicable, lock/tag/verify absence of voltage, approach boundaries, rated instruments, competent authorisation, remote review and arc-rated PPE selected by risk assessment. Verify permits, test instrument status and competency | Visual discrimination, fine dexterity, attention to switching sequence, communication and emergency withdrawal. Safety-critical if authorised testing/switching is assigned. Physician review only for specific functional concerns affecting the assigned electrical task; medical status never substitutes for electrical competency |
| ENG-T09 | Instrument calibration, loop checks, analyser maintenance oversight and field-device verification | Solvents, calibration gases, process vapours, noise and heat only where the actual products/equipment and work location create exposure; dermal/inhalation routes | Process release, pressure, electrical energy, ignition source, work at height and confined-space hazards where applicable | SDS and gas-cylinder data; calibration-gas composition; agent-specific ppm/mg/m³ only if exposure sampling is justified; noise dB(A); task and access records. No measured values supplied | Closed calibration systems, suitable ventilation, gas-cylinder restraint, isolation, approved procedures and competency. Verify gas inventory, leak checks, instrument calibration and work permits | Fine hand control, visual reading, troubleshooting, hearing/communication and concentration. Criticality depends on whether the loop protects a safety-critical function. Review if functional findings affect safe access, fine control or emergency egress |
| ENG-T10 | Control-system, PLC/DCS, network or OT configuration/support from control room, server room or office | Screen exposure, sedentary posture, cognitive load, on-call fatigue and psychosocial demand. Room temperature/noise/air quality only if measured or reported | Cyber/OT configuration error can disrupt control or protection; electrical/server-room access hazards and accidental control action | On-call roster, screen-work pattern, incident/change logs, room environmental data if investigated. No personal exposure measurement supplied | Change control, backups, access control, peer review, test environment, rollback plan, workstation ergonomics and realistic on-call arrangements. Verify change logs and incident review | Sustained attention, systems reasoning, precision, communication and response under time pressure. Operational criticality may be high for privileged control-system changes. No diagnosis scoring; physician review only for evidenced functional concern affecting essential on-call or control duties |
| ENG-T11 | Structural/civil inspection of foundations, buildings, structures, supports, roads or elevated structures | Outdoor heat/UV, dust, noise, awkward postures; work at height may create physical strain but is a safety exposure only where relevant | Falls from height, falling objects, unstable structures, traffic, excavation and dropped tools | WBGT °C, noise dB(A), dust sampling mg/m³ only if a specific dust source exists; inspection location, height/access method and duration. No values supplied | Ground-based/remote inspection where possible, approved access platform, fall prevention, exclusion zones, structural access approval and weather check. Verify inspection plan, access equipment and field observation | Balance, mobility, visual acuity, spatial judgement, climbing only if genuinely essential, concentration and communication. Criticality depends on inspection scope and asset function. Review only if verified functional capacity affects the specific access method |
| ENG-T12 | Pipeline/right-of-way, well pad, remote facility or route inspection by vehicle or on foot | Heat/UV, dust, diesel exhaust, noise, vibration, cold, biological/vector contact where locally present; inhalation, dermal and ergonomic routes | Road collision, terrain/fall, remote isolation, pressure release, excavation, wildlife and severe weather | Vehicle/route logs, driving hours, noise dB(A), WBGT °C, dust/agent sampling where source exists, weather, distance and field duration. No site records supplied | Journey management, communication/check-in, route planning, vehicle maintenance, hydration/rest arrangements, remote work controls and site access protocol. Verify trip logs, vehicle inspection and check-in records | Walking endurance, balance, navigation, attention, driving if assigned, radio use and decision-making. Emergency role generally self-rescue/muster unless designated. Physician review if documented functional issue affects driving, remote access or safe egress |
| ENG-T13 | Pre-commissioning, flushing, pressure/leak testing, energisation readiness and system handover | Noise, heat, cleaning chemicals, nitrogen or other gases, process residues and welding/solvent exposures only where the work pack and monitoring confirm them | Pressure test failure, stored energy, oxygen-deficient atmosphere, electrical energisation, chemical release and simultaneous operations | Test medium and pressure are process data, not worker exposure limits; gas/O₂ monitoring where required; noise dB(A); WBGT °C; SDS; test pack, isolation and work duration. No field values supplied | Approved test pack, calibrated gauges, exclusion zone, staged pressurisation, isolation, ventilation, gas monitoring and controlled handover. Verify test records, calibration and permit closure | Attention to sequence, reading instruments, communication, situational awareness and safe withdrawal. Criticality high where the engineer authorises test/handover steps. Review only if functional concerns affect assigned task or exposure follow-up |
| ENG-T14 | Start-up, shutdown, performance test or process troubleshooting support; may involve shift work and repeated site attendance | Shift-related fatigue, noise, heat, process agents, gases or fumes only if actual unit access and exposure support them | Unstable process, pressure/temperature excursion, release, fire/explosion and unexpected equipment movement | Actual roster, night work/call-outs, unit logs, noise dB(A), WBGT °C, agent-specific monitoring and access duration. No measurements supplied | Approved operating envelope, start-up/shutdown procedure, competent control-room authority, permit/LOTO interface, rest planning and clear escalation. Verify shift records and operating logs | Sustained attention, rapid but controlled reasoning, communication, decision-making and situational awareness. Safety-critical when providing control/authorisation support. Physician review may be appropriate for documented fatigue/sleep or functional concerns affecting actual shift duty |
| ENG-T15 | Factory acceptance testing (FAT), site acceptance testing (SAT), vendor workshop inspection and equipment demonstration | Noise, heat, solvents, test gases, soldering fumes or manual handling only if the test facility and actual task involve them | Electrical test energy, pressure systems, moving test rigs, lifting and equipment failure | Test schedule, workshop noise dB(A), agent-specific sampling if relevant, SDS, load-handling records and duration. No values supplied | Vendor HSE review, guarded test areas, isolation, ventilation, lifting plan, test procedure and competent witness. Verify FAT/SAT records and site inspection | Technical concentration, visual inspection, communication, mobility in workshop and safe positioning. Criticality depends on acceptance authority and equipment function. Physician review only where actual functional issue is relevant |
| ENG-T16 | HAZID/HAZOP/LOPA/SIL or other process-safety workshop, barrier review and action tracking | Primarily cognitive and psychosocial load, prolonged sitting, screen use and meeting fatigue; no process exposure in a desk-only session | Failure to identify or close a hazard can contribute to future process events; workshop attendance itself is not an exposure to the process hazard | Study terms of reference, participant hours, action register, attendance and review records. No occupational exposure measurement inherent | Competent facilitator, multidisciplinary participation, adequate preparation, action ownership, independent review and fatigue-aware meeting design. Verify attendance and action close-out | High concentration, systems thinking, challenge, communication and decision documentation. High consequence as a safety-management activity, but no automatic medical classification. Physician review only for relevant functional concerns |
| ENG-T17 | Technical incident investigation, failure analysis, evidence collection and site follow-up | Stressful incident exposure, possible distress, fatigue, noise/heat/chemical exposure only if entering the incident scene; routes depend on scene and role | Unstable scene, residual energy, contaminated equipment, traffic, fire or structural hazards | Scene entry log, investigation hours, roster, agent-specific monitoring if scene entry, witness/interview records. No exposure assumed from report review alone | Scene release by incident command, evidence-handling procedure, psychological support access, workload management, independent technical review and no entry before hazard control. Verify access authorisation and investigation plan | Analytical reasoning, impartiality, interviewing, memory/attention, communication and emotional demands. Criticality is case-dependent. Physician review only if an incident-related health concern or functional issue requires confidential assessment |
| ENG-T18 | Technical standards, document review, model management, engineering data and records support | DSE/visual and sedentary exposure, repetitive input, workload and psychosocial demand; archive dust only if physical archive handling is confirmed | Manual handling of archive boxes, falling files, slips/trips, electrical leads and fire | DSE pattern, workstation review, archive handling weights kg if applicable, indoor environmental data only if investigated. No values supplied | Digital records, safe shelving, ergonomic equipment, access controls, task variation and document-version control. Verify workstation and storage inspections | Accuracy, sustained attention, information management, visual review and confidentiality. Usually not emergency-critical; document integrity may be safety-critical where controlled technical records are involved. Review only for specific task-related functional concern |

## 2.3 Engineering position-to-task links

| Position ID | Candidate task links – confirm actual assignment |
|---|---|
| ENG-P01 | ENG-T01, T02, T03, T04, T14, T16, T17 |
| ENG-P02 | ENG-T01, T02, T04, T05, T06, T15, T17 |
| ENG-P03 | ENG-T01, T02, T04, T08, T13, T15, T17 |
| ENG-P04 | ENG-T01, T02, T04, T09, T10, T13, T15 |
| ENG-P05 | ENG-T01, T02, T04, T11, T17 |
| ENG-P06 | ENG-T01, T02, T04, T12, T13, T17 |
| ENG-P07 | ENG-T01, T02, T04, T07, T05, T17 |
| ENG-P08 | ENG-T01, T02, T04, T05, T07, T11, T15, T17 |
| ENG-P09 | ENG-T01, T02, T04, T05, T06, T14, T17 |
| ENG-P10 | ENG-T01, T02, T04, T13, T15, T17, T18 |
| ENG-P11 | ENG-T02, T04, T05, T08, T09, T13, T14, T15 |
| ENG-P12 | ENG-T01, T02, T03, T04, T13, T16, T17 |
| ENG-P13 | ENG-T01, T02, T04, T09, T10, T15, T18 |
| ENG-P14 | ENG-T01, T03, T04, T18; ENG-T02 only for actual site verification |
| ENG-P15 | ENG-T01, T02, T03, T15, T17, T18 |

These links are candidates, not an assertion that each employee performs all linked tasks. Confirm assignment, frequency and essential status with the job holder and supervisor.

---

# 3. Family 12 – Administration & Management

## 3.1 Position profiles

| Position ID | Position | Typical scope | Assignment confirmation |
|---|---|---|---|
| ADM-P01 | Executive / Department Manager | Strategy, decisions, governance, meetings and oversight | Confirm office, travel, site visits, on-call and crisis-management duties |
| ADM-P02 | Administrative Assistant / Secretary | Scheduling, correspondence, meeting support and records | Confirm screen, phone, filing and visitor-facing workload |
| ADM-P03 | Human Resources Specialist / Manager | Recruitment, employee relations, payroll interface, benefits and confidential cases | Confirm field visits, case-management exposure and peak workloads |
| ADM-P04 | Finance / Accounting / Payroll Officer | Accounting, payment, reconciliation, payroll and reporting | Confirm month-end peaks, screen work and any cash-handling duties |
| ADM-P05 | Procurement / Supply Chain / Expediting Officer | Tendering, purchase orders, vendor coordination and expediting | Distinguish office sourcing from warehouse, port or vendor-site attendance |
| ADM-P06 | Contracts / Legal / Compliance Specialist | Contract review, claims, legal files, compliance and audit support | Confirm hearing/field attendance, deadlines and confidential case duties |
| ADM-P07 | Document Controller / Records Officer | Controlled documents, archive, correspondence and retention | Confirm physical archive handling, scanning and site-document control |
| ADM-P08 | Planning / Reporting / Business Analyst | Budgets, plans, dashboards, performance reports and analysis | Confirm screen hours, reporting deadlines and operational data access |
| ADM-P09 | Corporate IT / Service Desk / Business Systems Officer | User support, business applications, devices and access administration | Distinguish desk support from server-room, data-centre and site attendance |
| ADM-P10 | Reception / Customer Service / Corporate Communications | Visitors, calls, public interface, communication and events | Confirm visitor volumes, conflict exposure, event setup and lone-working periods |
| ADM-P11 | Training / Learning & Development Coordinator | Course design, scheduling, classroom delivery and training records | Confirm practical demonstrations, travel and equipment setup |
| ADM-P12 | Office / Facilities / General Services Coordinator | Building services, maintenance coordination, cleaning and contractor interface | Distinguish coordination from hands-on maintenance or chemical use |
| ADM-P13 | Travel / Fleet / Visitor Logistics Coordinator | Travel bookings, visitor arrangements, transport and journey support | Confirm whether the role only books travel or personally drives/escorts visitors |

## 3.2 Task-level profiles

| Task ID | Definition, location and conditions | Potential health exposures and routes | Operational safety hazards – separate from OERI | Evidence, units and missing data | Controls and verification evidence | Demands, emergency role, criticality and physician-review relevance |
|---|---|---|---|---|---|---|
| ADM-T01 | Routine computer, email, spreadsheet, ERP, HRIS or finance-system work at office or approved remote workstation | Static posture, repetitive keyboard/mouse use, visual demand, screen glare, sedentary work and work-organisation stress | Cables, workstation electrical faults, slips/trips, falling office equipment | Actual screen/task pattern, workstation observation, lighting lux if assessed, temperature °C/RH % and ventilation data only if investigated. No individual measurements supplied | Adjustable workstation, screen/keyboard placement, task variation, movement breaks, workload design and equipment maintenance. Verify through workstation review and worker feedback | Visual accuracy, sustained attention, fine motor input, prioritisation and confidentiality. Normally no emergency role. Physician review only if symptoms or a functional issue are relevant to the actual task; diagnosis is not scored |
| ADM-T02 | Meetings, video conferences, workshops and extended decision sessions | Prolonged sitting, visual/screen exposure, vocal demand, meeting fatigue and psychosocial load; no chemical/physical exposure assumed | Trip hazards from temporary cables, crowded room, electrical equipment and evacuation obstruction | Meeting duration/frequency, room capacity, DSE use, lighting/noise/temperature if a concern is reported. No measurements supplied | Agenda and duration planning, breaks, hybrid access, room layout, cable management and accessible evacuation routes. Verify room inspection and meeting practices | Listening, communication, concentration, turn-taking, decision-making and note-taking. Emergency role only if formally assigned. Medical review only for task-specific functional concerns |
| ADM-T03 | Repetitive data entry, scanning, indexing, invoice processing or high-volume transaction work | Repetition, static posture, visual demand, time pressure and monotony; ergonomic/psychosocial routes | Paper cuts, manual handling of boxes, slips/trips and electrical equipment | Transaction volume, keyboard/mouse pattern, task duration, error/rework records, workstation assessment; no generic exposure value | Workflow automation, batch design, adjustable equipment, task variation, adequate staffing and quality checks. Verify workload and ergonomic review | Fine motor control, visual accuracy, sustained attention and pace management. Usually not emergency-critical. Physician review if task-specific functional evidence warrants |
| ADM-T04 | Payroll, accounts closing, reconciliations, payment runs and financial reporting with periodic deadlines | Prolonged DSE, sitting, visual demand, cognitive load, extended hours or fatigue during closing periods if actual records show it | Electrical/office hazards, manual handling of records, slips/trips; fraud/cybersecurity are organisational risks, not worker health exposures | Actual work hours, overtime and closing calendar, DSE assessment, workload records. No measurements supplied | Adequate staffing, realistic deadlines, peer checks, access controls, ergonomic setup and recovery after peak periods. Verify overtime and workload records | High accuracy, numeracy, sustained attention, confidentiality and deadline management. Financial approval may be business-critical, not a physical safety-critical task. Physician review only where a documented functional issue affects essential duties |
| ADM-T05 | Procurement, tender evaluation, supplier communication, purchase orders and expediting | DSE, prolonged sitting, travel fatigue only if travel occurs, psychosocial demand from competing deadlines/vendor disputes | Site/warehouse/port hazards only during confirmed visits; office trip/electrical hazards otherwise | Procurement cycle records, travel logs, actual site visit duration, DSE and workload evidence. No exposure measurements supplied | Segregation of duties, transparent approvals, remote supplier meetings where appropriate, travel controls, site induction and escorted access. Verify travel and visit records | Analytical review, negotiation, communication, concentration, integrity and conflict management. Usually no emergency role. Medical review only if task-related functional issue is documented |
| ADM-T06 | Contract drafting/review, legal research, claims, compliance assessment and confidential case handling | Screen and visual exposure, sedentary work, high cognitive demand, emotionally difficult case material and deadline-related stress | Office hazards; field or hearing travel hazards only where assigned | DSE pattern, hearing/site attendance, workload and deadline records; no medical or exposure inference from case type | Case allocation, peer review, confidentiality, workload prioritisation, access to support and ergonomic workstation. Verify workload and process records | Complex reasoning, reading, judgement, sustained attention, communication and emotional regulation. High business/legal consequence but not automatically safety-critical. Physician review only if a specific functional concern affects essential work |
| ADM-T07 | Document control, scanning, archive retrieval, controlled distribution and records retention | DSE, repetitive input, visual demand, dust during physical archive handling only if confirmed; manual handling of boxes if actual | Falling files, unstable shelving, manual-handling injury, slips/trips, fire and restricted egress | Archive location, box mass kg, retrieval frequency, DSE pattern, dust assessment if justified, storage inspection. No values supplied | Digital archive, stable shelving, step-stools/access equipment, safe box weights, dust control and fire-safe storage. Verify shelving inspection and task observation | Fine motor input, visual matching, accuracy, walking/reaching and information governance. Emergency role normally evacuation/accountability only if assigned. Physician review if actual physical handling or functional demands warrant |
| ADM-T08 | Planning, scheduling, dashboard preparation, KPI analysis and management reporting | DSE, sedentary posture, visual demand, prolonged concentration, deadline and information-overload stress | Office hazards; operational risk from inaccurate reports is a system/process issue, not a personal exposure | Screen pattern, reporting cycle, hours/overtime, workload records and workstation assessment. No measurements supplied | Data validation, clear ownership, manageable reporting cadence, task variation and workstation design. Verify data quality and workload review | Numeracy, analytical reasoning, sustained attention, prioritisation and communication. Criticality depends on use in operational decisions; no medical scoring. Review only for documented task-relevant function |
| ADM-T09 | IT service desk, business application support, endpoint management and user access administration | DSE, repetitive input, prolonged sitting, cognitive demand and on-call fatigue only if rostered | Electrical/server-room access hazards; cyber incident or access-control failure is a business/operational hazard, not an occupational exposure | Ticket volume, screen pattern, on-call roster, room temperature/noise only if investigated, access/change logs. No exposure measurements supplied | Ticket triage, change approval, least privilege, backup, workstation ergonomics, realistic on-call and escalation. Verify logs, roster and equipment maintenance | Troubleshooting, sustained attention, communication, precision and response under time pressure. Criticality may be high for business continuity, but not a medical category. Physician review only if functional concerns affect actual on-call or response duties |
| ADM-T10 | Reception, switchboard, visitor registration, public/customer communication and event support | Prolonged standing or sitting, voice use, visual demand, psychosocial stress from difficult interactions; indoor air/noise only if identified | Aggressive visitor/public interaction, slips/trips, crowding, security incident and blocked egress | Visitor volume, standing/sitting duration, incident records, noise dB(A) if assessed, workstation layout and lone-working periods. No measurements supplied | Safe reception design, duress/escalation process, staffing, seating options, visitor management, breaks and clear emergency instructions. Verify incident and facilities records | Communication, attention, visual identification, conflict de-escalation and mobility. May have a defined alarm/visitor-accountability role. Physician review only where a documented functional issue affects assigned duties |
| ADM-T11 | Training design, classroom delivery, virtual instruction and course administration | DSE, voice demand, prolonged standing, visual demand and travel fatigue where travel occurs | Room evacuation, cables/projectors, equipment setup and practical demonstration hazards only if present | Session duration, room inspection, DSE/voice pattern, travel logs, equipment inventory. No exposure measurements supplied | Accessible rooms, safe equipment setup, breaks, teaching rotation, remote delivery where suitable and practical-session risk assessment. Verify training-room checks | Communication, memory, attention, demonstration ability, standing/mobility if essential and group management. Emergency role only if designated. Physician review only for task-specific functional concern |
| ADM-T12 | Office facilities coordination, building walkdowns, contractor meetings and service-quality inspection | Cleaning-product exposure only if personally handling or entering an active cleaning task; noise, heat, dust or poor indoor air only if measured/reported. Desk-based coordination has no assumed chemical exposure | Electrical, work-at-height, contractor maintenance, fire systems, slips/trips and plant-room access hazards during actual walkdowns | Contractor work orders, site access, SDS if products are handled, noise dB(A), indoor air/ventilation data if investigated, temperature °C/RH % and task duration. No data supplied | Contractor control, permit/access requirements, remote monitoring, safe walkdown routes, ventilation maintenance and no untrained hands-on work. Verify work orders, contractor induction and inspection records | Walking, visual inspection, communication, prioritisation and hazard recognition. Emergency role depends on facilities assignment. Physician review only if actual task demands or verified exposures create a relevant concern |
| ADM-T13 | Business travel, site visits, visitor escort and travel/transport coordination; booking-only work is distinct from personally travelling or driving | Travel fatigue, prolonged sitting, motion discomfort, heat/UV and dust during field visits; vehicle exhaust only where source and exposure support it | Road collision, remote-site isolation, slips/falls, process/plant hazards and unsafe access during actual site visits | Travel itinerary, journey hours, driving hours if self-driving, site attendance, route and rest records, field exposure measurements only for actual site tasks. No personal data supplied | Journey management, approved transport, rest and check-in arrangements, site induction, escort and access authorisation. Verify travel and visitor logs | Attention, navigation, communication, mobility and ability to follow site instructions. Emergency role normally follow site muster unless formally assigned. Physician review if a documented functional concern affects driving, travel or field access |
| ADM-T14 | Remote/hybrid work from home or approved remote office; may include after-hours communication | DSE, unsuitable furniture, prolonged sitting, visual demand, isolation, blurred work/rest boundaries and psychosocial workload | Home electrical/fire/trip hazards are contextual and require proportionate assessment; no workplace plant hazards assumed | Work pattern, workstation self-assessment, hours/availability expectations, connectivity and incident report where relevant. No measurements supplied | Equipment support, clear working hours, ergonomic guidance, task planning, breaks, manager contact and secure information handling. Verify equipment provision and work-pattern review | Self-management, concentration, communication, digital skills and boundary management. Emergency response normally local/home emergency procedures, not company site response. Physician review only for a specific functional concern relevant to the agreed work arrangement |
| ADM-T15 | Business continuity, emergency administration, staff accounting, travel/communications support during a major incident | Stress, extended hours, sleep disruption and emotionally demanding communications; physical exposure only if deployed to an incident site | Incorrect information, communication breakdown, access-control failure and travel into an unsafe incident area | Incident roster, activation logs, duty hours, call-out duration, role description and after-action review. No exposure measurement unless site deployment occurs | Defined incident-management role, shift relief, verified information channels, escalation, remote working where possible and post-incident support. Verify activation and handover logs | Rapid information processing, communication, prioritisation, accuracy and sustained attention. May be business-critical during an incident; not automatically a field responder. Physician review if incident-related symptoms or functional concerns warrant confidential assessment |

## 3.3 Administration position-to-task links

| Position ID | Candidate task links – confirm actual assignment |
|---|---|
| ADM-P01 | ADM-T01, T02, T04, T05, T06, T08, T13, T15 |
| ADM-P02 | ADM-T01, T02, T03, T07, T10, T11 |
| ADM-P03 | ADM-T01, T02, T03, T04, T06, T10, T15 |
| ADM-P04 | ADM-T01, T02, T03, T04, T08 |
| ADM-P05 | ADM-T01, T02, T05, T06, T13 |
| ADM-P06 | ADM-T01, T02, T06, T07, T08 |
| ADM-P07 | ADM-T01, T03, T07, T08 |
| ADM-P08 | ADM-T01, T02, T03, T04, T08, T15 |
| ADM-P09 | ADM-T01, T02, T03, T09, T14, T15 |
| ADM-P10 | ADM-T02, T03, T10, T11, T15 |
| ADM-P11 | ADM-T01, T02, T11, T13 |
| ADM-P12 | ADM-T01, T02, T12, T15 |
| ADM-P13 | ADM-T01, T02, T05, T10, T13, T15 |

---

# 4. Shared evidence and measurement dictionary

The units below are data-capture examples, not exposure limits or acceptance criteria. Select a method appropriate to the task, agent, jurisdiction and sampling strategy with a competent occupational hygienist or ergonomist.

| Evidence family | Candidate data / unit | Required context and quality fields |
|---|---|---|
| Noise | dB(A), LAeq,T or applicable personal exposure descriptor | Personal versus area sample, task and shift duration, instrument class, calibration before/after, location and source |
| Lighting | lux | Measurement plane, task, daylight/artificial lighting, glare/reflection, instrument and calibration |
| Thermal comfort | °C and relative humidity % | Location, season, occupancy, air movement, clothing and measurement time; comfort data is not WBGT exposure assessment |
| Heat stress during field work | WBGT °C | Indoor/outdoor setting, radiant heat, workload, clothing/PPE, acclimatisation context and work/rest pattern |
| Indoor air / ventilation investigation | Agent-specific units; CO₂ ppm may be used as a ventilation-context indicator, not as a universal health limit | Sampling purpose, occupancy, outdoor reference, ventilation mode, instrument and interpretation method |
| Ergonomic assessment | Task observation, posture, reach, repetition, force, duration and workstation dimensions | Actual worker-task observation, equipment adjustability, work pattern and method; no single observation proves disease |
| Screen-based work | Actual hours, task pattern, breaks/activity changes and workstation assessment | Work records and worker report; screen hours are not a chemical dose or diagnostic score |
| Psychosocial work organisation | Workload, control, support, role clarity, relationships, change, work hours and call-outs | Confidential survey/interview and organisational records; do not convert questionnaire responses into an individual fitness score |
| Manual handling / archive | Load kg, lift/carry/push/pull frequency, reach, posture, distance and duration | Actual task observation, handling aids, variability and storage design |
| Travel / fatigue | Duty hours, driving hours, journey duration, night work, call-outs and rest opportunities | Actual roster and journey records, not assumptions from job title |
| Field chemical / gas exposure | Agent-specific ppm or mg/m³ | Current inventory/SDS, source, route, personal/area sample, averaging period, method, calibration and task linkage |

## 4.1 Current evidence availability

No company workstation survey, office environmental monitoring, engineering task observation, field visit log, roster, DSE assessment, workload survey, site access record, SDS inventory or personal exposure monitoring was supplied for this supplement. Therefore:

- Measurement values: **Not available – site/building/task data required**.
- Frequency and duration: **Not supplied – derive from actual work records, roster and observation**.
- Field task applicability: **Conditional – confirm with job holder, supervisor and work pack**.
- Office task applicability: **Candidate – confirm actual workstation and work pattern**.
- Source confidence: cited sources support general hazard plausibility; they do not establish an individual worker's exposure.
- Measurement quality: **Not assessable until method, calibration, sampling strategy and result are recorded**.
- Control effectiveness: **Not verified at any specific company site**.

## 4.2 Control hierarchy and verification

Where a physical or chemical hazard is confirmed, evaluate controls in order: elimination; substitution; engineering controls; administrative/work-practice controls; and PPE. For office and psychosocial risks, include work design, staffing, equipment adjustability, workload, role clarity, support, task variation and access to assistance. A policy or PPE issue record is not proof that the control is effective.

Record separately:
- control planned;
- control installed/implemented;
- person responsible;
- verification method and date;
- conditions under which it was checked;
- observed result and limitations;
- residual exposure evidence, if measured.

---

# 5. Task criticality, medical relevance and safeguards

| Situation | IOFI handling |
|---|---|
| Safety-critical engineering design, electrical testing, commissioning or process-safety approval | Define the exact authority, task and independent verification. Engineering governance and competence controls are not replaced by medical screening |
| Office work with no field assignment | Do not import H₂S, process chemical, noise, heat, confined-space, lifting or height hazards merely because the employer operates oil and gas facilities |
| Engineer attends plant/site | Add only hazards supported by the actual unit, task, location, time and evidence; do not copy the production operator's exposure profile |
| IT/OT access to control systems | Record cyber/operational consequence and change-control controls separately from occupational health exposures |
| High workload, long hours or after-hours support | Use actual hours, call-out, staffing, role and work-design evidence; do not infer a psychiatric condition or assign a health score |
| Confirmed exposure, symptoms, incident or health-surveillance finding | Refer for appropriate occupational-health/physician review based on the agent, event, task and applicable programme |
| Health condition, medication, symptom or functional finding may affect an essential task | Physician assesses relevance to that specific task and actual functional evidence; consider accommodation, equipment adjustment or alternative method |
| Missing task assignment, exposure measurement, roster or control verification | Record Unknown / Pending verification; never infer zero exposure or effective control |
| Office, hybrid or remote work | WORM records actual workstation, building, connectivity, support, hours, emergency arrangements and access; remote work is not automatically risk-free or hazardous |
| Site travel by an otherwise office-based employee | Create a temporary/occasional task assignment and assess journey/site context; do not permanently classify the whole role as field work |

IHVI and clinical records remain physician-restricted. HSE, HR, engineering and management outputs should contain only the functional restrictions, controls or accommodations necessary to manage the assigned task. Do not expose diagnoses, medications or clinical notes in general job-library records, work packs, engineering change records or routine HR exports.

---

# 6. WORM context fields for engineering and office work

| Context field | Engineering / technical support examples | Administration / management examples |
|---|---|---|
| Work mode | Office, home, control room, workshop, plant, wellsite, offshore installation, vendor facility | Office, hybrid, home, reception, archive, training room, travel, site visit |
| Access and travel | Site induction, permit access, transport, remote route, vendor access and escort | Commute, business travel, visitor access, remote connectivity and site escort |
| Environment | Unit noise/heat/chemical inventory, workshop ventilation, outdoor weather and lighting | Workstation, lighting, temperature, humidity, ventilation, noise, occupancy and accessible facilities |
| Medical capability | Actual site first aid, clinic, emergency transport and receiving facility during visits | Building first aid, emergency contacts, remote-worker arrangements and travel support |
| Communications | Radio/phone coverage, control-room contact, lone-worker check-in and escalation | IT connectivity, emergency notification, manager contact and business continuity |
| Work organisation | Shift/call-out, commissioning window, shutdown/turnaround, travel and task handover | Workload peaks, overtime, deadlines, staffing, role clarity, remote-hours expectations and recovery |
| Emergency arrangements | Site muster, evacuation, electrical/process incident response and visitor procedure | Building evacuation, fire warden assignment, visitor accountability and remote-work emergency contact |
| Contractor/vendor interface | Workshop/site induction, permit boundaries, vendor testing and SIMOPS | Supplier visits, reception, contractor access and office maintenance interface |

Do not invent evacuation times, clinic capability, ambulance availability, site exposure values, work hours or response times. Store the source, verification date and responsible owner for every WORM field.

---

# 7. Proposed relational data additions

Logical data design only; this document is not SQL and must not be run as a database migration.

| Table | Key fields | Purpose |
|---|---|---|
| iofi_job_positions | position_id, family_id, title, scope, work_modes, version, approval_state | Controlled position catalogue |
| iofi_job_tasks | task_id, family_id, definition, location_context, process_context, essential_status, criticality_basis, version | Task master independent of worker |
| iofi_position_task_links | position_id, task_id, applicability_state, confirmation_source, confirmed_by, confirmed_at | Candidate/confirmed task relationship |
| iofi_worker_task_assignments | assignment_id, worker_ref, position_id, task_id, site_id, start_date, end_date, assignment_source, confirmation_status | Time-bounded actual assignment; separate from generic role links |
| iofi_task_hazard_links | task_id, hazard_id, route, applicability_state, evidence_type, source_ref | Conditional health exposure relationship |
| iofi_measurements | measurement_id, task_id, site_id, hazard_id, value, unit, averaging_period, method, sampling_duration, measurement_date, instrument_id, calibration_status | Actual measurement; null is not zero |
| iofi_task_frequency_records | task_id, position_id, roster_period, frequency_value, frequency_unit, duration_value, duration_unit, source_ref | Actual frequency/duration from logs or observation |
| iofi_controls | control_id, task_id, hierarchy_level, control_description, owner, verification_method | Planned/implemented controls |
| iofi_control_verifications | control_id, verified_at, evidence_ref, result, limitations, verifier | Evidence of control performance |
| iofi_operational_hazards | task_id, hazard, event_pathway, critical_gate_status, control_ref | Operational safety hazards separate from OERI |
| iofi_job_demands | task_id, demand_domain, demand_description, essential_status, evidence_ref | Physical, sensory, cognitive and psychosocial demands |
| iofi_emergency_roles | task_id, role, competency, equipment, drill_ref, rescue_dependency | Actual emergency assignment and competency |
| iofi_site_context | site_id, work_mode, access, transport, medical_capability, evacuation, communications, environment, source, verified_at | WORM context with provenance |
| iofi_work_organisation_records | position_id, task_id, period, duty_hours, overtime_hours, callouts, night_work, break_pattern, source_ref | Workload/fatigue evidence; not a diagnostic score |
| iofi_physician_review_triggers | task_id, trigger_type, rationale, restricted_clinical_ref, review_status | Task-linked review triggers without diagnosis in operational records |
| iofi_evidence_sources | source_id, title, issuer, jurisdiction, version, publication_date, accessed_at, url, source_type | Traceable reference register |

## 7.1 Data quality rules

- Enforce unique identifiers, catalogue versions and effective dates.
- Keep measured, estimated, reported and unknown evidence distinct.
- Preserve original units and averaging periods; conversions require a documented method.
- Do not combine different agents, routes or incompatible units in one numeric field.
- Store source jurisdiction and source type: Egyptian law, Egyptian ministerial decision, international convention/code, regulator guidance, industry guidance, company standard or site evidence.
- Store not_applicable_reason; blank values must not imply non-applicability.
- A role-to-task link is not a worker assignment until confirmed and time-bounded.
- Keep medical records in a restricted medical domain; the task library contains no worker diagnosis.
- Store engineering criticality rationale and medical-review trigger separately; neither is inferred from job title alone.
- Store office and field work modes as task/assignment attributes, not fixed attributes of the department.

---

# 8. Expert validation required

| Reviewer | Questions requiring confirmation |
|---|---|
| Engineering discipline leads | Position boundaries, design/field split, task essentiality, approval authority and actual equipment/process scope |
| Operations / asset owners | Site access, walkdown routes, unit hazards, work permits, shutdown/start-up roles and shift/call-out pattern |
| Process safety / technical authorities | HAZID/HAZOP/LOPA/SIL governance, MOC responsibilities, independent verification and safety-critical engineering roles |
| Electrical / instrumentation / OT specialists | Voltage classes, test methods, switching authority, calibration gases, analyser systems and cyber/OT change control |
| Commissioning / project managers | Test packs, energisation, pressure testing, handover, SIMOPS and contractor interfaces |
| Occupational hygienist / ergonomist | Actual field and office sampling strategy, workstation assessment, noise/heat/chemical measurements and method suitability |
| HR / finance / procurement / legal leaders | Real work patterns, peak periods, overtime, confidential tasks, travel, public interface and role boundaries |
| Facilities / IT / business continuity | Building environment, workstation provision, remote-work support, emergency communication and continuity duties |
| Occupational physician | Task-specific functional demands, exposure-related surveillance and confidential review triggers; no diagnosis-only exclusion |
| Egyptian legal adviser / competent authority | Applicability of Labour Law No. 14 of 2025, current implementing decisions, sector-specific rules, public/private employer scope and any separate professional licensing requirements |

## 8.1 Review status

- Family 11 position/task catalogue: **Drafted; discipline and field verification pending**.
- Family 12 position/task catalogue: **Drafted; HR/facilities and work-pattern verification pending**.
- Site/building measurements: **Not supplied**.
- Task frequency/duration and overtime: **Not supplied**.
- Control effectiveness: **Not verified**.
- Physician approval: **Not performed**.
- Egyptian legal applicability mapping: **Not performed**.
- Weights, exposure limits, classification thresholds and automatic fitness decisions: **Not defined**.

---

# 9. References and jurisdiction notes

1. **CDC/NIOSH, Office Environments and Your Safety**, updated 16 July 2026. General office factors include workstation design, posture, movement, task design, indoor environment and psychosocial context. https://www.cdc.gov/niosh/office-environment/
2. **CDC/NIOSH, Elements of Ergonomics Programs**, updated 28 October 2026. A systematic process for identifying risk factors, collecting evidence, implementing and evaluating controls. https://www.cdc.gov/niosh/ergonomics/ergo-programs/index.html
3. **CDC/NIOSH, About Ergonomics and Work-Related Musculoskeletal Disorders**, reviewed 21 February 2024. Describes force, repetition, posture, vibration and psychosocial contributors to work-related musculoskeletal risk. https://www.cdc.gov/niosh/ergonomics/
4. **UK HSE, Working safely with display screen equipment**, guidance on workstation arrangement, posture, breaks, changes of activity, training and risk assessment. UK guidance; not Egyptian law. https://www.hse.gov.uk/msd/dse/
5. **UK HSE, Work-related stress and how to manage it**, describes assessment and the six Management Standards domains: demands, control, support, relationships, role and change. UK guidance; do not treat its legal statements as Egyptian legal duties. https://www.hse.gov.uk/stress/standards/
6. **ILO, Workplaces – Occupational Safety and Health Guide for Labour Inspectors and other stakeholders**, workstation design and display-screen work guidance. https://www.ilo.org/topics-and-sectors/occupational-safety-and-health-guide-labour-inspectors-and-other/workplaces
7. **IOGP–IPIECA Report 384, Health Risk Assessment and Management**, industry framework for integrating health risk assessment into oil-and-gas activities. https://www.iogp.org/bookstore/product/health-risk-assessment-and-management/
8. **OSHA, 29 CFR 1910.119 – Process Safety Management of Highly Hazardous Chemicals**, including process hazard analysis, management of change and pre-start-up review. United States regulation; used here only as a technical reference for engineering governance concepts, not as Egyptian law. https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.119
9. **Egypt, Labour Law No. 14 of 2025**, Official Gazette Issue 18 (supplement), 3 May 2025. Official-gazette text: https://www.sis.gov.eg/media/760267/القانون-رقم-14-لسنة-2025-بإصدار-قانون-العمل.pdf. The Ministry of Labour also lists the law in its legislation resources: https://www.labour.gov.eg/ar/القوانين-والتشريعات/. This supplement does not assign particular statutory duties to these job titles or determine applicability to a specific employer or worker category; that requires current official-text and implementing-decision review by Egyptian counsel/competent authority.

**Jurisdiction distinction:** CDC/NIOSH, UK HSE, ILO, IOGP and OSHA references are technical or international materials according to their own status and jurisdiction. They are not automatically Egyptian statutory limits, mandatory rules or medical standards. No foreign exposure limit, medical criterion or fitness rule has been imported into IOFI by this supplement.
