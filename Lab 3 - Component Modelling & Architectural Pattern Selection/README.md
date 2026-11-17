# Lab 3 — Component Modelling & Architectural Pattern Selection

## Pet Adoption & Shelter Management System

**Student:** Ahana Srinivas Sivaram  
**SRN:** PES1UG24CS910  
**Section:** H  
**Problem Statement:** #57 – Pet Adoption & Shelter Management System

---

## 🌟 Overview

Lab 3 converts the system requirements and workflows into a **component-level architectural model**.

After comparing the architectural styles specified in the lab, the selected architecture for the Pet Adoption & Shelter Management System is **Microservices Architecture**.

The final UML component diagram represents independently deployable services, portals, ports, provided interfaces, required interfaces, assembly connectors, dependencies, and REST/HTTPS service communication.

---

## 🎯 Lab 3 Objectives

The lab focuses on:

- Comparing **Layered, Microservices, and Client-Server** architectures
- Selecting an architecture based on the system requirements
- Modelling components using proper UML notation
- Showing provided and required interfaces
- Showing component dependencies and interactions
- Considering security and performance implications

---

# 1. 🏗️ Architectural Choice

## Comparison of the Three Architectural Styles

| Style | Fit for this system | Main trade-off |
|---|---|---|
| **Layered** | Separates presentation, business logic, and data access, which is straightforward for a system with a small, uniform workload. | Pet search and staff-only functions would share the same application layers and deployment, limiting independent scaling and release of the distinct capabilities in this scenario. |
| **Client-Server** | Gives applicant and staff clients a central server for shared services and data. | A centralized server is simple to reason about, but it couples the different workflows to one server tier and can constrain independent scaling of the high-demand pet search service. |
| **Microservices** | Maps pet search, applications, screening, medical records, and foster placement to separately deployable services with explicit APIs. | It supports independent scaling and service boundaries, but adds network, deployment, and data-consistency complexity. |

Microservices is selected because the requirements describe distinct capabilities and a specific performance target for pet search. Its independent scaling and service boundaries better fit those needs, while the additional operational complexity is a trade-off to manage.

## Microservices Architecture

The system is represented as independently deployable services behind two portals:

- Adoption Applicant Portal
- Shelter Staff Portal

The domain/service components include:

- Identity & Access Service
- Pet Search Service
- Adoption Application Service
- Screening Service
- Medical Records Service
- Foster Placement Service
- Order Manager
- Payment Service

The services communicate through defined REST/HTTPS APIs.

---

# 2. 🧩 Component Diagram

![Pet Adoption & Shelter Management System – Microservices Architecture](Component%20Diagram.png)

The diagram uses:

- `<<component>>` notation
- Ports
- Provided-interface **lollipops**
- Required-interface **sockets**
- Assembly connectors
- `<<use>>` dependencies
- Data-flow/protocol labels
- A `<<subsystem>> Domain Microservices (grouping)` boundary

---

# 3. 🔌 Interfaces and Service Interactions

The major interfaces represented in the component diagram are:

| Interface | Interaction |
|---|---|
| **Pet Search API** | Adoption Applicant Portal ↔ Pet Search Service |
| **Identity API** | Applicant/Staff portals ↔ Identity & Access Service |
| **Pet Availability API** | Pet Search Service → Adoption Application Service |
| **Adoption Application API** | Applicant Portal → Adoption Application Service |
| **Application Review API** | Staff Portal → Adoption Application Service |
| **Screening API** | Adoption Application Service ↔ Screening Service |
| **Adoption Order API** | Adoption Application Service ↔ Order Manager |
| **Medical Records API** | Staff Portal ↔ Medical Records Service |
| **Foster Placement API** | Staff Portal ↔ Foster Placement Service |
| **Payment Processing API** | Order Manager ↔ Payment Service |

The interfaces are labelled with **REST/HTTPS** and include representative request/response data flows.

---

# 4. 📐 UML Component Notation

The component diagram follows the UML notation required by the lab:

### Component

A rectangle with the `<<component>>` stereotype represents a portal or microservice.

### Provided Interface

A **lollipop/circle** represents a service offered by a component.

### Required Interface

A **socket/semicircle** represents a service required by a component.

### Ports

Small squares on component boundaries represent interaction points through which interfaces connect.

### Assembly Connectors

Solid connectors join required interfaces to provided interfaces.

### Usage Dependency

Dashed arrows with `<<use>>` represent actor usage of the portals.

---

# 5. 🔐 Security Advantage

Service boundaries keep sensitive information behind controlled interfaces.

Medical records and adoption-application review functionality are exposed through their own APIs, while both portals authenticate through the **Identity & Access Service**.

This allows access to sensitive information to be restricted to authorized Shelter Staff as required by **NFR-002**.

Payment handling is also isolated within the **Payment Service**.

---

# 6. ⚡ Performance Benefit

**NFR-001** requires multi-attribute pet search to achieve a target response time below 200 ms under the specified conditions.

With Microservices Architecture, the **Pet Search Service** can be scaled, cached, and optimized independently without scaling the rest of the system.

This is useful because pet search is expected to be used by many public applicants, while services such as Medical Records and Foster Placement primarily support Shelter Staff workflows.

---

# 7. 💡 Scenario-Related Reasons

### Reason 1 — Separate workflows map to separate services

The requirements identify distinct capabilities such as:

- Pet search
- Adoption application submission
- Adopter screening
- Application review
- Medical records
- Foster placement

Separating these responsibilities into services means changes to one capability can be made without directly modifying unrelated services.

### Reason 2 — Workloads are uneven

Pet search has a specific performance target and can receive significantly different traffic from internal shelter operations.

Microservices allow the Pet Search Service to be deployed and scaled independently.

---

# 8. 🔄 Key Workflow

A simplified adoption workflow through the architecture is:

```text
Adoption Applicant
        │
        ▼
Adoption Applicant Portal
        │
        ├── Pet Search API ──────────► Pet Search Service
        │                                  │
        │                                  └── Pet Availability API
        │
        ▼
Adoption Application Service
        │
        ├── Screening API ───────────► Screening Service
        │
        └── Adoption Order API ──────► Order Manager
                                            │
                                            └── Payment Processing API
                                                   │
                                                   ▼
                                            Payment Service
```

Shelter Staff independently interact with:

```text
Shelter Staff Portal
        │
        ├── Identity API ────────────► Identity & Access Service
        ├── Medical Records API ────► Medical Records Service
        └── Foster Placement API ───► Foster Placement Service
```

---

# 9. 📄 Written Justification

The complete one-page architectural justification is available here:

**[`Lab3_Written Justification.pdf`](<Lab3_Written Justification.pdf>)**

It documents:

- Architectural choice
- Two scenario-related reasons
- Security advantage
- Performance benefit

---

# 10. 📦 Lab 3 Deliverables

| File | Purpose |
|---|---|
| `Component Diagram.png` | Final UML component diagram |
| `Lab3_Written Justification.pdf` | One-page architecture justification |
| `Lab3_Component_Diagram_BW.drawio` | Editable UML component diagram |
| `README.md` | Lab documentation |

---

## 🗂️ Folder Structure

```text
Lab 3 - Component Modelling & Architectural Pattern Selection/
│
├── README.md
├── Component Diagram.png
├── Lab3_Written Justification.pdf
└── Lab3_Component_Diagram_BW.drawio
```

---

## ✅ Lab 3 Outcome

Lab 3 produces the final architectural view of the Pet Adoption & Shelter Management System.

The selected Microservices Architecture separates the system into independently deployable services and uses explicit interfaces to connect the services while addressing the system's security and performance requirements.
