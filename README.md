**Excel Mastery Assignment: Sales Operations & Analytics
Overview**

This project showcases end-to-end Excel analytics skills, including data cleaning, transformation, analysis, scenario modeling, and dashboard creation using transactional sales data from a multi-regional electronics distributor.
The dataset intentionally contained data-quality issues to simulate real-world conditions.

Dataset

631 rows, 32 columns

Transaction-level sales data

**Key issues**: duplicates, missing values, invalid prices, excessive discounts, and date inconsistencies

Data Cleaning & Preparation

Duplicate Removal-Duplicates identified and removed using OrderID

Assumption: No two valid orders share the same ID

**Data Quality Fixes**

Corrected data types for dates and numeric fields

Missing values in City, Channel, and Salesperson (~1.3%) replaced with "Unknown"

Negative prices corrected using ABS()

Discounts above 30% replaced with 15% (mean discount)

Invalid RequiredDate values corrected using average lead time logic

Derived Fields

LeadTimeDays = RequiredDate − OrderDate

Calculated Columns (Excel)

GrossRevenue

CostOfGoods

GrossProfit

MarginPct

**All calculations were implemented using Excel formulas.**

Dimensions & Enrichment

Month (MMM-YYYY) and Quarter

Geography hierarchy: Region → Country → City

ProductCategory

PriceBand (Low / Medium / High) using 33rd and 66th percentiles

Analysis Summary

Cohort analysis by Country and Month using PivotTables

Salesperson productivity analysis (top & bottom performers)

Channel mix analysis by Region

Service-level proxy using 7-day delivery target

Price compliance analysis for high-discount orders

**Scenario Modeling (What-If)**

Scenario analysis was implemented using custom formulas and adjusted data columns, not Excel’s built-in What-If tools.

Inputs included:

Discount cap

Unit cost inflation

Quantity uplift

Metrics dynamically recalculate and update dashboard visuals.

**Dashboard**

Single-page interactive dashboard

Slicers for Region, Country, Channel, ProductCategory, Month, and Salesperson

KPIs: Revenue, Gross Profit, Margin %, Avg Order Value, On-Time %

Multiple charts for trends, comparisons, and top contributors

**Note:
Dynamic titles reflecting slicer selections were not implemented due to difficulty in configuring them within Excel.**

Key Insights

5+ insights derived directly from the dashboard

At least one insight per Region

Insights documented on the dashboard sheet

Tools Used

Microsoft Excel

PivotTables & PivotCharts

Excel formulas and data modeling techniques
