**Commit history:** For Lab 5, see the [original repository](https://github.com/AhanaSrinivas/L5_64_public-transit-fare-calculator). For Labs 6–7, see the [original Lab 6 repository](https://github.com/AhanaSrinivas/L6_L7_64_bowling_alley/tree/main/LAB6).

**Name:** Ahana Srinivas Sivaram  
**SRN:** PES1UG24CS910  
**Section:** H

## Lab Repositories

- **Labs 1–4 — Pet Adoption & Shelter Management System / Lab 4 VibeCoding:** [Repository](https://github.com/AhanaSrinivas/MyProject_Pet-Adoption-Shelter-Management-System)
- **Lab 5 — Public Transit Fare Calculator:** [Repository](https://github.com/AhanaSrinivas/L5_64_public-transit-fare-calculator)
- **Labs 6–7 — Bowling Alley:** [Repository](https://github.com/AhanaSrinivas/L6_L7_64_bowling_alley)

---
# Software Engineering Lab Portfolio

A collection of Software Engineering lab submissions and project documents by **Ahana Srinivas Sivaram**.

**SRN:** PES1UG24CS910  
**Section:** H  
**Course:** Software Engineering  

This repository contains Labs 1–3 for **Problem Statement #57 — Pet Adoption & Shelter Management System**, the associated project-level specifications and testing documents, and Lab 4's separate **VibeCoding Match-3 game** assignment.

---

## Repository Highlights

- **Lab 1 — Requirements Engineering:** Requirements, use cases, use-case flows, and traceability.
- **Lab 2 — Agile Planning:** User stories, Scrum, Kanban, tasks, subtasks, and bug tracking.
- **Lab 3 — Architecture:** Microservices architecture, UML component diagram, and written justification.
- **Project specifications and testing:** SRS/RTM, Software Architecture and Design Specification (SAD), Software Test Plan (STP), and a test-case/traceability catalogue.
- **Lab 4 — VibeCoding:** Original and modified Match-3 game source code, before/after recordings, the lab handout/chat-history export PDF, and run instructions.
- **Lab 5 — Static Code Analysis:** Public Transit Fare Calculator reviewed with Pylint, Bandit, and Flake8, with findings, fixes, and before/after reports.
- **Lab 6 — Code and Branch Coverage:** Bowling Alley application, coverage test suites, saved results, and screenshots.
- **Lab 7 — Fuzz Testing:** Hypothesis tests and fixes for invalid player-name, frame, and scoreboard inputs, with screenshots and the final report.

## Project 1: Pet Adoption & Shelter Management System

### Problem Statement #57

The system is intended to support animal shelter and adoption workflows, including:

- Rescue medical intake and vaccination records
- Pet availability and multi-attribute search
- Adoption applications and adopter screening
- Application review and decisions
- Foster-home placement timelines

The primary actors are **Adoption Applicant** and **Shelter Staff**. The initial problem-statement requirements include five functional requirements (FR-001–FR-005) and two non-functional requirements (NFR-001–NFR-002). One key performance target is pet search under **200 ms** for the specified multi-attribute filters.

### Labs 1–3

#### [Lab 1 — Requirements Engineering & UML Use-Case Modelling](<Lab 1 - Requirements Engineering & UML Use-Case Modelling/README.md>)
Defines and organizes the requirements and actors, models use cases and their relationships, documents main/alternate/exception flows, and provides a requirements traceability matrix.

#### [Lab 2 — Agile Backlog Creation & Sprint Simulation in Jira](<Lab 2 - Agile Backlog Creation & Sprint Simulation in Jira/README.md>)
Documents the epics, user stories, tasks/subtasks, Kanban workflow, Scrum Sprint 1, and bug tracking.

#### [Lab 3 — Component Modelling & Architectural Pattern Selection](<Lab 3 - Component Modelling & Architectural Pattern Selection/README.md>)
Presents the selected **Microservices Architecture**, component model, service interactions, and written architecture justification.

### Project-level documents

| Document | Purpose |
|---|---|
| [Software Requirements Specification (SRS) and RTM](<Software Requirements Specification (SRS)_RTM.pdf>) | System scope, requirements, and traceability information. |
| [Software Architecture and Design Specification (SAD)](<Software Architecture and Design Specification(SAD).pdf>) | Architecture, component design, interfaces, sequence diagrams, and security architecture. |
| [Software Test Plan (STP)](<Software Test Plan (STP).pdf>) | Test scope, strategy, environment, responsibilities, and security validation approach. |
| [Software Test Cases and Traceability Catalogue](<Software Test Cases and Traceability Catalogue.pdf>) | Functional, non-functional, and security test cases with requirement traceability. |
| [Lab 1 Problem Statements](<57_SE_Lab1_SE_Problem_Statements.pdf>) | Original problem-statement reference. |

### Architecture preview

![Pet Adoption & Shelter Management System component diagram](<Lab 3 - Component Modelling & Architectural Pattern Selection/Component Diagram.png>)

## Project 2: Lab 4 — VibeCoding Match-3 Game

Lab 4 is a separate coding assignment based on the **57_match_three_gem** repository. The original and modified source trees are retained for comparison. The modified version includes the implemented gameplay fixes/features documented in its README; run and verify it locally rather than assuming graphical behavior is tested on every machine.

➡️ **[Open the Lab 4 README](<Lab 4 - VibeCoding/README.md>)** for setup, controls, tasks/features, video links, and deliverables.

Lab 4 files include:

- [Prompt Chat History](<Lab 4 - VibeCoding/Prompt Chat History.pdf>) — lab handout and exported conversation/chat-history record.
- [`before.mp4`](<Lab 4 - VibeCoding/before.mp4>) — before-change recording.
- [`after.mp4`](<Lab 4 - VibeCoding/after.mp4>) — after-change recording.
- [`ORIGINAL_57_match_three_gem/`](<Lab 4 - VibeCoding/ORIGINAL_57_match_three_gem/README.md>) — original source snapshot.
- [`MODIFIED_57_match_three_gem/`](<Lab 4 - VibeCoding/MODIFIED_57_match_three_gem/README.md>) — updated source snapshot.

## Lab 5 — Static Code Analysis

The Public Transit Fare Calculator lab applies Pylint, Bandit, and Flake8, records the findings, and documents fixes to code quality, security, and fare calculation behavior. The repository includes the final program, before-and-after analysis reports, and issue notes.

➡️ **[Open the Lab 5 README](<Lab 5 - Static Code Analysis/README.md>)** for setup, analysis commands, results, and deliverables.

## Lab 6 — Code and Branch Coverage

The Bowling Alley submission has separate top-level **Lab 6 — Code and Branch Coverage** and **Lab 7 — Fuzz Testing** folders. Lab 6 measures statement and branch coverage for the assigned application using separate test suites.

**Lab 6 files:** the application, code coverage and branch coverage tests, saved terminal results, and screenshots are in [Lab 6 — Code and Branch Coverage](<Lab 6 — Code and Branch Coverage/README.md>).

The recorded results cover all **35 executable statements (100%)** and all **26 decision outcomes (100%)**. The saved screenshots and reports are included with the submission.

➡️ For setup, coverage commands, and deliverables, see [Lab 6 — Code and Branch Coverage](<Lab 6 — Code and Branch Coverage/README.md>).

## Lab 7 — Fuzz Testing

Lab 7 uses Hypothesis property-based tests to find and fix invalid-input failures in the Bowling Alley player-name, frame, and scoreboard parsing functions. The final processor, tests, screenshots, and report are in [Lab 7 — Fuzz Testing](<Lab 7 — Fuzz Testing/README.md>).

The fixed `processor.py` and `test_processor.py` cover `format_player_name`, `parse_frame`, and `parse_scoreboard`. The tests check arbitrary and malformed inputs as well as valid examples. Invalid names return an empty string, invalid frames return `(0, 0)`, malformed scoreboard entries are skipped, and valid input keeps its expected behavior. All four Lab 7 tests pass.

The folder also contains `requirements.txt`, `pytest.ini`, the preserved starter files under `original/`, SS1–SS4 screenshots, and the final PDF report with its editable DOCX source.

➡️ For setup, test commands, and report details, see [Lab 7 — Fuzz Testing](<Lab 7 — Fuzz Testing/README.md>).

Install the dependencies from the corresponding lab folder with `python -m pip install -r requirements.txt`.

### Commit history for Labs 5–7

The original commit histories are preserved when these repositories are integrated into this portfolio. The source repositories are available here: [Lab 5](https://github.com/AhanaSrinivas/L5_64_public-transit-fare-calculator) and [Labs 6–7](https://github.com/AhanaSrinivas/L6_L7_64_bowling_alley).

## Repository Structure

```text
Github Format/
├── README.md
├── 57_SE_Lab1_SE_Problem_Statements.pdf
├── Software Requirements Specification (SRS)_RTM.pdf
├── Software Architecture and Design Specification(SAD).pdf
├── Software Test Plan (STP).pdf
├── Software Test Cases and Traceability Catalogue.pdf
├── Lab 1 - Requirements Engineering & UML Use-Case Modelling/
│   ├── README.md
│   ├── Requirements/
│   ├── UML - Main and Alternate/
│   └── Use Case Flow/
├── Lab 2 - Agile Backlog Creation & Sprint Simulation in Jira/
│   └── README.md and Scrum/Kanban/bug-tracking PDFs
├── Lab 3 - Component Modelling & Architectural Pattern Selection/
│   ├── README.md
│   ├── Component Diagram.png
│   ├── Lab3_Written Justification.pdf
│   └── Lab3_Component_Diagram_BW.drawio
├── Lab 4 - VibeCoding/
│   ├── README.md
│   ├── Prompt chat history.pdf
│   ├── before.mp4
│   ├── after.mp4
│   ├── ORIGINAL_57_match_three_gem/
│   └── MODIFIED_57_match_three_gem/
├── Lab 5 - Static Code Analysis/
│   ├── README.md
│   ├── fare_calculator.py
│   ├── issues.md
│   └── before/after Pylint, Bandit, and Flake8 reports
├── Lab 6 — Code and Branch Coverage/ (coverage tests, results, screenshots, and README)
└── Lab 7 — Fuzz Testing/ (fuzz tests, report, screenshots, and README)
```

## Recommended Navigation Order

1. Read the Lab 1 README to understand the problem and requirements.
2. Continue to Lab 2 for Agile planning and bug tracking.
3. Review Lab 3 for the architecture and component model.
4. Read the project-level SRS, SAD, STP, and test-case catalogue for the consolidated specifications and validation approach.
5. Open Lab 4's README for the separate Match-3 VibeCoding task, then review the PDF and before/after recordings.
6. Review Lab 5 for static-analysis findings and fixes.
7. Review Labs 6 and 7 for bowling coverage and fuzz-testing work.

---
