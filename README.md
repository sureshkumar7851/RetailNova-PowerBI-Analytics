# RetailNova \| Retail Inventory & Sales Analytics

An end-to-end Power BI analytics project designed to evaluate retail sales, profitability, inventory availability, product performance, returns and sales target achievement.

## Project Overview

The project covers 20 stores, 500 products and 5,000 customer records, with a reporting period from January 2024 to October 2026. It uses Power Query, relational data modeling, DAX and interactive Power BI dashboards. No SQL was used.

## Business Objectives

-   Monitor sales, gross profit and customer activity.
-   Identify top-performing products, brands and regions.
-   Identify low-stock, out-of-stock and slow-moving inventory.
-   Evaluate monthly sales growth and year-over-year performance.
-   Analyze product returns and store-level target achievement.

## Tools & Technical Skills

  ---------------------------------------------------------------------------------------------------
  Tool / Skill                        Application
  ----------------------------------- ---------------------------------------------------------------
  Power BI Desktop                    Interactive dashboard development

  Power Query (M)                     Data cleaning, transformation and quality checks

  DAX                                 KPI measures, ranking and time intelligence

  Data Modeling                       Fact and dimension tables, relationships and date table

  Data Visualization                  KPI cards, charts, tables, slicers and conditional formatting

  CSV                                 Source datasets
  ---------------------------------------------------------------------------------------------------

## Key Performance Indicators

  KPI                                   Result
  ----------------------------- --------------
  Total Sales                         ₹315.17M
  Total Orders                             25K
  Units Sold                               77K
  Gross Profit                         ₹86.64M
  Gross Profit Margin                   27.49%
  Total Customers                 5K (rounded)
  Average Order Value                  ₹12.61K
  Total Return Amount                  ₹10.86M
  Return Value Rate                      3.45%
  Return Transactions                    2,100
  Sales Target                        ₹327.91M
  Target Achievement                    96.12%
  Target Variance                     -₹12.73M
  Latest Inventory Value              ₹841.26M
  Stock on Hand                        282,691
  Low-Stock Store-Products               3,138
  Out-of-Stock Store-Products              637
  Slow-Moving Store-Products             4,727

## Dashboard Previews

### 1. Executive Overview

Monitors overall business performance, sales trends, regional sales, category performance and sales channels.

![Executive Overview](05_Screenshots/01_Executive_Overview.png)

### 2. Product Analysis

Analyzes brand sales, top 10 products, product ranking and category profitability.

![Product Analysis](05_Screenshots/02_Product_Analysis.png)

### 3. Inventory Analysis

Tracks latest inventory value, stock availability and store-level inventory risks.

![Inventory Analysis](05_Screenshots/03_Inventory_Analysis.png)

### 4. Sales & Time Analysis

Evaluates monthly and quarterly performance, YoY growth, MoM growth and YTD sales.

![Sales and Time Analysis](05_Screenshots/04_Sales_Time_Analysis.png)

### 5. Returns & Targets Analysis

Evaluates return reasons, return status, sales target variance and store-level target performance.

![Returns and Targets Analysis](05_Screenshots/05_Returns_Targets_Analysis.png)

## Dataset & Data Model

The model contains ten tables: Customers, Date, InventorySnapshots, Products, Purchases, Sales, SalesReturns, SalesTargets, Stores and Suppliers.

The main datasets include 50,000 sales lines, 120,000 inventory snapshots, 12,000 purchase lines and 2,100 return records. The model uses one-to-many relationships and a shared date dimension. The direct Purchases--Suppliers relationship is inactive to avoid ambiguous filter paths.

![Data Model](05_Screenshots/06_Data_Model.png)

## Data Cleaning & Validation

-   Assigned appropriate data types and checked key uniqueness.
-   Validated foreign keys and checked unmatched records.
-   Reviewed missing values, quantities, prices and dates.
-   Preserved legitimate missing delivery dates for in-transit purchases.
-   Tested KPI results, slicers and visual interactions.

## DAX Examples

``` dax
Total Sales = SUM(Sales[GrossSalesINR])

Target Achievement % = DIVIDE([Total Sales], [Total Sales Target], 0)

Target Variance = [Total Sales] - [Total Sales Target]

Return Value Rate % = DIVIDE([Total Return Amount], [Total Sales], 0)
```

Additional measures include product ranking, previous-year sales, MoM growth, YTD sales and latest-snapshot inventory metrics.

## Business Insights & Recommendations

  -------------------------------------------------------------------------------------------------------------
  Insight                                             Recommendation
  --------------------------------------------------- ---------------------------------------------------------
  West is the leading sales region.                   Maintain availability of high-demand products.

  Electronics leads sales and gross profit.           Prioritize profitable products and review return rates.

  Sales achieved 96.12% of target.                    Investigate store-level performance gaps.

  637 store-product combinations are out of stock.    Improve replenishment planning.

  4,727 store-product combinations are slow-moving.   Evaluate stock transfers and targeted promotions.

  Return value rate is 3.45%.                         Investigate damage, quality and other return reasons.
  -------------------------------------------------------------------------------------------------------------

## Repository Structure

``` text
RetailNova_PowerBI_project/
├── 01_Raw_Data/          # Source datasets
├── 03_PowerBI/           # Power BI project (.pbix)
├── 04_Documentation/     # Project report
├── 05_Screenshots/       # Five dashboard images and data model
└── README.md
```

## Project Files

-   [Power BI project folder](03_PowerBI/)
-   [Project documentation](04_Documentation/)
-   [Source datasets](01_Raw_Data/)
-   [Dashboard screenshots](05_Screenshots/)

## How to Use

1.  Download or clone this repository.
2.  Open the PBIX file in Power BI Desktop.
3.  Explore the five report pages using slicers and visual interactions.
4.  To refresh the report, update the source file paths in Power Query if necessary.

## Limitations

-   Gross profit is calculated before discounts, returns and operating expenses.
-   Return measures include all return statuses; year filtering follows the original sales order date.
-   Inventory KPIs use the latest snapshot rather than historical inventory totals.
-   Sales targets are defined at store-month level.
-   The 2026 reporting period ends in October; comparisons should use equivalent periods.
-   KPI values are rounded where indicated and were reviewed against project screenshots; the embedded model has not been independently executed for this README.

## Author

**Suresh Choudhary** --- Aspiring Data Analyst \| Power BI \| Python \| SQL \| Excel
