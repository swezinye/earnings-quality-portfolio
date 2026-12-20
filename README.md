# Do Earnings Turn into Cash?
### Earnings Quality in the Athletic Footwear and Apparel Industry, FY2021–2025

> **Key finding:** Inventory build-ups explained about 75% of the variation in accrual ratios across five athletic apparel firms (R² = 0.75, p < 0.001), with 2022 standing out as an industry-wide inventory shock.

**Course:** BUS 413/569 Accounting Data Analytics, Fall 2026
**Team:** Swe Zin Ye, Yasharah , Marissa 

**Tools:** Excel, Power Query, Power BI

## My role

Led data collection and cleaning (FactSet, SEC EDGAR, IFRS annual reports), built the Power Query and Power BI models, ran the statistical analysis, and wrote most of the research paper. Group project with Yasharah  and Marissa, who proposed the research idea.

---

## Project files

| Folder | File | What it shows |
|---|---|---|
| [paper](paper) | [Term Project_Research Paper.pdf](paper/Term%20Project_Research%20Paper.pdf) | Full research paper: motivation, methods, results, limitations |
| [presentation](presentation) | [Earnings_Quality_Presentation.pdf](presentation/Earnings_Quality_Presentation.pdf) | 8-minute class presentation |
| [dashboards](dashboards) | [dashboard_overview.png](dashboards/images/dashboard_overview.png) | Power BI dashboard |
| [methodology](methodology) | [Data_Collection_and_Cleaning_Excel.pdf](methodology/Data_Collection_and_Cleaning_Excel%20.pdf) | Data collection and cleaning steps in Excel |
| | [Data_Collection_and_Cleaning_PowerBI.pdf](methodology/Data_Collection_and_Cleaning_PowerBI.pdf) | Power Query transformation steps in Power BI |
| | [Data_Dictionary.pdf](methodology/Data_Dictionary.pdf) | Variable definitions and sources |

## Dashboard

![Power BI dashboard](dashboards/images/dashboard_overview.png)

---

## Overview

This project tests whether the profits reported by five athletic footwear and apparel companies are backed by operating cash flow. The industry holds large inventories, so earnings can run ahead of cash when stock builds up. That happened across the industry in 2022, when shipments delayed by COVID-19 factory closures arrived alongside new orders.

## Research questions

**Primary question:** Do athletic footwear and apparel firms that report strong earnings also generate strong operating cash flow?

**Supporting questions**
1. Which firms show persistent gaps between net income (NI) and cash flow from operations (CFO) over five years?
2. Do working-capital changes, especially inventory and receivables growth relative to revenue, explain large gaps?
3. Do flagged firm-years become less concerning after controlling for firm growth?

**Hypotheses**
- **H1:** NI and CFO are positively, but not perfectly, correlated.
- **H2:** The accrual ratio rises when inventory or receivables grow faster than revenue.

## Sample

| Firm | Ticker | Annual filing | Standard | Currency |
|---|---|---|---|---|
| Nike | NKE | Form 10-K | U.S. GAAP | USD |
| Under Armour | UAA | Form 10-K | U.S. GAAP | USD |
| Deckers Brands (Hoka) | DECK | Form 10-K | U.S. GAAP | USD |
| On Holding | ONON | Form 20-F | IFRS | CHF |
| adidas | ADS | Annual Report | IFRS | EUR |

5 firms × 5 fiscal years = 25 firm-years (FY2021–2025). All key measures are ratios, so firms are compared without currency conversion.

## Key measures

| Measure | Formula |
|---|---|
| Accrual ratio | (Net income − CFO) ÷ Total assets |
| Cash flow quality | CFO ÷ Net income |
| ROA | Net income ÷ Total assets |
| CFO to assets | CFO ÷ Total assets |
| Inventory gap | Inventory growth − Revenue growth |
| Receivables gap | Receivables growth − Revenue growth |
| Days inventory outstanding (DIO) | Average inventory ÷ COGS × 365 |
| Days sales outstanding (DSO) | Average receivables ÷ Revenue × 365 |

## Methods

1. **Data preparation** in Power Query: data types, missing values, fiscal-year alignment, calculated fields.
2. **Descriptive statistics** and trend charts of NI vs. CFO by firm.
3. **Outlier analysis** using the IQR rule, confirmed with z-scores.
4. **Correlation** (Pearson, with Spearman as a robustness check) for H1 and H2.
5. **Regression** of the accrual ratio on the inventory gap, with and without the outlier.
6. **Power BI dashboard** summarizing the findings.

## Key findings

- **2022 was an industry-wide event.** Most firm-years where earnings exceeded cash fell in 2022 and were driven by inventory build-ups. The gap reversed in 2023.
- **One outlier:** On 2022 (accrual ratio about 20%) was the only firm-year above the upper IQR fence.
- **H1 supported:** ROA and CFO to assets are strongly but not perfectly correlated (r = 0.70, n = 25).
- **H2 supported:** the inventory gap explains about 75% of the variation in the accrual ratio (slope 0.18, p < 0.001, n = 20). Removing On 2022 barely changes the slope (0.19).
- **Firms to watch:** adidas (DIO about 170 days in 2025) and Under Armour (DIO about 148 days, with falling revenue) show inventory rising again at the end of the period.

## Data availability

The raw dataset is not included. It was pulled from FactSet, which is licensed through the university and cannot be redistributed. The same financial statement figures are publicly available from:

- [SEC EDGAR company search](https://www.sec.gov/edgar/search/): 10-K filings for Nike, Under Armour and Deckers, and 20-F filings for On Holding
- [adidas annual reports](https://report.adidas-group.com/): adidas Group annual reports

Variable definitions are in the [data dictionary](methodology/Data_Dictionary.pdf), and every cleaning step is documented in the [methodology](methodology) folder.

## Limitations

- **Small sample:** 25 firm-years show associations, not proof of cause.
- **Mixed accounting standards:** On and adidas report under IFRS, which can place some lease and interest payments in financing cash flows and make CFO look stronger than under U.S. GAAP.
- **Different fiscal year-ends** across firms (May, March and December).

## Key references

- Sloan, R. G. (1996). Do stock prices fully reflect information in accruals and cash flows about future earnings? *The Accounting Review, 71*(3), 289–315.
- Thomas, J. K., & Zhang, H. (2002). Inventory changes and future returns. *Review of Accounting Studies, 7*(2–3), 163–187.

Full references are in the [research paper](paper/Term%20Project_Research%20Paper.pdf).
