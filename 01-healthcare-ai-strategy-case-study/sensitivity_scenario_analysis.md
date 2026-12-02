# Sensitivity & Scenario Analysis – Healthcare AI Strategy Case

## 1. Executive Summary

This case applies sensitivity and scenario analysis to a hypothetical 300-bed German hospital evaluating the implementation of an AI-powered clinical deterioration prediction system.

The analysis addresses two distinct strategic questions:

1. **Hospital Financial Resilience:** How do changes in revenue growth and operating costs influence hospital profitability, working capital, and free cash flow?
2. **Clinical AI Investment Viability:** How sensitive is the proposed AI investment's return on investment to clinical effectiveness, genuinely avoidable costs, and software licensing expenses?

The financial modeling approach builds on previous ratio analysis, benchmarking, free cash flow analysis, and a five-year three-statement forecast.

All financial figures and clinical effects are hypothetical educational assumptions, not actual hospital financial statements or validated clinical outcomes.

---

## 2. Methodology

### Scenario Analysis

Scenario analysis evaluates the combined effects of several changing assumptions under internally consistent business conditions.

Three FY 2026 hospital scenarios were developed:

- **Downside:** No revenue growth and higher operating cost ratios.
- **Base Case:** Revenue growth of 10% with historical cost ratios.
- **Upside:** Revenue growth of 15% with improved operating cost efficiency.

### Sensitivity Analysis

Sensitivity analysis evaluates how individual inputs affect financial outcomes.

Two analyses were performed:

- **One-way sensitivity:** The effect of revenue growth on Net Income and NOPLAT.
- **Two-way sensitivity:** The combined effect of revenue growth and the COGS-to-Revenue ratio on NOPLAT.

The separate clinical AI investment model also includes effectiveness scenarios and sensitivity analyses for cost savings and licensing expenses.

---

# Part A – Hospital Financial Scenario Analysis

## 3. Financial Model Assumptions

### FY 2025 Baseline

| Financial Metric | Hypothetical Value |
|---|---:|
| Revenue | €52.00M |
| COGS | €32.00M |
| SG&A | €16.00M |
| EBIT | €4.00M |
| Net PP&E | €42.00M |
| Accounts Receivable | €5.80M |
| Inventory | €1.40M |
| Operating Cash | €1.04M |
| Accounts Payable | €3.30M |
| Equity | €25.00M |
| Debt | €23.00M |

### Forecast Assumptions

| Parameter | Value |
|---|---:|
| Modeled Tax Rate | 25% |
| Cost of Debt | 5% |
| Base Revenue Growth | 10% |
| Historical COGS / Revenue | 61.54% |
| Historical SG&A / Revenue | 30.77% |
| Capital Turnover | 1.238 |
| Depreciation / Net PP&E | 5.24% |
| DSO | 40.71 days |
| DIO | 15.97 days |
| DPO | 37.64 days |

Working capital days and asset-turnover assumptions remain constant across scenarios.

The tax rate and financing costs are educational assumptions taken from the current forecasting exercise. They differ from the earlier historical cash flow lab.

## 4. Scenario Assumptions

| Financial Driver | Downside | Base | Upside |
|---|---:|---:|---:|
| Revenue Growth | 0% | 10% | 15% |
| COGS / Revenue | 65.00% | 61.54% | 59.00% |
| SG&A / Revenue | 33.00% | 30.77% | 29.00% |
| Tax Rate | 25% | 25% | 25% |
| Cost of Debt | 5% | 5% | 5% |

### Scenario Logic

**Downside:** Revenue stagnates while labor, materials, and other operating costs increase relative to revenue, reducing operating profitability.

**Base Case:** The hospital achieves 10% revenue growth while maintaining its historical operating cost structure.

**Upside:** Higher revenue growth is combined with improved operating efficiency, resulting in stronger operating margins.

These are modeled scenarios rather than probability-weighted forecasts.

## 5. FY 2026 Scenario Comparison

All amounts in € million.

| Financial Metric | Downside | Base | Upside |
|---|---:|---:|---:|
| Revenue | 52.000 | 57.200 | 59.800 |
| COGS | −33.800 | −35.200 | −35.282 |
| SG&A | −17.160 | −17.600 | −17.342 |
| EBIT | 1.040 | 4.400 | 7.176 |
| Net Income | −0.083 | 2.438 | 4.520 |
| NOPLAT | 0.780 | 3.300 | 5.382 |
| Net PP&E | 42.000 | 46.200 | 48.300 |
| Net Operating Working Capital | 4.833 | 5.434 | 5.771 |
| CAPEX | 2.200 | 6.620 | 8.830 |
| **Free Cash Flow** | **0.887** | **−1.394** | **−1.749** |
| Balance Check | 0.000 | 0.000 | 0.000 |

The scenario model uses prior-year debt of €23M at 5%, resulting in €1.15M of modeled interest expense.

Net Income is calculated using a simplified 25% tax adjustment to earnings before taxes. In the downside scenario, negative pre-tax earnings produce a modeled tax benefit. This assumes the benefit is realizable; without such a benefit, downside Net Income would be approximately −€0.110M.

### Balance Sheet Modeling Note

The FY 2025 baseline requires a €1.06M reconciliation of additional assets to align the simplified asset and financing positions.

The scenario balance sheet carries this reconciliation forward, retains modeled earnings in equity, and uses debt as a financing plug.

A balance check of zero confirms arithmetic consistency under these assumptions. It does **not** establish a fully integrated cash, debt, and financing forecast.

### Free Cash Flow Methodology

FCF is calculated using:

**FCF = NOPLAT + Depreciation − CAPEX − Change in Net Operating Working Capital**

CAPEX is estimated as:

**CAPEX = Change in Net PP&E + Depreciation**

This avoids treating growth in net PP&E as the entire capital expenditure while simultaneously adding depreciation back to cash flow.

Depreciation is assumed to be included in the modeled operating cost structure and is therefore not deducted a second time when calculating EBIT.

### Scenario Interpretation

The upside scenario generates the highest revenue, EBIT, and NOPLAT, reflecting stronger operating performance.

However, the model also assumes that a larger revenue base requires proportionally greater investment in physical assets. As a result, the upside scenario generates the lowest Free Cash Flow.

Conversely, downside Free Cash Flow is positive because the scenario assumes no expansion in net fixed assets and a small release of working capital.

This illustrates an important limitation of ratio-based forecasting:

**Higher profitability does not necessarily translate into higher short-term Free Cash Flow when additional capital investment is required.**

The investment assumptions require independent validation before drawing real-world conclusions.

---

## 6. One-Way Sensitivity Analysis

### Objective

Evaluate how changes in FY 2026 revenue growth affect Net Income and NOPLAT, holding operating cost ratios and financing assumptions constant.

### Assumptions

- FY 2025 Revenue: €52M.
- COGS / Revenue: 61.54%.
- SG&A / Revenue: 30.77%.
- Tax Rate: 25%.
- Prior-Year Debt: €23M.
- Cost of Debt: 5%.

### One-Way Sensitivity Results

All financial outputs in € million.

| Revenue Growth | Revenue | Net Income | NOPLAT |
|---|---:|---:|---:|
| 0% | 52.00 | 2.138 | 3.000 |
| 5% | 54.60 | 2.288 | 3.150 |
| 10% | 57.20 | 2.438 | 3.300 |
| 15% | 59.80 | 2.588 | 3.450 |
| 20% | 62.40 | 2.738 | 3.600 |

### Interpretation

With fixed COGS and SG&A ratios, higher revenue growth increases both Net Income and NOPLAT.

Across the tested range, NOPLAT increases from €3.0M to €3.6M.

However, revenue growth alone does not demonstrate improved operating efficiency because profit margins are assumed to remain constant.

The results also do not capture additional capital expenditures or changes in working capital associated with growth.

---

## 7. Two-Way Sensitivity Analysis

### Objective

Assess the combined influence of revenue growth and the COGS-to-Revenue ratio on FY 2026 NOPLAT.

SG&A / Revenue remains constant at its historical level of 30.77%, and the modeled tax rate remains 25%.

### Two-Way Sensitivity Table

**Output: NOPLAT (€ million)**

| Revenue Growth | COGS 59% | COGS 61.54% | COGS 63% | COGS 65% |
|---|---:|---:|---:|---:|
| 0% | 3.990 | 3.000 | 2.430 | 1.650 |
| 5% | 4.190 | 3.150 | 2.551 | 1.732 |
| 10% | 4.389 | 3.300 | 2.673 | 1.815 |
| 15% | 4.588 | 3.450 | 2.794 | 1.897 |
| 20% | 4.788 | 3.600 | 2.916 | 1.980 |

The 61.54% column uses the exact FY 2025 COGS ratio of 32/52.

### Key Findings

**Highest modeled NOPLAT:** Approximately €4.788M, with 20% revenue growth and a 59% COGS ratio.

**Lowest modeled NOPLAT:** Approximately €1.650M, with 0% revenue growth and a 65% COGS ratio.

### Evaluating the Key Financial Driver

The sensitivity analysis supports the hypothesis that operating cost efficiency is highly influential in this model.

At 10% revenue growth, reducing COGS / Revenue from 65% to 59% increases modeled NOPLAT by approximately €2.574M.

By comparison, changing revenue growth from 0% to 20%, while holding the historical COGS and SG&A ratios constant, increases NOPLAT by €0.600M.

Within these **specific tested ranges**, changes in the COGS ratio have a greater impact on NOPLAT than changes in revenue growth.

This does not prove that COGS is universally the most important financial driver. Results depend on the input ranges, assumptions, and business model.

### Strategic Interpretation

Improving the hospital's direct operating cost efficiency could have a substantial positive impact on operating profitability.

Potential improvement opportunities may include more efficient resource utilization, procurement processes, clinical workflow coordination, and reduced avoidable resource consumption.

However, the hospital-wide COGS ratio cannot be directly interpreted as avoided ICU transfer costs.

Any financial benefits attributed to the proposed AI system must be assessed separately and supported by clinical and economic evidence.

---

# Part B – Clinical AI Investment Scenario & Sensitivity Analysis

## 8. Investment Context

The hospital is evaluating an AI-powered clinical deterioration prediction system intended to support earlier identification of deteriorating patients and more timely clinical assessment.

### Baseline Assumptions

| Parameter | Hypothetical Value |
|---|---:|
| Annual Admissions | 12,000 |
| Unplanned ICU Transfers per Year | 240 |
| Initial Investment | €120,000 |
| Annual Recurring Costs | €90,000 |
| Analysis Horizon | 3 Years |
| Baseline Transfer Reduction | 20% |
| Savings per Genuinely Avoidable Transfer | €1,500 |

### Baseline Financial Results

| Metric | Amount |
|---|---:|
| Three-Year Costs | €390,000 |
| Annual Gross Savings | €72,000 |
| Three-Year Benefits | €216,000 |
| Net Financial Impact | −€174,000 |
| **Three-Year Simple ROI** | **−44.6%** |

The modeled benefits assume that the avoided transfers are clinically safe to avoid and result in genuinely avoidable costs.

These assumptions have not been established through clinical validation.

---

## 9. Clinical Effectiveness Scenario Analysis

| Metric | Conservative | Base | Optimistic |
|---|---:|---:|---:|
| Assumed Reduction in Unplanned ICU Transfers | 10% | 20% | 35% |
| Avoided Transfers per Year | 24 | 48 | 84 |
| Annual Savings | €36,000 | €72,000 | €126,000 |
| Three-Year Benefits | €108,000 | €216,000 | €378,000 |
| Three-Year Costs | €390,000 | €390,000 | €390,000 |
| Net Financial Impact | −€282,000 | −€174,000 | −€12,000 |
| **Three-Year ROI** | **−72.3%** | **−44.6%** | **−3.1%** |

### Interpretation

All three clinical effectiveness scenarios produce a negative ROI within the three-year horizon.

Even the optimistic scenario, assuming a 35% reduction in unplanned ICU transfers, does not fully recover investment costs.

A reduction in ICU transfers is not automatically a clinical benefit. Earlier ICU escalation may be medically appropriate and can improve patient safety.

Consequently, reduced transfer numbers should not be used as an isolated clinical or financial success metric.

---

## 10. One-Way Sensitivity – Savings per Avoided ICU Transfer

The assumed reduction in unplanned transfers remains fixed at 20%.

| Avoidable Cost per Transfer | Three-Year Benefits | Three-Year ROI |
|---|---:|---:|
| €1,000 | €144,000 | −63.1% |
| €1,500 | €216,000 | −44.6% |
| €2,500 | €360,000 | −7.7% |

### Interpretation

The investment's financial viability depends strongly on the amount of cost that can genuinely be avoided.

Higher assumed cost savings improve the ROI considerably.

However, even savings of €2,500 per avoided ICU transfer do not produce a positive ROI under the baseline effectiveness assumption.

Importantly, accounting costs per ICU stay should not automatically be treated as avoidable savings. Variable cost structures and capacity effects require independent analysis.

---

## 11. One-Way Sensitivity – Annual Software Licensing Costs

Baseline annual savings remain fixed at €72,000, while maintenance, training, and other modeled expenses remain unchanged.

| Annual Licensing Costs | Three-Year Total Costs | Three-Year ROI |
|---|---:|---:|
| €30,000 | €300,000 | −28.0% |
| €60,000 | €390,000 | −44.6% |
| €90,000 | €480,000 | −55.0% |

### Interpretation

Lower licensing expenses improve ROI and may reduce investment exposure.

Nevertheless, reducing annual licensing costs to €30,000 does not achieve a positive three-year ROI under the other baseline assumptions.

Software procurement terms therefore represent an important, but not sufficient, financial improvement opportunity.

---

## 12. Break-Even Analysis

The baseline project requires €390,000 in total three-year benefits to recover its modeled costs.

Required annual savings:

**€390,000 / 3 = €130,000**

Required avoided ICU transfers:

**€130,000 / €1,500 = 86.7 transfers annually**

Required reduction:

**86.7 / 240 × 100 = approximately 36.1%**

### Break-Even Result

The proposed system would require approximately a **36.1% reduction in genuinely avoidable ICU transfers** to break even over three years, assuming all other financial parameters remain unchanged.

This is a financial break-even threshold, not a validated or recommended clinical performance target.

---

# Part C – Integrated Strategic Interpretation

## 13. Comparison of the Two Analyses

| Dimension | Hospital Financial Model | Clinical AI Investment Model |
|---|---|---|
| Primary Question | How resilient are hospital profitability and cash flows? | Is the proposed AI investment financially viable? |
| Main Drivers | Revenue growth, COGS, SG&A, PP&E, working capital | Clinical effectiveness, avoidable costs, licensing expenses |
| Main Outputs | Net Income, NOPLAT, FCF | Project Benefits, Net Impact, ROI |
| Time Horizon | FY 2026 scenarios within a five-year forecast | Three-year project evaluation |
| Central Finding | Profitability improves under favorable assumptions, but FCF remains sensitive to capital requirements | ROI remains negative in the three modeled effectiveness scenarios |
| Key Limitation | Simplified financial statement and asset-investment assumptions | Unvalidated clinical effectiveness and avoidable cost estimates |

## 14. Executive Interpretation

Scenario analysis demonstrates that the hospital's operating profitability is highly sensitive to its direct operating cost structure, with improvements in COGS efficiency producing a substantial increase in modeled NOPLAT across the tested assumptions.

However, higher revenue and profitability do not necessarily translate into stronger free cash flow, as the simplified financial model assumes increasing capital investment requirements.

The separate clinical AI investment analysis indicates negative financial returns across conservative, base, and optimistic effectiveness scenarios, with break-even requiring approximately a 36.1% reduction in genuinely avoidable unplanned ICU transfers under unchanged cost assumptions.

Therefore, the combined financial evidence does not justify immediate hospital-wide deployment, although a limited, independently funded feasibility pilot could be considered following appropriate clinical, technical, regulatory, and safety assessment.

## 15. Strategic Recommendation

**Recommendation: No-Go for Immediate Hospital-Wide AI Deployment**

The proposed investment should not proceed to full-scale implementation under the current assumptions.

The hospital should prioritize:

1. Validating direct operating cost structures and identifying genuine efficiency opportunities.
2. Assessing the financial feasibility of clinical AI separately from broader hospital cost improvements.
3. Verifying whether predicted clinical deterioration alerts lead to appropriate, timely, and beneficial clinical action.
4. Testing workflow feasibility, model performance, alert burden, and patient safety before any clinical deployment.
5. Reassessing the business case only after obtaining credible clinical and financial evidence.

A separately funded 12-week feasibility pilot could be considered after readiness requirements are met. Such a pilot would not, by itself, prove reductions in mortality, ICU transfers, or costs.

---

## 16. Methodological Limitations

All figures in this project are hypothetical and intended for educational consulting analysis.

The hospital scenario model uses constant working capital days, a proportional PP&E assumption, and simplified interest and tax calculations.

The balance sheet employs a disclosed historical reconciliation and a debt balancing item. A zero balance check therefore does not demonstrate fully modeled financing, liquidity, or cash movements.

The scenario model's capital expenditure assumptions may overstate the short-term investment required for revenue growth. Scenario FCF should not be interpreted as a validated cash forecast.

The clinical AI investment analysis assumes a direct relationship between avoided ICU transfers and financial savings. This relationship has not been validated.

The financial results do not include discounted cash flow, NPV, additional adverse event costs, reimbursement changes, clinical quality effects, or patient safety benefits.

Both analytical models should be refined using actual hospital data before supporting real investment decisions.

---

## 17. Learning Outcomes

This case demonstrates the ability to:

- Develop downside, base, and upside financial scenarios.
- Distinguish scenario analysis from one-way and two-way sensitivity analysis.
- Evaluate the effect of revenue growth and cost ratios on operating profitability.
- Interpret the difference between accounting profitability and free cash flow.
- Examine clinical AI investment outcomes under alternative financial assumptions.
- Identify important assumptions, analytical limitations, and potential modeling biases.
- Integrate financial evidence into a structured, risk-aware strategic recommendation.

### Final Conclusion

**Operating cost efficiency is an influential profitability driver within the tested hospital scenarios, while the proposed clinical AI investment remains financially unattractive under the current assumptions.**

The recommended approach is an evidence-driven evaluation of clinical and operational feasibility rather than immediate hospital-wide implementation.
