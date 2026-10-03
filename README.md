# Pet Adoption & Shelter Management System

A Software Engineering lab project for **Problem Statement #57**, documenting the analysis, requirements, Agile planning, and architectural design of a Pet Adoption & Shelter Management System.

**Student:** Ahana Srinivas Sivaram  
**SRN:** PES1UG24CS910  
**Section:** H  
**Problem Statement:** #57 – Pet Adoption & Shelter Management System

---

## 🌟 Highlights

- 📋 **Requirements Engineering:** Functional and non-functional requirements, acceptance criteria, UML use-case modelling, use-case flows, and an RTM.
- 🔄 **Agile Planning & Sprint Simulation:** Jira-style Epics, User Stories, Tasks, Subtasks, Kanban workflow, Scrum Sprint 1, and bug tracking.
- 🧩 **Architectural Design:** A UML Component Diagram using **Microservices Architecture**, with components, ports, provided/required interfaces, dependencies, and service interactions.
- 📄 **Complete Lab Deliverables:** Each lab folder contains the corresponding diagrams, documents, supporting files, and a dedicated README.

---

## ℹ️ Overview

The **Pet Adoption & Shelter Management System** is an animal shelter management portal designed to support the adoption process and related shelter operations.

The system covers the management of rescue medical intake and vaccination information, pet availability, adoption applications, adopter screening, application review, and foster-home placement timelines. The primary stakeholders are **Adoption Applicant** and **Shelter Staff**.

This repository documents the project progressively across three Software Engineering labs:

**Requirements → Agile Planning → Architecture**

The repository is primarily an academic Software Engineering documentation and modelling submission. It does not contain a runnable application implementation.

---

## 🎯 Problem Statement

### Problem Statement #57 — Pet Adoption & Shelter Management System

The problem statement describes an animal shelter management portal that tracks:

- Rescue medical intake histories
- Prospective adopter screening questionnaires
- Foster-home placement timelines
- Pet availability for adoption
- Adoption applications and their review

The target actors are:

- **Adoption Applicant**
- **Shelter Staff**

The Lab 1 problem statement specifies **5 Functional Requirements (FR-001 to FR-005)** and **2 Non-Functional Requirements (NFR-001 and NFR-002)**.

A key performance requirement is that multi-attribute pet search should support filtering by **Species, Age, Breed, and Good with Kids**, with a target response time of **less than 200 ms** under the specified conditions.

---

## 🧭 Project Progression

### Lab 1 — Requirements Engineering & UML Use-Case Modelling

The first stage establishes what the system must do.

It includes:

- Functional and non-functional requirements
- Priorities, acceptance criteria, and rationale
- Actors and use cases
- `«include»` and `«extend»` relationships
- Main, alternate, and exception use-case flows
- Requirements Traceability Matrix (RTM)

➡️ **[Open Lab 1 README](<Lab 1 - Requirements Engineering & UML Use-Case Modelling/README.md>)**

### Lab 2 — Agile Backlog Creation & Sprint Simulation in Jira

The second stage converts the requirements into an Agile planning structure.

It includes:

- 7 requirement-level Epics
- 9 User Stories
- 7 implementation Tasks
- 7 Subtasks
- Kanban workflow
- Scrum Sprint 1 planning and execution
- 7 reported bugs with requirement traceability

➡️ **[Open Lab 2 README](<Lab 2 - Agile Backlog Creation & Sprint Simulation in Jira/README.md>)**

### Lab 3 — Component Modelling & Architectural Pattern Selection

The third stage converts the system requirements into an architectural design.

The selected architecture is **Microservices Architecture**.

The component model includes portals, domain services, Identity & Access, Order Manager, Payment Service, ports, provided/required interfaces, REST/HTTPS communication, and a grouped domain-microservices subsystem.

➡️ **[Open Lab 3 README](<Lab 3 - Component Modelling & Architectural Pattern Selection/README.md>)**

---

## 🖼️ Project Architecture Preview

![Pet Adoption & Shelter Management System – Microservices Architecture](<Lab 3 - Component Modelling & Architectural Pattern Selection/Component Diagram.png>)

The architecture separates major system responsibilities into independently deployable services. Service communication is represented through REST/HTTPS APIs using UML provided-interface and required-interface notation.

---

## 🗂️ Repository Structure

```text
Github Format/
│
├── README.md
│
├── 57_SE_Lab1_SE_Problem_Statements.pdf
│
├── Lab 1 - Requirements Engineering & UML Use-Case Modelling/
│   ├── README.md
│   ├── Pet Adoption Shelter Management System.pdf
│   ├── RTM.md
│   │
│   ├── Requirements/
│   │   └── Requirements_Table.xlsx
│   │
│   ├── UML - Main and Alternate/
│   │   ├── Main Flow Use Case Diagram.drawio
│   │   ├── Main Flow Use Case Diagram.png
│   │   ├── Alternate Flow Use Case Diagram.drawio
│   │   └── Alternate Flow Use Case Diagram.png
│   │
│   └── Use Case Flow/
│       ├── Main Flow.docx
│       ├── Alternate Flow.docx
│       └── Exception Flow.docx
│
├── Lab 2 - Agile Backlog Creation & Sprint Simulation in Jira/
│   ├── README.md
│   ├── kanban_Ahana Srinivas Sivaram_PES1UG24CS910.pdf
│   ├── scrum_Ahana Srinivas Sivaram_PES1UG24CS910.pdf
│   ├── bug tracking_Ahana Srinivas Sivaram_PES1UG24CS910.pdf
│   └── images/
│       ├── kanban_final_board.png
│       ├── scrum_sprint_backlog.png
│       └── bug_tracking_backlog.png
│
└── Lab 3 - Component Modelling & Architectural Pattern Selection/
    ├── README.md
    ├── Component Diagram.png
    ├── Lab3_Written Justification.pdf
    └── Lab_3_Architecture_Student_handout.pdf
```

---

## 📚 Lab Deliverables at a Glance

| Lab | Main Focus | Key Deliverables |
|---|---|---|
| **Lab 1** | Requirements & Use Cases | Requirements Table, RTM, Use-Case Diagrams, Use-Case Flows |
| **Lab 2** | Agile & Jira Simulation | Kanban, Scrum, User Stories, Tasks, Subtasks, Bug Tracking |
| **Lab 3** | Architecture & Components | Component Diagram, Written Justification |

---

## 📌 How to Navigate This Repository

If you want to understand the project from the beginning, follow the labs in order:

1. **Lab 1** — Understand the problem, requirements, actors, use cases, and traceability.
2. **Lab 2** — See how those requirements were converted into an Agile backlog and sprint workflow.
3. **Lab 3** — See how the requirements and workflows informed the final component-level architecture.

Each Lab README provides the detailed explanation and links to the corresponding submission artifacts.
