# Excel Sales Analytics: Summit Outdoor Co. (2025)

An end-to-end Excel analysis of 600 sales orders for a fictional New Zealand outdoor-gear retailer. The workbook answers four business questions:

1. Which regions, product categories and months drive revenue and profit?
2. Which sales reps are hitting their targets, and what commission do they earn?
3. How can any order be looked up quickly and reliably?
4. What could 2026 profit look like under different pricing, volume and cost assumptions?

> \*\*File:\*\* `Excel\_Sales\_Analytics\_Portfolio.xlsx` · Requires Excel 2021 or Microsoft 365 for XLOOKUP. Everything else works in Excel 2010 and later.

\---

## Skills demonstrated

|Skill|Sheet|How it's used|
|-|-|-|
|**PivotTables**|`Pivot`|Revenue by Region × Category, built on the `tblSales` Excel Table so it picks up new rows on refresh|
|**Charts**|`Dashboard`|Monthly revenue line chart, category revenue/profit bar chart, rep attainment column chart, scenario comparison chart|
|**XLOOKUP**|`Lookup\_Tool`|Order lookup with a built-in "Not found" message; left lookup (product name → ID)|
|**VLOOKUP**|`Sales\_Data`, `Lookup\_Tool`|Product name and category pulled from the product master into every order line|
|**INDEX-MATCH**|`Sales\_Data`, `Analysis`, `Lookup\_Tool`|Price and cost lookups, two-way INDEX-MATCH-MATCH (region × month), approximate-match commission tiers|
|**SUMIFS / COUNTIFS**|`Analysis`|Monthly revenue by region using a date window (`">="\&start`, `"<="\&EOMONTH(start,0)`), orders per rep, category × customer-type counts|
|**IF (nested)**|`Analysis`, `Sales\_Data`, `What\_If`|Order size bands, target status, tiered commission rates, scenario verdicts|
|**Conditional formatting**|`Sales\_Data`, `Analysis`, `What\_If`|Data bars, 3-colour scales, icon sets, and formula-based rules that shade whole rows|
|**What-if analysis**|`What\_If`|Two-variable **Data Table** (price × volume → net profit), plus a **Goal Seek** exercise checked against an algebraic solution|
|**Scenario modelling**|`What\_If`|Base / Optimistic / Pessimistic switcher using data validation + INDEX-MATCH, with all three scenarios side by side|

\---

## Workbook structure

|Sheet|Purpose|
|-|-|
|`About`|Project overview, skills map with links to each sheet, colour legend|
|`Sales\_Data`|600 order lines in an Excel Table (`tblSales`). Raw inputs are order details; product name, category, price, cost, revenue, profit, margin and size band are formulas|
|`Products`|Product master: 12 products, 4 categories, prices and costs|
|`Sales\_Reps`|8 reps, regions, annual targets, commission tier table|
|`Lookup\_Tool`|Interactive order lookup comparing XLOOKUP, VLOOKUP and INDEX-MATCH|
|`Analysis`|KPIs, monthly revenue heatmap, rep performance and commission, category summary|
|`Pivot`|PivotTable of revenue by region and category|
|`Dashboard`|KPI tiles and charts on one page|
|`What\_If`|Scenario model, sensitivity Data Table, Goal Seek|

**Colour convention:** blue text = hardcoded input · black = formula · green = formula linking another sheet · yellow fill = interactive cell (dropdown or lever).

\---

## Key findings

* **$570K revenue** and **$262K gross profit** (45.9% margin) from 600 orders. Average order value is about $950.
* **Tents bring in 40% of revenue** but have the **lowest margin** (42%). Packs and apparel earn more per dollar sold.
* **Auckland generates \~40% of revenue.** December is the biggest month (\~$90K). May to September are mostly quiet, apart from a spike in June caused by a few large wholesale orders.
* **Wholesale is 16% of orders but \~59% of revenue**, so a small number of large accounts carry the business.
* **4 of 8 reps met target**, 2 are close (90–99%), and 2 are below 90%.
* **Scenarios:** the base case grows net profit by about 26%. The pessimistic case (price −2%, volume −8%, costs up) cuts net profit by about 69%, which shows how sensitive profit is to volume.

\---

## How to use it

1. **Lookup\_Tool:** pick an Order ID from the yellow dropdown. All three lookup methods should return the same results.
2. **What\_If:** change the *Selected scenario* dropdown, or edit the blue scenario inputs, and watch the projection and Dashboard chart update.
3. **Goal Seek:** go to *Data → What-If Analysis → Goal Seek*, set cell `H8` to the target in `H23` by changing `H6`. The answer should match the formula in `H25`.
4. **Pivot:** add *Sales Rep* to Rows or *Customer Type* to Filters. Use *Data → Refresh All* after editing the data.
5. Change a price on the `Products` sheet. Every sheet recalculates.

\---

## Data

The data is synthetic, generated for this project: 600 orders between 1 Jan and 31 Dec 2025, with seasonality (higher in the NZ summer) and a mix of retail, online and wholesale customers. Company, products and people are fictional. Operating expenses on `What\_If` are an illustrative assumption.

\---





**Author:** Dayadevi KR · [LinkedIn](#) · [Portfolio](#)

