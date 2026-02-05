# Sales Performance Dashboard (Power BI)

## Project Overview
This project is an end-to-end **Sales Performance Dashboard** built using **Power BI**, designed for management-level decision making. The dashboard provides a clear view of sales trends, profitability, customer segments, and regional performance with interactive filters and time intelligence.

The project demonstrates the complete Power BI workflow: **data preparation, data modeling, DAX measures, time intelligence, and dashboard design**.

## Business Objectives
- Monitor overall **sales and profit performance**
- Analyze **monthly sales trends** over multiple years
- Compare performance across **customer segments, regions, and product categories**
- Track **Year-to-Date (YTD)** performance and **Year-over-Year (YoY)** growth

## Tools & Technologies
- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Power Query** for data cleaning

## Data Model
- Single fact table (Sales data)
- Dedicated **Date Table** created using DAX
- One-to-many relationship between Date Table and Sales table

## Key Features
- Custom Date Table (Year, Month, Quarter, Year-Month)
- Explicit DAX measures (no implicit aggregations)
- Time intelligence measures:
  - Total Sales
  - Total Profit
  - Sales YTD
  - Sales YoY %
- Interactive slicers:
  - Year
  - Segment
  - Region
- Drill-down enabled on sales trend (Year → Month)

## Dashboard Components
- **KPI Cards**: Total Sales, Total Profit, Sales YTD, Sales YoY %
- **Line Chart**: Monthly Sales Trend with drill-down
- **Bar / Column Charts**:
  - Sales by Segment
  - Sales by Category
  - Sales by Region
- Rich tooltips with additional KPIs for better context

## Design Principles
- Clean and professional layout
- Limited color palette (White, Blue, Light Grey)
- Consistent formatting and alignment
- Business-focused titles and labels

## How to Use
1. Download the `.pbix` file
2. Open it in **Power BI Desktop**
3. Interact with slicers (Year, Segment, Region)
4. Explore trends, comparisons, and KPIs

## Key Learnings
- Importance of a proper Date Table for time intelligence
- Writing clean, reusable DAX measures
- Designing dashboards for business users

## Author
**Muhammad Husnain**  
Data Analyst | Power BI Developer

## Feedback
If you find this project useful, feel free to star the repository or share feedback.

