# Dashboard build guide

## Worksheets

1. Monthly Sales: continuous month on Columns, SUM(Sales) on Rows; add prior-period calculation only after loading multi-year data.
2. Market Performance: Market vs SUM(Sales), colored by SUM(Profit); sort descending.
3. Sales and Profit: SUM(Sales) vs SUM(Profit) scatterplot, one mark per Product or Country; reference line at zero profit.
4. Category Mix: Category/SubCategory hierarchy with sales and profit in tooltip.

## Dashboard interactions

Create an overview with KPI text, Monthly Sales, Market Performance, and Category Mix. Add filters for OrderDate, Market, Segment, and Category, applying them to all relevant worksheets. Add a filter action from Market Performance to the detail sheets and a highlight action from Category Mix to the scatterplot.

## Formatting and checks

Use a consistent currency format and an accessible palette that distinguishes positive and negative profit. Tooltips should include sales, profit, profit margin, and order count. Validate worksheet totals against the CSV, test each filter, and inspect the loss-making orders.

The sample is deliberately small and synthetic. A real map should use verified geographic dimensions and a production dashboard should include additional years.
