# Requirements Traceability Matrix (RTM)

## Project: Pet Adoption & Shelter Management System

The Requirements Traceability Matrix (RTM) establishes traceability between the identified requirements and their corresponding design, implementation, and testing artifacts.

| Req ID      | Requirement                                                                                                                                                          | Type           | Priority | Use Case / Functional Area                         | Design Module                           | Implementation Unit               | Test Case ID | Acceptance Test ID | Status  |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | -------- | -------------------------------------------------- | --------------------------------------- | --------------------------------- | ------------ | ------------------ | ------- |
| **FR-001**  | The system shall allow Shelter Staff to log animal vaccination and medical intake records and update the animal's availability status to **Ready for Adoption**.     | Functional     | High     | Manage Animal Medical Intake & Vaccination Records | Animal Medical & Vaccination Management | Animal Medical/Vaccination Module | TC-001       | AT-001             | Planned |
| **FR-002**  | The system shall allow an Adoption Applicant to submit an adoption application for an animal marked as available.                                                    | Functional     | High     | Submit Pet Adoption Application                    | Adoption Application Management         | Adoption Application Module       | TC-002       | AT-002             | Planned |
| **FR-003**  | The system shall allow an Adoption Applicant to complete the required adopter screening questionnaire as part of the adoption application.                           | Functional     | High     | Complete Adopter Screening Questionnaire           | Adopter Screening Management            | Screening Questionnaire Module    | TC-003       | AT-003             | Planned |
| **FR-004**  | The system shall allow Shelter Staff to review submitted adoption applications and record an approval or rejection decision.                                         | Functional     | High     | Review & Decide on Adoption Application            | Application Review Management           | Application Review Module         | TC-004       | AT-004             | Planned |
| **FR-005**  | The system shall allow Shelter Staff to assign an animal to a foster home and record the foster placement timeline.                                                  | Functional     | Medium   | Manage Foster Home Placement Timeline              | Foster Placement Management             | Foster Placement Module           | TC-005       | AT-005             | Planned |
| **NFR-001** | The pet search catalog shall support multi-attribute filtering using **Species, Age, Breed, and Good with Kids**, with a page response time of less than **200 ms**. | Non-Functional | High     | Search Pets with Multiple Filters                  | Pet Search & Filtering                  | Pet Search Module                 | TC-006       | AT-006             | Planned |
| **NFR-002** | The system shall restrict access to animal medical records and adoption application information to authorized Shelter Staff.                                         | Non-Functional | High     | Protect Sensitive Records                          | Authentication & Authorization          | Access Control Module             | TC-007       | AT-007             | Planned |

---

## Traceability Details

### FR-001 — Manage Animal Medical Intake and Vaccination Records

**Requirement:**
The system shall allow Shelter Staff to record animal medical intake and vaccination information and update the animal's availability status to **Ready for Adoption**.

**Traces to:**

* Design: Animal Medical & Vaccination Management
* Implementation: Animal Medical/Vaccination Module
* Test Case: TC-001
* Acceptance Test: AT-001

**Verification:**

* Staff can record medical intake information.
* Staff can record vaccination information.
* Animal status changes to **Ready for Adoption** when the required medical conditions are satisfied.
* An animal under medical quarantine cannot be marked available.

---

### FR-002 — Submit Pet Adoption Application

**Requirement:**
The system shall allow an Adoption Applicant to submit an adoption application for an available animal.

**Traces to:**

* Design: Adoption Application Management
* Implementation: Adoption Application Module
* Test Case: TC-002
* Acceptance Test: AT-002

**Verification:**

* Applicant can select an available animal.
* Applicant can submit the application.
* Application is stored and linked to the selected animal.
* Application cannot be submitted for an unavailable animal.

---

### FR-003 — Complete Adopter Screening Questionnaire

**Requirement:**
The system shall allow an Adoption Applicant to complete the required screening questionnaire.

**Traces to:**

* Design: Adopter Screening Management
* Implementation: Screening Questionnaire Module
* Test Case: TC-003
* Acceptance Test: AT-003

**Verification:**

* Mandatory screening questions are displayed.
* Applicant can provide responses.
* Responses are stored with the adoption application.
* Application cannot proceed without mandatory screening information.

---

### FR-004 — Review & Decide on Adoption Application

**Requirement:**
The system shall allow Shelter Staff to review submitted adoption applications and record approval or rejection.

**Traces to:**

* Design: Application Review Management
* Implementation: Application Review Module
* Test Case: TC-004
* Acceptance Test: AT-004

**Verification:**

* Shelter Staff can view submitted applications.
* Staff can approve an application.
* Staff can reject an application.
* An application cannot be approved or rejected before it has been submitted.

---

### FR-005 — Manage Foster Home Placement Timeline

**Requirement:**
The system shall allow Shelter Staff to assign an animal to a foster home and record the foster placement timeline.

**Traces to:**

* Design: Foster Placement Management
* Implementation: Foster Placement Module
* Test Case: TC-005
* Acceptance Test: AT-005

**Verification:**

* Staff can select an animal.
* Staff can assign a foster home.
* Start date is recorded.
* Expected end date is recorded.
* Foster placement cannot be created without a foster home and start date.

---

### NFR-001 — Pet Search Performance and Filtering

**Requirement:**
The pet search catalog shall support filtering by Species, Age, Breed, and Good with Kids while maintaining a page response time below **200 ms**.

**Traces to:**

* Design: Pet Search & Filtering
* Implementation: Pet Search Module
* Test Case: TC-006
* Acceptance Test: AT-006

**Verification:**

* Multiple search filters can be applied simultaneously.
* Correct animals are returned based on the selected filters.
* Search response time is below 200 ms under the defined test conditions.

---

### NFR-002 — Authorized Access to Sensitive Records

**Requirement:**
The system shall restrict access to animal medical records and adoption application information to authorized Shelter Staff.

**Traces to:**

* Design: Authentication & Authorization
* Implementation: Access Control Module
* Test Case: TC-007
* Acceptance Test: AT-007

**Verification:**

* Authorized Shelter Staff can access sensitive records.
* Unauthorized users are denied access.
* Unauthorized users cannot modify sensitive records.

---

## Traceability Summary

| Category                                       | Count |
| ---------------------------------------------- | ----: |
| Functional Requirements                        |     5 |
| Non-Functional Requirements                    |     2 |
| **Total Requirements**                         | **7** |
| Requirements with Design Traceability          |     7 |
| Requirements with Implementation Traceability  |     7 |
| Requirements with Test Traceability            |     7 |
| Requirements with Acceptance Test Traceability |     7 |

**Traceability Coverage: 100%**

---

## Traceability Flow

```text
Requirement
    ↓
Use Case / Functional Area
    ↓
Design Module
    ↓
Implementation Unit
    ↓
Test Case
    ↓
Acceptance Test
```

This RTM provides both **forward traceability** from requirements to implementation/testing and **backward traceability** from testing artifacts back to their originating requirements.
