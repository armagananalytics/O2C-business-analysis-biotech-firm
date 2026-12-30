---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, not-yet-validated]
---

# Test Scenarios — UAT for O2C Remediation

- Problem: 24 user stories with 59 acceptance criteria (AC) need executable test scenarios for User Acceptance Testing (UAT) before go-live.
- My contribution: Designed one test case per acceptance criterion; defined test data, steps, expected results and testers; kept the numbering identical to the traceability matrix.
- Review first: [Traceability Matrix](08-traceability-matrix.csv) — every TC ID maps to one AC, one user story, one business requirement and one pain point.

## Summary

**Test scope:** All Must (BR-01 to BR-10) and Should (BR-11 to BR-20) requirements, as in [05-business-requirements.md](05-business-requirements.md).

**Test count:** 59 test cases (TC-01 to TC-59): 49 for the Must stories (one per detailed acceptance criterion in [07-user-stories-acceptance.md](07-user-stories-acceptance.md)) and 10 for the Should stories (one per summary criterion).

**How to read a test case:** Setup = the data that must exist. Steps = what the tester does. Expected result = what the tester must see for the case to pass. The AC column links to the criterion in file 07 User stories & acceptance. The Should stories have one summary criterion each, numbered AC-15-1 (US-15) to AC-24-1 (US-24) in file 07 and mirrored in the traceability matrix. SAP-specific names (transactions, tables, formats) are not used here; they are in [11-technical-appendix.md](11-technical-appendix.md).

**Test phases:** Unit (developer) → Integration (connections between systems) → System (SAP S/4HANA Cloud) → UAT (business users) → Performance → Regression.

**Environment:** SAP S/4HANA Cloud quality system plus a test area on SAP's add-on platform (BTP) for the connections and the portal (assumption to confirm with the SAP technical lead).

**Execution status:** All cases are Designed and not executed. UAT runs in Phase 3 of the 90-day plan (Days 61–81), see [10-improvement-plan-90day.md](10-improvement-plan-90days.md).

## Test Data Setup (Prerequisites)

| Data set | Description | Source | Volume |
|----------|-------------|--------|--------|
| Customers | 50 DACH customers: 20 hospitals, 15 distributors, 10 labs, 5 government | Migration template | 50 |
| Materials | 200 biotech products: 50 cold-chain, 30 standard, 20 consumables, 100 intercompany | Migration template | 200 |
| Contracts | 15 active contracts with tier prices, rebates and chargeback rules; 500 contract price records in total | Contract migration (BR-02) | 15 / 500 |
| GTN rules | 25 rules: 12 rebate types, 8 chargeback rules, 5 return and price-protection rules | BR-03 setup | 25 |
| Payment history | 24 months of bank statements for training the cash application model | Synthetic generator | about 15,000 payments |
| Open receivables | Open invoices across aging buckets (0–30 to 180+ days) | Aging snapshot | 500 |
| Proof of delivery samples | PDF, data and temperature file per delivery from the transport system | Logistics sample | 100 |
| Bank statements | 3 house banks, daily files for 30 days | Synthetic generator | 90 files |

---

## Test Scenarios by Requirement

### BR-01: Contract Price Determination at Order Entry (US-01)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|------|-------------------|-------|-----------------|--------|
| TC-01 | AC-01-1 | Contract price applied automatically | Customer CUST-001 has an active contract price of €120 per unit for MAT-010 (valid for 2026) | Create a sales order for CUST-001, MAT-010, 10 units | Price is €120, taken from the contract; no manual price entry needed | Sales Order Processor |
| TC-02 | AC-01-2 | Expired contract price falls back to list price | CUST-002 had a contract price of €85 for MAT-020 that expired on 2025-12-31; list price is €95 | Create a sales order for CUST-002, MAT-020 | Price is €95 (list price) and a pricing warning is shown | Sales Order Processor |
| TC-03 | AC-01-3 | No contract price: list price without error | New customer CUST-003 has no contract price; list price of MAT-030 is €200 | Create a sales order for CUST-003, MAT-030 | Price is €200 (list price); no error message | Sales Order Processor |
| TC-04 | AC-01-4 | Manual price override needs dual approval | CUST-001 / MAT-010 contract price €120; approvers are a Sales Director test user and a Head of O2C test user | 1. Enter a manual price of €110<br>2. Submit for approval<br>3. Sales Director approves<br>4. Try to save the order<br>5. Head of O2C approves<br>6. Save the order | Order cannot be saved after step 3; after both approvals it is saved at €110; the change log shows both approvers | Sales Director + Head of O2C |
| TC-05 | AC-01-5 | Most specific price wins | CUST-001 / MAT-010 has three prices: customer + material €120, customer only €125, material only €130 | 1. Create an order<br>2. Deactivate the customer + material price and create another order<br>3. Deactivate the customer-only price and create another order | Order 1 = €120; order 2 = €125; order 3 = €130 | Sales Order Processor |

### BR-02: Contract Master Data in SAP (US-02, US-03)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|------|-------------------|-------|-----------------|--------|
| TC-06 | AC-02-1 | New price version keeps history | Existing price record for CUST-001 / MAT-010: version 1, €120 | Create a new record at €125 with new validity dates and quantity scale | Version 2 is saved; version 1 is archived with an end date; the change is logged | Contracts Administrator |
| TC-07 | AC-02-2 | Future-dated price activates by itself | Price for CUST-004 / MAT-040 created with a start date of 2026-07-01 | 1. Create an order with a test date before the start date<br>2. Create an order with the test date set to 2026-07-01 | Order 1 uses the list price; order 2 uses the contract price; no manual activation | Contracts Administrator |
| TC-08 | AC-02-3 | Overlapping validity is rejected | CUST-001 / MAT-010 price valid 2026-01-01 to 2026-12-31 already exists | Create a second price for the same customer, material and price type, valid from 2026-06-01, and save | Message "Overlapping validity not allowed for this price key"; record is not saved | Contracts Administrator |
| TC-09 | AC-03-1 | Migration load of 500+ contract prices | Migration file with 500 contract prices prepared from the template | Load the file with SAP's standard data migration tool | All valid records are created; failures are below 1% (fewer than 5 of 500) and each failure has a reason code | Contracts Administrator |
| TC-10 | AC-03-2 | Reconciliation after migration | Migration of TC-09 completed | Run the reconciliation report | Source count equals SAP count (500); customer, material, price, validity and scale match for every record | Contracts Administrator |
| TC-11 | AC-03-3 | Change after migration goes through SAP | A migrated contract in SharePoint is updated after migration | Complete the change request workflow in SAP | SAP price record shows the update; the SharePoint version is marked "Migrated — SAP is master" | Contracts Administrator |
| TC-12 | AC-03-4 | Legacy contract folders are retired | Reconciliation (TC-10) and cutover completed | 1. Decommission the SharePoint/Excel contract folders<br>2. Try to edit a file in a folder | Folders are read-only and archived; the edit is refused; changes are possible only through the SAP change workflow | Contracts Administrator |

### BR-03: GTN Accrual at Billing and Variance Report (US-04, US-05)

| TC ID | AC      | Test                                     | Setup (test data)                                                                                                            | Steps                                                                                 | Expected result                                                                                                                                                                         | Tester             |
| ----- | ------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| TC-13 | AC-04-1 | Separate accounting line per GTN type    | CUST-005 has rules for rebate (3%), chargeback, return provision and price protection; invoice of 200 units × €100 = €20,000 | Create and save the invoice; open the accounting document                             | Four separate lines: rebate accrual (€600), chargeback accrual, return provision, price protection accrual; each with ledger account, profit center and reference to contract and price | Billing Specialist |
| TC-14 | AC-04-2 | Chargeback depends on the payer          | Distributor CUST-006 sells to payer PAY-001 (chargeback 15%) and payer PAY-002 (10%)                                         | Create an invoice of €5,000 for CUST-006 linked to PAY-001                            | Chargeback accrual is 15% × €5,000 = €750; the line shows the payer                                                                                                                     | Billing Specialist |
| TC-15 | AC-04-3 | Retroactive volume tiers (accrual only)  | Tiers: over 1,000 units = 5%, over 2,000 = 8%; CUST-005 year-to-date volume 1,000 units before the invoice                   | Create an invoice for 200 units (€20,000)                                             | Year-to-date volume is 1,200 units, so 5% applies: accrual €1,000; no retroactive correction is posted (that is US-15)                                                                  | Billing Specialist |
| TC-16 | AC-04-4 | Return provision for cold-chain products | MAT-070 (cold-chain) has a historical return rate of 2%; price €300                                                          | Create an invoice for 50 units (€15,000)                                              | Return provision of 2% × €15,000 = €300 is booked to the provision account                                                                                                              | Billing Specialist |
| TC-17 | AC-04-5 | Audit trail for an accrual               | Invoice with GTN accruals from TC-13 is posted                                                                               | Open the accounting document; drill down to the invoice and its "GTN Accrual Details" | Full trace is shown: contract → price → rule → input values → calculated amount → ledger account                                                                                        | Finance Controller |
| TC-18 | AC-05-1 | Monthly variance report                  | Three months of billing and customer claim data; one line with 7% variance, one with 3%                                      | Generate the monthly variance report                                                  | Report shows Accrued year-to-date, Actual Claimed year-to-date and Variance % by customer, material and GTN type; the 7% line is flagged (outside ±5%), the 3% line is not              | Finance Controller |
| TC-19 | AC-05-2 | Alert when chargebacks exceed accrual    | CUST-006 chargeback claims exceed the accrual by 16%; a second customer by 12%                                               | Run the variance report                                                               | Alert for the 16% case to Finance Controller and Contracts Administrator; the 12% case is flagged only                                                                                  | Finance Controller |

### BR-04: Delivery Proof Auto-Link to Billing (US-06, US-07)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result                                                                                                                                                                      | Tester             |
| ----- | ------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| TC-20 | AC-06-1 | Proof of delivery attaches automatically | Delivery DLV-001 with goods issue posted; the carrier completes delivery in the transport system | Let the transport system send the proof (PDF, timestamp, GPS, temperature file) | Proof is attached to DLV-001 automatically; status is "Proof Received"                                                                                                               | Logistics Lead     |
| TC-21 | AC-06-2 | Proof is copied to the invoice | DLV-001 has proof attached | Create and save the invoice | Proof is attached to the invoice; flag "POD Attached" = Yes                                                                                                                          | Billing Specialist |
| TC-22 | AC-06-3 | Provisional invoice when proof is missing | Delivery DLV-002 of cold-chain MAT-070, goods issue posted, no proof received | 1. Create the invoice<br>2. Check the accounting document and emails<br>3. Repeat for a customer set up with a billing block | Provisional invoice is created; revenue goes to deferred revenue; flag "POD Missing" = Yes; automatic email to Logistics Lead and KAM. With the billing block, no invoice is created | Billing Specialist |
| TC-23 | AC-06-4 | Late proof finalizes the invoice | Provisional invoice from TC-22 exists | Let the late proof arrive from the transport system | Provisional invoice is reversed; final invoice is created and revenue recognized; deferred revenue is cleared                                                                        | Billing Specialist |
| TC-24 | AC-07-1 | Proof visible on the dispute screen | Dispute of type POD_MISSING for the invoice of DLV-002 | 1. Open the dispute case<br>2. Repeat after the proof has arrived | Case header shows "Missing" with the expected date; after arrival it shows the proof attachment                                                                                      | AR Clerk           |

### BR-05: Cash Application and Bank Import (US-08, US-09)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|------|-------------------|-------|-----------------|--------|
| TC-25 | AC-08-1 | Single invoice matched by reference | Bank statement: payment €10,000 with a valid structured reference for INV-001; INV-001 is open for €10,000 | Import the statement and run Cash Application | Payment is matched to INV-001 and cleared; clearing document posted; no exception | AR Clerk |
| TC-26 | AC-08-2 | Batch payment covers several invoices | One payment of €25,000 with references for INV-002 (€10,000), INV-003 (€8,000), INV-004 (€7,000) | Import the statement and run Cash Application | All three invoices are cleared; the allocation log shows oldest-first allocation (configurable) | AR Clerk |
| TC-27 | AC-08-3 | No reference: exception queue with suggestions | Payment €5,000 without reference; open items INV-005 (€5,000, 30 days), INV-006 (€4,950, 45 days), INV-007 (€5,100, 60 days) | 1. Import and run Cash Application<br>2. Open the Exception Queue<br>3. Confirm the first suggestion | Payment is in the queue with top 3 suggestions: INV-005, INV-006, INV-007; after confirmation INV-005 is cleared and the confirmation is stored for model learning | AR Clerk |
| TC-28 | AC-08-4 | Auto-match rate measured | 30 days of statements imported and processed | Refresh the dashboard and read the cash application tile | Auto-match rate is at least 75% at UAT; exception count and aging are shown. The 80% target is measured 30 days after go-live, not in UAT | Treasury Lead |
| TC-29 | AC-09-1 | Daily bank statement import | Daily file import configured for the 3 house banks; one bank's file is deliberately missing in a second run | Run the nightly batch twice (all files present; one file missing) | Run 1: three statements appear, no manual upload. Run 2: log shows failure for the missing bank only | Treasury Lead |

### BR-06: Structured Payment Reference (US-10)

| TC ID | AC      | Test                                 | Setup (test data)                           | Steps                                   | Expected result                                                                                                                | Tester             |
| ----- | ------- | ------------------------------------ | ------------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| TC-30 | AC-10-1 | Payment QR code and reference on PDF | Invoice for a German customer               | Generate the PDF invoice                | PDF shows an EPC/GiroCode QR code with IBAN, amount and reference; the ISO 11649 reference is in the "Payment Reference" field | Billing Specialist |
| TC-31 | AC-10-2 | Reference in the e-invoice file      | Invoice for a customer registered on Peppol | Send the e-invoice and inspect the file | The file contains the ISO 11649 reference in its payment-reference field and the due date in its payment-terms field           | Billing Specialist |
| TC-32 | AC-10-3 | Swiss QR-bill                        | Invoice for a Swiss customer in CHF         | Generate the PDF invoice                | PDF contains a Swiss QR-bill payment part with the ISO 11649 creditor reference                                                | Billing Specialist |

### BR-07: Dispute Management (US-11)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|------|-------------------|-------|-----------------|--------|
| TC-33 | AC-11-1 | Short payment creates a dispute | Payment of €9,500 for INV-005 (€10,000): €500 price difference; second case: €300 rebate difference | Post the payment clearing for each case | Case 1: Type PRICING, owner Contracts / Pricing Admin (SH-08), SLA 5 days, timer running across investigation and resolution. Case 2: Type GTN_VARIANCE, owner Finance Controller (SH-15), SLA 10 days, timer running across investigation and resolution | AR Clerk |
| TC-34 | AC-11-2 | Dispute created from a customer email | Dispute mailbox; one clear price-complaint email and one unclear email | Send both emails | Clear email: case PRICING, owner Contracts / Pricing Admin (SH-08), SLA 5 days, case ID sent to the customer. Unclear (low confidence) email: goes to the manual triage queue | AR Clerk |
| TC-35 | AC-11-3 | Escalation at 80% of SLA (hourly / event-driven timer) | PRICING dispute DIS-002 (5-day SLA, 80% = 4.0 days / 96 h) and POD_MISSING dispute DIS-003 (3-day SLA, 80% = 2.4 days / 57.6 h) in the *Investigate and Resolve Dispute* sub-process | Let the hourly or event-driven SLA timer reach 96 h (DIS-002) and 57.6 h (DIS-003) | Escalation email goes to the owner, the owner's manager and the KAM precisely at 80% of each SLA (including time spent in investigation/collaboration); cases remain open and flagged "Escalated" | AR Clerk |
| TC-36 | AC-11-4 | Resolution stops the timer | DIS-002 is open; credit memo CM-001 issued (repeat with an invalid case closed at intake as *Dispute Closed (Invalid / Rejected)* and a valid case closed as *Dispute Rejected (Customer Pays)*) | Set the status to Resolved with the corresponding outcome code | SLA timer stops; resolution code recorded (*Credit Memo Issued*, *Write-Off Posted*, *Dispute Rejected (Customer Pays)*, or *Dispute Closed (Invalid / Rejected)*); customer notified; dispute aging updated in the dashboard | AR Clerk |
| TC-37 | AC-11-5 | POD_MISSING dispute routing | Dispute DIS-003 of type POD_MISSING for the invoice of DLV-002 | Open the dispute | Owner is Logistics / Warehouse Lead (SH-09, Responsible per Dispute-Type RACI); AR Team Lead (SH-03) and Billing Specialist (SH-04) are consulted; SLA 3 days; proof status is visible (see TC-24) | AR Clerk |
| TC-38 | AC-11-6 | QUALITY, TERMS and OTHER disputes | One new dispute of each type | Open each dispute | Each case goes to the owner defined in the Dispute-Type RACI (QUALITY → SH-09 Logistics / Warehouse Lead; TERMS → SH-03 AR Team Lead; OTHER → SH-03 AR Team Lead); SLA timer starts at 10 days (confirmed in the 2026-02-19 Fit-to-Standard workshop) across investigation and resolution; escalation at 80% (8.0 days / 192 h) applies | AR Clerk |

### BR-08: Credit Risk Class and Blocks (US-12)

| TC ID | AC      | Test                                       | Setup (test data)                                                                        | Steps                                                                                                        | Expected result                                                                                                                                        | Tester                       |
| ----- | ------- | ------------------------------------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------- |
| TC-39 | AC-12-1 | Nightly risk class                         | 50 customers with payment history; insurer scores loaded                                 | Run the nightly risk class job                                                                               | Every customer has a risk class 01–10; the credit limit is assigned from the risk class table; changes are logged                                      | Credit Manager               |
| TC-40 | AC-12-2 | Soft block and hard block                  | CUST-011 moves from class 03 to 06; later to 07                                          | Create an order after each change                                                                            | Class 06: warning (soft block) with the reason shown. Class 07: the order is blocked or enters an approval workflow (hard block) with the reason shown | Sales Order Processor        |
| TC-41 | AC-12-3 | Release of a hard block                    | CUST-011 is hard-blocked; Sales asks for release with the reason code "Parent guarantee" | 1. Start the release workflow<br>2. Credit Manager approves<br>3. Check the block<br>4. Head of O2C approves | Block stays until the second approval; then it is released; log shows reason, both approvers and timestamps                                            | Credit Manager + Head of O2C |
| TC-42 | AC-12-4 | Lower insurer limit changes the risk class | Coverage limit for CUST-012 reduced by 20% and loaded (file or manual upload)            | Run the next nightly job                                                                                     | Risk class is recalculated and worse; limit is adjusted; open orders of CUST-012 are flagged for review                                                | Credit Manager               |

### BR-09: e-Invoicing (US-13)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|------|-------------------|-------|-----------------|--------|
| TC-43 | AC-13-1 | Peppol sending | Invoice for a customer registered on Peppol | Create the invoice and let output management send it | E-invoice goes through the Peppol access point; status "Sent" in the monitor; customer receives it | Billing Specialist |
| TC-44 | AC-13-2 | Fallback for customers not on Peppol | Invoice for a customer not on Peppol | Create the invoice and let output management choose the channel | PDF with QR code and ISO 11649 reference is emailed; status "Emailed" | Billing Specialist |
| TC-45 | AC-13-3 | Peppol failure | Peppol access point simulated as down | Create the invoice and watch output management | 3 retries (every 15 minutes), then fallback to email; alert goes to IT when all attempts fail | IT |

### BR-10: DSO Dashboard (US-14)

| TC ID | AC | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|------|-------------------|-------|-----------------|--------|
| TC-46 | AC-14-1 | Daily refresh | Refresh scheduled for 06:00 | Open the dashboard at 07:00 | All tiles show data of the previous day; no "data stale" warning | Head of O2C |
| TC-47 | AC-14-2 | Segment filter | Dashboard is open | Filter by the "Distributor" segment | Countback DSO, aging, dispute mix and cash application rate show distributors only | Head of O2C |
| TC-48 | AC-14-3 | DSO increase alert | Countback DSO is 6 days higher than the prior month; a second test month with +4 days | View the trend tile for both months | +6 days: red alert flag and drill-down to the top 10 customers behind the increase; +4 days: no alert | Head of O2C |
| TC-49 | AC-14-4 | Board pack export | Dashboard with filters applied | Click Export (CSV and PDF) | File contains the current filter context and a timestamp | Head of O2C |

### BR-11 to BR-20 (Should) — One Test per Story

| TC ID | AC | BR | Test | Setup (test data) | Steps | Expected result | Tester |
|-------|----|----|------|-------------------|-------|-----------------|--------|
| TC-50 | AC-15-1 | BR-11 | Monthly settlement run | One month of accruals and actual claims for CUST-005 | Run the monthly settlement | Retroactive tier correction and the difference are posted; a settlement statement is created per customer | Finance Controller |
| TC-51 | AC-16-1 | BR-12 | Customer portal: dispute and payment | Customer portal test account for CUST-010 | 1. Raise a dispute<br>2. Click "Pay Now" on an invoice | Case is created in SAP with a standard code and the SLA starts; payment page shows the ISO 11649 reference and amount pre-filled | Customer (test user) |
| TC-52 | AC-17-1 | BR-13 | Dunning with dispute exclusion | One disputed and one undisputed overdue invoice; one invoice at level 3 | 1. Run dunning<br>2. Resolve the dispute and run dunning again | Disputed invoice is skipped; after resolution it returns at the correct level; at level 3 a task goes to the Credit Manager and the KAM | AR Clerk |
| TC-53 | AC-18-1 | BR-14 | Intercompany billing | Delivery to a group company | Post the goods issue | Intercompany invoice is created automatically and internal balances are eliminated | Billing Specialist |
| TC-54 | AC-19-1 | BR-15 | Master data quality scorecard | Test data with duplicate customers, missing payment terms and an expired contract | Run the monthly scorecard | Duplicates, missing payment terms and expired contracts are listed; alert goes to the MDG | MDG |
| TC-55 | AC-20-1 | BR-16 | Revenue recognition at delivery | Delivery with proof, invoice with GTN | Create the invoice | Delivery obligation is recorded at the delivery date; variable consideration (GTN) at accrual | Finance Controller |
| TC-56 | AC-21-1 | BR-17 | Carrier invoice three-way match | Carrier invoice, delivery proof and freight contract; a second carrier invoice 8% above contract | Run the match | Matched invoice is posted automatically; the invoice with a variance above 5% goes to the exception list | Logistics Lead |
| TC-57 | AC-22-1 | BR-18 | Direct bank connection | Direct connection to a test bank; one statement in a wrong format | Receive both statements | Correct statement appears in SAP; format error goes to the exception log | Treasury Lead |
| TC-58 | AC-23-1 | BR-19 | Insurer data feed | Insurer feed with a changed coverage limit for one buyer | Receive the feed and run the next nightly job | Limit is stored; risk class updated; affected open orders flagged; claim workflow can be started | Credit Manager |
| TC-59 | AC-24-1 | BR-20 | Predictive DSO and bad debt | Historical data of 24 months | Run the model | 30/60/90-day DSO forecast and a bad-debt probability per customer are produced | Head of O2C |

---

## Test Execution Plan (UAT Phase)

The days follow the work packages WP-18 to WP-22 in [10-improvement-plan-90day.md](10-improvement-plan-90days.md).

| Sprint     | Focus                                            | Test cases     | Testers                            | Days  | Go/No-Go criteria                                                          |
| ---------- | ------------------------------------------------ | -------------- | ---------------------------------- | ----- | -------------------------------------------------------------------------- |
| UAT Wave 1 | Pricing, contracts, billing, GTN                 | TC-01 to TC-19 | Sales, Contracts, Billing, Finance | 61–74 | 100% Must pass; 0 Critical defects                                         |
| UAT Wave 2 | Logistics, proof of delivery                     | TC-20 to TC-24 | Logistics, Billing, AR             | 61–67 | 100% Must pass                                                             |
| UAT Wave 3 | Cash application, bank, invoice output, disputes | TC-25 to TC-38 | AR, Treasury, Billing              | 68–81 | Auto-match rate at least 75% (target 80% after tuning); 0 Critical defects |
| UAT Wave 4 | Credit, e-invoicing, dashboard                   | TC-39 to TC-49 | Credit, Billing, Head of O2C       | 75–81 | 100% Must pass                                                             |
| UAT Wave 5 | Should-have stories                              | TC-50 to TC-59 | Respective owners                  | 75–81 | At least 8 of 10 pass (80%); a Critical defect is a blocker                |

## Defect Management

| Severity | Definition                                                  | Fix time        | Blocks go-live?              |
| -------- | ----------------------------------------------------------- | --------------- | ---------------------------- |
| Critical | Data loss, wrong posting, compliance failure, process stops | 4 hours         | Yes                          |
| High     | Major function broken, painful workaround exists            | 1 business day  | Yes, if more than 3 are open |
| Medium   | Minor function issue, clear workaround                      | 3 business days | No                           |
| Low      | Cosmetic or enhancement                                     | On live         | No                           |

## Validation Status

- Test scenarios: Reconstructed from the acceptance criteria in file 07; one test case per criterion. 
- Test data: Planned (generator scripts not yet written or run in the quality system).
- Test management: Jira/Xray structure planned (Epics = BR, Stories = US, Tests = TC).
- Execution: Not yet validated — UAT pending project launch.

## References

- [05-business-requirements.md](05-business-requirements.md) — Business requirements
- [07-user-stories-acceptance.md](07-user-stories-acceptance.md) — User stories and acceptance criteria
- [08-traceability-matrix.csv](08-traceability-matrix.csv) — TC → AC → US → BR → PAIN
- [06-to-be-process-design.md](06-to-be-process-design.md) — Process context
- [11-technical-appendix.md](11-technical-appendix.md) — SAP-specific terms
- SAP Activate Realize Phase — Test Management Guide