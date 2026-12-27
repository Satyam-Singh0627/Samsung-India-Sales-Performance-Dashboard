# Samsung India Sales Performance Dashboard 2025

An interactive sales analytics dashboard developed using Microsoft Power BI to analyze Samsung India's 2025 sales data and understand sales performance across products, regions, states, and payment methods.

## Dashboard Preview

![Samsung India Sales Dashboard](dashboard-overview.png)

**[View Dashboard Screenshot (PNG)](dashboard-overview.png)**

## Project Overview

This project focuses on transforming raw, unformatted sales data into an interactive Power BI dashboard through data cleaning, data transformation, data analysis, and visualization.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Excel

## Dataset

The project contains three datasets:

- **Sales_Raw:** Sales transaction records.
- **Product_Master:** Product information, segments, prices, and launch years.
- **India_State_Map:** State and regional mapping information.

Original sales dataset: 912 records.

## Data Cleaning & Transformation

Performed the following operations:

- Handled missing values in text, numeric, and date columns.
- Identified and handled date conversion errors.
- Removed currency symbols and unnecessary commas from price values.
- Converted inconsistent quantity values into numeric format.
- Combined customer first and last names into a single column.
- Standardized text values and product names.
- Checked duplicate Order IDs.
- Extracted year values from product launch information.
- Corrected column data types.
- Removed unnecessary columns.
- Cleaned and prepared tables for analysis.

## Data Analysis & Calculations

Created calculated measures to analyze:

- Gross Sales
- Discount Amount
- Net Sales
- Total Orders
- Units Sold

## Dashboard KPIs

- Total Sales
- Gross Sales
- Discount Amount
- Total Orders

## Visualizations

The dashboard includes the following charts and visuals:

1. **Monthly Sales Trend:** Monthly net sales performance throughout 2025.
2. **Orders by Payment Method:** Distribution of orders across payment methods.
3. **Net Sales by State:** Geographical distribution of sales across Indian states.
4. **Units Sold by Region:** Comparison of quantities sold across regions.
5. **Orders by Product Segment:** Distribution of orders across different product segments.
6. **Month Slicer:** Interactive filtering of dashboard data.

## Interactive Features

- Month-based filtering using slicers.
- Interactive charts and cross-filtering.
- State-wise geographical sales visualization.
- KPI cards for quick performance tracking.
- Multiple sales analysis views in one dashboard.

## Project Files

| File | Description |
|---|---|
| `Samsung_India_Sales_Dashboard.pbix` | Power BI dashboard |
| `dashboard-overview.png` | Dashboard screenshot |
| `Samsung_India_Sales_2025_RAW_UNFORMATTED.xlsx` | Original dataset |

## How to Use

1. Download the Power BI `.pbix` file.
2. Open it using Microsoft Power BI Desktop.
3. Explore the dashboard and interact with the available slicers and visuals.

---

**Project:** Samsung India Sales Performance Dashboard 2025

**Category:** Data Analytics & Business Intelligence