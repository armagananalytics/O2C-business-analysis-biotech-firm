---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [reconstructed, not-yet-validated]
---
# To-Be Process Design — Target SAP O2C Process

- Problem: HCB's current (As-Is) order-to-cash process has 10 critical pain points that push DSO (days sales outstanding) to 82 days. The target process must remove manual handoffs, enforce contract prices, automate the expected-deduction bookings (GTN accruals), link delivery proof to invoices and reach an 80%+ automatic payment-matching rate.
- My contribution: Designed the end-to-end target process in BPMN 2.0 based on SAP S/4HANA Cloud standard order-to-cash; defined what is automated, where systems connect, which controls apply and how master data is governed; validated in a Solution Design Review with stakeholders.
- Review first: [To-Be BPMN](assets/O2C_TO-BE_Finance_Full.bpmn) — editable target state model with lanes, automation markers, color coding and system connections.

## Summary

**Design principle:** Use SAP standard first, extend minimally, automate as much as possible. Every Must/Should requirement maps to a process step with a clear system owner, data flow and control.

**Terms used (short):** GTN (gross-to-net) = deductions such as rebates, chargebacks, returns and price protection that reduce revenue. ePOD = electronic proof of delivery. Cash application = matching incoming payments to open invoices. Dunning = automatic payment reminders. SLA = maximum time allowed to resolve a case. 


**Key transformations from As-Is:**

| As-Is                                                                  | To-Be                                                                                                                                      | DSO Impact           |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------- |
| Contract prices looked up by hand; prices overridden in 22% of orders  | The system finds the contract price automatically; overrides need two approvers                                                            | -7.4 days            |
| GTN deductions tracked in Excel and booked monthly                     | Deductions calculated and booked automatically when the invoice is created                                                                 | -2.8 days (indirect) |
| Delivery proof sits in the transport system and is emailed to AR       | Proof is sent to SAP automatically and attached to the delivery and invoice; revenue recognition is no longer held up                      | -5.3 days            |
| Only 34% of payments matched automatically; the rest manually          | SAP Cash Application (machine learning) plus a structured payment reference and QR code on 100% of invoices                                | -3.6 days            |
| Quality/Return Disputes in email and Excel, 22 days on average         | Standard dispute codes, workflow routing, SLA timers and customer self-service                                                             | -1.7 days            |
| Credit review 12% manual; credit blocks released without documentation | Risk class calculated nightly; soft block (warning) for 04–06; hard block (07–10) release needs reason code + dual approval (Credit Mgr + Head O2C) | -1.1 days            |
| 40% of invoices uploaded manually to customer portals                  | 100% e-invoicing through the Peppol network, with a QR-code PDF as fallback; status tracking                                               | -0.8 days            |

**Total projected DSO reduction:** about 23 days (82 → 59), which beats the 65-day target with a buffer. *(Note: 23 days represents the upper bound if all root causes are fully eliminated; the financial business case uses a conservative baseline of **17 days / DSO 65** — see `Notes/financial_assumptions.md`.)*

## To-Be Process Flow (BPMN Reference)

See [assets/O2C_TO-BE_Finance_Full.bpmn](assets/O2C_TO-BE_Finance_Full.bpmn) for the full editable model.

**Pools (separate organizations):**
- Customer (external)
- Company process (O2C TO-BE) — contains all lanes below
- Credit Insurer, Transport System and Bank (external, shown as collapsed pools that exchange messages with the company process)

**Lanes (organizational units and systems inside the company pool), top to bottom:**
- Self-Service Portal and Order Intake
- IT / SAP Systems (S/4HANA Cloud + SAP BTP add-on platform)
- Sales / Key Account Management
- Master Data Governance (Contracts and Pricing) — now accountable for contract, customer and material records
- Finance, with five sub-lanes: Credit Management (automated), Order Management, Billing (automated GTN), Accounts Receivable / Collections (exceptions only) and Treasury
- Logistics / Warehouse (integrated)

### Main Sequence (Happy Path — Automated)

The numbered steps follow one order from purchase order to payment. Step 2 runs in the background and feeds step 3. The recurring jobs (nightly credit calculation, daily dunning, daily dashboard refresh, monthly settlement) are listed after the steps.

1. **Customer** sends a purchase order through the portal or EDI. Portal and EDI orders are already structured.
2. **Master Data Governance (in the background):** anyone who needs a new or changed contract price, customer or material record submits a change request. The governance team reviews and approves it, maintains the record with version history and validity dates, and updates the data quality scorecard. The released price records are what the system reads in step 3 (BR-02, BR-15).
3. **Sales** enters the sales order. The system finds the contract price automatically from the governed price records. A manual price change needs two approvers (Sales Director and Head of O2C); an approved change is applied and logged, a rejected one keeps the contract price (BR-01).
4. **Credit (automated):** each night the system calculates a risk class (01–10) and sets the credit limit from payment history, DSO trend, financial score and the insurer score. At order entry, a **soft block** (risk classes 04–06) displays a non-blocking warning with the reason code and allows the order to proceed. A **hard block** (risk classes 07–10) halts the order and triggers a release workflow requiring a documented reason code and **dual digital approval from the Credit Manager and the Head of O2C** (timestamped log). If released, the order proceeds to confirmation; if rejected, the order ends as *Order Rejected (Hard Block)* (BR-08, BR-19).
5. **Logistics** creates the delivery and posts the goods issue. The electronic proof of delivery (time, GPS, temperature log) arrives from the transport system, is attached to the delivery and is copied to the invoice automatically (BR-04). If the proof is missing at billing, see the exception paths.
6. **Billing** creates the invoice. The system calculates and books the GTN deductions (rebate, chargeback, return, price protection) as separate accounting lines, and recognizes revenue at delivery with proof (BR-03, BR-16). Output management then adds a payment QR code and a structured payment reference and sends the invoice as an e-invoice through Peppol (BR-06, BR-09).
7. **Customer portal** shows the invoice with the payment reference already filled in (BR-12).
8. **Bank:** the bank statement arrives and is imported daily. SAP Cash Application matches payments to open invoices (target: at least 80% automatic). Matched items are cleared; the rest go to the AR Clerk's exception queue with the top 3 suggestions (BR-05).
9. **Dispute (if any):** the case is created automatically from a payment difference or a portal submission or an email. It gets a standard code with its confirmed SLA and RACI owner (confirmed in the 2026-02-19 Fit-to-Standard workshop; see [02-stakeholder-map.md](02-stakeholder-map.md)): PRICING = 5 days (SH-08), POD_MISSING = 3 days (SH-09), QUALITY = 10 days (SH-09), GTN_VARIANCE = 10 days (SH-15), TERMS = 10 days (SH-03), OTHER = 10 days (SH-03). Invalid cases are closed at intake as *Dispute Closed (Invalid / Rejected)* and the customer is informed. Valid cases are routed per the RACI into the *Investigate and Resolve Dispute* sub-process (investigation/collaboration + resolution), and the SLA timer starts across both steps. At 80% of the SLA an hourly or event-driven timer triggers a non-interrupting escalation (e.g., 2.4 days / 57.6 h for POD_MISSING, 4.0 days / 96 h for PRICING, 8.0 days / 192 h for 10-day types). Valid cases end as *Credit Memo Issued*, *Write-Off Posted*, or *Dispute Rejected (Customer Pays)* (BR-07).

**Recurring jobs (separate timers, same process model):**

- **Every night:** risk class and credit limit calculation, using the insurer score data (BR-08, BR-19).
- **Every day:** dunning runs automatically and skips disputed invoices; level 3 escalates to the Credit Manager and the Key Account Manager (BR-13).
- **Every day:** the dashboard shows countback DSO, receivables aging, disputes, cash application rate and GTN variance (BR-10).
- **Every month end:** the GTN settlement run posts the differences between accruals and actual settlements (BR-11).

### Exception Paths (Key Differences from As-Is)

| Exception | As-Is Handling | To-Be Handling |
|-----------|----------------|----------------|
| Price override needed | Sales changes the price by hand; no audit trail | Dual approval (Sales Director + Head of O2C); change is logged |
| Delivery proof missing at billing | Billing blocked; AR emails Logistics; 2-5 days delay | A provisional invoice is created (revenue deferred); Logistics is alerted automatically; the arriving proof finalizes the invoice |
| Payment cannot be matched (confidence below 80%) | AR Clerk searches by hand (12 days on average) | Exception queue with the top 3 suggested matches by amount, date and customer; the clerk's choice trains the model |
| Dispute raised | Email/Excel; no SLA; lost threads | Portal or email → automatic classification → workflow → SLA timer (hourly/event-driven, covering investigation + resolution) → escalation at 80% of the SLA |
| Dispute is not valid | Handled by email, no record | Case is closed at intake as *Dispute Closed (Invalid / Rejected)* with a standard explanation and the customer is informed; the closure is logged |
| Hard credit block release | Undocumented; verbal | The system enforces a documented reason code and **dual digital approval (Credit Manager + Head of O2C)**; if not approved, the order is rejected |
| GTN variance at settlement | Quarterly manual reconciliation | Monthly automated settlement run with difference posting (BR-11) |

## Automation and Integration Overview

### What SAP S/4HANA Cloud Does by Itself (Core)

| Area                                                       | What is set up                                                                                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Sales, delivery and billing                                | Contract price rules; copying of data from order to delivery to invoice; output rules for invoices                           |
| Accounts receivable (booking, clearing, dunning, disputes) | Accounts for GTN accruals; dunning levels and texts; dispute management with standard codes                                  |
| Credit management                                          | Risk class rules; credit limit assignment; soft-block warnings (04–06) and hard-block (07–10) dual-approval release workflow |
| Cash application                                           | Machine-learning model training; confidence thresholds; exception queue                                                      |
| Output management                                          | Invoice layouts with QR code; output rules; e-invoice network connection                                                     |
| Revenue accounting                                         | BR-16 (Should) — recognize revenue at delivery plus proof of delivery                                                        |

### Connections to Other Systems (SAP BTP Add-On Platform)

| Connection | How it works | Frequency |
|------------|--------------|-----------|
| Transport system → SAP (delivery proof, BR-04) | Automatic message from the transport system; proof attached to the delivery | Real time (event-driven) |
| Customer portal → SAP (disputes, payments, BR-12) | Portal sends cases and payments through a web interface | Real time |
| e-Invoice network (Peppol) ↔ SAP (BR-09) | Invoices sent through the network; status returned to SAP | Per invoice |
| Bank → SAP (bank statements, BR-05 and BR-18) | Daily file import (BR-05); direct multi-bank connection (BR-18) | Daily / intra-day |
| SAP → analytics dashboard (BR-10) | Dashboard reads SAP data | Daily refresh |
| Credit insurer → SAP (risk data, BR-19) | Insurer data feed updates the customer's risk class | Daily |

### Master Data Governance (New)

Master data governance means that changes to core records follow a request, approval and release process.

| Domain | How it is managed | Owner | Process |
|--------|-------------------|-------|---------|
| Customer | Governed change requests | SH-12 | Change request → workflow → approval → distribution to systems |
| Contract / price | Price records with versions | SH-08 | The contract admin creates price records; versions are kept; validity is checked at order entry |
| Material | Governed change requests | SH-12 | Standard process |
| Bank / payment | Bank connection setup | SH-11 | Multi-bank connection |

## Controls and Compliance (Embedded in the Process)

| Control Point | As-Is | To-Be | Evidence |
|---------------|-------|-------|----------|
| Price equals contract | Manual sample check | Automatic; override needs two approvers | Change history log |
| GTN accrual audit trail | Excel, no trail | Decision rules, separate accounting line, change history | Full trace: contract → price → accrual → ledger |
| Delivery proof exists | Manual email | Provisional invoice (revenue deferred) until proof is attached; billing block configurable per customer or product (BR-04) | Attachment on delivery and invoice |
| Cash application accuracy | Manual, error-prone | Confidence score + exception queue + clerk validation = learning loop | Cash application log and model metrics |
| Dispute SLA | None | Workflow timer (hourly/event-driven) + escalation + dashboard | Workflow log |
| Hard credit block release | Undocumented | Reason code + **dual approval (Credit Manager + Head of O2C)** + timestamp | Credit audit trail |
| e-Invoice compliance | Manual portal upload | Peppol e-invoice + QR fallback; status monitor | Output log |
| Revenue recognition cutoff | Manual spreadsheet | Automatic at delivery plus proof (BR-16) | Revenue accounting data |

## Validation Status

- Process design: Validated in the Solution Design Review (2026-03-05) with SH-01, SH-02, SH-11, SH-13
- BPMN model: Not imported into Signavio or SAP Process Manager — XML generated from design specs and checked for structure only
- Fit-Gap alignment: Cross-checked against the Fit-Gap table in [05-business-requirements.md](05-business-requirements.md)
- Automation feasibility: Confirmed with the SAP Functional Lead (SH-11) for Must/Should items
- System connections: Reviewed with IT (SH-10) — SAP BTP capacity confirmed

## References

- [03-as-is-process-analysis.md](03-as-is-process-analysis.md) — As-Is comparison
- [05-business-requirements.md](05-business-requirements.md) — Requirements traceability
- [07-user-stories-acceptance.md](07-user-stories-acceptance.md) — User stories per process step
- [08-traceability-matrix.csv](08-traceability-matrix.csv) — PAIN → BR → US → AC → TC
- [assets/O2C_AS-IS_Finance_Full.bpmn](assets/O2C_AS-IS_Finance_Full.bpmn) — As-Is model
- [assets/O2C_TO-BE_Finance_Full.bpmn](assets/O2C_TO-BE_Finance_Full.bpmn) — This model (editable BPMN 2.0 XML)
- SAP Activate Explore Phase — Fit-to-Standard Workshop