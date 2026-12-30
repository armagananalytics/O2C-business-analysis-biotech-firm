---
category: business-analysis
status: final
project-type: process-design
evidence-status: [reconstructed]
---
# BPMN Differences — As-Is vs To-Be O2C Process

This document explains the structural and semantic differences between the As-Is and To-Be BPMN models for the HCB Order-to-Cash (O2C) remediation project. It is intended for reviewers who open `assets/O2C_AS-IS_Finance_Full.bpmn` and `assets/O2C_TO-BE_Finance_Full.bpmn` in Camunda Modeler, Signavio, or draw.io and want a quick map of what changed and why.

---

## 1. High-Level Comparison

| Dimension                 | As-Is (`assets/O2C_AS-IS_Finance_Full.bpmn`)        | To-Be (`assets/O2C_TO-BE_Finance_Full.bpmn`)                                                                |
| ------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Primary integration**   | Email, Excel, SharePoint, manual portal uploads     | SAP BTP / CPI APIs (TMS, Portal, Peppol, Banks, Insurer, SAC)                                               |
| **External pools**        | Customer                                            | Customer, Credit Insurer, Transport System, Bank                                                            |
| **Finance structure**     | Flat / fragmented handoffs across departments       | **1 top-level Finance lane with 5 sub-lanes** (Credit, Order Management, Billing, AR/Collections, Treasury) |
| **Automation level**      | ~34% (Cash App only); mostly manual tasks           | ~80%+ target (Cash App ML + Workflows + scheduled jobs)                                                     |
| **Pricing & GTN**         | Manual overrides (22%); Excel accruals at month-end | Auto contract price (`DS_Price`); dual-approval override; real-time GTN accruals at billing                 |
| **Delivery proof (ePOD)** | Manual email from TMS (2–5 days delay)              | Real-time signal (`Signal_Proof`) auto-attached; provisional invoice if missing                             |
| **Credit control**        | Manual review (12%); undocumented releases          | Nightly risk class (01–10); soft block warning (04–06); hard block (07–10) dual-approval release            |
| **Disputes**              | Email/Excel, 22-day average, no SLA                 | 6 standard codes, RACI routing, SLA timers with 80% escalation (`B_SLA`)                                    |

---

## 2. Swimlane Architecture (To-Be)

Inside the company pool (`O2C TO-BE (Target Process)`), the **top-to-bottom** lanes are:

1. **Self-Service Portal and Order Intake**
2. **IT / SAP Systems (S/4HANA Cloud + SAP BTP Add-On Platform)**
3. **Sales / Key Account Management**
4. **Master Data Governance (Contracts and Pricing)**
5. **Finance** — grouped into **5 sub-lanes**:
   ```
   Finance (top-level)
   ├── Credit Management (automated nightly job + hard-block workflow)
   ├── Order Management
   ├── Billing (automated GTN + revenue recognition + output)
   ├── Accounts Receivable / Collections (exceptions + disputes + dunning)
   └── Treasury (daily bank statement import)
   ```
6. **Logistics / Warehouse (Integrated)**

*(External collapsed pools: Customer, Credit Insurer, Transport System, Bank — connected via 7 message flows.)*

---

## 3. Human vs. System Tasks — The Core Shift

| Category                 | As-Is (Human / Manual)                 | To-Be (System / Automated)                                                             | To-Be (Human — Exception Only)                                                                        |
| ------------------------ | -------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Pricing**              | Manual override in orders (22%)        | Auto contract price lookup (`T_Price`) reading `DS_Price`                              | Dual approval (`T_Approve`: Sales Director + Head of O2C)                                             |
| **GTN Accruals**         | Excel workbook → monthly journal entry | Auto calculation & booking at billing (`T_GTN`)                                        | Monthly exception/variance review                                                                     |
| **Cash Application**     | Manual clearing (34% auto)             | ML model ≥80% target auto-match (`T_Match`, `T_Clear`)                                 | Exception queue with top-3 suggestions (`T_Queue`)                                                    |
| **Dispute Management**   | Email/Excel tracker, no SLA            | Auto case creation with 6 standard codes (`T_Case`), routing & SLA timer (`T_Route`)   | Investigation & resolution (`T_Collab`, `T_Resolve`); 80% SLA escalation (`T_Escal`)                  |
| **ePOD Handling**        | Manual email from TMS (2–5 d delay)    | Real-time intake & auto-attach (`T_Attach`)                                            | Provisional invoice if missing (`T_Prov`) → finalized on late proof (`T_Final`)                       |
| **Credit Block Release** | Undocumented verbal release            | Nightly risk class & limit job (`T_Risk`); order check (`T_Credit`)                    | Hard block (07–10) release requires reason code + dual approval (`T_HardAppr`: Credit Mgr + Head O2C) |
| **DSO Reporting**        | Manual Excel consolidation             | Daily SAC dashboard refresh (`T_Dash`)                                                 | None (self-service analytics)                                                                         |
| **Dunning**              | Manual run                             | Daily auto dunning skipping disputes (`T_Dun`)                                         | Escalation at level 3 (`T_DunEsc`)                                                                    |
| **Output / e-Invoicing** | Print/Email, 40% manual portal upload  | QR + ISO 11649 output (`T_Output`), Peppol e-invoice (`T_Peppol`), portal (`T_Portal`) | None                                                                                                  |

---

## 4. Gateway Logic — From Blocking to Managing

| Gateway (To-Be ID)            | Decision Question                          | Behavior                                                                                                                |
| ----------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `GW_Override` / `GW_Approved` | Manual Price Change Requested? / Approved? | Dual approval workflow (Sales Director + Head of O2C); approved change logged (`T_Apply`)                               |
| `GW_Credit`                   | Credit Decision                            | OK (01–03) & Soft block warning (04–06) → proceed to `T_Confirm`; Hard block (07–10) → dual-approval release (`T_Soft`) |
| `GW_HardRel`                  | Hard Block Released?                       | Released (Credit Mgr + Head O2C) → `T_Confirm`; Rejected → `E_Hard` (*Order Rejected*)                                  |
| `GW_Proof`                    | Proof of Delivery Available?               | Yes → Final invoice (`T_Inv`); No → Provisional invoice (`T_Prov`) + alert (`T_Alert`) + wait for `Signal_Proof`        |
| `GW_Conf`                     | Match Confidence ≥80%?                     | Yes → Auto-clear (`T_Clear`); No → Exception Queue (`T_Queue`)                                                          |
| `GW_Diff`                     | Payment Difference Found?                  | No → `E_Clear`; Yes → Create Dispute Case (`T_Case`)                                                                    |
| `GW_Valid`                    | Case Valid?                                | No → Close & inform customer (`T_Close`); Yes → Route with SLA (`T_Route`)                                              |
| `GW_Res`                      | Resolution?                                | Credit Memo (`E_CM`), Write-Off (`E_WO`), or Customer Pays (`E_Paid`)                                                   |
| `GW_Lvl`                      | Dunning Level 3 Reached?                   | Yes → Escalate to Credit Mgr + KAM (`T_DunEsc`); No → Reminders sent (`E_Rem`)                                          |

---

## 5. Integration Layer — From Silos to BTP / CPI

| Message Flow | Direction              | As-Is                      | To-Be                                               |
| ------------ | ---------------------- | -------------------------- | --------------------------------------------------- |
| `Msg_1`      | Customer → Intake      | PDF / EDI                  | Portal, or EDI                                      |
| `Msg_2`      | SAP → Customer         | Manual portal upload (40%) | Peppol e-invoice (UBL 2.1)                          |
| `Msg_3`      | SAP → Customer         | Email PDF                  | Customer Portal with pre-filled ISO 11649 reference |
| `Msg_4`      | Customer → Intake      | Free-form email            | Portal or Dispute mailbox → standard code           |
| `Msg_5`      | Credit Insurer → SAP   | Manual / none              | Daily risk score feed (BR-19)                       |
| `Msg_6`      | Transport System → SAP | Manual email (2–5 d delay) | Real-time ePOD (timestamp, GPS, temp log)           |
| `Msg_7`      | Bank → Treasury        | Manual statement upload    | Automated daily statement import (MT940/CAMT.053)   |

*(Data store: `DS_Price` — Contract Price Records, written by Master Data Governance and read by `T_Price`.)*

---

## 6. Pain Point Transformation (`PAIN-01` to `PAIN-10`)

| Pain ID | As-Is Manifestation                                | To-Be Resolution |
|---------|---------------------|------------------|
| `PAIN-01` | Manual price override (22%)                        | Auto contract price + dual-approval override (`BR-01`) |
| `PAIN-02` | GTN tracked in Excel, booked monthly               | Real-time GTN accruals at billing (`BR-03`, `BR-11`) |
| `PAIN-03` | 40% contracts in SharePoint/Excel                  | Single source in SAP with version history (`BR-02`) |
| `PAIN-04` | ePOD manual email, 2–5 d delay                     | Real-time TMS integration + provisional invoice (`BR-04`) |
| `PAIN-05` | Cash app 34% auto, manual matching                 | ML auto-match ≥80% target + exception queue (`BR-05`, `BR-06`) |
| `PAIN-06` | Dispute email/Excel, 22 d avg                      | 6 standard codes, SLA timers, 80% escalation (`BR-07`) |
| `PAIN-07` | Credit 12% manual, undocumented release            | Nightly risk class + hard-block dual approval (`BR-08`, `BR-19`) |
| `PAIN-08` | 40% invoices uploaded manually to portals          | 100% Peppol e-invoicing + QR-PDF fallback (`BR-09`, `BR-06`) |
| `PAIN-09` | Revenue recognition cutoff in spreadsheets         | Automated recognition at delivery + proof (`BR-16`, `BR-04`) |
| `PAIN-10` | Fragmented master data (duplicates, missing terms) | Master Data Governance lane + quality scorecard (`BR-15`, `BR-02`) |

---

## 7. Color Conventions in `O2C_TO-BE_Finance_Full.bpmn`

Matches the legend box placed inside the *Logistics / Warehouse* lane:

- 🟢 **Green** = Automatic step (system task / service task)
- 🟡 **Yellow** = Human decision or approval (gateways, dual approvals, review tasks)
- 🔴 **Red** = Exception path (hard block, rejected order, provisional invoice, exception queue, escalations, write-off)
- 🔵 **Blue** = Connection to another system (ePOD attach, Peppol, Portal, Bank import)

---

## 8. Traceability to Project Artifacts (`08` and `09`)

| To-Be BPMN Element | Requirement & Story | Test Cases (`09-test-scenarios.md`) |
|--------------------|---------------------|-------------------------------------|
| `T_Price`, `T_Approve`, `T_Apply` | `BR-01`, `US-01` | `TC-01` to `TC-05` |
| `T_MDGMaint`, `DS_Price` | `BR-02`, `US-02`, `US-03` | `TC-06` to `TC-12` |
| `T_GTN` | `BR-03`, `US-04`, `US-05` | `TC-13` to `TC-19` |
| `T_Attach`, `T_Prov`, `T_Final`, `C_Proof` | `BR-04`, `US-06`, `US-07` | `TC-20` to `TC-24` |
| `T_Import`, `T_Match`, `T_Clear`, `T_Queue` | `BR-05`, `US-08`, `US-09` | `TC-25` to `TC-29` |
| `T_Output` | `BR-06`, `US-10` | `TC-30` to `TC-32` |
| `T_Case`, `T_Route`, `T_Resolve`, `B_SLA` | `BR-07`, `US-11` | `TC-33` to `TC-38` |
| `T_Risk`, `T_Credit`, `T_Soft`, `GW_HardRel` | `BR-08`, `US-12` | `TC-39` to `TC-42` |
| `T_Peppol` | `BR-09`, `US-13` | `TC-43` to `TC-45` |
| `T_Dash` | `BR-10`, `US-14` | `TC-46` to `TC-49` |
| `T_Settle`, `T_Portal`, `T_Dun`, `T_MDGScore`, `T_Rev` | `BR-11`–`BR-13`, `BR-15`, `BR-16`, `BR-18`, `BR-19` | `TC-50`–`TC-52`, `TC-54`–`TC-55`, `TC-57`–`TC-58` |

*(Note: `BR-14` intercompany billing [`TC-53`], `BR-17` freight audit [`TC-56`], and `BR-20` predictive DSO [`TC-59`] are omitted from the main BPMN diagram for readability.)*
