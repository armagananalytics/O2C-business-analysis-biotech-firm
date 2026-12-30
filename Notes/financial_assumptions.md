---
category: business-analysis
status: draft
project-type: process-design
evidence-status: [synthetic, estimated]
---
# Financial Assumptions & Business Case — O2C Remediation (HCB)

This document captures the estimated financial parameters used to build the business case for the 90-day O2C remediation project. All figures are **synthetic estimates** for portfolio demonstration purposes, calibrated to a mid-sized DACH-focused health-biotech company (HCB). They are **not** based on actual HCB financial data.

---

## 1. Revenue & Working Capital Baseline

| Parameter                                  | Value      | Derivation / Notes                                  |
| ------------------------------------------ | ---------- | --------------------------------------------------- |
| **Annual Net Revenue**                     | €84M       | Mid-sized biotech, DACH focus; synthetic            |
| **Daily Average Credit Sales**             | €230K      | €84M ÷ 365 ≈ €230K                                  |
| **Current DSO (Countback)**                | 82 days    | Baseline (last 5 months)                            |
| **Current Open AR**                        | €18.86M    | 82 days × €230K/day ≈ €18.86M                       |
| **Target DSO (Days Sales Outstanding)**    | ≤65 days   | Industry median (biotech)                           |
| **Target Open AR**                         | €14.95M    | 65 days × €230K/day                                 |
| **Cash Release (Working Capital Release)** | **€3.91M** | €18.86M → €14.95M = cash flow improvement (17 days) |

---

## 2. Project Costs

| Cost Category                          | Amount       | Basis                                                                                                                      |
| -------------------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **CAPEX / Implementation (90 days)**   | **€604K**    | From `10-improvement-plan-90day.md`                                                                                        |
| **Annual OPEX / Licenses (Year 1+)**   | **€180K/yr** | S/4HANA Cloud subscription (named users), BTP consumption, Peppol Access Point, SAC — estimated for ~25 professional users |
| **Total 3-Year Cost (CAPEX + 3×OPEX)** | **€1.14M**   | €604K + 3 × €180K (€1,144K nominal)                                                                                        |
| **Total PV Cost (@ 10% WACC)**         | **€1.05M**   | €604K CAPEX + €447.63K PV(OPEX) = €1,051.63K                                                                               |

---

## 3. Financial Parameters

| Parameter                          | Value                            | Source / Rationale                                                                                   |
| ---------------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **WACC / Hurdle Rate**             | **10%**                          | Typical for mid-cap EU biotech; used as discount rate for NPV                                        |
| **Project Evaluation Horizon**     | **3 years**                      | Standard SAP Cloud subscription commitment period                                                    |
| **Internal DSO Gap (Addressable)** | **24 days**                      | Root-cause analysis: DSO 58 → 82 = +24 days, ~100% internal process gaps                             |
| **Targeted Improvement Capture**   | **~71% (conservative baseline)** | 17 days DSO reduction (82 → 65) aligns with Section 1 target; ~75% (18 days) provides a 1-day buffer |
| **Sustained DSO Post-Remediation** | **65 days**                      | Meets ≤65 target (17-day reduction from 82-day baseline)                                             |

---

## 4. Benefit Quantification

| Benefit Stream                              | Annual / One-Time | Value      | Calculation                                                              |
| ------------------------------------------- | ----------------- | ---------- | ------------------------------------------------------------------------ |
| **Working Capital Release (One-Time)**      | One-Time          | **€3.91M** | AR reduction from 82→65 days (€18.86M → €14.95M)                         |
| **Reduced Write-Offs / Dispute Losses**     | Annual            | **€0.05M** | Est. 1.5% of disputed AR (€18.86M × 18% disputed = €3.39M × 1.5% ≈ €51K) |
| **FTE Savings (AR/Collections Efficiency)** | Annual            | **€0.20M** | ~2 FTE redeployed @ €100K loaded cost                                    |
| **Total Annual Recurring Benefit**          | Annual            | **€0.25M** | €51K + €200K = **€251K/yr**                                              |

*Note: Disputed AR is aligned with `03-as-is-process-analysis.md` (`PAIN-06`: 18% of invoices disputed).*

---

## 5. 3-Year NPV & ROI


| Item                               | Cash Flow (€) | Timing                             |
| ---------------------------------- | ------------- | ---------------------------------- |
| CAPEX (Implementation)             | -€604K        | t=0 (Month 0–3)                    |
| Working Capital Release            | +€3,910K      | t=0.5 (Month 6, Go-Live + 90 days) |
| Year 1 Net Benefit (Annual – OPEX) | +€71K         | t=1 (€251K – €180K)                |
| Year 2 Net Benefit (Annual – OPEX) | +€71K         | t=2 (€251K – €180K)                |
| Year 3 Net Benefit (Annual – OPEX) | +€71K         | t=3 (€251K – €180K)                |

$$
\text{NPV}_{10\%} = -604 + \frac{3,910}{(1.1)^{0.5}} + \frac{71}{(1.1)^1} + \frac{71}{(1.1)^2} + \frac{71}{(1.1)^3}
$$

$$
\text{NPV}_{10\%} \approx -604 + 3,728.04 + 64.55 + 58.68 + 53.34 = \mathbf{€3,300.61\text{K}} \approx \mathbf{€3.30\text{M}}
$$

**(Gross PV Benefits = €3,728.04K + €624.20K = €4,352.24K; Total PV Costs = €604K + €447.63K = €1,051.63K. OPEX is subtracted once via the annual net cash flows.)**

- **PV of Working Capital Release (t=0.5):** €3,910K ÷ (1.10)^0.5 = **€3,728.04K**
- **PV of Gross Annual Benefits (t=1–3, €251K/yr):** €251K/1.10 + €251K/1.10² + €251K/1.10³ = €228.18K + €207.44K + €188.58K = **€624.20K**
- **PV of Annual OPEX (t=1–3, €180K/yr):** €180K/1.10 + €180K/1.10² + €180K/1.10³ = €163.64K + €148.76K + €135.24K = **€447.63K**

**3-Year ROI** = **~314%**

```
ROI = (Total PV Benefits – Total PV Costs) / Total PV Costs
    = (4,352.24 – 1,051.63) / 1,051.63
    ≈ 3.14× = 314%
```

**Payback Period** = **~6 months** 

---

## 6. Sensitivity Analysis

| Scenario                              | DSO Improvement | NPV @ 10%  | ROI      |
| ------------------------------------- | --------------- | ---------- | -------- |
| **Base Case (17 days / 71% capture)** | 17 days (82→65) | **€3.30M** | **314%** |
| Conservative (60% capture)            | 14 days (82→68) | €2.64M     | 251%     |
| Optimistic (90% capture)              | 22 days (82→60) | €4.40M     | 418%     |
| Higher WACC (12%, fixed CF)           | 17 days (82→65) | €3.26M     | 315%     |
| Lower Revenue (€70M)                  | 17 days (82→65) | €2.68M     | 255%     |

*Note: Sensitivity scenarios isolate working capital release while holding annual operational benefits (€251K/yr) constant. At 12% WACC, NPV declines (€3.30M → €3.26M) as expected, while ROI edges up 1 pp (314% → 315%) because the PV of 3-year OPEX costs falls slightly faster than the PV of the early t=0.5 working capital inflow.*

---

## 7. Key Assumptions & Risks

| Assumption                                             | Risk if Wrong                                            | Mitigation                                                               |
| ------------------------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------ |
| 17 days of the 24-day internal DSO gap are recoverable | Actual capture drops to 50–60% → NPV drops ~20–33%       | Phase-gate Go/No-Go at Day 30/60; early cash app ML baseline measurement |
| €84M revenue stable                                    | Revenue decline → daily sales lower → AR release smaller | Revenue growth helps (higher denominator in DSO)                         |
| WACC 10%                                               | Cost of capital rises → NPV lower                        | Project still pays back in <7 months via WC release                      |


---

## 8. Links to Project Artifacts

| Artifact | Link |
| --- | --- |
| 90-Day Improvement Plan (with Budget Summary) | [10-improvement-plan-90day.md](10-improvement-plan-90days.md) |
| As-Is Process Analysis (PAIN-06 disputed AR baseline) | [03-as-is-process-analysis.md](../03-as-is-process-analysis.md) |
| Root Cause Analysis (DSO gap quantification) | [04-root-cause-analysis.md](../04-root-cause-analysis.md) |
| Business Requirements (scope defining cost) | [05-business-requirements.md](../05-business-requirements.md) |
| Traceability Matrix | [08-traceability-matrix.csv](../08-traceability-matrix.csv) |

---

## 9. Reverse Decision Threshold — >50% Macro Factor Rule

**Threshold definition:** When macro factors exceed 50% of the 24-day DSO (Days Sales Outstanding) deterioration (>12 days), the **strategic target (≤65 DSO) becomes unachievable** via internal O2C remediation alone.

### 9.1 Core Logic (Condensed)

| Parameter                       | Base Assumption                                      |
| ------------------------------- | ---------------------------------------------------- |
| Total DSO deterioration (58→82) | 24 days                                              |
| Assumed internal & addressable  | 100% (24 days)                                       |
| Target reduction (82→65)        | 17 days (~71% capture)                               |
| Fixed project cost              | CAPEX €604K + OPEX €180K/yr (€1.05M PV over 3 years) |

**If macro share >50% (>12 days of 24):**
1. Internal addressable gap <12 days
2. Target capture (~71%) <8.5 days
3. Post-remediation DSO >73.5 days → **misses ≤65 target**
4. Benefits shrink proportionally to internal gap; fixed costs remain unchanged

### 9.2 Quantitative Threshold Table

| Scenario                      | Macro Impact | Internal Gap | Capture (~71%) | Post-DSO | NPV @10%   | ROI      | Verdict                    |
| ----------------------------- | ------------ | ------------ | -------------- | -------- | ---------- | -------- | -------------------------- |
| **Base**                      | 0.0 d        | 24.0 d       | 17.0 d         | 65.0 d   | **€3.30M** | **314%** | ✅ **Strong go**            |
| **40% Macro**                 | 9.6 d        | 14.4 d       | 10.2 d         | 71.8 d   | ~€1.56M    | ~148%    | ⚠️ Viable, target missed   |
| **Threshold → 50%** **Macro** | 12.0 d       | 12.0 d       | 8.5 d          | 73.5 d   | ~€1.12M    | ~107%    | ⚠️ Threshold (Target Miss) |
| **60% Macro**                 | 14.4 d       | 9.6 d        | 6.8 d          | 75.2 d   | ~€0.69M    | ~66%     | ❌ Re-scope recommended     |
| **80% Macro**                 | 19.2 d       | 4.8 d        | 3.4 d          | 78.6 d   | ~-€0.18M   | ~-17%    | ❌ Below 10% hurdle / Stop  |

**Why 50%?** At 50% macro:
- Even though NPV stays positive (**~€1.12M / 107% ROI**) due to the one-off working capital release, the **strategic DSO target (≤65) fails by 8.5 days**.
- NPV crosses break-even (0) at **~75.8% macro** (18.2d macro / 5.8d internal gap) and turns negative at 80% macro (~-€0.18M, ~-17% ROI), falling below the 10% hurdle rate.
- **Strategic miss + execution risk** justify a re-scope at >50% macro. 
- **Why is 40% not threshold?** When the internal inefficiency component falls below the level of external influence—that is, when Macro > Internal—continuing the project with the same scope becomes meaningless.

### 9.3 Operational Decision Rule (Gate 1, Day 30)

> **If Pareto of >60-day AR shows macro-coded root causes (`PAYER_DELAY`, `REGULATORY_CUT`, `FX_IMPACT`, `FORCE_MAJEURE`) sum to >50% of weighted DSO impact (>12 days equivalent) → STOP / RE-SCOPE.**

**Gate 1 Checklist:**
1. Pareto >60-day AR by root-cause code
2. Sum DSO impact of macro codes
3. If macro sum > 12 days equivalent → **Escalate to Steering Committee for re-scope/stop**


---

> **Disclaimer:** All figures are synthetic estimates for portfolio demonstration. They follow standard biotech/O2C business case methodology but do not represent any real company's financials.
