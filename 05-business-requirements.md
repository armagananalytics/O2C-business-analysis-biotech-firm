---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, not-yet-validated]
---

# Business Requirements — O2C Remediation (MoSCoW + Fit-Gap)

- Problem: HCB (a fictional biotech company) needs a launch-ready requirements baseline for a 90-day order-to-cash (O2C) remediation that reduces DSO (days sales outstanding) from 82 to 65 days or less.
- My contribution: Facilitated Fit-to-Standard workshops (5 days); translated pain points into atomic, testable requirements; prioritized them with MoSCoW.
- Review first: [Traceability Matrix](08-traceability-matrix.csv) — PAIN → BR → US → AC → TC traceability (pain point → business requirement → user story → acceptance criterion → test case).

## Summary

**Scope:** SAP S/4HANA Cloud, Private Edition (System Conversion from ECC 6.0) — sales and billing, accounts receivable, credit management, invoice output, cash application, e-invoicing. Region: DACH (Germany, Austria, Switzerland).

**Requirements count:** 37 in total (BR-01 to BR-37) — 10 Must, 10 Should, 10 Could, 7 Won't. Must and Should (20 requirements) are in release scope; Fit-Gap and effort estimates cover these 20.

**Fit-Gap outcome — Must and Should, 20 requirements:**

| Classification                                 | Count | %   | Requirements                                                                                                                                                                 |
| ---------------------------------------------- | ----- | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fit (SAP standard already does it)             | 6     | 30% | BR-01, BR-05, BR-09, BR-13, BR-14, BR-18                                                                                                                                     |
| Gap — settings only (configuration)            | 3     | 15% | BR-02, BR-08, BR-15                                                                                                                                                          |
| Gap — extra build needed (extension) (add-ons) | 11    | 55% | 5 connections to other systems (BR-04, BR-10, BR-12, BR-17, BR-19), 4 extra logic add-ons (BR-03, BR-07, BR-11, BR-16), 1 document layout (BR-06), 1 analytics model (BR-20) |

Classification rule: the heaviest part of a requirement decides its class (for example, settings plus a new document layout counts as extension). BR-02's data migration uses SAP's standard migration tool and is counted as settings only. Could (10): 1 Fit (BR-28), 9 need extra build; not estimated. Won't (7): not classified.

**Design stance:** No custom programming inside the SAP core is planned for Must/Should requirements. The 11 extension items are built next to the core with SAP's standard add-on tools (SAP Business Technology Platform, short BTP, and SAP Analytics Cloud for dashboards). This is an assumption to confirm with the SAP functional lead.

## Terms Used in This File

| Term | Plain meaning |
|------|---------------|
| O2C (order-to-cash) | The whole process from a customer order to the money arriving |
| DSO | Days sales outstanding: average days between invoice and payment (lower is better) |
| GTN (gross-to-net) | Deductions between list price and what the company really earns, such as rebates, chargebacks, returns and price protection |
| Rebate / chargeback | Rebate: a discount paid later for volume. Chargeback: a refund to a distributor who sold to a customer at a lower contract price |
| Contract price | The price agreed with a customer in a contract, stored in SAP and used automatically on orders |
| ePOD | Electronic proof of delivery (signature, time, location, temperature log) |
| TMS | Transport management system used by the carrier or logistics team |
| Cash application | Matching an incoming payment to the open invoices it pays |
| Clearing | Closing an open invoice in the books once it is paid |
| Dunning | Automatic payment reminders at increasing levels |
| Dispute | A customer's objection to an invoice (wrong price, missing delivery proof and so on) |
| Credit limit / risk class / credit block | The maximum open amount allowed for a customer / a rating of the customer's payment risk / a stop on new orders when the limit or risk is exceeded |
| Structured payment reference | A standardized reference number on the invoice (international standard ISO 11649) that lets the bank data be matched automatically |
| e-invoicing / Peppol | Sending invoices as machine-readable files through a European network (Peppol) according to the European e-invoice standard EN 16931 |
| SLA | Service level agreement: the maximum time allowed to resolve a case |
| Master data | Core records such as customers, materials and contracts |
| Fit-Gap | Comparing a requirement with what the software does as delivered (Fit) and listing what is missing (Gap) |
| MoSCoW | Priority method: Must, Should, Could, Won't |
| Person-day (PD) | One person working one day; used for effort estimates |

## MoSCoW Requirements

### MUST HAVE — Critical for DSO Reduction and Go-Live

| BR ID | Title                                                           | Pain Point       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Fit/Gap                             | Priority |
| ----- | --------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | -------- |
| BR-01 | Contract Price Determination at Order Entry                     | PAIN-01, PAIN-03 | When a sales order is entered, the system finds the contract price automatically. Manual price changes are only possible with authorization and a second approver (dual control).                                                                                                                                                                                                                                                                                                      | Fit (settings)                      | P1       |
| BR-02 | Contract Master Data in SAP (Single Source)                     | PAIN-03          | All active contracts are maintained in SAP with versions, validity dates and status. The legacy SharePoint/Excel contract files are retired. Existing contracts are loaded with SAP's standard data migration tool.                                                                                                                                                                                                                                                                    | Gap (settings)                      | P1       |
| BR-03 | GTN Accrual Posting at Billing (Rebate/Chargeback/Return)       | PAIN-02          | When an invoice is created, the system calculates and books the expected deductions: volume rebate, payer chargeback, return provision and price protection. Each deduction has its own accounting line that can be traced back to contract, product and customer. Scope: posting at billing plus a report comparing booked and actual claims. The monthly settlement and the retroactive volume-tier correction belong to BR-11.                                                      | Gap (extension — extra logic)       | P1       |
| BR-04 | Delivery Proof Auto-Link to Billing Document                    | PAIN-04          | The electronic proof of delivery (PDF plus timestamp, GPS and temperature log) is received from the transport system, attached to the delivery, copied to the invoice and visible on the AR dispute screen. Billing rule (default): for cold-chain products without proof, a provisional invoice is created and revenue is deferred; the final invoice and revenue recognition follow when the proof arrives. Optional per customer or product: block billing until proof is attached. | Gap (extension — system connection) | P1       |
| BR-05 | Cash Application Auto-Match ≥80%                                | PAIN-05          | SAP's machine-learning cash application is trained on 24 months of history (minimum 6 months clean history required). Matching uses the structured payment reference, invoice number, amount and customer. One payment can cover several invoices (oldest first or proportional, configurable). Payments with less than 80% confidence go to an exception queue. Bank statements are imported daily without manual upload (simple file import); the direct bank connection is BR-18.   | Fit (settings + model training)     | P1       |
| BR-06 | Structured Payment Reference on All Invoices                    | PAIN-05          | Every invoice (print, email, e-invoice) carries a payment QR code (EPC/GiroCode for Germany and Austria, QR-bill for Switzerland) and a structured payment reference (ISO 11649). Showing the reference in the customer portal is delivered with BR-12.                                                                                                                                                                                                                                | Gap (settings + document layout)    | P1       |
| BR-07 | Dispute Management with Standard Codes and SLA Workflow         | PAIN-06          | Six dispute types with fixed SLA and RACI owner (confirmed in the 2026-02-19 Fit-to-Standard workshop; see [Stakeholder Map & RACI](02-stakeholder-map.md)): PRICING = 5 days (SH-08 Contracts / Pricing Admin), POD_MISSING = 3 days (SH-09 Logistics / Warehouse Lead), QUALITY = 10 days (SH-09 Logistics / Warehouse Lead), GTN_VARIANCE = 10 days (SH-15 Finance Controller), TERMS = 10 days (SH-03 AR Team Lead), OTHER = 10 days (SH-03 AR Team Lead). Cases are created automatically from payment differences, customer emails (AI classification) or manual entry, routed to the owner defined in the RACI, timed across the full investigation and resolution sub-process (T_Collab + T_Resolve) and escalated at 80% of the SLA via an hourly or event-driven timer (e.g., 2.4 days / 57.6 h for POD_MISSING, 4 days / 96 h for PRICING, 8 days / 192 h for 10-day types). Closure outcomes are standardized: invalid cases are closed at intake as Dispute Closed (Invalid / Rejected); valid cases close as Credit Memo Issued, Write-Off Posted, or Dispute Rejected (Customer Pays). Portal-originated cases are delivered with BR-12. | Gap (settings + extra logic)        | P1       |
| BR-08 | Credit Risk Class Automation and Block Enforcement              | PAIN-07          | Each night the system calculates a risk class (01–10) from payment history, DSO trend, financial score and credit insurance score, and assigns a credit limit automatically. Releasing a credit block requires a documented reason code and dual approval. The insurer score is loaded as data (file or manual); the automated insurer feed is BR-19.                                                                                                                                  | Gap (settings)                      | P1       |
| BR-09 | e-Invoicing Compliance (EN 16931 / Peppol)                      | PAIN-08          | 100% of DACH invoices are sent as e-invoices through the Peppol network. Fallback: PDF with QR code and structured payment reference. The sending status is visible in SAP.                                                                                                                                                                                                                                                                                                            | Fit (settings)                      | P1       |
| BR-10 | DSO Dashboard (Countback DSO, Aging, Dispute, Cash Application) | All              | An SAP Analytics Cloud dashboard shows countback DSO by segment, receivables aging, dispute volume and age by code, cash application auto-rate and GTN accrual variance. Refreshed daily, with role-based access.                                                                                                                                                                                                                                                                      | Gap (extension — system connection) | P1       |

### SHOULD HAVE — High Value

| BR ID | Title                                                    | Pain Point       | Description                                                                                                                                                                    | Fit/Gap                             |
| ----- | -------------------------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------- |
| BR-11 | Rebate/Chargeback Settlement Automation                  | PAIN-02          | Monthly settlement run: compares actual claims with booked accruals, posts the difference, corrects retroactive volume tiers and sends a settlement statement to the customer. | Gap (extension)                     |
| BR-12 | Customer Self-Service Portal (Dispute, Invoice, Payment) | PAIN-06, PAIN-08 | Portal for invoice download, raising disputes with a standard code, payment status and delivery proof view. Target: 60% fewer emails.                                          | Gap (extension — system connection) |
| BR-13 | Automated Dunning with Escalation                        | PAIN-07          | Three dunning levels; level 3 automatically escalates to the Credit Manager and the Key Account Manager (KAM). Disputed invoices are excluded from dunning.                    | Fit (settings)                      |
| BR-14 | Intercompany Billing Automation                          | PAIN-05          | For HCB group companies, the intercompany invoice is created automatically at delivery, which removes manual reconciliation.                                                   | Fit (settings)                      |
| BR-15 | Master Data Quality Scorecard and Alerts                 | PAIN-10          | Monthly scorecard: duplicate customers, missing payment terms, invalid tax numbers, expired contracts. Alerts go to the master data owner.                                     | Gap (settings)                      |
| BR-16 | Revenue Recognition Cutoff Automation                    | PAIN-09          | SAP's revenue accounting is set up for biotech: revenue is recognized at delivery (with proof of delivery), and variable consideration (GTN) is recognized at accrual.         | Gap (extension)                     |
| BR-17 | Carrier Invoice Verification (Freight Audit)             | PAIN-04          | Three-way match: carrier invoice against delivery proof against freight contract; automatic posting of matched invoices. Reduces logistics disputes.                           | Gap (extension — system connection) |
| BR-18 | Bank Statement Processing (Multi-Bank Connection)        | PAIN-05          | Direct, automated connection to several banks: import, reading of different bank formats and start of cash application. Exception handling for format deviations.              | Fit (settings)                      |
| BR-19 | Credit Insurance Integration                             | PAIN-07          | Policy limits, covered buyers and claim workflow in SAP. The risk class is updated automatically from the insurer's data feed.                                                 | Gap (extension — system connection) |
| BR-20 | Advanced Analytics: Predictive DSO and Bad Debt          | All              | Predictive model: DSO forecast for 30/60/90 days and bad-debt probability per customer. Inputs: payment behavior, dispute history, macro data.                                 | Gap (extension)                     |

### COULD HAVE — Nice to Have, Phase 2

| BR ID | Title | Description | Fit/Gap |
|-------|-------|-------------|---------|
| BR-21 | AI-Powered Contract Ingestion (PDF → SAP) | Text recognition reads pricing terms from contract PDFs and fills the SAP contract prices | Gap (extension) |
| BR-22 | Dynamic Discounting (Early Payment Options) | Offer a 1-2% discount for payment within 15 days via the portal; apply it automatically on receipt | Gap (extension) |
| BR-23 | Blockchain-Based Proof of Delivery for Cold Chain | Tamper-proof temperature log on a ledger; auditor access | Gap (extension) |
| BR-24 | Automated Chargeback Validation vs Payer Data | Match chargeback claims with payer reimbursement data, if available | Gap (system connection) |
| BR-25 | Customer Health Score (Churn Risk + Payment Risk) | One score shared by Sales and Finance | Gap (extension) |
| BR-26 | Electronic Bank Guarantee Management | Digital guarantee workflow for high-risk customers | Gap (extension) |
| BR-27 | Multi-GAAP Revenue Reporting (IFRS 15 + Local) | Parallel revenue recognition for statutory reporting | Gap (extension) |
| BR-28 | Automated Tax Determination | For cross-border DACH and EU sales | Fit (settings) |
| BR-29 | Process Mining Continuous Monitoring | Analyze system event logs to find bottlenecks | Gap (system connection) |
| BR-30 | Chatbot for AR Clerk Support (Dispute, Clearing) | AI assistant in Teams or SAP | Gap (extension) |

### WON'T HAVE (This Phase) — Explicitly Deferred

| BR ID | Title                                                          | Reason                                                               |
| ----- | -------------------------------------------------------------- | -------------------------------------------------------------------- |
| BR-31 | Full New S/4HANA Implementation (Greenfield)                   | Out of scope; this program improves the existing system (brownfield) |
| BR-32 | CRM Replacement                                                | Separate program                                                     |
| BR-33 | Non-DACH Entity Rollout                                        | Phase 2+                                                             |
| BR-34 | Custom Mobile App for Field Sales                              | Low return on investment                                             |
| BR-35 | AI-Powered Collections Negotiation                             | Immature technology; regulatory risk                                 |
| BR-36 | Real-Time Treasury (In-House Bank)                             | Separate workstream                                                  |
| BR-37 | Full Revenue Recognition (IFRS 15) Automation for All Entities | Phased by entity                                                     |

## Fit-Gap Detail (Must/Should Only)

| BR ID | SAP standard function used | What must be set up or built | Type | Effort (Person-Days) |
|-------|----------------------------|------------------------------|------|----------------------|
| BR-01 | Standard pricing | Pricing rules and sequence for contract prices; pricing procedure adjusted | Settings | 12 |
| BR-02 | Contract price maintenance | Price record layout by customer and material; data migration of existing contracts | Settings + migration | 20 |
| BR-03 | Billing | Decision rules for each GTN type; accrual accounts; link to accounting | Extra logic | 35 |
| BR-04 | Delivery and attachments | Connection to the transport system; attachment of proof to delivery and invoice | System connection | 25 |
| BR-05 | SAP Cash Application | Prepare 24 months of training data; deploy the model; confidence threshold; exception queue | Settings + ML | 30 |
| BR-06 | Output management | Invoice layout with QR code and payment reference; output rules; e-invoice network registration | Settings + layout | 18 |
| BR-07 | Collections and dispute management | Dispute types; workflow; SLA escalation; email and portal intake | Settings + extra logic | 28 |
| BR-08 | Credit management | Risk class rules; credit limit assignment; block reason codes; approval workflow | Settings | 15 |
| BR-09 | e-Invoicing | Registration with the e-invoice network; partner profiles; status monitor; fallback setup | Settings | 10 |
| BR-10 | Analytics dashboard | Data model; dashboard pages; scheduling; roles | System connection | 22 |
| BR-11 | Standard accounting postings | Settlement run; difference posting; statement output | Extension | 30 |
| BR-12 | SAP BTP add-on platform | Portal design; login; services for disputes and payments | System connection | 40 |
| BR-13 | Dunning | Dunning procedure; levels; texts; exclusion of disputed invoices | Settings | 8 |
| BR-14 | Intercompany billing | Billing type; partner determination; elimination of internal balances | Settings | 10 |
| BR-15 | Master data tools | Data views; scheduling; alert setup | Settings | 12 |
| BR-16 | Revenue accounting | Identify delivery obligations; variable consideration; price allocation | Extension | 45 |
| BR-17 | Invoice verification (extended) | Three-way match logic; automatic posting; carrier portal | System connection | 35 |
| BR-18 | Bank connectivity | Bank connection; format mapping; reading rules | Settings | 15 |
| BR-19 | Credit management (extended) | Insurer interface; risk class update; claim workflow | System connection | 25 |
| BR-20 | Predictive analytics | Historical data set; model training; dashboard integration | Extension | 30 |

**Total Must/Should effort (settings + extension): 465 person-days** (Must 200 + Should 265). Capacity: 5 functional + 2 technical + 1 test FTE (full-time equivalents) = 8 FTE × about 64 working days (90 calendar days) ≈ 512 person-days. This is feasible but at roughly 91% load.

## Dependencies and Boundaries

Some requirements are close neighbours. This table shows where one ends and the next begins.

| Pair | Boundary |
|------|----------|
| BR-03 / BR-11 | BR-03: booking deductions at billing plus a report comparing booked and actual claims. BR-11: monthly settlement run, retroactive volume-tier correction and settlement statements. |
| BR-05 / BR-18 | BR-05: daily bank statement import by simple file so cash application runs without manual upload. BR-18: direct multi-bank connection with format mapping and exception handling. |
| BR-07 / BR-12 | BR-07: cases created from payment differences, customer emails (AI classification) and manual entry. BR-12: the portal channel (raise dispute, invoices, payment status, payment reference display). |
| BR-08 / BR-19 | BR-08: risk class based on the loaded insurer score. BR-19: automated insurer data feed and claim workflow. |

## Requirements Quality Checklist (INVEST + Atomic)

- [x] Each BR is Independent (can be implemented and tested separately, within the dependencies listed above)
- [x] Each BR is Negotiable (scope adjustable via MoSCoW)
- [x] Each BR is Valuable (traces to DSO reduction or compliance)
- [x] Each BR is Estimable (effort estimated in Fit-Gap)
- [x] Each BR is Small (max 45 PD; 10 of 20 below 25 PD)
- [x] Each BR is Testable (acceptance criteria defined in [07-user-stories-acceptance.md](07-user-stories-acceptance.md))
- [x] Each BR is Atomic (single capability, not compound)
- [x] Each BR has traceability to PAIN (see [08-traceability-matrix.csv](08-traceability-matrix.csv))

## Validation Status

- Requirements: Validated in Fit-to-Standard workshops with SH-02, SH-03, SH-04, SH-05, SH-06, SH-08, SH-09, SH-11, SH-12, SH-15, SH-17
- Fit-Gap: Not verified in a SAP system — based on SAP documentation and the functional lead's assessment
- Effort estimates: Reconstructed from similar project benchmarks (±30% accuracy)
- MoSCoW: Agreed with VP Finance (SH-01) and Head of O2C (SH-02) in the Solution Design Review