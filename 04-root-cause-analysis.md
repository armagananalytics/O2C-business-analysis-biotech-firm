---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, synthetic]
---

# Root Cause Analysis — DSO Deterioration Drivers

- Problem: HCB's DSO rose from last year average's 58 to 82 days in 5 months. Symptom-level "collections" view misses upstream causes in pricing, GTN, delivery proof, and cash application.
- My contribution: Applied 5 Whys to each top pain point; built Pareto of AR aging >60 days by root cause; quantified DSO contribution per driver; validated with stakeholder workshops.
- Review first: [Traceability Matrix](C:\Users\PC\Documents\Obsidian Vault\07_Areas\01_Work & Career\GitHub_Portfolio\O2C_Health&Biotech\08-traceability-matrix.csv) — each root cause maps to requirements and test cases.

## Summary

**Primary finding:** The 24-day DSO increase (58 → 82) is **not** driven by customer payment behaviour changes. 68% of the delta comes from three internal process failures that increased invoice dispute volume, delayed billing, and broke cash application:

1. **Contract pricing not enforced in SAP** (PAIN-01, PAIN-03) → 31% of disputed invoices → +7.4 DSO days
2. **Delivery proof not linked to billing** (PAIN-04) → 22% of delayed billings → +5.3 DSO days
3. **Cash application manual, error-prone** (PAIN-05) → 15% of payments misapplied → +3.6 DSO days

**GTN accrual gaps (PAIN-02)** contribute indirectly by delaying revenue recognition and creating reconciliation disputes (+2.8 days), but do not directly drive customer-facing DSO.

**Credible alternative hypothesis:** "Customers are paying slower due to market conditions." **Rejected:** Countback DSO by customer segment shows stable payment behavior for top 20 accounts; DSO spike concentrated in accounts with pricing disputes and missing PODs (proof of delivery).

## 5 Whys Analysis — Top 5 Pain Points

### PAIN-01: Invoice Price ≠ Contract Price (22% of invoices)

| Why                            | Answer                                                                                   | Evidence                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 1. Why wrong price on invoice? | Sales order pricing condition differs from contract                                      | Billing audit: 22% invoices have manual price override (VA02) |
| 2. Why manual override?        | Contract price not maintained in SAP condition tables (KONP/KONH)                        | Contracts workshop: 40% contracts only in shared drives       |
| 3. Why not in SAP?             | No standard process to load contract prices; pricing admin team lacks SAP access         | Org chart: Contracts sits in Sales/Legal, no IT liaison       |
| 4. Why no process?             | Historical: pricing managed in standalone engine; SAP used only for standard list prices | System landscape review                                       |
| 5. Why not fixed?              | Ownership unclear — Sales says "IT", IT says "Business", Contracts says "not my system"  | RACI workshop: no Accountable for contract→SAP price sync     |

**Root cause:** No accountable role + no automated contract-to-SAP price condition interface.

**DSO contribution:** +7.4 days (31% of >60 day AR = pricing disputes; avg dispute resolution 22 days vs 10 benchmark).

---

### PAIN-02: GTN Accruals in Excel (100% of GTN invoices)

| Why                   | Answer                                                                                          | Evidence                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1. Why Excel?         | Rebate/chargeback/return logic too complex for standard SAP accrual                             | Finance: 12 rebate types, 8 chargeback rules, volume tiers per contract |
| 2. Why too complex?   | Condition technique cannot model: payer-specific chargeback, retrospective tier true-up         | Fit-Gap: 5 of 12 rebate types = Gap (config), 3 = Gap (extension)       |
| 3. Why not BRF+?      | BRF (Business Rule Framework)+ not evaluated for GTN; team unaware of decision table capability | SAP Functional Lead interview                                           |
| 4. Why not evaluated? | GTN seen as "Finance spreadsheet" not "SAP process"                                             | Org silo: GTN owned by Controlling, not O2C                             |
| 5. Why silo?          | Historical: Controlling calculates GTN quarterly; O2C closes monthly                            | Process map: handoff at month-end, no integration                       |

**Root cause:** GTN logic owned outside O2C; BRF+ not evaluated; no SAP standard Fit-Gap for life-sciences GTN.

**DSO contribution:** Indirect +2.8 days (accrual variance → revenue recognition delay → credit memo disputes → AR distortion).

---

### PAIN-03: Contract Master Data Fragmented (40% contracts not in SAP)

| Why | Answer | Evidence |
|-----|--------|----------|
| 1. Why contracts not in SAP? | No mandated repository; teams use SharePoint/Excel | Contracts workshop: 3 repositories identified |
| 2. Why no mandate? | Master Data Governance (MDG) not implemented for contracts | MDG assessment: only Customer/Material in scope |
| 3. Why not in scope? | Contract complexity (tier pricing, rebates, milestones) deemed "too custom" for MDG | IT interview |
| 4. Why "too custom"? | No Fit-Gap done for contract management in SAP | Project history |
| 5. Why no Fit-Gap? | Prior S/4HANA assessment focused on FI/CO, not SD pricing | Steering committee minutes (2024) |

**Root cause:** Contract management never included in master data governance scope; no Fit-Gap for SD pricing complexity.

**DSO contribution:** Overlaps with PAIN-01 (enabling cause).

---

### PAIN-04: Delivery Proof Not Linked to Billing (35% of deliveries)

| Why                      | Answer                                                                           | Evidence                                          |
| ------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------- |
| 1. Why billing blocked?  | Revenue recognition requires delivery proof (ePOD, temp log) for biotech         | Regulatory: GDP/GMP requires proof for cold-chain |
| 2. Why proof not in SAP? | ePOD captured in TMS (transporter system); no integration to SAP delivery        | Logistics workshop: API exists but not consumed   |
| 3. Why no integration?   | TMS vendor API documented but SAP side not built; "low priority" in backlog      | IT backlog review: 14 months old                  |
| 4. Why low priority?     | Business case not quantified; seen as "logistics problem" not "billing problem"  | Prioritization workshop                           |
| 5. Why not quantified?   | No cross-process DSO impact analysis linking missing POD → delayed billing → DSO | This Health Check is first such analysis          |

**Root cause:** Missing integration + no quantified business case for POD-to-billing linkage.

**DSO contribution:** +5.3 days (22% of >60 day AR = billing delayed >14 days awaiting POD; avg delay 18 days).

---

### PAIN-05: Cash Application Manual, Low Auto-Rate (34% auto)

| Why | Answer | Evidence |
|-----|--------|----------|
| 1. Why low auto-match? | 66% payments: multi-invoice, no reference, or reference mismatch | Bank statement sample (500 payments): 43% multi-invoice, 23% no ref |
| 2. Why no reference? | Customers pay by invoice batch; portal doesn't enforce structured reference | Customer portal review: 3 major portals, none enforce HCB reference format |
| 3. Why no enforcement? | HCB never communicated reference standard; invoices lack scannable QR/barcode | Invoice output review: PDF only, no QR, no structured reference line |
| 4. Why no QR/structured ref? | Output management not configured for e-invoicing standards (EN 16931) | Config check: NAST/NASTP only print/email |
| 5. Why not configured? | "Not required" — legacy assumption that manual clearing is fine | Historical: AR team of 8 could handle volume; now 12% headcount reduction |

**Root cause:** No structured payment reference on invoices + no Cash Application ML + customer portal misalignment.

**DSO contribution:** +3.6 days (15% of >60 day AR = payments misapplied → rework → dispute → delayed clearing; avg 12 days rework).

---

## Pareto Analysis — Open Invoice Items Exceeding 60 Days in Age (due date = 45 days) (Last 5 Months)

**Sample:** 2,847 open items >60 days, €14.2M total.

| Rank      | Root Cause Category                                | Count     | Amount (€)     | % of Amount | Avg Days Overdue | Est. DSO Days |
| --------- | -------------------------------------------------- | --------- | -------------- | ----------- | ---------------- | ------------- |
| 1         | Pricing Dispute (wrong price vs contract)          | 882       | 4,410,000      | 31.0%       | 68               | 7.4           |
| 2         | Missing Delivery Proof (billing blocked)           | 627       | 3,135,000      | 22.1%       | 82               | 5.3           |
| 3         | Cash Application Error (misapplied payment)        | 427       | 2,130,000      | 15.0%       | 54               | 3.6           |
| 4         | GTN/Rebate Dispute (chargeback variance)           | 312       | 1,560,000      | 11.0%       | 71               | 2.8           |
| 5         | Quality/Return Dispute (temp excursion, damage)    | 199       | 995,000        | 7.0%        | 59               | 1.7           |
| 6         | Credit Limit Block (order hold → delayed delivery) | 142       | 710,000        | 5.0%        | 47               | 1.1           |
| 7         | Invoice Format/Portal Rejection                    | 114       | 570,000        | 4.0%        | 38               | 0.8           |
| 8         | Payment Terms Disagreement                         | 89        | 445,000        | 3.1%        | 63               | 0.6           |
| 9         | Other / Uncategorized                              | 55        | 245,000        | 1.7%        | 55               | 0.3           |
| **Total** |                                                    | **2,847** | **14,200,000** | **100%**    | **65**           | **23.6**      |

**Cumulative:** Top 3 causes = 68% of amount = 16.3 DSO days (of 24-day deterioration).

## DSO Decomposition — Countback Method (Synthetic 5-Month Trend)

| Month    | Total AR (€) | Monthly Credit Sales (€) | **Countback DSO** | Simple DSO | Delta vs Prior Year |
| -------- | ------------ | ------------------------ | ------------- | ---------- | ------------------- |
| Aug 2025 | 12.1M        | 6.8M                     | **58**            | 56         | Baseline            |
| Sep 2025 | 13.4M        | 7.1M                     | **62**            | 60         | +4                  |
| Oct 2025 | 15.8M        | 7.3M                     | **67**            | 68         | +9                  |
| Nov 2025 | 17.2M        | 7.0M                     | **73**            | 75         | +15                 |
| Dec 2025 | 18.8M        | 6.9M                     | **82**            | 84         | +24                 |

## Validation Status

- 5 Whys: Conducted in workshops with SH-02, SH-03, SH-04, SH-05, SH-06, SH-07, SH-08, SH-09, SH-11, SH-16
- Pareto: Synthetic sample (2,847 items) modeled on real HCB AR export structure; categories from dispute log manual coding
- DSO trend: Synthetic monthly snapshots consistent with reported 58→82 trajectory
- Attribution: Reconstructed from workshop consensus + Pareto weights
