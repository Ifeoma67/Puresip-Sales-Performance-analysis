# PureSip Beverages | Sales Performance & Folder-Based Reporting

PureSip's regional teams tracked sales in separate spreadsheets. I built a Power BI case study around a folder-based reporting workflow, bringing monthly sales, retailer performance, brand mix and geographic distribution into one report.

![PureSip sales dashboard with monthly, regional, retailer and beverage-brand views](puresip-dashboard.png)

## Business questions

- Which retail accounts contribute the most sales?
- How do sales vary by month, state and beverage brand?
- How can incoming regional files be consolidated consistently for reporting?

## Reporting workflow

The source brief specifies a local folder containing regional sales spreadsheets. The workflow uses Power Query to combine like-for-like files and standardise fields such as order date, retailer, region, beverage brand, unit price and quantity. The report uses Power BI measures for total sales, units sold and retailer count, with Beverage Brand and Contact slicers.

When refreshing locally, point the folder query to an authorised input folder and provide files with the expected schema. Check column types, duplicated transactions and totals against the source before replacing a published report. Folder ingestion supports a repeatable refresh workflow. Refresh scheduling and gateway configuration were outside the scope verified for this case study.

## Dashboard results

| Metric | Dashboard reading |
|---|---:|
| Total sales | $1,213,017.50 |
| Units sold | 2,309,850 |
| Retailers | 4 |
| Highest displayed month | August, approximately $116.0K |
| Lowest displayed month | February, approximately $78.6K |
| Leading beverage brand | Dasani Water, approximately $233.8K |

- **Retailer concentration.** Walmart leads the retailer ranking and represents roughly one-third of sales. Review account exposure before committing additional volume to a single retailer.
- **Planning signal.** August led the displayed monthly view, with December close behind at $115.3K. Compare equivalent periods across multiple years before using these peaks to set stock or staffing levels.
- **Brand mix.** Dasani Water led Coca-Cola ($228.4K) by approximately $5.4K. Compare both brands on margin and availability before making assortment decisions. The dashboard shows sales value and unit volume.

## Scope and metric notes

Figures are read from the supplied dashboard. The visible month labels run January to December and do not establish a calendar year. The $238,850 versus $250,000 KPI uses Contact as its trend axis. Verify the underlying contact, filter context and target definition before citing it as a performance result. The repository package contains the report preview and documentation. The original workbook inputs and Power BI model are separate from the public portfolio materials.

**Author:** Ifeoma Chinyere Edeh | MSc Data Science
