# Simple Data Works: Omnichannel Retail & Revenue Intelligence

An end-to-end **Business Intelligence and retail analytics solution built with Microsoft Power BI**. The project consolidates multi-year sales, product returns, customer demographics, product catalogue data, and geographic territories into an interactive decision-support dashboard.

> **Reporting period:** 2020–2022  
> **Primary tool:** Microsoft Power BI  
> **Project file:** `Simple Data Works.pbit`

## Overview

The project addresses fragmented retail data and limited performance visibility by combining separate flat-file datasets into a unified analytical model. Power Query is used for data ingestion and transformation, while a hybrid **Star/Snowflake schema** supports analysis across sales, returns, products, customers, dates, and territories.

The report includes executive KPIs, geographic performance, product and customer analysis, time-intelligence metrics, growth targets, and an interactive What-If pricing simulator.

## Key Metrics

| Metric | Reported value |
|---|---:|
| Total revenue | **$24,914,586.82** |
| Total cost | **$14,456,871.39** |
| Total profit | **$10,457,715.43** |
| Gross profit margin | **41.97%** |
| Units sold | **84,174** |
| Distinct orders | **25,164** |
| Sales line items | **56,046** |
| Return records | **1,809** |
| Units returned | **1,828** |
| Unit return rate | **2.17%** |
| Product SKUs | **293** |
| Product subcategories | **37** |
| Product categories | **4** |
| Unique customers | **18,154** |
| Custom DAX measures | **37** |

*Values are reported for the 2020–2022 dataset in the project documentation.*

## Business Problems Addressed

1. **Fragmented data:** Separate annual sales files, return logs, customer records, product catalogues, and territory data made consolidated reporting difficult.
2. **Limited performance monitoring:** Static totals did not provide rolling trends, month-over-month comparisons, or automated growth-target tracking.
3. **Pricing uncertainty:** Stakeholders needed a way to simulate price increases and discounts and assess their effect on revenue and profit before changing prices.

## Features

- **Unified sales model:** Appends the 2020, 2021, and 2022 sales extracts into one `Sales Data` fact table.
- **Power Query ETL:** Applies data-type enforcement, text cleanup, null handling, append operations, and derived analytical attributes.
- **Star/Snowflake data model:** Connects sales and returns to shared product, customer, territory, and calendar dimensions.
- **Executive KPIs:** Revenue, profit, orders, units sold, customers, and return-rate measures.
- **Time intelligence:** Year-to-date revenue, previous-month comparisons, 10-day rolling revenue, and 90-day rolling profit.
- **Growth targets:** Dynamic monthly revenue, order, and profit targets set at 10% above the previous month's actual performance, with variance-gap measures.
- **What-If pricing:** A disconnected `Price Adjustment(%)` parameter supports price-increase and discount scenarios. The report calculates adjusted price, revenue, and profit while holding product costs constant.
- **Interactive reporting:** Cross-page slicers, custom navigation, category tooltips, geographic views, and dynamic metric selectors.
- **Defensive calculations:** Uses DAX `DIVIDE()` and `SELECTEDVALUE()` patterns to handle zero denominators and default parameter selections.

## Data Sources and Model

The documented source model includes:

### Fact tables

- `Fact_Sales_2020` — 2,630 rows
- `Fact_Sales_2021` — 23,935 rows
- `Fact_Sales_2022` — 29,481 rows
- `Returns Data` — 1,809 rows

The three annual sales extracts are appended in Power Query into the consolidated `Sales Data` table.

### Dimension tables

- `Product Lookup`
- `Product Subcategories Lookup`
- `Product Categories Lookup`
- `Customer Lookup`
- `Territory Lookup`
- `Calendar Lookup`

The product catalogue uses a three-level hierarchy: product → subcategory → category. The calendar dimension contains 912 dates for the documented reporting period.

## Dashboard Pages

The report documentation describes these report views:

| Page | Purpose |
|---|---|
| Executive Summary (`exec dashboard`) | High-level KPIs, monthly trends, targets, and category performance |
| MAP | Geographic sales and return performance by territory |
| Product Details | Product and subcategory analysis, returns, and What-If pricing |
| Customer Details | Customer demographics, spending, orders, and revenue per customer |
| Category Tooltip | Context-sensitive category and product diagnostics |
| Page 1 / Page 2 | Development and validation canvases described in the project documentation |

## Technology Stack

- **Microsoft Power BI** — semantic model, report visuals, and interactive dashboard
- **Power Query (M)** — data ingestion, cleaning, transformation, and consolidation
- **DAX** — measures, time intelligence, target calculations, and scenario modelling
- **CSV flat files** — documented source-data format
- **Power BI theme JSON** — custom visual styling (`CY24SU02.json`)

## Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- The Power BI template file: `Simple Data Works.pbit`
- The source CSV files referenced by the Power Query queries

### Open the report

1. Clone or download this repository.
2. Open `Simple Data Works.pbit` in Power BI Desktop.
3. If prompted, provide the locations of the required source CSV files.
4. Check the Power Query source paths and update them for your local environment if necessary.
5. Select **Refresh** to load the data.
6. Explore the report pages and use the available slicers, metric selectors, and pricing parameter.

> **Note:** The project documentation describes the template and source-data structure, but this README does not assume that the `.pbit`, CSV files, or theme JSON are included in the repository. Add the required files before expecting the report to refresh successfully.

## Example DAX Measures

The project documentation describes measures including:

```dax
Total orders =
DISTINCTCOUNT('Sales Data'[OrderNumber])
```

```dax
Quantity Sold =
SUM('Sales Data'[OrderQuantity])
```

```dax
Total Revenue =
SUMX(
    'Sales Data',
    'Sales Data'[OrderQuantity] * 'Sales Data'[Retail Price]
)
```

```dax
Total Cost =
SUMX(
    'Sales Data',
    'Sales Data'[OrderQuantity] *
    RELATED('Product Lookup'[ProductCost])
)
```

```dax
Total Profit =
[Total Revenue] - [Total Cost]
```

```dax
Return Rate =
DIVIDE(
    [Quantity Returned],
    [Quantity Sold],
    "No Sales"
)
```

## Key Business Insights

- **Revenue concentration:** Bikes account for approximately **94.89% of total revenue**, despite representing about **16.55% of units sold**.
- **Accessory volume:** Accessories account for approximately **68.68% of units sold**, while contributing about **3.64% of revenue**.
- **Return-rate focus:** The overall unit return rate is **2.17%**. Bikes have a reported unit return rate of **3.08%**, making them an important quality-improvement focus.
- **Sales growth:** Sales line items increased from 2,630 in 2020 to 29,481 in 2022.

## Data Validation

The documented validation work includes:

- Checking product, customer, territory, and calendar key relationships.
- Reconciling calculated-column revenue against the dynamic `SUMX` revenue measure.
- Verifying reported revenue, cost, and profit totals.
- Using defensive DAX patterns for ratios and What-If parameter defaults.

## Limitations and Future Improvements

The project documentation identifies the following next steps:

1. **Model cleanup:** Remove redundant staging and experimental tables, disable load for staging queries, standardise measure names, and remove unused development pages.
2. **Row-Level Security:** Add territory-based RLS so users only see the regions they are authorised to access.
3. **Cloud data integration:** Move source files from local paths to a cloud warehouse or managed SharePoint/OneLake location.
4. **Incremental refresh:** Configure `RangeStart` and `RangeEnd` for the consolidated sales table to reduce refresh time as data grows.

## Repository Structure

A suggested repository layout:

```text
simple-data-works/
├── README.md
├── Simple Data Works.pbit
├── data/
│   ├── Fact_Sales_2020.csv
│   ├── Fact_Sales_2021.csv
│   ├── Fact_Sales_2022.csv
│   ├── Returns Data.csv
│   └── lookup-files/
├── theme/
│   └── CY24SU02.json
└── screenshots/
    ├── executive-dashboard.png
    ├── geographic-map.png
    ├── product-details.png
    └── customer-details.png
```

This is a suggested structure; filenames and assets should be adjusted to match the files actually committed to the repository.

## Author

**Durjay Barman**

---

*Project documentation source: “Simple Data Works: Omnichannel Retail & Revenue Intelligence” (37-page PDF).*
