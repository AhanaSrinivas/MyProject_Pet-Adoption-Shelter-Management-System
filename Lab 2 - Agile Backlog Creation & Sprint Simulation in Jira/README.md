# Lab 2 — Agile Backlog Creation & Sprint Simulation in Jira

## Pet Adoption & Shelter Management System

**Student:** Ahana Srinivas Sivaram  
**SRN:** PES1UG24CS910  
**Section:** H  
**Problem Statement:** #57 – Pet Adoption & Shelter Management System

---

## 🌟 Overview

Lab 2 converts the requirements established in Lab 1 into an **Agile planning and sprint-management structure** using Jira-style Epics, User Stories, Tasks, Subtasks, Kanban workflow, Scrum Sprint 1, and bug tracking.

The work is organised around the five Functional Requirements and two Non-Functional Requirements from Problem Statement #57.

The repository contains three Lab 2 evidence documents:

- **Kanban Space**
- **Scrum Space**
- **Bug Tracking Space**

---

## 🎯 Lab 2 Outcomes

The completed work contains:

- **7 Epics**
- **9 User Stories**
- **7 implementation Tasks**
- **7 Subtasks**
- **16 planned Scrum Sprint 1 work items**
- **49 story-point estimate across the User Stories**
- **7 tracked bugs**
- Requirement relationships between backlog items and reported bugs

---

# 1. 📚 Epics

The seven requirement-level Epics are:

| Epic | Requirement | Priority |
|---|---|---|
| **EPIC 1** | FR-001 — Manage Animal Medical Intake and Vaccination Records | High |
| **EPIC 2** | FR-002 — Submit Pet Adoption Application | High |
| **EPIC 3** | FR-003 — Complete Adopter Screening Questionnaire | High |
| **EPIC 4** | FR-004 — Review and Decide on Adoption Application | High |
| **EPIC 5** | FR-005 — Manage Foster Home Placement Timeline | Medium |
| **EPIC 6** | NFR-001 — Pet Search Performance and Security | High |
| **EPIC 7** | NFR-002 — Authorized Access to Sensitive Records | High |

---

# 2. 📝 User Stories

## Story 1.1 — Record Animal Medical Intake Information

- **As a:** Shelter Staff member
- **I want to:** record an animal's medical intake information
- **So that:** the animal's medical history is properly maintained
- **Priority:** High
- **Parent:** FR-001 — Manage Animal Medical Intake and Vaccination Records
- **Story Points:** 5

## Story 1.2 — Record Animal Vaccination Information

- **As a:** Shelter Staff member
- **I want to:** record an animal's vaccination information
- **So that:** the animal's vaccination status is maintained
- **Priority:** High
- **Parent:** FR-001 — Manage Animal Medical Intake and Vaccination Records
- **Story Points:** 3

## Story 2.1 — Select Animal for Adoption

- **As an:** adopter
- **I want to:** select an animal for adoption
- **So that:** I can begin the adoption process for my preferred animal
- **Priority:** High
- **Parent:** FR-002 — Submit Pet Adoption Application
- **Story Points:** 5

## Story 2.2 — Submit Pet Adoption Application

- **As an:** adopter
- **I want to:** submit a pet adoption application
- **So that:** I can formally apply to adopt the selected animal
- **Priority:** High
- **Parent:** FR-002 — Submit Pet Adoption Application
- **Story Points:** 5

## Story 3.1 — Complete Adopter Screening Questionnaire

- **As an:** adopter
- **I want to:** complete the adopter screening questionnaire
- **So that:** the shelter can evaluate my suitability for adopting a pet
- **Priority:** High
- **Parent:** FR-003 — Complete Adopter Screening Questionnaire
- **Story Points:** 5

## Story 4.1 — Review Adoption Application

- **As a:** Shelter Staff member
- **I want to:** review an adoption application
- **So that:** I can evaluate the application and make an appropriate adoption decision
- **Priority:** High
- **Parent:** FR-004 — Review and Decide on Adoption Application
- **Story Points:** 5

## Story 5.1 — Manage Foster Home Placement Timeline

- **As a:** Shelter Staff member
- **I want to:** manage the foster home placement timeline
- **So that:** animal foster placements can be scheduled and tracked effectively
- **Priority:** Medium
- **Parent:** FR-005 — Manage Foster Home Placement Timeline
- **Story Points:** 5

## Story 6.1 — Search Pets with Multiple Filters

- **As an:** adopter
- **I want to:** search for pets using multiple filters
- **So that:** I can quickly find animals matching my preferences while receiving efficient search results
- **Priority:** High
- **Parent:** NFR-001 — Pet Search Performance and Security
- **Story Points:** 8

## Story 7.1 — Protect Adoption Application Information

- **As a:** Shelter Staff member
- **I want:** adoption application information to be accessible only to authorized users
- **So that:** sensitive applicant information remains protected
- **Priority:** High
- **Parent:** NFR-002 — Authorized Access to Sensitive Records
- **Story Points:** 8

---

# 3. 🛠️ Tasks and Subtasks

### TASK 1 — FR-001
**Implement Animal Medical Record Management**

- Implement functionality to record, update, and maintain animal medical intake and vaccination records.
- **Priority:** High
- **Parent:** FR-001

**Subtask 1.1 — Implement Medical and Vaccination Record Entry**

Create functionality for shelter staff to enter and maintain animal medical intake and vaccination information.

### TASK 2 — FR-002
**Implement Pet Adoption Application**

- Implement functionality for adopters to select an animal and submit a pet adoption application.
- **Priority:** High
- **Parent:** FR-002

**Subtask 2.1 — Implement Animal Selection and Application Submission**

Implement animal selection and the required functionality for submitting an adoption application.

### TASK 3 — FR-003
**Implement Adopter Screening Questionnaire**

- Implement the adopter screening questionnaire to collect required information for evaluation.
- **Priority:** High
- **Parent:** FR-003

**Subtask 3.1 — Implement Screening Questionnaire Form**

Create the questionnaire form and enable adopters to provide the required responses.

### TASK 4 — FR-004
**Implement Adoption Application Review**

- Implement functionality for shelter staff to review submitted applications and make decisions.
- **Priority:** High
- **Parent:** FR-004

**Subtask 4.1 — Implement Application Review and Decision**

Provide shelter staff with the ability to review application details and record the final decision.

### TASK 5 — FR-005
**Implement Foster Home Placement Timeline**

- Implement functionality to schedule, manage, and track foster home placement timelines.
- **Priority:** Medium
- **Parent:** FR-005

**Subtask 5.1 — Implement Foster Placement Scheduling and Tracking**

Provide scheduling and tracking functionality for foster placements.

### TASK 6 — NFR-001
**Implement Pet Search Performance and Security**

- Ensure search responds efficiently while maintaining security.
- **Priority:** High
- **Parent:** NFR-001

**Subtask 6.1 — Optimize and Secure Pet Search**

Optimize search operations for efficient response times and apply appropriate security controls.

### TASK 7 — NFR-002
**Implement Authorized Access to Sensitive Records**

- Implement access control to ensure sensitive records are available only to authorized users.
- **Priority:** High
- **Parent:** NFR-002

**Subtask 7.1 — Implement Access Control for Sensitive Records**

Implement authorization checks to restrict access to sensitive adoption and animal records.

---

# 4. 🗺️ Final Backlog Hierarchy

```text
FR-001
├── Story 1.1 — Record Animal Medical Intake Information
├── Story 1.2 — Record Animal Vaccination Information
└── Task 1
    └── Subtask 1.1

FR-002
├── Story 2.1 — Select Animal for Adoption
├── Story 2.2 — Submit Pet Adoption Application
└── Task 2
    └── Subtask 2.1

FR-003
├── Story 3.1 — Complete Adopter Screening Questionnaire
└── Task 3
    └── Subtask 3.1

FR-004
├── Story 4.1 — Review Adoption Application
└── Task 4
    └── Subtask 4.1

FR-005
├── Story 5.1 — Manage Foster Home Placement Timeline
└── Task 5
    └── Subtask 5.1

NFR-001
├── Story 6.1 — Search Pets with Multiple Filters
└── Task 6
    └── Subtask 6.1

NFR-002
├── Story 7.1 — Protect Adoption Application Information
└── Task 7
    └── Subtask 7.1
```

---

# 5. 🟦 Kanban Space

The Kanban submission documents:

- Seven Epics
- Nine User Stories
- Seven Tasks
- Seven Subtasks
- Final Kanban workflow

The final Kanban board uses the workflow columns:

**Backlog → Selected for Development → In Progress → Done**

The final board is included in the [Kanban evidence PDF](<kanban_Ahana Srinivas Sivaram_PES1UG24CS910.pdf>).

📄 **Full evidence:**  
[`kanban_Ahana Srinivas Sivaram_PES1UG24CS910.pdf`](<kanban_Ahana Srinivas Sivaram_PES1UG24CS910.pdf>)

---

# 6. 🟪 Scrum Space

The Scrum submission documents:

- Epic creation
- User Stories and story-point estimates
- Implementation Tasks
- Subtasks
- Sprint 1 backlog
- Sprint start
- Progressive sprint execution
- Sprint completion
- Burndown chart
- Completed work items
- Reflection questions

Sprint 1 contains **16 planned work items** and a **49 story-point estimate** across the User Stories.

The Sprint 1 backlog and burndown evidence are included in the [Scrum evidence PDF](<scrum_Ahana Srinivas Sivaram_PES1UG24CS910.pdf>).

📄 **Full evidence:**  
[`scrum_Ahana Srinivas Sivaram_PES1UG24CS910.pdf`](<scrum_Ahana Srinivas Sivaram_PES1UG24CS910.pdf>)

---

# 7. 🐛 Bug Tracking

Seven bugs were documented and related to the corresponding requirements.

| Bug | Issue | Related Requirement | Priority |
|---|---|---|---|
| **BUG 1** | Animal medical intake record cannot be saved | FR-001 | High |
| **BUG 2** | Adoption application cannot be submitted | FR-002 | High |
| **BUG 3** | Screening questionnaire accepts incomplete responses | FR-003 | High |
| **BUG 4** | Shelter staff cannot review submitted adoption application | FR-004 | High |
| **BUG 5** | Foster placement timeline displays incorrect dates | FR-005 | Medium |
| **BUG 6** | Pet search takes too long with multiple filters | NFR-001 | Medium |
| **BUG 7** | Unauthorized users can access sensitive adoption records | NFR-002 | Highest |

The bug-tracking submission documents the backlog, board, bug details, and requirement relationships.

The bug-tracking board is included in the [bug-tracking evidence PDF](<bug tracking_Ahana Srinivas Sivaram_PES1UG24CS910.pdf>).

📄 **Full evidence:**  
[`bug tracking_Ahana Srinivas Sivaram_PES1UG24CS910.pdf`](<bug tracking_Ahana Srinivas Sivaram_PES1UG24CS910.pdf>)

---

# 8. 📦 Lab 2 Deliverables

| File | Purpose |
|---|---|
| `kanban_Ahana Srinivas Sivaram_PES1UG24CS910.pdf` | Kanban backlog, hierarchy, workflow, and final board |
| `scrum_Ahana Srinivas Sivaram_PES1UG24CS910.pdf` | Scrum backlog, Sprint 1, execution, burndown, and reflection |
| `bug tracking_Ahana Srinivas Sivaram_PES1UG24CS910.pdf` | Bug backlog, bug board, bug details, and relationships |
| Evidence PDFs | Kanban, Scrum, burndown, and bug-tracking screenshots |

---

## 🔗 Relationship to Lab 1

Lab 2 uses the requirements established in Lab 1 as the basis for its Agile backlog.

For example:

```text
Lab 1 Requirement
        ↓
Lab 2 Epic
        ↓
User Story
        ↓
Task
        ↓
Subtask
```

The seven requirement-level Epics preserve the same FR/NFR identifiers used in Lab 1.

---

## 🔗 Relationship to Lab 3

The backlog identifies the major functional areas that later appear as architectural components/services in Lab 3, including:

- Pet Search
- Adoption Application
- Screening
- Medical Records
- Foster Placement
- Identity & Access
- Order Management
- Payment

---

## ✅ Lab 2 Outcome

Lab 2 demonstrates how the requirements were transformed into an Agile planning structure and simulated through Kanban and Scrum workflows, while also tracking defects against the corresponding requirements.
