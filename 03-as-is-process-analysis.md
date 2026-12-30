---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, synthetic]
---

# As-Is Process Analysis — O2C Current State

- Problem: HCB's fragmented O2C process across SAP ECC, standalone pricing, Excel GTN, manual logistics proof, and email-driven disputes drives DSO to 82 days.
- My contribution: Facilitated 4-day as-is workshop series; mapped end-to-end flow in BPMN; cataloged pain points with frequency/impact; identified data gaps and system handoffs.
- Review first: [[O2C_AS-IS_Finance_Full.bpmn]] — editable model with swimlanes, pain markers, and data flows.

## Summary

**Current state:** Order-to-Cash spans 7 subprocesses, 5 systems, 4 manual handoffs, and 3 Excel-dependent steps. Average invoice touches 3.2 systems before payment. 68% of overdue AR (>60 days) traces to upstream defects: wrong price (31%), missing delivery proof (22%), cash application error (15%).

**Key metrics (last 5 months):**

| Metric                                | Value       | Industry Benchmark |
| ------------------------------------- | ----------- | ------------------ |
| DSO (Countback)                       | 82 days     | 65 days            |
| First-Time-Right Invoice Rate         | 78%         | 92%                |
| Avg Dispute Resolution                | 22 days     | 10 days            |
| Cash Application Auto-Rate            | 34%         | 80%                |
| GTN Accrual Variance (est. vs actual) | ±18%        | ±5%                |
| Credit Blocked Order Rate             | 12%         | 3%                 |
| Manual Rework per Invoice             | 1.4 touches | 0.3 touches        |

## As-Is Process Flow (BPMN Reference)

See [[assets/as-is-o2c.bpmn](../assets/as-is-o2c.bpmn) ](obsidian://open?vault=Obsidian%20Vault&file=07_Areas%2F01_Work%20%26%20Career%2FGitHub_Portfolio%2FO2C_Health%26Biotech%2Fassets%2FO2C_AS-IS_Finance_Full.bpmn)for the full editable model. Key structural elements:

**Lanes (Organizational Units):**
- Customer (External)
- Sales / Key Account Management
- Contracts & Pricing
- Finance
- Logistics / Warehouse
- IT / SAP Systems

**Swimlanes within Finance Pool:** Credit, Order Mgmt, Billing, AR/Collections, Treasury.

**Main Sequence (Happy Path):**
1. Customer → PO received (email/EDI/portal)
2. Sales → Order entry in SAP SD (VA01) → *Pricing determination* (condition technique + manual overrides)
3. Credit → Automatic limit check (risk class) → *Manual review for 12% of orders*
4. Logistics → Delivery creation (VL01N) → Goods issue (PGI) → *ePOD captured in standalone TMS, not linked to SAP*
5. Billing → Invoice creation (VF01) → Output management (print/email) → *No e-invoicing; 40% require manual portal upload*
6. AR → Payment received → *Manual cash application (FBL5N/F-28) — 66% multi-invoice, no reference*
7. AR → Dispute handling (email/Excel tracker) → Credit memo / write-off → *No workflow, no SLA*
8. Treasury → Bank reconciliation → DSO reporting (manual Excel consolidation)

## Pain Point Catalog (from Workshops & Data)

| PAIN ID | Subprocess           | Description                                                                      | Frequency (Est.)              | Impact (DSO Days)  | Root Cause Category      | Evidence Source         |
| ------- | -------------------- | -------------------------------------------------------------------------------- | ----------------------------- | ------------------ | ------------------------ | ----------------------- |
| PAIN-01 | Pricing / Order      | Invoice price ≠ contract price; manual override in 22% of orders                 | 22% of invoices               | +14 days           | Master data / config gap | Billing audit (Q4 2025) |
| PAIN-02 | GTN / Billing        | Rebate/chargeback/return accruals in Excel; not posted at billing                | 100% of GTN-relevant invoices | +9 days            | System gap (no BRF+)     | Finance interview       |
| PAIN-03 | Contract Mgmt        | Contract price conditions not maintained in SAP; 40% in shared drives            | 40% of contracts              | +11 days           | Process gap              | Contracts workshop      |
| PAIN-04 | Delivery Proof       | ePOD, temp logs, customs docs in TMS/email; not linked to delivery/billing       | 35% of deliveries             | +18 days           | Integration gap          | Logistics workshop      |
| PAIN-05 | Cash Application     | 66% payments multi-invoice / no reference; manual matching in F-28               | 66% of payments               | +16 days           | Process / tool gap       | AR aging analysis       |
| PAIN-06 | Dispute Mgmt         | No standardized codes; email/Excel tracker; avg resolution 22 days               | 18% of invoices disputed      | +10 days           | Process / tool gap       | Dispute log (5 mo)      |
| PAIN-07 | Credit Management    | Risk classes outdated; 12% orders manually reviewed; blocks released without doc | 12% of orders                 | +4 days            | Master data / config     | Credit workshop         |
| PAIN-08 | Output / e-Invoicing | 40% invoices manually uploaded to customer portals; format errors                | 40% of invoices               | +3 days            | Config gap               | Billing audit           |
| PAIN-09 | Revenue Recognition  | Manual cutoff testing; GTN variance delays close                                 | Monthly close                 | +2 days (close)    | Process gap              | Finance interview       |
| PAIN-10 | Master Data          | 23% customer masters duplicate/incomplete; payment terms inconsistent            | Ongoing                       | +5 days (indirect) | Governance gap           | MDG assessment          |

**Total estimated DSO impact of addressable pains:** ~92 days gross (stand-alone estimates; overlapping, so not additive). Net attributed impact: ~24 days (DSO increase 58 → 82; see [04-root-cause-analysis.md](04-root-cause-analysis.md)). Gap to industry benchmark (65 days): 17 days.

## Data Gaps Identified

| Gap                                       | Affected Analysis               | Workaround Used                                       |
| ----------------------------------------- | ------------------------------- | ----------------------------------------------------- |
| No unique dispute code taxonomy           | Pareto of dispute reasons       | Manual categorization of 5-month email sample (n=347) |
| GTN actuals vs accrual not tracked in SAP | Accrual variance quantification | Finance team manual reconciliation (quarterly)        |
| Delivery proof ↔ billing doc link missing | Revenue recognition blockers    | Logistics/AR manual email confirmation (2–5 days)     |
| Cash application match rate by rule       | Auto-rate improvement target    | Sample of 500 payments manually classified            |
| Contract price condition coverage in SAP  | Pricing accuracy baseline       | Contracts team manual audit of top 50 customers       |

## Validation Status

- Process flows: Validated in workshops with SH-02, SH-03, SH-04, SH-06, SH-08, SH-09, SH-11
- Frequency estimates: Synthetic (normally based on workshop consensus + 5-month data sample)
- DSO impact attribution: Reconstructed (Pareto of AR aging >60 days by dispute code + pricing variance + missing POD)
- System gaps: Synthetic (normally system access during workshops)
