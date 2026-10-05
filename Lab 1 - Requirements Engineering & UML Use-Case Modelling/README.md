# Lab 1 — Requirements Engineering & UML Use-Case Modelling

## Pet Adoption & Shelter Management System

**Student:** Ahana Srinivas Sivaram  
**SRN:** PES1UG24CS910  
**Section:** H  
**Problem Statement:** #57 – Pet Adoption & Shelter Management System

---

## 🌟 Overview

Lab 1 establishes the **requirements and behavioural model** for the Pet Adoption & Shelter Management System.

The system is an animal shelter management portal that tracks rescue medical intake histories, prospective adopter screening questionnaires, and foster-home placement timelines. The primary actors are **Adoption Applicant** and **Shelter Staff**.

This lab translates the problem statement into a structured requirements set and UML use-case model, followed by detailed use-case flow specifications and requirements traceability.

---

## 🎯 Objectives

The Lab 1 work covers:

- Analysing Problem Statement #57
- Defining exactly **5 Functional Requirements**
- Defining **2 Non-Functional Requirements**
- Assigning priorities and acceptance criteria
- Identifying system actors and use cases
- Modelling `«include»` and `«extend»` relationships
- Documenting main, alternate, and exception flows
- Preparing a Requirements Traceability Matrix

---

## 📋 Requirements

The complete requirements are maintained in:

**[`Requirements/Requirements_Table.xlsx`](<Requirements/Requirements_Table.xlsx>)**

### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| **FR-001** | Record animal vaccination and medical intake information and update availability to “Ready for Adoption” | High |
| **FR-002** | Allow an Adoption Applicant to submit an adoption application for an available animal | High |
| **FR-003** | Allow an Adoption Applicant to complete the required adopter screening questionnaire | High |
| **FR-004** | Allow Shelter Staff to review submitted adoption applications and record approval/rejection | High |
| **FR-005** | Allow Shelter Staff to assign an animal to a foster home and record the foster placement timeline | Medium |

### Non-Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| **NFR-001** | Support multi-attribute pet search using Species, Age, Breed, and Good with Kids, with a target page response below 200 ms under the specified load/security conditions | High |
| **NFR-002** | Restrict access to animal medical records and adoption application information to authorized Shelter Staff | High |

Each requirement in the spreadsheet contains its **Type, Description, Priority, Acceptance Criteria, and Rationale**.

---

## 👥 Actors

The system has two primary actors:

1. **Adoption Applicant**
2. **Shelter Staff**

---

## 🔄 UML Use-Case Model

The use-case model represents the major interactions between the actors and the system.

### Main Use Cases

- View / Search Available Pets
- Submit Adoption Application
- Complete Screening Questionnaire
- Review Adoption Application
- Request Additional Information

### UML Relationships

- **Submit Adoption Application** `«include»` **Complete Screening Questionnaire**
- **Request Additional Information** `«extend»` **Review Adoption Application**

The diagrams are available in the **UML - Main and Alternate** folder.

### Main Flow

![Main Flow Use-Case Diagram](<UML - Main and Alternate/Main Flow Use Case Diagram.png>)

### Alternate Flow

![Alternate Flow Use-Case Diagram](<UML - Main and Alternate/Alternate Flow Use Case Diagram.png>)

Editable `.drawio` versions of both diagrams are also included in the same folder.

---

## 📝 Use-Case Flow Specifications

The detailed flow documents are stored in:

**[`Use Case Flow/`](<Use Case Flow/>)**

### Main Flow

[`Main Flow.docx`](<Use Case Flow/Main Flow.docx>)

Documents the normal successful adoption-application flow, including:

- Preconditions
- Postconditions
- Main Success Scenario
- Alternate Flow

### Alternate Flow

[`Alternate Flow.docx`](<Use Case Flow/Alternate Flow.docx>)

Documents the alternate scenario in which the adoption applicant selects a different available animal during the adoption process.

### Exception Flow

[`Exception Flow.docx`](<Use Case Flow/Exception Flow.docx>)

Documents the system/database failure scenario that may occur while saving an adoption application.

---

## 🔗 Requirements Traceability Matrix

[`Requirements Traceability Matrix (RTM).md`](<../Requirements Traceability Matrix (RTM).md>) provides traceability from the defined requirements through the functional/design and verification structure.

The RTM covers:

- Requirement ID
- Requirement description
- Requirement type
- Priority
- Use-case / functional area
- Design module
- Implementation unit
- Test case ID
- Acceptance test ID
- Status

This provides a structured link between requirements and later Software Engineering activities.

---

## 📦 Lab 1 Deliverables

| File / Folder | Purpose |
|---|---|
| `Requirements/Requirements_Table.xlsx` | Complete requirements table |
| `../Requirements Traceability Matrix (RTM).md` | Requirements Traceability Matrix |
| `UML - Main and Alternate/` | Main and alternate UML use-case diagrams and editable draw.io files |
| `Use Case Flow/Main Flow.docx` | Main use-case flow |
| `Use Case Flow/Alternate Flow.docx` | Alternate use-case flow |
| `Use Case Flow/Exception Flow.docx` | Exception flow |
| `Pet Adoption Shelter Management System.pdf` | Lab 1 consolidated document |
| `57_SE_Lab1_SE_Problem_Statements.pdf` | Problem statement reference |

---

## 🗂️ Folder Structure

```text
Lab 1 - Requirements Engineering & UML Use-Case Modelling/
│
├── README.md
├── Pet Adoption Shelter Management System.pdf
│
├── Requirements/
│   └── Requirements_Table.xlsx
│
├── UML - Main and Alternate/
│   ├── Main Flow Use Case Diagram.drawio
│   ├── Main Flow Use Case Diagram.png
│   ├── Alternate Flow Use Case Diagram.drawio
│   └── Alternate Flow Use Case Diagram.png
│
└── Use Case Flow/
    ├── Main Flow.docx
    ├── Alternate Flow.docx
    └── Exception Flow.docx
```

---

## ✅ Lab 1 Outcome

Lab 1 establishes the project's requirements baseline and behavioural model. The outputs from this lab form the foundation for the Agile backlog created in **Lab 2** and the architectural design developed in **Lab 3**.
