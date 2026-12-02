# Global Sales Performance Dashboard

A Tableau portfolio project for exploring global sales by market, product, customer segment, and time. All records are fictional sample data.

## Questions explored

- How are sales, profit, and profit margin trending?
- Which markets and product categories drive performance?
- Which products have high sales but weak or negative profit?
- How does the product mix vary by market and segment?

## Dashboard plan

1. **Global overview:** KPI tiles, monthly sales trend, market map or ranked market bars, and category contribution.
2. **Market deep dive:** market and segment filters, sales vs profit scatterplot, and product ranking.
3. **Product performance:** category/subcategory treemap and a sales/profit table with negative-profit highlighting.

Provide coordinated filters for OrderDate, Market, Category, and Segment. Add dashboard filter/highlight actions between the market and product views; use tooltips for sales, profit, margin, and order count.

## Build it in Tableau

1. Connect to `data/global_sales.csv` and verify date, number, and geographic field types.
2. Create the calculated fields in [tableau/calculated-fields.md](tableau/calculated-fields.md).
3. Build the worksheets and dashboards described in [docs/dashboard-guide.md](docs/dashboard-guide.md).
4. Add interactive filters/actions and confirm they work across dashboard sheets.
5. Validate totals against the CSV and inspect markets with negative profit.

## Repository layout

- `data/global_sales.csv` — fictional transaction sample
- `tableau/calculated-fields.md` — calculated-field formulas
- `docs/dashboard-guide.md` — worksheet, dashboard, and interaction plan

## Limitations

The dataset is synthetic and small, so the map and rankings are for demonstration only. This repository includes Tableau-ready data and build instructions, not a packaged `.twb` workbook.

## Screenshots

No Tableau workbook or rendered dashboard screenshot is included. The repository provides Tableau-ready sample data, calculated fields, and a dashboard build guide.

## Tech stack

Tableau · calculated fields · CSV · interactive dashboard design.

## Business value

Comparing sales, profit, and margin together can help analysts identify where revenue growth is accompanied by healthy returns and where product or market review may be needed.

## Requirements

Tableau Desktop or Tableau Public is required to build and view the dashboard locally. Follow the build steps above with the supplied fictional CSV file.
