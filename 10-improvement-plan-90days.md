---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, not-yet-validated]
---
# 90-Days Improvement Plan — O2C Remediation Launch Ready

- Problem: HCB needs a prioritized, sequenced, and resourced 90-days plan to launch the O2C remediation project targeting DSO reduction from 82 to ≤65 days.
- My contribution: Designed the 90-days plan with work packages, dependencies, owners, gates, and risk mitigation; aligned with SAP Activate Realize/Deploy phases; validated with VP Finance and Head O2C in Solution Design Review.
- Review first: [Traceability Matrix](08-traceability-matrix.csv) — plan traces to requirements and test cases.

## Summary

**Objective:** Launch-ready remediation project that delivers measurable DSO improvement within 90 days of go-live, using standard SAP configuration and minimal extensions.

**Approach:** 3 phases × 30 days — **Foundation** (master data, config, integration), **Automation** (standard SAP Condition Technique, ML, workflows), **Validation** (UAT, cutover, hypercare). Each phase ends with a **Go/No-Go gate**.

**Resources (committed):**
- 1× Project Manager (PM) — 1.0 FTE
- 1× SAP Functional Lead (SD/FI/AR) — 1.0 FTE
- 1× SAP Technical Lead (CPI/Pricing) — 1.0 FTE
- 2× Functional Consultants (SD + FI/AR) — 1.0 FTE each (2.0 FTE)
- 1× Integration Specialist (CPI/BTP) — 1.0 FTE
- 1× Test Manager — 1.0 FTE
- 2× Testers (Business super-users) — 0.5 FTE each (1.0 FTE)
- 1× Change Manager / Trainer — 1.0 FTE
- Business SMEs (7 areas: AR, Billing, Credit, Sales, Contracts, Logistics, Treasury) — 0.5 FTE each (3.5 FTE)

**Total capacity:** ~10.0 FTE core (part-time/ramp-adjusted across phases to ~830 person-days / 64 business days) + 3.5 FTE SME. *(Note: The 465 PD / 8 FTE build figure in [05-business-requirements.md](05-business-requirements.md) covers Must/Should build effort only; the additional ~365 PD in this budget covers PM, integration, testing, UAT, training and cutover.)*

---

## Phase 1: Foundation (Days 1–30) — "Get the Data Right"

**Gate 1 (Day 30): Go/No-Go for Automation Phase**
- Criteria: Master data migrated & reconciled; core config complete; TMS integration tested; test data loaded; UAT scripts approved; **macro-factor check passed** (if external/macro factors such as payer delays or market conditions explain >50% / >12 days of the 24-day DSO gap, trigger **STOP / RE-SCOPE** per `Notes/financial_assumptions.md`).

| WP ID | Work Package                                              | Owner                  | Duration  | Dependencies | Deliverable                                                                                                                                                            |
| ----- | --------------------------------------------------------- | ---------------------- | --------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WP-01 | Project Setup & Kickoff                                   | PM                     | Day 1-3   | —            | Charter, RACI, communication plan, Jira/Xray project                                                                                                                   |
| WP-02 | Customer Master Cleanup & Migration                       | MDG Owner + Func       | Day 3-15  | WP-01        | 50 customers cleaned, deduplicated, payment terms standardized; reconciliation report                                                                                  |
| WP-03 | Contract & Price Condition Migration (BR-02)              | Contracts Admin + Func | Day 5-20  | WP-02        | 15 contracts → 500 condition records migrated via standard API/Migration Cockpit (persisted in KONH/KONP tables); versioned with validity dates; reconciliation report |
| WP-04 | Core SD/FI/AR Configuration (BR-01, BR-08, BR-13, BR-14)  | Func Lead              | Day 5-25  | WP-02, WP-03 | Pricing procedure variant; credit risk class config; dunning procedure; intercompany billing; transport to Q                                                           |
| WP-05 | TMS → SAP ePOD Integration (BR-04)                        | Integration + Func     | Day 10-28 | WP-01        | CPI iFlow: TMS API → GOS attachment; tested with 100 ePOD samples; error handling                                                                                      |
| WP-06 | Multi-Bank Connectivity & Statement Import (BR-05, BR-18) | Tech + Treasury        | Day 10-20 | WP-01        | 3 house banks connected; daily MT940/CAMT import (BR-05 file + BR-18 direct MBC); format mapping                                                                       |
| WP-07 | Output Management Config (BR-06, BR-09)                   | Func + Tech            | Day 15-25 | WP-04        | Standard SAP Condition Technique output determination; Adobe Forms (QR, Swiss QR-bill, ISO 11649); Peppol AP registration; test invoices                               |
| WP-08 | Test Data Preparation & ML Training Set                   | Test Mgr + Tech        | Day 15-30 | WP-02, WP-06 | 24mo payment history (15k payments) for Cash App ML; 500 open AR items; synthetic generators                                                                           |
| WP-09 | UAT Script Finalization & Approval                        | Test Mgr + SMEs        | Day 20-30 | WP-04, WP-07 | All 59 TCs (TC-01 to TC-59) reviewed, approved, in Jira/Xray; test data mapped                                                                                         |

**Risks & Mitigation (Phase 1):**

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Contract migration data quality issues | High | High | Early reconciliation (WP-03); parallel run with SharePoint; Contracts Admin dedicated |
| TMS API changes / authentication delays | Medium | High | Early integration spike (Day 1-5); fallback: manual CSV upload for UAT |
| Peppol Access Point registration delay | Low | Medium | Start registration Day 1 (external dependency); fallback: QR-PDF email |
| SME availability (0.5 FTE) | High | Medium | Fixed time blocks (Tue/Thu 9-12); executive sponsor escalation |

---

## Phase 2: Automation (Days 31–60) — "Make It Automatic"

**Gate 2 (Day 60): Go/No-Go for Validation Phase**
- Criteria: Standard SAP Condition Technique rules deployed & unit tested; Cash App ML model trained & baseline auto-rate measured; Dispute workflow active; SAC dashboard live; integration flows green.

| WP ID | Work Package                                                         | Owner         | Duration  | Dependencies        | Deliverable                                                                                                                                                                                                       |
| ----- | -------------------------------------------------------------------- | ------------- | --------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WP-10 | GTN Accrual Rules (BR-03)                                            | Func + Tech   | Day 31-50 | WP-03, WP-04        | 25 decision tables (rebate, chargeback, return, price protection); unit test 100% pass; deployed to Q                                                                                                             |
| WP-11 | Risk Class & Credit Limit (BR-08)                                    | Func + Tech   | Day 31-45 | WP-04               | Nightly job; risk class 01-10; limit assignment table; hard-block dual-approval release workflow; unit tested                                                                                                     |
| WP-12 | Price Determination Enhancement (BR-01)                              | Func          | Day 31-40 | WP-03, WP-04        | Access sequences, condition tables, dual-approval override workflow; unit tested                                                                                                                                  |
| WP-13 | Cash Application ML Model Training (BR-05)                           | Tech + AR SME | Day 31-55 | WP-08               | Model trained on 24mo history; baseline auto-rate measured; confidence thresholds set; exception queue config                                                                                                     |
| WP-14 | Dispute Management Workflow (BR-07)                                  | Func + Build  | Day 35-55 | WP-04               | FDM/Build workflow: 6 standard dispute types, SLA timers, escalation, email/manual intake; unit tested                                                                                                            |
| WP-15 | SAC Dashboard Development (BR-10)                                    | Func + SAC    | Day 35-55 | WP-02, WP-04, WP-08 | Countback DSO, Aging, Dispute, Cash App, GTN Variance tiles; daily refresh; role-based access                                                                                                                     |
| WP-16 | Should-Have Config (BR-11, BR-12, BR-15, BR-16, BR-17, BR-19, BR-20) | Func + Tech   | Day 38-58 | WP-04, WP-15        | Settlement program; portal setup; dunning config; intercompany; MD quality report; revenue recognition cutoff; freight audit stub; insurer feed; predictive DSO baseline; unit tested *(note: BR-18 is in WP-06)* |
| WP-17 | Integration Testing (End-to-End)                                     | Tech + Func   | Day 50-60 | WP-10 to WP-16      | Full O2C cycle: Order → Delivery → ePOD → Billing+GTN → Invoice+QR/Peppol → Payment → Cash App → Dispute (if any) → Dashboard                                                                                     |

**Risks & Mitigation (Phase 2):**

| Risk                                | Likelihood | Impact | Mitigation                                                                                    |
| ----------------------------------- | ---------- | ------ | --------------------------------------------------------------------------------------------- |
| GTN rules complexity > estimated    | Medium     | High   | Incremental delivery: Rebate → Chargeback → Return → Price Protection; early Finance review   |
| Cash App ML auto-rate <70% baseline | Medium     | High   | Rule-based fallback (structured ref) covers 60%+; ML tunes over hypercare; manual queue sized |
| Dispute workflow scope creep        | Medium     | Medium | Freeze 6 standard types; park custom types for Phase 2                                        |
| SAC data model performance          | Low        | Medium | CDS views optimized; aggregate tables for DSO; test with full dataset                         |

---

## Phase 3: Validation & Launch (Days 61–90) — "Prove It Works"

**Gate 3 (Day 90): Go-Live Decision**
- Criteria: UAT 100% Must pass, 80% Should pass; ≤ 3 defects; cutover plan approved; hypercare staffed; Board sign-off.

| WP ID | Work Package                                  | Owner           | Duration  | Dependencies                      | Deliverable                                                                                                                        |
| ----- | --------------------------------------------- | --------------- | --------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| WP-18 | UAT Wave 1 (Pricing, Contracts, Billing, GTN) | Test Mgr + SMEs | Day 61-74 | WP-09, WP-10, WP-12, WP-17        | TC-01 to TC-19 executed (BR-01, BR-02, BR-03); defects logged; retest; sign-off                                                    |
| WP-19 | UAT Wave 2 (Logistics, ePOD)                  | Test Mgr + SMEs | Day 61-67 | WP-05, WP-17                      | TC-20 to TC-24 executed (BR-04); sign-off                                                                                          |
| WP-20 | UAT Wave 3 (Cash App, Output, Dispute)        | Test Mgr + SMEs | Day 68-81 | WP-06, WP-07, WP-13, WP-14, WP-17 | TC-25 to TC-38 executed (BR-05, BR-06, BR-07); auto-rate ≥75%; sign-off                                                            |
| WP-21 | UAT Wave 4 (Credit, e-Invoicing, Dashboard)   | Test Mgr + SMEs | Day 75-81 | WP-11, WP-15, WP-17               | TC-39 to TC-49 executed (BR-08, BR-09, BR-10); sign-off                                                                            |
| WP-22 | UAT Wave 5 (Should-Have UAT Sampling)         | Test Mgr + SMEs | Day 75-81 | WP-06, WP-16                      | TC-50 to TC-59 executed (BR-11 to BR-20); at least 8 of 10 pass (80%)                                                              |
| WP-23 | Performance & Volume Testing                  | Tech            | Day 65-75 | WP-17                             | 500 orders/day; 200 invoices/day; 100 payments/day; response times <2s                                                             |
| WP-24 | Cutover Planning & Rehearsal                  | PM + Tech       | Day 75-85 | All UAT                           | Cutover plan: data freeze, migration sequence, fallback, go-live checklist; dress rehearsal                                        |
| WP-25 | Training & Change Enablement                  | Change Mgr      | Day 65-85 | WP-18 to WP-21                    | Role-based training: AR (Cash App, Dispute), Billing (GTN, Output), Sales (Portal, Pricing), Logistics (ePOD), Credit (Risk Class) |
| WP-26 | Go-Live Decision & Launch                     | PM + Steering   | Day 88-90 | WP-23, WP-24, WP-25               | Go/No-Go presentation; Board approval; production transport; hypercare schedule                                                    |

**Risks & Mitigation (Phase 3):**

| Risk                                 | Likelihood | Impact | Mitigation                                                                                 |
| ------------------------------------ | ---------- | ------ | ------------------------------------------------------------------------------------------ |
| UAT defects > capacity               | Medium     | High   | Defect triage daily; Critical = immediate fix; Medium/Low = backlog                        |
| Cutover data migration issues        | Medium     | High   | Rehearsal (WP-24); parallel run 5 days pre-go-live                                         |
| User adoption resistance             | High       | Medium | Super-user network; hands-on training in Q; quick reference cards; change manager embedded |
| Post-go-live Cash App auto-rate <80% | Medium     | Medium | Hypercare: daily model tuning; rule-based boost; 30-day target 80%                         |

---

## Go/No-Go Gates Summary

| Gate | Timing | Decision Makers | Criteria | Artifacts Reviewed |
|------|--------|-----------------|----------|-------------------|
| Gate 1 | Day 30 | PM, Func Lead, Head O2C | Master data clean; core config done; integration tested; UAT scripts ready; **macro factors ≤50% of DSO gap (else STOP/RE-SCOPE)** | Reconciliation reports, config docs, integration test results, Jira/Xray, macro-factor analysis |
| Gate 2 | Day 60 | PM, Func Lead, Tech Lead, VP Finance | Automation deployed; baseline metrics measured; integration green; dashboard live | Unit test reports, ML baseline, workflow demo, SAC dashboard, integration test report |
| Gate 3 | Day 90 | Steering Committee (VP Finance, CFO, Head O2C, PM) | UAT passed; performance ok; cutover rehearsed; training done; hypercare ready | UAT sign-off, defect report, performance report, cutover plan, training records |

---

## DSO Measurement Plan

| Period             | Milestone                          | Countback DSO (days)    | Measurement purpose                                                                                                                   |
| ------------------ | ---------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Pre-project        | Baseline                           | 82 (synthetic baseline) | Reference point for the portfolio case.                                                                                               |
| Project Days 1–30  | Foundation                         | —                       | Verify master-data cleanup and core configuration. No DSO benefit is attributed to this phase.                                        |
| Project Days 31–60 | Automation and integration testing | —                       | Verify pricing, GTN accrual, and delivery-proof integration in the test environment. Test results are not production DSO.             |
| Project Days 61–90 | UAT and cutover                    | —                       | Complete UAT and cutover readiness checks. Capture the latest pre-go-live DSO as a separate comparator if the project is implemented. |
| Go-Live + 30 days  | Hypercare review                   | Measure and report      | Review early movement in DSO alongside invoice accuracy, dispute resolution time, and cash application auto-match rate.               |
| Go-Live + 60 days  | Benefits checkpoint                | Measure and report      | Assess whether DSO is trending toward the Day +90 target and document any remaining blockers.                                         |
| Go-Live + 90 days  | Benefits assessment                | ≤65 (target)            | Compare measured DSO with the pre-go-live comparator and assess whether the target was met.                                           |

Measurement owner: Head of Order-to-Cash. Use the same countback method and reporting scope at each checkpoint. The 82-day baseline is synthetic; no production DSO outcomes have been measured.

---

## Budget Summary (Indicative)

| Category                          | Internal FTE (Days) | External (Days) | Labor (€)   | Tools / Fees (Est. €)  | Total (Est. €) |
| --------------------------------- | ------------------- | --------------- | ----------- | ---------------------- | -------------- |
| Project Management                | 90                  | —               | 45,000      | Jira, Confluence, Xray | 45,000         |
| Functional Config                 | 180                 | 60              | 150,000     | —                      | 150,000        |
| Technical (CPI, Standard Pricing) | 120                 | 90              | 150,000     | BTP/CPI consumption    | 150,000        |
| Integration (TMS, Peppol, Banks)  | 60                  | 30              | 60,000      | Peppol AP fees         | 60,000         |
| Testing & UAT                     | 120                 | —               | 60,000      | —                      | 60,000         |
| Training & Change                 | 60                  | 20              | 50,000      | Training materials     | 50,000         |
| Tools / Licenses Allowance        | —                   | —               | —           | Estimated allowance    | 10,000         |
| **Subtotal**                      | **630**             | **200**         | **515,000** | **10,000**             | **525,000**    |
| Contingency (15%)                 | —                   | —               | —           | —                      | 78,750         |
| **Total**                         | **630**             | **200**         | **515,000** | **10,000**             | **~603,750**   |
Note 1: The 90-day budget items have been calculated based on 64 full-time working days, plus a buffer for overtime during the hypercare/cutover period or for shifts between project phases.

*Note 2: Internal FTE costed at €500/day; External at €1,000/day. Tools/licenses allowance (€10,000) separated out to preserve exact labor math.*

---

## Success Metrics & KPIs (Post-Go-Live)

| KPI                                 | Baseline      | Target & Timing               | Owner              | Measurement                                                                       |
| ----------------------------------- | ------------- | ----------------------------- | ------------------ | --------------------------------------------------------------------------------- |
| DSO (Countback)                     | 82 days       | ≤65 days by Go-Live + 90 days | Head O2C           | SAC Dashboard (Daily)                                                             |
| Invoice Accuracy (First-Time-Right) | 78%           | ≥95% by Go-Live + 90 days     | Billing Specialist | Billing Audit (Monthly)                                                           |
| Dispute Resolution Time             | 22 days       | ≤10 days by Go-Live + 90 days | AR Lead            | FDM/Workflow (Weekly)                                                             |
| Cash Application Auto-Match Rate    | 34%           | ≥80% by Go-Live + 30 days     | Treasury Lead      | SAP bank statement processing and payment clearing results; reported daily in SAC |
| GTN Accrual Variance                | ±18%          | ±5% by Go-Live + 90 days      | Finance Ctrl       | Variance Report (Monthly)                                                         |
| Credit Block Release Compliance     | 0% documented | 100% by Go-Live + 90 days     | Credit Mgr         | UKM Audit (Monthly)                                                               |
| e-Invoicing Adoption (DACH)         | 0%            | 100% by Go-Live + 90 days     | Billing Lead       | Output Monitor (Daily)                                                            |

Cash application auto-match rate = incoming customer payments matched and cleared without manual intervention ÷ all in-scope incoming customer payments processed in the same period × 100. Count payments, not invoices. The Go-Live + 30 days assessment uses payments processed during the first 30 days after go-live.

---

## Validation Status

- Plan: Developed in Planning Workshop (2026-03-10; logged in [02-stakeholder-map.md](02-stakeholder-map.md)) with SH-02, SH-10, SH-11, SH-13
- Resource commitments: **Verbal confirmation** from department heads; formal allocation pending Gate 1
- Budget: Indicative; not approved by Finance Committee
- Timeline: Aggressive but feasible per SAP Activate benchmarks for similar scope
- Dependencies: Peppol AP registration (external), TMS API stability, SME availability
- **Not yet validated** — project not launched; plan is launch-ready proposal

## References

- [05-business-requirements.md](05-business-requirements.md) — Requirements scope
- [06-to-be-process-design.md](06-to-be-process-design.md) — Process changes
- [07-user-stories-acceptance.md](07-user-stories-acceptance.md) — UAT scope
- [08-traceability-matrix.csv](08-traceability-matrix.csv) — Traceability to plan work packages
- [09-test-scenarios.md](09-test-scenarios.md) — UAT execution plan