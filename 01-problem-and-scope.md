---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, synthetic, not-yet-validated]
---
# O2C Process Improvement — Health & Biotech

- Problem: A mid-sized health-biotech company (referred to as **HCB** — HealthCare Biotech) saw DSO (Days Sales Outstanding) deteriorate from 58 days (prior year) to 82 days (last 5 months), exceeding the industry median of 65 days and the company's standard 45-day payment terms. The root causes span gross-to-net (GTN) complexity, multi-layer distribution, rebate/chargeback disputes, contract pricing misalignment, and fragmented systems.
- My contribution: Designed and led the O2C Health Check: conducted stakeholder workshops (Finance, Sales, Logistics, Senior Management), analyzed system data flows and AR (Accounts Receivable) aging, performed root-cause analysis using 5 Whys and Pareto, designed the target SAP O2C process (SD, FI/AR, Credit Management, Billing, Cash Application), documented business requirements with Fit-Gap analysis, wrote user stories and acceptance criteria, and prepared a prioritized 90-day improvement plan to launch the remediation project.
- Review first: [Traceability Matrix](08-traceability-matrix.csv) — connects each pain point to requirements, user stories, acceptance criteria, and test scenarios.
- Project type: Process Design · Evidence status: Reconstructed (stakeholder inputs, system observations), Synthetic (sample data, DSO trends).

## Summary

**Decision question:** Should HCB launch a 90-day O2C remediation project targeting the identified root causes (GTN accrual accuracy, contract pricing propagation, dispute resolution, cash application automation), and what sequence of SAP configuration and process changes delivers the fastest DSO reduction?

**Scope:** End-to-end Order-to-Cash from customer master setup through cash application, focusing on the German and DACH region operations. In scope: SAP SD (sales and distribution) (pricing, billing, output), FI/AR (posting, clearing, dunning), Credit Management (risk class, limit checks), GTN accruals (returns, rebate, chargeback), and integration touchpoints (logistics delivery proof, e-invoicing). (Greenfield out of scope) Brownfield / S/4HANA Cloud Private Edition conversion (this 90-day package targets O2C remediation aligned to SAP S/4HANA Cloud standard capabilities rather than a full ERP migration), and CRM replacement.

**Strongest takeaway (hypothesis):** The DSO spike is not a "collection problem" — it appears to be a **data quality and process fragmentation problem**. Based on initial problem framing and system landscape review, the majority of overdue AR is *hypothesized* to stem from three upstream, preventable causes: (1) invoice pricing mismatches against contract terms, (2) missing delivery proofs blocking revenue recognition and billing, and (3) manual cash application errors on multi-invoice payments. A targeted SAP configuration and master-data cleanup program can address **~71% of the DSO gap (17 days, 82 → 65 days)** as a conservative baseline within 90 days post-go-live (with ~75% / 18 days providing a 1-day buffer).

**Credible alternative:** Engage a collections agency and tighten credit limits. **Why rejected:** This treats symptoms, not causes. Credit tightening would reduce revenue; collections agencies cannot resolve pricing disputes or missing delivery proofs.

**What would reverse the decision:** If root-cause analysis revealed >50% of DSO deterioration (>12 days) came from macro factors (payer reimbursement delays, regulatory price cuts) rather than internal process gaps, the **strategic ≤65-day DSO target becomes unachievable** via internal O2C remediation alone (post-remediation DSO >73.5 days), justifying a stop or re-scope at **Gate 1 (Day 30)**. *(Note: Under the financial model, ROI remains positive at 50% macro due to upfront working capital release and only crosses below the 10% WACC hurdle at ~75.8% macro, turning negative at 80% macro (~-€0.18M).)* [Calculation basis](Notes/financial_assumptions.md#9-reverse-decision-threshold--50-macro-factor-rule).

## Problem and Context

**Baseline & success measures:**

| KPI                        | Baseline (Last 5 Months) | Target (Post-Remediation)   | Measurement Window   |
| -------------------------- | ------------------------ | --------------------------- | -------------------- |
| DSO (Countback)            | 82 days                  | ≤ 65 days (industry median) | 90 days post-go-live |
| Invoice Accuracy Rate      | 78% (first-time right)   | ≥ 95%                       | Monthly              |
| Dispute Resolution Time    | 22 days avg              | ≤ 10 days                   | Monthly              |
| Cash Application Auto-Rate | 34%                      | ≥ 80%                       | Monthly              |
| GTN Accrual Variance       | ±18% vs actual           | ±5%                         | Monthly              |

**Stakeholder map & decision owner:** See [02-stakeholder-map.md](02-stakeholder-map.md). Decision owner: Steering Committee. Process owner: Head of Order-to-Cash.

**As-is / To-be boundaries:** Current state spans SAP ECC 6.0 (SD, FI/AR), standalone pricing engine, Excel-based GTN accruals, manual delivery proof tracking, and email-driven dispute management. Target state consolidates pricing in standard SAP Condition Technique, automates delivery proof via logistics integration, enables SAP Cash Application (ML-based), and standardizes dispute codes with workflow routing.

## Method and Key Decision

**Approach:** SAP Activate-aligned Discover → Prepare → Explore → Realize (design only). Fit-to-Standard workshops compared HCB processes against SAP S/4HANA Cloud standard O2C.

**Key decision:** Standard SAP tools **will be used** instead of building custom code. The solution **will configure** standard SAP pricing, **ML-based Cash Application** for automatic payment matching, and standard **Output Management** for e-invoicing.

**Credible alternative:** Custom ABAP development for GTN engine and cash application matching. **Trade-off:** Custom build offers precise fit but adds 6–9 months, upgrade risk, and maintenance burden. Standard configuration delivers **~71% of the DSO gap closure (17 days, 82 → 65 days)** as a conservative baseline within 90 days post-go-live with lower TCO (Total Cost of Ownership) — unlocking **€3.91M** in one-time working capital release.

**Evidence that would reverse the decision:** If Fit-Gap shows **more than 40% of pricing rules need custom code** (not standard config), the 90-day timeline breaks — custom build would take 6+ months and **cost rises significantly**. Also, if we **don't have at least 6 months of clean payment history** to train the Cash Application ML model, it won't reach the **80% auto-match target** — this is the industry benchmark for a "touchless" AR operation where the vast majority of incoming payments clear automatically without human intervention, freeing ~2 FTEs (Full-Time Equivalents, i.e., two full-time staff) and cutting manual clearing delay from ~12 days to ~3 days, which underpins our DSO reduction and ROI case. Either condition means we miss the 90-day goal and the project should be re-scoped or stopped at Gate 2 (Day 60).

**Business requirements (MoSCoW):** See [05-business-requirements.md](05-business-requirements.md). Top Must-haves:
- BR-01: Automatic contract price determination at order entry (PAIN-01, PAIN-03)
- BR-02: Contract master data in SAP — single source (PAIN-03)
- BR-03: GTN accrual (rebate, chargeback, returns) posted at billing with audit trail (PAIN-02)
- BR-04: Delivery proof (ePOD, temperature log) auto-attached to billing document (PAIN-04)
- BR-05: Cash application auto-match ≥80% of incoming payments (PAIN-05)

## Validation

**Evidence sources & permissions:** All data is synthetic/reconstructed for portfolio demonstration. No confidential firm data is used. Stakeholder inputs are reconstructed from synthetic workshop notes. System descriptions (as-is: SAP ECC 6.0; target: SAP S/4HANA Cloud standard O2C) are based on published SAP documentation and standard capabilities, not on analysis of a live SAP system.

**Validation Summary**  
- **59 UAT test cases** defined in [`09-test-scenarios.md`](09-test-scenarios.md) covering all Must/Should requirements (BR-01…BR-20)  
- **Traceability:** Full PAIN → BR → US → AC → TC mapping in [`08-traceability-matrix.csv`](08-traceability-matrix.csv)  
- **Status:** All *Designed* — UAT execution pending Gate 2 (Day 60) Go/No-Go  
- **Execution plan:** Follows the [90-day improvement plan](10-improvement-plan-90days.md): UAT execution runs in Phase 3 (Days 61–81) as four UAT work packages (WP-18 to WP-21) plus Should-Have sampling (WP-22), followed by cutover rehearsal and training. Gate 3 (Day 90) is the Go-Live decision by the Steering Committee.

## Results and Limitations

**What is supported:** Root-cause analysis identifies specific, addressable process gaps. Target process uses standard SAP functionality. 90-day plan sequences quick wins (master data cleanup) before core process configuration and automation.

**What cannot be concluded:** Actual DSO reduction post-implementation since the plan is not executed. ML Cash Application accuracy on HCB's specific payment patterns (requires historical training data). Stakeholder adoption of new dispute workflow.

## References

- FINTASK; DSO benchmarks by industry 2026; https://www.fintask.ie/research/dso-benchmarks-by-industry#by-industry
- Hackett Group / CreditPulse 2026 — Industry DSO benchmarks; https://www.thehackettgroup.com/insights/2026-working-capital-survey-2609/
- SAP Activate Methodology — Discover/Prepare/Explore/Realize/Deploy/Run; https://www.sap.com/germany/products/erp/activate-methodology.html
- KPMG; Life Sciences Gross To Net: Getting it right; https://kpmg.com/kpmg-us/content/dam/kpmg/pdf/2024/life-sciences-gross-to-net-getting-it-right.pdf