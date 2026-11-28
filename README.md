# Spending Intelligence — Excel Data Analytics Case Study

![Excel dashboard preview](Spending_Analytics_Dashboard_Preview.png)

## Overview
A fictional spending dataset was analyzed to understand which spending categories are most significant, how transaction counts differ from spending values, and how payment methods affect the category breakdown.

**Scope:** October 2026 | **Tools:** Microsoft Excel, PivotTables, PivotCharts, Slicers, Excel formulas | **Data:** synthetic training data.

## Business questions
1. Which categories contribute the most to spending?
2. Does a high number of transactions imply higher total spending?
3. How does the spending breakdown change by payment method?
4. Which category should be reviewed first, without jumping to unsupported cost-cutting recommendations?

## Data preparation
- Original dataset: **46 rows**, including one duplicate transaction (`T017`).
- Removed the duplicate to retain **45 unique transactions**.
- Normalized the `Coffee` category naming.
- Filled the missing category in `T036` as `Health`, inferred from the `Clinic` description (an assumption that would require verification in a real project).
- Reconciled the cleaned total against the raw source.

## Key results (all payment methods)
| Metric | Result |
|---|---:|
| Clean transactions | 45 |
| Total spend | SAR 5,571.34 |
| Average transaction | SAR 123.81 |
| Highest spend category | Bills — SAR 1,363.21 |
| Next highest | Groceries — SAR 1,237.43 |
| Highest payment-method spend | Cash — SAR 1,981.80 |

**Interpretation:** Bills represents about 24.5% of total spending across seven transactions, making it a reasonable first category to review. This does not imply that those charges are unnecessary. Payment-method totals cannot establish payment-use frequency by themselves; this dataset has 15 transactions for each of the three methods.

## Deliverables
- **`Spending_Analytics_Portfolio.xlsx`** — presentation-ready dashboard, data-cleaning evidence, quality checks, and narrative case study. Use the **All Methods / Cash / Card / Apple Pay** dropdown on `Dashboard!K5` to update the dashboard figures and primary chart.
- **`Spending_Analytics_Original_Pivot_Slicer.xlsx`** — preserved source workbook showing the hands-on PivotTable, PivotChart, and Slicer exercises. This is kept separate so the original interactive Pivot features are not lost during reformatting.
- **`Spending_Analytics_Dashboard_Preview.png`** — dashboard preview for a repository README or portfolio thumbnail.

## Excel file structure
| Worksheet | Purpose |
|---|---|
| `Dashboard` | Filterable KPIs, category chart, spend/transactions table, payment mix, and takeaways |
| `Project_Story` | Business question, cleaning steps, findings, recommendations, limitations |
| `Transactions_Clean` | Cleaned transactions and per-row quality check |
| `Transactions_Raw` | Raw data for traceability |
| `Quality_Checks` | Row-count, spend, duplicate and payment reconciliations |

## How to review
1. Open the portfolio `.xlsx` in Microsoft Excel.
2. Review the `Dashboard` worksheet with **All Methods** selected.
3. Change the payment dropdown to inspect how totals and category spend change.
4. Check `Quality_Checks` and `Project_Story`.
5. Open the preserved original workbook if you want to inspect the native Excel PivotTable, PivotChart, and Slicer.

## Recommendation
Review individual `Bills` line items to distinguish fixed, necessary expenses from potentially adjustable expenses. More context about the purpose and recurrence of bills is needed before making specific savings recommendations.

## Limitations
The data is **fictional and designed for learning**. It is not a live client dataset. This case study demonstrates technical practice and analytical reasoning; it does not represent measured savings or business impact.

## Contribution note
The original Excel exercises included data cleaning, PivotTables, charting, a payment-method Slicer, and interpretation. The portfolio presentation and narrative were organized with AI assistance. Descriptions of individual contributions should be tailored to what can be demonstrated in an interview.
