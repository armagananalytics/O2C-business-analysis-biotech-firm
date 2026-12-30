---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed]
---
# Stakeholder Map & RACI — O2C Health Check

- Problem: HCB's DSO deterioration requires cross-functional alignment; unclear ownership of pricing, delivery proof, and dispute resolution leads to blame-shifting between departments.
- My contribution: Identified stakeholders through org chart review and workshop attendance logs; defined RACI (Responsible-Accountable-Consulted-Informed) for each O2C subprocess; designed communication plan for Health Check and remediation phases.
- Review first: [[08-traceability-matrix.csv|Traceability Matrix]] — stakeholder ownership traces to requirements and test scenarios.

## Summary

**Key insight:** No single owner for "invoice accuracy" — pricing sits with Sales/Contracts, master data with IT/Finance, billing with Finance, delivery proof with Logistics. This fragmentation is a root cause of DSO drift.

**Decision owner:** Steering Committee — approves 90-day plan budget and go/no-go gates.

**Process owner:** Head of Order-to-Cash (or equivalent, e.g., Finance Operations Manager) — accountable for DSO KPI, remediation execution.

## Stakeholder Register

| ID    | Role / Group                | Department           | Interest Level | Influence Level | Key Concerns                                                                                                                                     | Communication Need                                     |
| ----- | --------------------------- | -------------------- | -------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| SH-01 | VP Finance / CFO            | Finance              | High           | High            | DSO, cash flow, audit compliance, project ROI                                                                                                    | Steering committee (bi-weekly), go/no-go decisions     |
| SH-02 | Head of O2C                 | Finance / Operations | High           | High            | Process efficiency, team workload, KPI ownership                                                                                                 | Weekly sync, escalation path                           |
| SH-03 | AR Team Lead                | Finance              | High           | Medium          | Dispute volume, cash application effort, dunning effectiveness                                                                                   | Daily standup (remediation), weekly review             |
| SH-04 | Billing Specialist          | Finance              | High           | Medium          | Invoice accuracy, output management, e-invoicing compliance                                                                                      | Workshop participant, UAT tester                       |
| SH-05 | Credit Manager              | Finance              | Medium         | High            | Credit limit adherence, risk class accuracy, blocked orders                                                                                      | Monthly review, ad-hoc for high-risk customers         |
| SH-06 | Sales Director              | Sales                | High           | High            | Revenue recognition timing, customer satisfaction, contract adherence                                                                            | Monthly business review, contract change notifications |
| SH-07 | Key Account Managers        | Sales                | Medium         | Medium          | Customer-specific pricing, rebate agreements, dispute escalation                                                                                 | Bi-weekly sync during remediation                      |
| SH-08 | Contracts / Pricing Admin   | Sales / Legal        | High           | Medium          | Contract master data quality, price condition maintenance, version control                                                                       | Weekly data quality report, change request process     |
| SH-09 | Logistics / Warehouse Lead  | Supply Chain         | High           | Medium          | Delivery proof (ePOD), temperature logs, customs docs, return processing                                                                         | Daily integration monitoring, exception escalation     |
| SH-10 | IT / SAP Basis              | IT                   | Medium         | High            | System configuration, transport management, integration stability                                                                                | Transport approval, production support                 |
| SH-11 | SAP Functional Lead (SD/FI) | IT / Finance         | High           | High            | Fit-Gap resolution, configuration, test script execution                                                                                         | Daily during Explore/Realize, UAT coordination         |
| SH-12 | Master Data Governance      | IT / Finance         | Medium         | High            | Customer/vendor/material master quality, duplication, authorization                                                                              | Monthly data quality scorecard                         |
| SH-13 | Senior Management / Board   | Executive            | Medium         | High            | Strategic alignment, budget, risk, regulatory reporting                                                                                          | Monthly dashboard, quarterly steering                  |
| SH-14 | External Auditor            | External             | Low            | Medium          | Audit trail completeness, revenue recognition compliance, GTN documentation                                                                      | Annual audit, ad-hoc evidence requests                 |
| SH-15 | Finance Controller          | Finance              | High           | Medium          | GTN accrual variance, monthly rebate/chargeback settlement, revenue cutoff                                                                       | Monthly close review, variance alerts, UAT tester      |
| SH-16 | Sales Order Processor       | Sales / Operations   | High           | Low             | Automatic contract pricing at order entry, fewer manual overrides                                                                                | Workshop participant, UAT tester, super-user training  |
| SH-17 | Treasury Lead               | Finance              | Medium         | Medium          | Collection uncertainty around disputed invoices, combined with unapplied cash from unmatched payments, distorts short-term cash flow forecasting | Real-time cash visibility updates.                     |

## RACI Matrix — O2C Subprocesses


|**Subprocess**|**VP Finance**|**Head O2C**|**AR Lead**|**Billing**|**Credit Mgr**|**Fin. Ctrl**|**Sales Dir**|**KAM**|**Order Proc.**|**Contracts**|**Logistics**|**IT/SAP**|**Master Data**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|**Customer Master Setup**|I|A|C|C|C|I|C|I|I|C|I|C|**R**|
|**Contract & Price Maintenance**|I|A|I|C|I|C|C|C|I|**R**|I|C|C|
|**Credit Limit & Risk Class**|I|A|C|I|**R**|I|C|I|I|I|I|C|C|
|**Order Entry & Pricing**|I|A|I|C|C|I|C|C|**R**|C|I|C|I|
|**Delivery & Proof Capture**|I|A|I|I|I|I|C|I|I|I|**R**|C|I|
|**Billing & Invoice Output**|I|A|C|**R**|I|I|C|I|I|C|I|C|I|
|**GTN Accrual (Rebate/Chargeback)**|A|C|C|C|I|**R**|C|C|I|C|I|C|I|
|**Revenue Recognition**|A|C|C|C|I|**R**|I|I|I|C|I|C|I|
|**Dispute Management**|I|A|**R**|C|I|C|C|C|I|C|C|C|I|
|**Cash Application**|I|A|**R**|C|I|I|I|I|I|I|I|C|I|
|**Dunning & Collections**|I|A|**R**|I|C|I|C|C|I|I|I|C|I|
|**DSO Reporting & Analysis**|A|**R**|C|I|I|C|C|I|I|I|I|C|I|

**Legend:** R = Responsible (does the work), A = Accountable (decides & owns outcome), C = Consulted (provides input), I = Informed (kept updated).


### Dispute-Type Ownership & SLA Matrix (BR-07)

Confirmed in the 2026-02-19 Fit-to-Standard workshop. All SLA timers run hourly or event-driven from routing through resolution (`T_Collab` + `T_Resolve`), triggering non-interrupting escalation at 80% of the SLA.

| Dispute Code | Owner (R — Responsible)            | Accountable (A)  | Consulted (C)                                      | SLA (Days) | 80% Escalation Trigger |
| ------------ | ---------------------------------- | ---------------- | -------------------------------------------------- | ---------- | ---------------------- |
| PRICING      | Contracts / Pricing Admin (SH-08)  | Head O2C (SH-02) | AR Team Lead (SH-03), KAM (SH-07)                  | 5          | 4.0 days (96 h)        |
| POD_MISSING  | Logistics / Warehouse Lead (SH-09) | Head O2C (SH-02) | AR Team Lead (SH-03), Billing Specialist (SH-04)   | 3          | 2.4 days (57.6 h)      |
| QUALITY      | Logistics / Warehouse Lead (SH-09) | Head O2C (SH-02) | AR Team Lead (SH-03), KAM (SH-07)                  | 10         | 8.0 days (192 h)       |
| GTN_VARIANCE | Finance Controller (SH-15)         | Head O2C (SH-02) | Contracts / Pricing Admin (SH-08), AR Lead (SH-03) | 10         | 8.0 days (192 h)       |
| TERMS        | AR Team Lead (SH-03)               | Head O2C (SH-02) | Billing Specialist (SH-04), Credit Manager (SH-05) | 10         | 8.0 days (192 h)       |
| OTHER        | AR Team Lead (SH-03)               | Head O2C (SH-02) | KAM (SH-07), Billing Specialist (SH-04)            | 10         | 8.0 days (192 h)       |

## Communication Plan

| Forum                    | Frequency        | Participants                                                                | Purpose                                                  | Owner                  |
| ------------------------ | ---------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------- |
| Steering Committee       | Bi-weekly        | SH-01, SH-02, SH-13                                                         | Go/no-go, budget, risk escalation, strategic decisions   | Head O2C               |
| O2C Remediation Standup  | Daily (30 min)   | SH-02, SH-03, SH-04, SH-09, SH-11                                           | Blockers, integration status                             | Head O2C               |
| Fit-to-Standard Workshop | 5 days (Explore) | SH-02, SH-03, SH-04, SH-05, SH-06, SH-08, SH-09, SH-11, SH-12, SH-15, SH-17 | Process walkthrough, gap identification, solution design | SAP Functional Lead    |
| UAT Coordination         | Weekly (Realize) | SH-03, SH-04, SH-05, SH-06, SH-07, SH-08, SH-09, SH-11, SH-15, SH-16, SH-17 | Test script review, defect triage, sign-off              | Head O2C               |
| Data Quality Review      | Monthly          | SH-12, SH-03, SH-04, SH-08, SH-11                                           | Master data health, duplication, authorization conflicts | Master Data Governance |
| Executive Dashboard      | Monthly          | SH-01, SH-02, SH-13, SH-15                                                  | KPI trends, project health, risk heatmap                 | Head O2C               |

## Change Management Stakeholders

| Group                  | Impact                                                        | Resistance Risk                             | Mitigation                                                      |
| ---------------------- | ------------------------------------------------------------- | ------------------------------------------- | --------------------------------------------------------------- |
| AR Clerks              | High — new cash application, dispute workflow                 | Medium — fear of automation replacing roles | Super-user program; reposition to exception handling & analysis |
| Billing Specialists    | Medium — standart SAP Condition Technique, e-invoicing output | Low — reduces manual rework                 | Hands-on training in sandbox; quick wins demonstrated early     |
| Key Account Managers   | Medium — dispute portal, contract visibility                  | Medium — accustomed to email escalation     | Self-service portal demo; SLA transparency                      |
| Logistics Team         | Low — ePOD integration (mostly IT-led)                        | Low — improves their visibility             | Early involvement in integration testing                        |
| Credit Team            | Low — enhanced risk class, automated blocks                   | Low — better tools                          | Configuration walkthrough; rule transparency                    |
| Finance Controllers    | Medium — automated GTN accrual & cutoff                       | Low — replaces manual Excel reconciliation  | Variance report walkthrough; parallel close validation          |
| Sales Order Processors | Medium — automated pricing & dual-approval                    | Low — eliminates manual price lookups       | Sandbox order-entry training; clear override escalation guide   |

## Workshop Log

| Date       | Workshop                  | Participants (SH-IDs)                      | Outcome                                                                          |
| ---------- | ------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------- |
| 2026-01-15 | Kickoff & Scope           | 01, 02, 06, 13                             | Charter signed; DSO baseline agreed                                              |
| 2026-01-22 | As-Is Walkthrough (SD)    | 02, 03, 04, 05, 06, 07, 08, 11, 16         | Order-to-billing flow mapped; capturing pain points                              |
| 2026-01-29 | As-Is Walkthrough (FI/AR) | 02, 03, 04, 05, 07, 11, 16                 | Dispute, cash app, dunning flows mapped; capturing pain points                   |
| 2026-02-05 | GTN & Revenue Deep Dive   | 01, 02, 04, 06, 08, 11, 15, 17             | Rebate/chargeback/return accrual logic documented; Excel dependency confirmed    |
| 2026-02-12 | Logistics Integration     | 02, 09, 11                                 | ePOD, temperature log, customs doc flow mapped; integration gaps                 |
| 2026-02-19 | Fit-to-Standard (5 days)  | 02, 03, 04, 05, 06, 08, 09, 11, 12, 15, 17 | Gaps identified                                                                  |
| 2026-03-05 | Solution Design Review    | 01, 02, 11, 13                             | Target process approved; 90-day plan baseline; indicative budget baseline agreed |
| 2026-03-10 | Planning Workshop         | 02, 10, 11, 13                             | 90-day plan, resource plan and indicative budget alignment                       |
| 2026-03-12 | UAT Design Session        | 02, 03, 04, 05, 06, 08, 09, 11, 15, 16, 17 | User stories, GWT acceptance criteria, and UAT test scenarios reviewed           |