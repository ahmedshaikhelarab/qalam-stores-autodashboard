# AutoDashboard output: Qalam Stores

The same tool on different input. This workbook is what the AutoDashboard macro produces: a cleaned table, a summary with the KPI, month, branch and product blocks, and a dashboard with three charts. Here it has been run against a stationery and school-supplies chain instead of the supermarket sample, to show the macro is not tied to one dataset.

The chain, Qalam Stores, is fictional: 5 stores, 24 products in 6 categories, 90 days from 1 September to 29 November 2026. The numbers are synthetic; the shape of the output is the macro's.

## What the macro wrote
| Sheet | What it holds |
| --- | --- |
| Data | The raw input as it arrived: dates in three formats and as Excel serial numbers, store names in capitals or with a leading space, product names with stray spaces, blank rows, a repeated header and a Total trailer. |
| Clean | The cleaned table: date, store, product, category, quantity, sales. |
| Summary | The four blocks the macro builds: KPIs, sales by month, sales by store with share, top 10 products. |
| Dashboard | The three charts: sales by month, sales by store, top 10 products. |

## What it shows
- Sales of 1.21M EGP across 3,603 clean lines.
- Qasr is the strongest store at 27.5% of sales; Roda is the weakest at 15.3%. Stores stay in alphabetical order in every table and chart, with the strongest green and the weakest red.
- September carries a back-to-school bump in the first two weeks, then November is 8.5% below October.

## Status
The macro module lives in the excel-auto-dashboard-macro repository. It has not been run in a real Excel installation, so this output reproduces its documented steps rather than a verified run: same cleaning rules, same summary blocks, same three charts. Run the module yourself on the Data sheet and the result should look like this.

## Files
- Qalam-Stores-AutoDashboard.xlsx: the workbook, 4 sheets, opens on Data.
- Qalam-Stores-Dashboard-Preview.pdf: the dashboard page on its own.
