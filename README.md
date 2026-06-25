# Model-Based Systems Engineering of a Tactical UAS Ground Control Station

**Author:** Lewis Attis. [LinkedIn](https://www.linkedin.com/in/lewis-attis-25b23815b/)

---

## Project Summary

This repository documents the systems engineering of a **Tactical UAS Ground Control Station (GCS) for ISR**: a portable, ruggedised system that allows a dismounted infantry section operating in a UK land environment to control an unmanned aerial vehicle (UAV) and receive live intelligence, surveillance and reconnaissance (ISR) video from it, in order to assess a semi-urban building complex from a stand-off position of 800 m to 1.5 km before committing troops to clear it.

The project follows the **V-model lifecycle**, using **Arcadia/Capella** as the central modelling methodology. It covers the left-hand side of the V-model: Business and Mission Analysis (the Concept of Operations), Stakeholder Requirements Definition, System Requirements Definition, and Architecture Definition (Operational, System, Logical and Physical architecture). Each phase builds directly on the last, with traceability maintained from the original capability gap down to the physical hardware that implements it.

The GCS was chosen for its unclassified nature and rich stakeholder complexity: seven distinct stakeholders, a real operational constraint (a 15-minute decision window) and a genuine capability gap grounded in a mission vignette. The project was undertaken to build practical competence in model-based systems engineering and the V-model lifecycle, with direct relevance to UK defence.

---

## Mission Vignette

Every section of this project, from the ConOps through to the architecture model, is grounded in a single, consistent scenario:

An 8-person infantry section is tasked with clearing a semi-urban building complex. Before committing troops, the section commander needs to identify hostile presence, entry and exit points, and civilian occupation within the complex. The GCS allows the UAS operator to fly a UAV and conduct a systematic sweep of the building complex from a stand-off position of 800 m to 1.5 km, well outside the immediate danger area, and stream the live ISR video back to the section commander. The section commander has 15 minutes from task receipt to reach a go/no-go decision, and relays target information (grid, description and assessed threat) to Company HQ over Bowman tactical comms.

This vignette is used as the reference point throughout the requirements and architecture, so that every stakeholder need, system requirement and architectural element can be traced back to a concrete operational moment rather than an abstract description.

---

## Lifecycle Overview

| Phase | Artefacts | Status |
|---|---|---|
| Business & Mission Analysis | Concept of Operations | Complete |
| Stakeholder Requirements | Stakeholder requirements (STK-001 to STK-019) | Complete |
| System Requirements | System requirements (SYS-001 to SYS-016) | Complete |
| Architecture Definition | Capella model: Operational, System, Logical, Physical Architecture | Complete |
| Verification & Validation | Test procedures, validation argument | Not yet started |

The natural next step for this project is producing SysML diagrams in Papyrus to complement the Capella model, followed by the right-hand side of the V-model (verification and validation). See [Future Work](#future-work).

---

## Repository Structure

```
/conops          Concept of Operations (PDF)
/requirements    Stakeholder and System requirements (XLSX + PNG)
/capella         Capella model files and exported diagram images
  /model         Raw .aird / .capella / .afm model files
  /diagrams      Exported PNG images of all architecture diagrams
```

---

## Traceability Walkthrough

Traceability runs through every artefact in this project. Every system capability can be traced from an operational need down to the physical hardware that implements it, and back up the other way too. The clearest example is the system's core capability, **live ISR video**, which is followed through every layer below.

**1. Operational need (ConOps S2, S6)**
The capability gap identifies that infantry sections cannot identify hostile presence, entry/exit points or civilian occupation from a stand-off position without risking lives. The To-Be concept describes the operator conducting a UAS sweep and streaming live ISR video to the section commander.

**2. Stakeholder requirements**
This need is expressed as STK-002, STK-003 and STK-004: the section commander's requirements to be provided with information on hostile presence, entry/exit points and civilian occupation.

**3. System requirements**
These stakeholder requirements are decomposed into SYS-001 (receive ISR video data from the UAS over a datalink), SYS-002 (display ISR video on a screen) and SYS-014 (process ISR video), each independently verifiable by test and each tracing back to its stakeholder parent(s).

**4. System Architecture**
At the system level, three functions, *Send UAS flight commands*, *Process ISR video* and *Stream live ISR video*, are allocated inside the system boundary, with the UAS Operator, Section Commander and Coalition Partner as the system actors interfacing with it.

**5. Logical Architecture**
The same functions are allocated to dedicated logical components: **Datalink Control Management**, **Video Processing** and **Video Streaming**, connected by named functional exchanges (*Raw ISR Video* to *Processed ISR Video* to *Live ISR Video*).

**6. Physical Architecture**
The logical components are then realised in hardware. A **Datalink Radio** receives the raw video over the air, a **Computing Unit** processes it, and a **Display Unit** presents it to the operator and, by extension, the section commander. All of it sits inside a single **Ruggedised Enclosure**.

This same chain, ConOps to stakeholder requirement to system requirement to system function to logical component to physical component, is maintained for every capability in the model. It's documented in full in the requirements spreadsheets, where every requirement's Parent STK and Child System Requirement is recorded, and shown visually in the System, Logical and Physical Architecture diagrams.

---

## Tools Used

| Tool | Purpose |
|---|---|
| **Capella (Arcadia)** | Central MBSE methodology: Operational, System, Logical and Physical architecture |
| **Microsoft Excel** | Stakeholder and System requirements management, with full bidirectional traceability |

---

## Key Design Decisions

**Derived requirements.** Not every system requirement traces back to an explicitly stated stakeholder need. SYS-012 (automatic frequency switching under jamming) and SYS-013 (saving ISR video data) were both derived by reasoning about the operational and legal context rather than from a direct stakeholder statement, and are sourced to the relevant ConOps section instead. The reasoning behind each one is recorded in its Change History.

**System boundary.** The UAV was deliberately left outside the system boundary. The GCS is the system under design, and the UAV is treated as an external actor it commands and receives data from. This kept the project scoped to a single system rather than a system-of-systems, with the GCS to UAV relationship governed by STANAG 4586.

**Multi-parent traceability.** Where a system requirement is genuinely driven by more than one stakeholder need, all of the direct contributing parents are listed rather than collapsing to a single nearest one. SYS-001 (receive ISR video), for example, is driven by the section commander's information needs, the coalition partner's data-sharing need, and the operator's need to see footage in order to fly the UAV. Listing all three is a more accurate record of why the requirement exists.

**Out-of-scope stakeholder requirements.** STK-017, STK-018 and STK-019 (Company HQ's need for grid, description and threat assessment) have no corresponding system requirements. That's deliberate, not an oversight: this information is relayed by the section commander over Bowman tactical comms, which sits outside the GCS boundary.

**A gap found late, fixed upstream.** While building the physical-to-logical traceability, the Control Interface (the hardware the operator uses to fly the UAV) had no logical component to map to. Rather than fold it into Datalink Control Management, a new logical component, Operator Control Management, was added, keeping each component to a single responsibility. This meant going back and adding a matching system function and system requirement (SYS-015) as well.

---

## Known Limitations

- **Performance requirements** are limited. Quantified figures such as video latency or processing time weren't added, because without live stakeholder elicitation there's no credible source to trace them back to in the ConOps, and a made-up number would undermine the traceability the rest of the project relies on.
- **Jamming behaviour** (SYS-012) exists as a system requirement but isn't yet represented as a distinct function in the Capella model. It would be broken out into specific frequency-detection and switching functions during detailed design.
- **Physical Function / Physical Component allocation matrix** wasn't completed, due to a Capella tooling constraint. The same traceability is shown directly in the Logical and Physical Architecture diagrams and the requirements spreadsheets.
- **Single mission vignette.** The whole model is developed and validated against one scenario, the semi-urban building complex clearance. A real system would be analysed against several mission types, which would likely surface requirements this model does not yet capture. The single vignette keeps the project focused, but its scope is bounded by that choice.
- **Scenario diagrams** at the System, Logical and Physical Architecture levels (Capella's Functional/Interface/Exchange Scenarios) couldn't be created, because Capella requires formal interface and exchange definitions that aren't yet present in the model. The equivalent Operational Activity Scenario is complete and included.

---

## Future Work

This project covers the left-hand side of the V-model, from Business and Mission Analysis through Architecture Definition. Planned next steps:

- **SysML diagrams in Papyrus.** Use Case, Block Definition and Internal Block Diagrams, re-expressing the existing Capella architecture in SysML notation.
- **Verification & Validation.** Formal test procedures for each system requirement and a system-level validation argument tracing back to the original capability gap.
- **UAV as a second system.** Modelling the UAV as its own system with its own architecture, and formalising the GCS to UAV interface as a proper system-of-systems exercise.
- **Human Factors analysis.** A task and cognitive load analysis of the operator interface, against DEF STAN 00-82.
- **Detailed design trade studies.** Comparing specific implementation options, like enclosure material or processing hardware, against weighted criteria, once the project moves into detailed design.
