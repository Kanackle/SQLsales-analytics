https://public.tableau.com/app/profile/kanak.somani/viz/NorthwindTraining/Story1?publish=yes

The following is a Tableau link that helps visualize the data obtained from Northwind Trading
Some sales representatives under performing their revenue targets in relation to the amount of sales orders closed, whilst some sales reps over perform.
This visualization aims to attempt to answer the reason behind this. 


# Sales & Customer Analytics — Northwind

**MySQL · Python · Tableau**

A portfolio analysis of Northwind sales data, exploring revenue trends, product sales, customer value and differences across sales representatives.

## Business question
How do revenue and customer activity vary across sales representatives, and which patterns deserve further investigation?

## Explore the work
- [SQL analysis](queries.sql)
- [Python analysis notebook](northwind_analysis.ipynb)
- [Tableau story](https://public.tableau.com/app/profile/kanak.somani/viz/NorthwindTraining/Story1?publish=yes)
- [Screenshots folder](screenshots/)

## Analysis covered
Monthly revenue, revenue by order, product revenue, customer revenue and order counts, sales-representative revenue and customer counts, and revenue by shipping country.

## Metric definitions
- **Revenue:** sum of UnitPrice × Quantity × (1 − Discount) across order lines. This is sales revenue, not profit, and does not include a cost calculation.
- **Order count:** distinct OrderID values, to avoid counting each order line as a separate order.
- **Average revenue per customer:** representative revenue divided by the number of distinct customers served by that representative.
- **Geography:** shipping country. Joining employee territories directly to order lines can duplicate revenue when employees serve several territories.

## Interpretation limits
Raw revenue rankings do not establish individual employee performance. Customer portfolios, product mix, time employed and assignment differences may affect the comparisons. Revenue-target attainment cannot be assessed without documented targets. The current summary does not claim that any representative missed a quota or that the analysis caused a commercial improvement.

## Run notes
The SQL file uses a `northwind` database and was written for MySQL/MySQL Workbench. CSV inputs are included in the repository. To reproduce the analysis, create/import the Northwind tables with matching column types and keys, inspect the SQL table names for consistent capitalization, and run `queries.sql`. The root does not currently provide a complete verified schema/import workflow, so this is not yet a one-command setup. Check the notebook's paths before executing it.

Before publishing numerical findings, reconcile the query totals against the Tableau story and document the data version, date coverage and source. A dashboard link is provided above; its availability and values were not validated during the documentation review.
