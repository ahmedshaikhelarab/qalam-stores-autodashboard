# Qalam Stores: sales dashboard (synthetic data)

A five-page sales dashboard for a five-store stationery retailer, built in Excel with the cleaning documented step by step. The data is synthetic: it is generated for this portfolio, and there is no real Qalam Stores, no real branch and no real customer anywhere in it.

## The preview
`Qalam-Stores-Dashboard-Preview.pdf` is five A4-landscape pages, one question each:

| Page | What it answers |
| --- | --- |
| 1 Summary | Net sales, units, sales lines, average line, products sold, November against October, and net sales by week. |
| 2 Performance by store | The five stores in fixed alphabetical order, share of sales, units, and the change over the last 30 days. |
| 3 Products and categories | Top ten and bottom ten products, category contribution, and a Pareto of the 28 products. |
| 4 Time | Monthly and weekly trend from a zero axis, month-on-month change, and the weekday pattern the data actually shows. |
| 5 Method | Source, the nine cleaning steps in order, the calculation rules, the tools, and what the sample does not claim. |

House rules applied throughout: stores stay in alphabetical order in every table and chart, the strongest store is green and the weakest red, growth is read in percentages, and each chart carries one headline.

## What the workbook contains
One sheet per page, plus the data behind it:

| Sheet | What it holds |
| --- | --- |
| Summary | The KPI block, monthly and weekly sales, and the written read. |
| Stores | The five stores with net sales, share, units and the 30-day change. |
| Products | Top ten, bottom ten, category contribution and the Pareto figures. |
| Time | Monthly, weekly and weekday tables. |
| Method | The source, the cleaning steps, the rules and what is not claimed. |
| Clean_Data | All 3,603 clean lines, so every figure can be traced. |
| Raw_Data | The export as it arrived: mixed dates, stray spaces, blank rows, repeated headers and total rows. |
| Product_Catalog | The 28 products with SKU, category and list price. |

## The numbers
- Net sales EGP 1,208,054 over 90 days (1 September to 29 November 2026), 14,734 units on 3,603 sales lines, an average line of EGP 336.
- Qasr is the strongest store at 27.5% of sales; Roda is the weakest at 15.3%, which is 55.6% of Qasr.
- Art is the largest category at 30.2%; Notebooks is the smallest at 7.6%.
- November is 8.5% below October, and the last four weeks are 4.2% below the four before. The fall is mostly fewer sales: 1,159 lines against 1,256, with the average line at EGP 331 against 334.
- The six largest products, 21% of the catalogue, carry 44.8% of net sales.

## The cleaning
The export arrives messy on purpose, the way a branch system hands it over: 3,670 rows with 52 blank rows, 14 repeated header rows, one total row, three date formats, stray spaces in store and product names, and quantity stored as text. The Method page lists the nine steps in order, and the Method sheet repeats them. Clean result: 3,603 rows.

## What this workbook does not claim
- It does not claim a real company, real stores or real customers.
- It does not claim a measured margin: there is no cost column in the export, so there is no margin or profit figure anywhere in the file.
- It does not claim a live connection to any system: it is a finished file, not a report refreshed from a database.
- It does not claim the store ranking was discovered: store sizes are set in the generator, so the order is built in.
- The weekday pattern is weak (27.2% between the best and worst day), and the file says so rather than inventing a weekend effect.

## Files
- Qalam-Stores-Dashboard-Preview.pdf: the five-page preview.
- Qalam-Stores-AutoDashboard.xlsx: the workbook behind it.
