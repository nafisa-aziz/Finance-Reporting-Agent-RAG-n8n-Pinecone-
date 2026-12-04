# Sales data: Google Sheet structure

The weekly sales tables from the source report were moved into one Google Sheet with three tabs. Only the two summary tabs are embedded.

## Tab 1: Weekly_Sales (624 rows, not embedded)

| Column | Content |
|---|---|
| A Product | e.g. NovaPhone X1 |
| B SKU | e.g. NPX1 |
| C Week_Start | Date |
| D Units_Sold | Number |
| E Site_Visits | Number |
| F Conversion_Rate | Percent |
| G Unit_Price_USD | Number |
| H Revenue_USD | Number |
| I Month | `=DATE(YEAR(C2),MONTH(C2),1)` |
| J Year | `=YEAR(C2)` |

All four products are stacked in one table (156 rows each). Each week counts in the month it starts in.

## Tab 2: Monthly_Summary (144 rows → namespace `sales-monthly`)

Rows are ordered by product, then month (36 per product).

| Column | Formula (row 2) |
|---|---|
| A Product, B SKU | Typed |
| C Month | `=DATE(2023,1,1)`, then `=EDATE(C2,1)`; displayed as "Jan 2023" |
| D Weeks | `=COUNTIFS(Weekly_Sales!$A:$A,$A2,Weekly_Sales!$I:$I,$C2)` |
| E Units_Sold | `=SUMIFS(Weekly_Sales!$D:$D,Weekly_Sales!$A:$A,$A2,Weekly_Sales!$I:$I,$C2)` |
| F Site_Visits | `=SUMIFS(Weekly_Sales!$E:$E,Weekly_Sales!$A:$A,$A2,Weekly_Sales!$I:$I,$C2)` |
| G Revenue_USD | `=SUMIFS(Weekly_Sales!$H:$H,Weekly_Sales!$A:$A,$A2,Weekly_Sales!$I:$I,$C2)` |
| H Conversion_Rate | `=E2/F2` (weighted, not an average of weekly rates) |
| I Avg_Unit_Price_USD | `=G2/E2` |
| J Avg_Weekly_Revenue_USD | `=G2/D2` |
| K Revenue_MoM_Change | `=IF(A2=A1,J2/J1-1,"")`, on weekly-adjusted revenue |
| L Revenue_YoY_Change | From row 14: `=IF(A14=A2,J14/J2-1,"")` |

**Why weekly-adjusted:** months contain 4 or 5 week-starts. Comparing raw totals creates false swings (Jan→Feb 2023 raw −16%, weekly-adjusted +5%).

### Sample rows

| Product | SKU | Month | Weeks | Units | Visits | Revenue_USD | Conv. | MoM | YoY |
|---|---|---|---|---|---|---|---|---|---|
| NovaPhone X1 | NPX1 | Jan 2023 | 5 | 49,206 | 1,519,129 | 40,723,190.43 | 3.24% | | |
| NovaPhone X1 | NPX1 | Feb 2023 | 4 | 39,292 | 1,194,300 | 34,242,472.39 | 3.29% | 5.11% | |
| NovaPhone X1 | NPX1 | Dec 2025 | 4 | 41,316 | 1,435,057 | 36,980,888.56 | 2.88% | 13.92% | 2.45% |

## Tab 3: Yearly_Summary (15 rows → namespace `sales-annual`)

Rows: 4 products × 3 years, plus "All Products" × 3 years.

| Column | Formula |
|---|---|
| D Weeks | `=COUNTIFS(Weekly_Sales!$A:$A,$A2,Weekly_Sales!$J:$J,$C2)` |
| E–G Units, Visits, Revenue | `SUMIFS` on Weekly_Sales with Product and Year |
| H Conversion_Rate | `=E2/F2` |
| I Avg_Unit_Price_USD | `=G2/E2` |
| J Revenue_YoY_Change | `=IF(A3=A2,G3/G2-1,"")` |
| All Products rows | `=SUMIF($C$2:$C$13,$C14,E$2:E$13)` (same pattern for F, G) |

Every year has 52 weeks per product, so annual YoY uses raw totals.

## Validation checks used
- Weekly rows = 624; sum of monthly Weeks = 624
- Product 3-year revenue totals match the source report to the cent
- MoM/YoY blank at each product's first month (no comparisons across products)

## Row-to-text expressions (n8n Edit Fields)

**Monthly**
```
Monthly online sales | {{ $json.Product }} ({{ $json.SKU }}) | {{ $json.Month }} | Weeks: {{ $json.Weeks }} | Units sold: {{ $json.Units_Sold }} | Site visits: {{ $json.Site_Visits }} | Revenue: ${{ $json.Revenue_USD }} | Conversion rate: {{ $json.Conversion_Rate }} | Avg unit price: ${{ $json.Avg_Unit_Price_USD }} | Avg weekly revenue: ${{ $json.Avg_Weekly_Revenue_USD }} | Revenue change vs previous month (weekly-adjusted): {{ $json.Revenue_MoM_Change || 'n/a' }} | Revenue change vs same month last year (weekly-adjusted): {{ $json.Revenue_YoY_Change || 'n/a' }}
```
Metadata: `product` = `{{ $json.Product }}`, `period` = `{{ $json.Month }}`, `period_type` = `month`

**Yearly**
```
Annual online sales | {{ $json.Product }} ({{ $json.SKU }}) | Year {{ $json.Year }} | Weeks: {{ $json.Weeks }} | Units sold: {{ $json.Units_Sold }} | Site visits: {{ $json.Site_Visits }} | Revenue: ${{ $json.Revenue_USD }} | Conversion rate: {{ $json.Conversion_Rate }} | Avg unit price: ${{ $json.Avg_Unit_Price_USD }} | Revenue change vs previous year: {{ $json.Revenue_YoY_Change || 'n/a' }}
```
Metadata: `product` = `{{ $json.Product }}`, `period` = `{{ $json.Year }}`, `period_type` = `year`
