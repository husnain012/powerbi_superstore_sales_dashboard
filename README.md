# Sales Performance Dashboard (Power BI)

## Project Overview

This project is an interactive **Sales Performance Dashboard** built using **Power BI**, designed to support management-level decision-making.

The dashboard analyzes Superstore sales data from 2014 to 2017, providing insights into sales trends, profitability, customer segments, product categories, and regional performance.

The project demonstrates the complete Power BI workflow: **data preparation, data modeling, DAX measures, time intelligence, and dashboard design**.

## Business Problem

Businesses need to understand sales performance, profitability, customer behavior, and regional trends to identify growth opportunities and performance gaps.

This dashboard provides a centralized view of key business metrics to support sales planning, performance monitoring, and resource allocation.

## Business Objectives

- Monitor overall sales and profit performance.
- Analyze monthly sales trends over multiple years.
- Compare performance across customer segments, regions, and product categories.
- Track Year-to-Date (YTD) performance and Year-over-Year (YoY) growth.
- Identify opportunities for business growth and performance improvement.

## Tools & Technologies

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query
- Data Modeling
- Time Intelligence

## Data Model

- Single fact table containing sales data.
- Dedicated Date Table created using DAX.
- One-to-many relationship between the Date Table and Sales table.

## Key Features

- Custom Date Table with Year, Month, Quarter, and Year-Month.
- Explicit and reusable DAX measures.
- Key performance and time intelligence measures:
  - Total Sales
  - Total Profit
  - Sales YTD
  - Sales YoY %
- Interactive slicers:
  - Year
  - Segment
  - Region
- Year-to-month drill-down on the sales trend chart.
- Conditional formatting and detailed tooltips.

## Time Intelligence

The dashboard uses a dedicated Date Table and DAX time intelligence functions to calculate YTD sales and YoY growth.

The YoY growth measure is designed to compare annual sales against the corresponding previous year.

In the refined version:

- When a single year is selected, YoY growth reflects that year's performance against the previous year.
- When multiple years or no specific year are selected, the measure displays growth for the latest year in the current selection.
- When previous-year sales are unavailable, the measure returns a blank value.

This approach avoids misleading growth comparisons across multiple years.

## Dashboard Components

- **KPI Cards:** Total Sales, Total Profit, Sales YTD, and Sales YoY %.
- **Line Chart:** Monthly sales trend with drill-down.
- **Bar and Column Charts:**
  - Sales by Segment
  - Sales by Category
  - Sales by Region
- Rich tooltips with additional KPIs for better analytical context.

## Key Performance Metrics

| Metric | Value |
|---|---:|
| Analysis Period | 2014–2017 |
| Total Sales | $2.3M |
| Total Profit | $286.4K |
| Approximate Profit Margin | 12.45% |

## Key Business Findings

- The West region leads sales performance with approximately $730K in revenue, followed by the East region at $680K.
- The South region records the lowest sales at approximately $390K.
- Technology is the highest-selling product category, generating approximately $840K.
- The Consumer segment generates approximately $1.16M in sales, contributing around 50% of total revenue.
- November and December record the highest aggregated monthly sales.
- February records the lowest aggregated monthly sales at approximately $60K.
- The business generates approximately $286.4K in total profit.

## Business Recommendations

| Key Finding | Recommended Business Action |
|---|---|
| West region leads sales performance | Evaluate successful regional sales strategies and assess their suitability for other regions. |
| South region has the lowest sales | Investigate customer demand, market coverage, and regional marketing performance. |
| Technology generates the highest sales | Evaluate inventory requirements, product availability, and promotional opportunities. |
| Consumer segment contributes approximately 50% of sales | Prioritize consumer engagement while exploring growth opportunities in Corporate and Home Office segments. |
| November and December show strong sales | Prepare inventory, staffing, and promotional campaigns ahead of peak sales periods. |
| February records the lowest sales | Test targeted promotions and customer engagement campaigns during lower-sales periods. |

## Potential Business Impact

The analysis could help business stakeholders:

- Identify regional growth opportunities.
- Improve inventory and promotional planning.
- Develop targeted customer engagement strategies.
- Allocate sales and marketing resources more effectively.
- Improve sales performance monitoring.
- Support informed management decisions through interactive reporting.

These recommendations represent potential business outcomes rather than measured improvements.

## Project Limitations

- The analysis is based on historical sales data from 2014 to 2017.
- Monthly sales figures are aggregated across the analysis period.
- Higher sales do not necessarily indicate higher profitability.
- Additional information on costs, discounts, market size, and customer demand would help validate the proposed recommendations.

## Design Principles

- Clean and professional layout.
- Limited color palette using white, blue, and light grey.
- Consistent formatting and alignment.
- Business-focused titles and labels.

## Dashboard Preview

![Sales Performance Dashboard](superstore_sales_dashboard.png)

## How to Use

1. Download the `.pbix` file from this repository.
2. Open it in Power BI Desktop.
3. Interact with the Year, Segment, and Region slicers.
4. Explore sales trends, comparisons, and KPIs.

## Key Learnings

- Creating a dedicated Date Table for time intelligence.
- Writing clean and reusable DAX measures.
- Understanding DAX filter context in time intelligence calculations.
- Building interactive management dashboards.
- Analyzing sales performance across multiple business dimensions.
- Translating analytical findings into practical business recommendations.

## Skills Demonstrated

- Power BI
- Power Query
- DAX
- Data Modeling
- Time Intelligence
- KPI Reporting
- Sales Performance Analysis
- Data Visualization
- Business Intelligence
