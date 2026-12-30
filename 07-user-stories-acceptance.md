---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, not-yet-validated]
---

# User Stories and Acceptance Criteria — O2C Remediation

- Problem: 20 Must/Should business requirements (of 37 defined in 05 Business Requirements) need translation into testable user stories with observable Given/When/Then criteria for user acceptance testing (UAT).
- My contribution: Wrote INVEST-compliant user stories for all Must/Should requirements; defined Given/When/Then (GWT) acceptance criteria; mapped them to business requirements and test scenarios; reviewed them with AR, Billing, Credit and Sales super-users (experienced end users who test and champion the solution).
- Review first: [Traceability Matrix](08-traceability-matrix.csv) — BR → US → AC → TC traceability (business requirement → user story → acceptance criterion → test case).

## Summary

**Story count:** 24 user stories (14 Must, 10 Should) covering all 20 Must/Should requirements (BR-01 to BR-20). Acceptance criteria: 49 detailed Given/When/Then criteria for the Must stories (US-01 to US-14) and 10 summary criteria for the Should stories (US-15 to US-24) — **59 AC in total**.

**Story format:** As a [role], I want to [action], so that [value].

**Criteria format:** Given [precondition], When [action], Then [observable outcome].

**Roles with their own stories:** Sales Order Processor (SH-16), Contracts Administrator (SH-08), Billing Specialist (SH-04), Finance Controller (SH-15), Logistics Clerk (SH-09), AR (accounts receivable) Team Lead (SH-03), Treasury Lead, Credit Manager (SH-05), Head of O2C (SH-02), Master Data Owner (SH-12, US-19), Customer via Portal (US-16). Sales / Key Account Managers (KAM, SH-07) only receive notifications and have no story of their own.

**Terms used (short):** GTN (gross-to-net) = deductions such as rebates, chargebacks, returns and price protection that reduce revenue. ePOD = electronic proof of delivery. Cash application = matching incoming payments to open invoices. Dunning = automatic payment reminders. SLA = maximum time allowed to resolve a case. Provisional invoice = an invoice issued before delivery proof exists, with revenue held back (deferred). 

---

## Must-Have Stories (BR-01 to BR-10)

### BR-01: Contract Price Determination at Order Entry

**US-01** — As a Sales Order Processor, I want the system to determine the correct contract price automatically when I enter an order, so that I do not need to override prices by hand and invoices are accurate.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-01-1 | A valid customer exists with an active contract price for the ordered material | I create a sales order for that customer and material | The contract price is applied automatically; no manual entry is needed |
| AC-01-2 | A contract price exists but its validity date has expired | I create a sales order | The system uses the standard list price instead and shows a pricing warning |
| AC-01-3 | No contract price exists for the customer and material | I create a sales order | The system uses the standard list price without an error |
| AC-01-4 | A Sales Director needs to override the contract price for a strategic deal | I enter a manual price override and the dual-approval workflow starts | The override needs digital approval from the Sales Director and the Head of O2C (per RACI) before the order can be saved; the change is logged |
| AC-01-5 | Several contract prices overlap (customer-specific and material-specific) | I create a sales order | The most specific price wins: customer plus material first, then customer, then material |

---

### BR-02: Contract Master Data in SAP (Single Source)

**US-02** — As a Contracts Administrator, I want to maintain contract prices in SAP with versions and validity dates, so that Sales always uses current, approved prices.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-02-1 | I open the contract price maintenance screen | I create a new price record with validity dates, quantity scale and customer/material | The record is saved with a version number; the previous version is archived; the change is logged |
| AC-02-2 | A contract price is created with a future start date | The start date arrives | The price becomes active automatically; no manual activation is needed |
| AC-02-3 | I try to create a second price for the same customer, material and price type with overlapping validity | I save | The system rejects it with the message "Overlapping validity not allowed for this price key" |

**US-03** — As a Contracts Administrator, I want to migrate all active contracts from SharePoint/Excel into SAP, so that there is a single source of truth for pricing.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-03-1 | A migration file (CSV/XML) with 500+ contract prices is prepared from the template | I run the load with SAP's standard data migration tool | All records are created in SAP; the error log shows less than 1% failures; every failure has a clear reason code |
| AC-03-2 | The migration is complete | I run the reconciliation report | Source count equals SAP count; all key fields (customer, material, price, validity, scale) match |
| AC-03-3 | A contract in SharePoint is updated after the migration | The change request workflow in SAP is completed | The SAP price record reflects the update; the SharePoint version is marked "Migrated — SAP is master" |
| AC-03-4 | The migration is reconciled (AC-03-2) and cutover is completed | The legacy SharePoint/Excel contract folders are decommissioned | The folders are set to read-only and archived; further contract changes are possible only through the SAP change workflow |

---

### BR-03: GTN Accrual Posting at Billing

**US-04** — As a Billing Specialist, I want GTN accruals (rebate, chargeback, return, price protection) to be calculated and booked automatically when the invoice is created, so that revenue is shown net of expected deductions and no spreadsheet is needed.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-04-1 | An invoice is created for a customer and material with active GTN rules | The invoice is saved | The accounting document has separate lines for Volume Rebate Accrual, Chargeback Accrual, Return Provision and Price Protection Accrual — each with the correct ledger account, profit center and a reference to the contract and price |
| AC-04-2 | A chargeback rule depends on the payer (different payer = different percentage) | An invoice is created for a distributor who sells to that payer | The system finds the payer linked to the distributor and applies that payer's chargeback percentage |
| AC-04-3 | A volume rebate has retroactive tiers (for example, over 1,000 units = 5%, over 2,000 = 8%) | An invoice is booked for a customer with year-to-date volume of 1,200 units | The accrual uses the 5% tier, based on year-to-date volume including the current invoice; the retroactive correction is out of scope here (it belongs to US-15 / BR-11) |
| AC-04-4 | A return provision is required for temperature-sensitive products | An invoice is created for a cold-chain material | The return provision percentage, based on the historical return rate for that material, is booked to the provision account |
| AC-04-5 | Finance needs to audit an accrual amount | Finance opens the accounting document and drills down to the invoice and its "GTN Accrual Details" | Full trace: contract → price → rule → input values → calculated amount → ledger account |

**US-05** — As a Finance Controller, I want the difference between booked and actual GTN claims reported monthly, so that provisions are accurate and surprises in the profit and loss statement are minimal.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-05-1 | A month-end period has booked accruals and recorded customer claims or deductions | The variance report is generated | The report shows Accrued year-to-date, Actual Claimed year-to-date and Variance %, by customer, material and GTN type; variance outside ±5% (the target accuracy) is flagged |
| AC-05-2 | A chargeback claim exceeds its accrual by more than 15% | The variance report runs | An alert goes to the Finance Controller and the Contracts Administrator for contract review (an escalation level above the ±5% flag) |

---

### BR-04: Delivery Proof Auto-Link to Billing

**US-06** — As a Logistics Clerk, I want the electronic proof of delivery (including the temperature log) from the transport system to attach automatically to the SAP delivery and invoice, so that billing is not blocked and I do not have to email documents.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-06-1 | A delivery has left the warehouse (goods issue posted in SAP) | The carrier completes delivery in the transport system and the proof (PDF plus data: timestamp, GPS, temperature file) is generated | The proof is received automatically, attached to the SAP delivery, and the delivery status changes to "Proof Received" |
| AC-06-2 | An invoice is created for a delivery that has proof attached | The invoice is saved | The proof is copied to the invoice automatically; the flag "POD Attached" = Yes |
| AC-06-3 | Billing is attempted for a delivery without proof (cold-chain material; this is the default rule per BR-04, and a billing block can be configured per customer or product) | The invoice is saved | A provisional invoice is created: revenue goes to a deferred-revenue account; the flag "POD Missing" = Yes; an email goes automatically to the Logistics Clerk and the Key Account Manager |
| AC-06-4 | The proof arrives after the provisional invoice was created | The system processes the late proof | The provisional invoice is reversed; the final invoice is created and revenue is recognized; deferred revenue is cleared |

**US-07** — As an AR Team Lead, I want to see the delivery proof directly on the dispute screen, so that I can resolve proof-related disputes without emailing Logistics.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-07-1 | A dispute of type "POD_MISSING" is opened for an invoice | I open the dispute case | The proof attachment (or a "Missing" status with the expected date) is visible in the case header |

---

### BR-05: Cash Application Auto-Match ≥80%

**US-08** — As an AR Team Lead, I want incoming payments to be matched and cleared against open invoices automatically, so that I only handle exceptions.

| AC ID   | Given                                                                                      | When                      | Then                                                                                                                                                                   |
| ------- | ------------------------------------------------------------------------------------------ | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-08-1 | A bank statement is imported with payments that contain a structured payment reference     | SAP Cash Application runs | Payments with a valid reference are matched to open invoices and cleared; a clearing document is posted                                                                |
| AC-08-2 | One payment covers several invoices (batch payment) and each invoice has its own reference | Cash Application runs     | The model allocates oldest-first (configurable) or proportionally; each invoice is cleared; the allocation log is visible                                              |
| AC-08-3 | A payment has no reference or an unreadable one                                            | Cash Application runs     | The payment goes to the Exception Queue with suggestions (top 3 matches by amount, date and customer); the AR TYeam Lead confirms one and the model learns             |
| AC-08-4 | The auto-match rate is measured                                                            | The dashboard refreshes   | Auto-match rate is at least 75% at UAT/go-live acceptance and at least 80% (target) 30 days after go-live, after model tuning; exception count and aging are displayed |

**US-09** — As a Treasury Analyst, I want bank statements imported automatically every day, so that cash application runs without a manual file upload.

| AC ID   | Given                                                               | When                   | Then                                                                                                 |
| ------- | ------------------------------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------- |
| AC-09-1 | A scheduled daily file import is configured for HCB's 3 house banks | The nightly batch runs | The statements appear in SAP without manual action; the import log shows success or failure per bank |

---

### BR-06: Structured Payment Reference on All Invoices

**US-10** — As a Billing Specialist, I want every invoice (PDF, email, e-invoice) to include a payment QR code and a structured payment reference (ISO 11649), so that customers can pay correctly and cash application matches automatically.

| AC ID   | Given                                              | When                   | Then                                                                                                                                                                           |
| ------- | -------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| AC-10-1 | An invoice is generated for a DACH customer        | Output management runs | The PDF contains a payment QR code (EPC/GiroCode for Germany and Austria) with IBAN, amount and reference; the ISO 11649 reference is printed in the "Payment Reference" field |
| AC-10-2 | An invoice is sent as an e-invoice through Peppol  | Output management runs | The e-invoice file contains the ISO 11649 reference in its payment-reference field and the due date in its payment-terms field                                                 |
| AC-10-3 | An invoice is generated for a Swiss customer (CHF) | Output management runs | The PDF contains a Swiss QR-bill payment part that carries the ISO 11649 creditor reference                                                                                    |

---

### BR-07: Dispute Management with Standard Codes and SLA Workflow

**US-11** — As an AR Team Lead, I want disputes to be created automatically from payment differences and customer emails, categorized with standard codes and routed to the right owner with an SLA timer, so that resolution is fast and measurable.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-11-1 | A payment clears with a remaining difference (short payment) | Cash application posts the clearing | A dispute case is created automatically: Type = PRICING (price difference) or GTN_VARIANCE (rebate difference); Owner = Contracts / Pricing Admin (SH-08) for PRICING or Finance Controller (SH-15) for GTN_VARIANCE (per Dispute-Type RACI in 02-stakeholder-map.md); the SLA timer starts across investigation and resolution (PRICING = 5 days, GTN_VARIANCE = 10 days) |
| AC-11-2 | A customer emails a price complaint to the dispute mailbox | AI classification returns a high-confidence result (threshold configurable) | A dispute case is created: Type = PRICING; Owner = Contracts / Pricing Admin (SH-08); SLA = 5 days; the customer receives the case ID; low-confidence emails go to a manual triage queue |
| AC-11-3 | A dispute reaches 80% of its allowed time across the investigation and resolution sub-process (e.g., 4.0 days / 96 h for PRICING, 2.4 days / 57.6 h for POD_MISSING, 8.0 days / 192 h for 10-day types) | The hourly or event-driven SLA timer triggers | An escalation email goes to the owner, the owner's manager and the Key Account Manager while the case remains open |
| AC-11-4 | A dispute is resolved (invalid cases closed at intake as *Dispute Closed (Invalid / Rejected)*; valid cases closed as *Credit Memo Issued*, *Write-Off Posted*, or *Dispute Rejected (Customer Pays)*) | The owner sets the status to Resolved | The SLA timer stops; the resolution code is recorded; the customer is notified; dispute aging is updated in the dashboard |
| AC-11-5 | A dispute of type "POD_MISSING" is created | The dispute opens | Owner = Logistics / Warehouse Lead (SH-09, Responsible per Dispute-Type RACI); AR Team Lead (SH-03) and Billing Specialist (SH-04) are consulted; SLA = 3 days; the case links automatically to the delivery proof status (US-07) |
| AC-11-6 | A dispute of type QUALITY, TERMS or OTHER is created (from any channel above) | The dispute opens | The case is routed to the owner defined in the Dispute-Type RACI (QUALITY → SH-09 Logistics / Warehouse Lead; TERMS → SH-03 AR Team Lead; OTHER → SH-03 AR Team Lead); the SLA timer starts at 10 days (confirmed in the 2026-02-19 Fit-to-Standard workshop) across investigation and resolution; escalation at 80% (8.0 days / 192 h) applies |

---

### BR-08: Credit Risk Class Automation and Block Enforcement

**US-12** — As a Credit Manager, I want customer risk classes calculated nightly from payment behaviour and external scores, with automatic limit assignment and documented block release, so that credit decisions are consistent and auditable.

| AC ID   | Given                                                                                                                               | When                              | Then                                                                                                                                                                                                          |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-12-1 | The nightly risk class job runs                                                                                                     | It processes each active customer | The risk class (01–10) is updated using DSO trend (3 months), payment reliability, credit insurer score and financial health; the credit limit is assigned automatically from the risk class table            |
| AC-12-2 | A customer's risk class gets worse (for example, 03 → 06)                                                                           | The next order is entered         | Soft block (warning) for risk classes 04–06; hard block (the order is blocked / enters an approval workflow); Sales sees the block reason in the order                                                        |
| AC-12-3 | Sales requests the release of a hard-blocked customer                                                                               | The release workflow is triggered | It requires a reason code (for example, "New collateral", "Parent guarantee") and digital approval from the Credit Manager and the Head of O2C (per RACI); the release is logged with timestamp and approvers |
| AC-12-4 | A reduced credit-insurer coverage limit for a buyer is loaded into SAP (file or manual upload; the automated feed is US-23 / BR-19) | The next nightly run executes     | The risk class is recalculated; the limit is adjusted; affected open orders are flagged for review                                                                                                            |

---

### BR-09: e-Invoicing Compliance (EN 16931 / Peppol)

**US-13** — As a Billing Specialist, I want 100% of DACH invoices sent as e-invoices through Peppol with a QR-code PDF as fallback, so that we are compliant and customers receive invoices in their preferred format.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-13-1 | An invoice is created for a customer registered on Peppol | Output management chooses the channel | The e-invoice is sent through a Peppol access point (certified provider); status "Sent" appears in the output status monitor; the customer receives it in their own system |
| AC-13-2 | The customer is not on Peppol | Output management chooses the channel | A PDF with QR code and ISO 11649 reference is emailed; status "Emailed" appears in the monitor |
| AC-13-3 | Sending through Peppol fails (technical error) | Output management retries | It retries 3 times (every 15 minutes), then falls back to email; an alert goes to IT if all attempts fail |

---

### BR-10: DSO Dashboard (Countback, Aging, Dispute, Cash Application)

**US-14** — As a Head of O2C, I want a dashboard (SAP Analytics Cloud) refreshed daily that shows countback DSO by segment, receivables aging, dispute volume and age by code, cash application auto-rate and GTN variance, so that I can track the remediation impact in near real time.

| AC ID | Given | When | Then |
|-------|-------|------|------|
| AC-14-1 | The dashboard is opened | Data refreshes on the daily schedule | All tiles show current data (previous day); no "data stale" warning |
| AC-14-2 | I filter by the "Distributor" segment | The dashboard updates | Countback DSO, aging, dispute mix and cash application rate show distributors only |
| AC-14-3 | DSO rises by more than 5 days compared with the prior month | I view the trend tile | A red alert flag appears; I can drill down to the top 10 customers driving the increase |
| AC-14-4 | I need data for a Board pack | I click "Export" | A CSV/PDF is generated with the current filter context and a timestamp |

---

## Should-Have Stories (BR-11 to BR-20) — Abridged

Each Should story has one summary Given/When/Then criterion mapped to an explicit `AC ID` for traceability.

| AC ID   | US ID | BR    | Role               | Title                                   | Key AC (Sample)                                                                                                                                                                                                                                            |
| ------- | ----- | ----- | ------------------ | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-15-1 | US-15 | BR-11 | Finance Controller | Rebate/Chargeback Settlement Automation | Given the monthly run, When executed, Then the retroactive tier correction and the difference are posted and a settlement statement is generated per customer                                                                                              |
| AC-16-1 | US-16 | BR-12 | Customer (Portal)  | Customer Self-Service Portal            | Given portal access, When a customer raises a dispute, Then a case is created in SAP with a standard code and the SLA starts; When the customer clicks "Pay Now", Then the ISO 11649 reference and amount are pre-filled                                   |
| AC-17-1 | US-17 | BR-13 | AR Team Lead       | Automated Dunning with Escalation       | Given a dunning run, When an invoice is disputed, Then it is excluded from dunning; When resolved, Then it is included again at the correct level; When level 3 is reached, Then an escalation task goes to the Credit Manager and the Key Account Manager |
| AC-18-1 | US-18 | BR-14 | Billing Specialist | Intercompany Billing Automation         | Given a delivery to a group company, When the goods issue is posted, Then the intercompany invoice is created automatically and internal balances are eliminated                                                                                           |
| AC-19-1 | US-19 | BR-15 | Master Data Owner  | Master Data Quality Scorecard           | Given the monthly run, When the scorecard is generated, Then duplicates, missing payment terms and expired contracts are listed and alerts are sent                                                                                                        |
| AC-20-1 | US-20 | BR-16 | Finance Controller | Revenue Recognition Cutoff Automation   | Given a delivery with proof, When billing happens, Then revenue accounting records the delivery obligation at the delivery date and variable consideration at accrual                                                                                      |
| AC-21-1 | US-21 | BR-17 | Logistics Clerk    | Carrier Invoice Verification            | Given a carrier invoice, When the three-way match (carrier invoice, delivery proof, freight contract) runs, Then the invoice is posted automatically; a variance above 5% goes to an exception list                                                        |
| AC-22-1 | US-22 | BR-18 | Treasury Analyst   | Multi-Bank Connection                   | Given the direct bank connection is configured, When a statement is received from the bank, Then it appears in SAP; format errors go to an exception log (the daily file import is US-09 / BR-05)                                                          |
| AC-23-1 | US-23 | BR-19 | Credit Manager     | Credit Insurance Integration            | Given the insurer data feed, When a coverage limit changes, Then the limit is stored, the risk class is updated in the next run and affected open orders are flagged; a claim workflow is available                                                        |
| AC-24-1 | US-24 | BR-20 | Head of O2C        | Predictive DSO and Bad Debt             | Given historical data, When the model runs, Then a 30/60/90-day DSO forecast and a bad-debt probability per customer are produced                                                                                                                          |

---

## Story Quality Checklist

- [x] Independent — Each story can be developed and tested in isolation, within the dependencies listed in [05-business-requirements.md](05-business-requirements.md) (Dependencies and Boundaries)
- [x] Negotiable — Scope is adjustable (for example, SLA days, auto-match %)
- [x] Valuable — Every story traces to DSO reduction or compliance (BR → PAIN)
- [x] Small — Max 6 AC per story; most 3-5
- [x] Testable — All detailed AC (US-01 to US-14) are observable Given/When/Then; Should stories (US-15 to US-24) carry one summary criterion each
- [x] Traceable — Full BR → US → AC → TC in [08-traceability-matrix.csv](08-traceability-matrix.csv)

## Validation Status

- Stories and AC: Reconstructed from workshop outputs with super-users (SH-03, SH-04, SH-05, SH-06, SH-08, SH-09, SH-15, SH-16) and reviewed in the UAT Design Session (`2026-03-12` in [02-stakeholder-map.md](02-stakeholder-map.md))
- INVEST compliance: Self-assessed; not independently audited
- Test scenarios: Derived in [09-test-scenarios.md](09-test-scenarios.md)
- UAT execution: Not yet validated — pending project launch