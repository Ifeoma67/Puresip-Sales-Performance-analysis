# PureSip Beverages | Sales Performance & Folder-Based Reporting

PureSip's regional teams tracked sales in separate spreadsheets. To bring those scattered files into one view, I built a Power BI case study centred on a folder-based reporting workflow—uniting monthly sales, retailer performance, brand mix, and geographic distribution in a single report.

![PureSip sales dashboard with monthly, regional, retailer and beverage-brand views](puresip-dashboard.png)

## Business Questions & Analytical Flow

The report is structured to answer three practical questions in sequence:

- **Ingestion & consistency:** How can incoming regional files be consolidated reliably for reporting?
- **Account & product mix:** Which retail accounts contribute the most sales, and how do results vary by beverage brand?
- **Temporal & geographic patterns:** How do sales shift across displayed months and states?

## Reporting Workflow & Refresh Checks

Following the source brief, the workflow points Power Query at a local folder of regional sales spreadsheets, combines like-for-like files, and standardises key fields—order date, retailer, region, beverage brand, unit price, and quantity. In Power BI, measures calculate total sales, units sold, and retailer count, paired with Beverage Brand and Contact slicers for interactive exploration[cite: 1].

When refreshing locally, point the folder query to an authorised input folder containing files that match the expected schema[cite: 1]. Before replacing a published report, validate column types, check for duplicate transactions, and reconcile summary totals against the source files[cite: 1]. Folder ingestion provides a repeatable local refresh workflow, while scheduled refreshes and data gateway configuration sit outside the verified scope of this case study[cite: 1].

## Dashboard Results

| Metric | Dashboard reading |
|---|---:|
| Total sales | $1,213,017.50 |
| Units sold | 2,309,850 |
| Retailers | 4 |
| Highest displayed month | August, approximately $116.0K |
| Lowest displayed month | February, approximately $78.6K |
| Leading beverage brand | Dasani Water, approximately $233.8K |[cite: 1]

- **Retailer concentration:** Walmart leads the retailer ranking at roughly one-third of total sales. Review account exposure before committing extra volume to a single retail partner[cite: 1].
- **Brand mix:** Dasani Water edges out Coca-Cola ($228.4K) by approximately $5.4K[cite: 1]. Because the dashboard reports sales value and unit volume, compare both brands on margin and stock availability before making assortment decisions[cite: 1].
- **Seasonal & planning signals:** August led the displayed monthly trend ($116.0K) with December close behind ($115.3K), while February was lowest ($78.6K)[cite: 1]. Recommendation: Compare equivalent periods across multiple years before using these peaks to set stock or staffing levels[cite: 1].

## Scope, Governance & Metric Notes

All figures are read from the supplied dashboard, and the repository package contains the report preview and documentation rather than the original workbook inputs or Power BI model files[cite: 1]. Visible month labels run from January to December but do not establish a calendar year[cite: 1]. In addition, the $238,850 versus $250,000 KPI uses Contact along its trend axis [cite: 1].

**Author:** Ifeoma Chinyere Edeh | MSc Data Science | Data Analyst [cite: 1]
