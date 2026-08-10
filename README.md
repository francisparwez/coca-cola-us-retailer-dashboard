# Coca Cola US Retailer Dashboard (Microsoft Excel)

An interactive Microsoft Excel dashboard built using Pivot Tables, Pivot Charts, Slicers, and Dashboard Design techniques to analyze Coca-Cola retailer sales across the United States.

This project demonstrates how Excel can be used to transform raw transactional sales data into an interactive business intelligence dashboard.

---

## Dashboard Preview (So Far)

![Dashboard](dashboard-preview.png)

## Project Overview

The dashboard provides insights into:

- Total Sales
- Units Sold
- Average Selling Price
- Operating Profit
- Sales by Beverage Brand
- Sales by Retailer
- Quarterly Sales Trends
- Operating Profit Margin
- Regional Performance

Users can filter the dashboard dynamically using slicers.

---

## Key Performance Indicators (KPIs)

The dashboard summarizes the following business metrics:

- Total Sales
- Total Units Sold
- Average Price per Unit
- Total Operating Profit

---

## Business Questions

This dashboard is designed to answer questions such as:

- Which beverage brand generates the highest sales?
- Which retailer contributes the most revenue?
- Which region has the highest operating profit?
- How do sales change over time?
- Which products have the highest operating margins?
- How do sales differ between states and cities?

---

## Project Objectives

- Transform raw transactional data into a clean reporting dataset.
- Build interactive Pivot Tables and Pivot Charts.
- Design an executive dashboard for business users.
- Enable interactive filtering using Excel Slicers.
- Present sales and profitability insights in a clear visual format.

---

## Dataset

The dataset contains retailer transaction data including:

- Retailer
- Invoice Number
- Invoice Date
- Region
- State
- City
- Beverage Brand
- Price per Unit
- Units Sold
- Total Sales
- Operating Profit
- Operating Margin

---

## Tools Used

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- Conditional Formatting
- Excel Tables
- Dashboard Design
- Basic Excel Formulas

---

## Dashboard Features

- Interactive Region Filter
- Year Filter
- KPI Cards
- Dynamic Pivot Tables
- Pivot Charts
- Sales Trend Analysis
- Retailer Comparison
- Beverage Brand Comparison

---

## Skills Demonstrated

- Data Cleaning
- Data Preparation
- Dashboard Design
- Business Reporting
- Pivot Tables
- Pivot Charts
- Slicer Configuration
- KPI Reporting
- Conditional Formatting
- Data Visualization

---

## Folder Structure

```
📁 Coca-Cola-Sales-Dashboard
│
├── coca-cola-us-retailer.xlsx
├── dashboard-preview.png
└── README.md
```

---

## Development Progress

### Stage 1 — Dataset Import
- Imported the raw Coca-Cola retailer dataset into Excel.
- Converted the data into an Excel Table for easier analysis.

---

### Stage 2 — Dashboard Layout

- Created a dedicated **Dashboard** worksheet.
- Removed worksheet gridlines for a cleaner presentation.
- Designed the dashboard canvas using shapes.
- Added a left navigation panel for interactive slicers.
- Designed the dashboard header with the project title and subtitle.
- Added KPI card placeholders for key business metrics.
- Created report sections for:
  - Sales by Beverage Brand
  - Sales by Retailer
  - Sales & Operating Margin by Quarter
- Added Coca-Cola and USA branding elements.
- Applied a consistent dashboard colour palette throughout the report.

---

### Stage 3 — Data Analysis (Part 1)

- Created a dedicated **Analyse** worksheet for Pivot Tables.
- Verified the dataset was already formatted as an Excel Table.
- Built Pivot Tables to calculate dashboard KPI metrics:
  - Total Sales
  - Units Sold
  - Average Price per Unit
  - Operating Profit
- Created a Pivot Table to analyse **Sales by Beverage Brand**.
- Created a Pivot Table to analyse **Sales by Retailer**.
- Created a Pivot Table for **Quarterly Sales and Operating Margin** analysis.
- Changed **Price per Unit** from **Sum** to **Average**.
- Changed **Operating Margin** from **Sum** to **Average**.
- Configured the quarterly Pivot Table using **Tabular Form**.
- Removed Pivot Table subtotals to improve dashboard readability.

---

### Stage 4 — Data Analysis (Part 2)

- Prepared a separate chart data range by referencing the quarterly Pivot Table.
- Created a clean dataset for the quarterly sales and operating margin chart.
- Removed unnecessary zero values from the copied data.
- Separated the reporting layer from the Pivot Table structure to simplify chart creation.
- Completed the data preparation phase for dashboard visualisations.

---

### Stage 5 — Dashboard Visuals (Part 1)

- Connected the **Sales by Beverage Brand** table to the Pivot Table data using worksheet references.
- Connected the **Sales by Retailer** table to the Pivot Table data using worksheet references.
- Calculated year-over-year sales variance using worksheet formulas.
- Renamed **Grand Total** to **Total** for improved presentation.
- Applied number formatting with thousand separators and zero decimal places.
- Highlighted total rows using custom colours, borders and bold formatting.
- Applied conditional formatting with green data bars to visually compare sales variance across brands and retailers.
- Created four KPI cards for:
  - Total Sales
  - Units Sold
  - Average Price per Unit
  - Total Operating Profit
- Added text boxes inside the KPI card shapes.
- Linked each KPI textbox directly to the corresponding values in the **Analyse** worksheet.
- Removed textbox fill colours and outlines to integrate the KPI values into the dashboard card design.
- Applied consistent typography, alignment, sizing and formatting across the KPI cards.
- Continued separating dashboard presentation from the underlying analytical layer.

---

### Stage 5 — Dashboard Visuals (Part 2)

- Created the quarterly chart source using the prepared data range from the **Analyse** worksheet.
- Selected the quarterly sales and operating margin data for chart creation.
- Inserted a **Clustered Column** chart to visualise quarterly sales.
- Converted the chart into a **Combo Chart** by adding the operating margin as a line series.
- Placed Operating Profit Margin on a **Secondary Axis** because it uses a different scale from sales.
- Renamed the chart series:
  - Sales
  - Operating Profit Margin
- Removed the default chart title because the dashboard already contains a dedicated section header.
- Moved the completed chart from the **Analyse** worksheet to the **Dashboard** worksheet.
- Formatted the sales axis using number formatting with thousand separators and zero decimal places.
- Applied the dashboard dark blue colour `#032662` to the sales columns.
- Formatted the Operating Profit Margin line using red `#C00000`.
- Added white circular markers to the Operating Profit Margin line for improved visibility.
- Applied a red 1pt border to the line markers.
- Removed the chart background fill and border to integrate the visual with the dashboard design.

---

### Stage 6 — Interactive Dashboard

- Created a **Region** slicer from the Pivot Table analysis.
- Moved the Region slicer to the **Dashboard** worksheet.
- Connected the Region slicer to the relevant Pivot Tables using **Filter Connections**.
- Created a **Years (Invoice Date)** slicer for year-based filtering.
- Configured the Year slicer to display only available years with data.
- Moved the Year slicer to the **Dashboard** worksheet.
- Connected the Year slicer to the KPI Pivot Table.
- Positioned both slicers within the dashboard navigation panel.
- Added a **Last Update Jan 2024** label to the dashboard.
- Completed the interactive filtering functionality of the dashboard.

---

## Project Status

### ✅ Step 1 — Dashboard Structure

- Dashboard layout
- Branding
- Report sections
- KPI placeholders

### ✅ Step 2 — Data Analysis

- ✅ Data Validation
- ✅ KPI Pivot Table
- ✅ Beverage Brand Pivot Table
- ✅ Retailer Pivot Table
- ✅ Quarterly Pivot Table
- ✅ Chart Source Preparation

### ✅ Step 3 — Dashboard Visuals (In Progress)

- ✅ KPI Cards
- ✅ Beverage Sales Table
- ✅ Retailer Sales Table
- ✅ Quarterly Sales & Operating Margin Chart

### ✅ Step 4 — Interactive Dashboard (In Progress)

- ✅ Region Slicer
- ✅ Year Slicer
- ✅ Dynamic Filtering
- ✅ Final Formatting

## Key Insights

- Coca-Cola generated the highest total sales across both years.
- Sales increased significantly from 2022 to 2023 for all beverage brands.
- West Soda recorded the highest retailer sales.
- Operating margin remained relatively stable while quarterly sales increased in 2023.