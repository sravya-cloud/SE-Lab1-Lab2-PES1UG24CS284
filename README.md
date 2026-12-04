# Software Engineering Lab – Lab 1 & Lab 2

**Problem Statement #38 – Dropshipping Inventory & Order Orchestrator**

**Name:** Mutnuri Nagavalli Sri Sravya
**SRN:** PES1UG24CS284
**Course:** Software Engineering Lab, Dept. of CSE, PES University

## Overview

An automated e-commerce backend that ingests storefront (Shopify/WooCommerce) order webhooks, verifies third-party supplier stock in real time, splits multi-vendor orders, dispatches supplier purchase orders and tracks shipment tracking numbers.

**Actors:** E-Commerce Platform, E-Store Owner, Supplier Partner

## Lab 1 – Requirements Engineering & UML Use-Case Modelling

### Deliverables

| # | Deliverable | Files |
|---|---|---|
| 1 | Requirements Table (FR-001 to FR-005, NFR-001 & NFR-002) with Requirements Traceability Matrix | `Lab1_Requirements_Table.docx`, `Lab1_Requirements_Table.pdf` |
| 2 | UML Use-Case Diagram (actors, use cases UC-01 to UC-07, «include» and «extend») | `Lab1_UseCase_Diagram.pdf`, `Lab1_UseCase_Diagram.drawio` |
| 3 | Use-Case Flow Specification – UC-01 Receive & Process Order (Preconditions, Postconditions, Main Success Scenario, Alternate Flows) | `Lab1_UseCase_Flow_UC01.docx`, `Lab1_UseCase_Flow_UC01.pdf` |

### Use Cases

| ID | Use Case | Requirement |
|---|---|---|
| UC-01 | Receive & Process Order | FR-001, NFR-001 |
| UC-02 | Verify Supplier Inventory («include» from UC-01) | FR-001 |
| UC-03 | Dispatch Supplier Purchase Order («include» from UC-01) | FR-001 |
| UC-04 | Split Multi-Vendor Order («extend» UC-01) | FR-002 |
| UC-05 | Update Order Status | FR-003 |
| UC-06 | Track Shipment | FR-004 |
| UC-07 | View Order & Fulfillment Status | FR-005 |

The `.drawio` file can be opened at [app.diagrams.net](https://app.diagrams.net).

## Lab 2 – Agile Backlog Creation & Sprint Simulation in Jira

Jira Scrum project **Dropshipping Inventory & Order Orchestrator** (key: DIOO), built from the Lab 1 requirements.

| # | Deliverable | Files |
|---|---|---|
| 1 | Epics, User Stories, priorities and story points; screenshots of backlog, sprint boards and burndown charts; reflection answers | `Lab2_Jira_Report.pdf`, `Lab2_Jira_Report.docx` |

### Epics

| Epic | Name | Story Points |
|---|---|---|
| DIOO-1 | Order Ingestion & Supplier Fulfillment | 26 |
| DIOO-2 | Order Tracking & Fulfillment Visibility | 11 |
| DIOO-3 | Platform Performance & Reliability | 8 |

### Sprints

| Sprint | Duration | Committed | Completed |
|---|---|---|---|
| DIOO Sprint 1 | 1 week | 23 SP (4 stories) | 23 SP |
| DIOO Sprint 2 | 1 week | 22 SP (5 stories) | 22 SP |
