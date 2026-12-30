# Power BI Sales Analysis Dashboard

**5 Report Pages | 18 DAX Measures | 6 CSV Sources | Currency in INR**

## Project Overview

A five-page interactive Power BI dashboard developed to analyze sales performance, profitability, customer purchasing behavior, regional performance and financial metrics.

The project uses Power Query for data preparation, a star schema for data modeling and DAX measures for business calculations and year-over-year comparisons.

## Project Objectives

- Analyze sales performance and profitability.
- Compare revenue across regions and sales channels.
- Evaluate customer purchasing behavior.
- Measure repeat customer rates and average order value.
- Examine the impact of discounts and cost of goods sold (COGS) on gross profit.
- Track year-over-year sales and profit growth.

## Tools & Technologies

| Technology | Purpose |
|------------|---------|
| Microsoft Power BI Desktop | Dashboard development and reporting |
| Power Query | Data preparation and transformation |
| DAX | Business calculations and performance metrics |
| CSV | Data storage and importing |
| Data Modeling | Table relationships and star schema |
| Data Visualization | Interactive reports and business analysis |

## Dataset Information

The project uses six CSV files organized into one fact table and five dimension tables.

| Table | Description |
|-------|-------------|
| FactSales | Sales transactions, quantities, discounts, costs and profits |
| DimCustomer | Customer details, age groups and customer segments |
| DimProduct | Product categories, subcategories and brands |
| DimGeography | Cities, states, regions and countries |
| DimChannel | Sales channels and channel types |
| DimDate | Calendar dates, months, quarters and years |

An additional calculated table, Financial Stages, is used to organize the financial waterfall chart.

## Project Workflow

1. Importing CSV datasets into Power BI.
2. Promoting column headers using Power Query.
3. Assigning appropriate data types.
4. Creating relationships between tables.
5. Implementing a star schema.
6. Developing DAX measures.
7. Creating interactive visualizations.
8. Implementing slicers and filters.
9. Designing five analytical report pages.

## Data Modeling

The project follows a star schema with FactSales as the central fact table.

| Fact Table Column | Dimension Table Column |
|-------------------|------------------------|
| FactSales[CustomerID] | DimCustomer[CustomerID] |
| FactSales[ProductID] | DimProduct[ProductID] |
| FactSales[GeographyID] | DimGeography[GeographyID] |
| FactSales[ChannelID] | DimChannel[ChannelID] |
| FactSales[OrderDate] | DimDate[Date] |

## Dashboard Pages

### 1. Sales & Profit Overview

- Total Net Sales
- Total Gross Profit
- Gross Profit Margin
- Total Orders
- Monthly Sales Trends
- Category-wise Sales Performance
- Year-over-Year Sales Growth
- Year-over-Year Gross Profit Growth

### 2. Regional Analysis

- Regional Sales Performance
- State-wise Sales and Gross Profit
- Regional Profit Margins
- Product Category Performance by Region
- Regional Discount Analysis
- Regional Order Analysis

### 3. Channel Analysis

- Channel-wise Sales Distribution
- Annual Sales by Channel
- Regional Sales Channel Contribution
- Channel-wise Order Analysis
- Sales and Gross Profit Comparisons

### 4. Customer Analysis

- Active Customers
- Repeat Customers
- Repeat Customer Rate
- Average Order Value
- Average Orders per Customer
- Customer Segment Performance
- Age Group Analysis

### 5. Financial Analysis

- Total Gross Sales
- Total Discounts
- Cost of Goods Sold (COGS)
- Discount Rate
- Category-wise Financial Performance
- Gross Sales to Gross Profit Waterfall
- Discount and Profitability Analysis

## Key Performance Indicators

| KPI | Description |
|-----|-------------|
| Total Net Sales | Revenue after discounts |
| Total Gross Sales | Sales before discounts |
| Total Gross Profit | Revenue remaining after cost of goods sold |
| Gross Profit Margin | Gross profit as a percentage of net sales |
| Total Orders | Number of distinct orders |
| Active Customers | Customers with recorded purchases |
| Repeat Customers | Customers with more than one distinct order |
| Repeat Customer Rate | Percentage of active customers making repeat purchases |
| Average Order Value | Average net sales per order |
| Average Orders per Customer | Average number of orders per active customer |
| Discount Rate | Discounts as a percentage of gross sales |
| Total COGS | Total cost of goods sold |
| YoY Sales Growth | Annual percentage change in net sales |
| YoY Gross Profit Growth | Annual percentage change in gross profit |

## Key DAX Measures

### Total Net Sales

```dax
Total Net Sales =
SUM('FactSales'[NetSalesINR])
```

### Total Gross Profit

```dax
Total Gross Profit =
SUM('FactSales'[GrossProfitINR])
```

### Gross Profit Margin

```dax
Gross Profit Margin % =
DIVIDE([Total Gross Profit], [Total Net Sales], 0)
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT('FactSales'[OrderID])
```

### Active Customers

```dax
Active Customers =
DISTINCTCOUNT('FactSales'[CustomerID])
```

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Net Sales], [Total Orders], 0)
```

### Average Orders per Customer

```dax
Average Orders per Customer =
DIVIDE([Total Orders], [Active Customers], 0)
```

### Repeat Customers

```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES('FactSales'[CustomerID]),
        CALCULATE(
            DISTINCTCOUNT('FactSales'[OrderID])
        ) > 1
    )
)
```

### Repeat Customer Rate

```dax
Repeat Customer Rate % =
DIVIDE([Repeat Customers], [Active Customers], 0)
```

### Total Discounts

```dax
Total Discounts =
SUM('FactSales'[DiscountAmountINR])
```

### Total Gross Sales

```dax
Total Gross Sales =
SUM('FactSales'[GrossSalesINR])
```

### Total COGS

```dax
Total COGS =
SUM('FactSales'[COGS_INR])
```

### Discount Rate

```dax
Discount Rate % =
DIVIDE([Total Discounts], [Total Gross Sales], 0)
```

### Previous Year Sales

```dax
Previous Year Sales =
CALCULATE(
    [Total Net Sales],
    SAMEPERIODLASTYEAR('DimDate'[Date])
)
```

### Year-over-Year Sales Growth

```dax
YoY Sales Growth % =
DIVIDE(
    [Total Net Sales] - [Previous Year Sales],
    [Previous Year Sales]
)
```

### Previous Year Gross Profit

```dax
Previous Year Gross Profit =
CALCULATE(
    [Total Gross Profit],
    SAMEPERIODLASTYEAR('DimDate'[Date])
)
```

### Year-over-Year Gross Profit Growth

```dax
YoY Gross Profit Growth % =
DIVIDE(
    [Total Gross Profit] - [Previous Year Gross Profit],
    [Previous Year Gross Profit]
)
```

### Financial Waterfall Value

```dax
Financial Waterfall Value =
SWITCH(
    SELECTEDVALUE('Financial Stages'[Stage]),
    "Gross Sales", [Total Gross Sales],
    "Discounts", -[Total Discounts],
    "COGS", -[Total COGS]
)
```

## Data Visualization

The dashboard incorporates the following visualizations:

- KPI Cards
- Clustered Bar Charts
- Clustered Column Charts
- Line Charts
- Area Charts
- Donut Charts
- Pie Charts
- Treemaps
- Waterfall Charts
- Scatter Charts
- Funnel Charts
- Matrix Tables
- Combination Charts
- Interactive Slicers

## Business Analysis

The dashboard supports analysis of the following business questions:

- Which regions generate the highest sales and gross profit?
- Which product categories have the strongest profit margins?
- How do discounts affect overall profitability?
- Which sales channels contribute the most revenue?
- How frequently do customers make repeat purchases?
- How does sales performance change year over year?
- Which customer segments generate the highest average order value?

## How to Use

1. Download the Power BI report (.pbix) from this repository.
2. Open the file using Microsoft Power BI Desktop.
3. Navigate through the five report pages.
4. Use the available slicers to filter the report.
5. Explore sales, customer and financial performance.

Refreshing the underlying data requires access to the original CSV files.

## Skills Demonstrated

- Business Intelligence
- Data Analysis
- Data Cleaning and Transformation
- Power Query
- DAX
- Data Modeling
- Star Schema Design
- Time Intelligence
- KPI Development
- Financial Analysis
- Customer Analytics
- Interactive Dashboard Development
- Data Visualization
- Data Storytelling

## Limitations

- The dashboard depends on the availability of the source datasets for data refresh.
- Repeat customer calculations depend on the selected filters and reporting period.
- Year-over-year growth calculations require corresponding historical data.
- The current implementation uses imported CSV datasets.

## Future Improvements

- Integrate SQL-based data sources.
- Implement scheduled data refresh.
- Introduce sales forecasting.
- Add drill-through report pages.
- Implement row-level security.
- Expand customer retention analysis.
- Develop a mobile-optimized dashboard layout.

## Author

**Rohan Dube**

[GitHub Profile](https://github.com/Knocller)

---

Developed as part of my Data Science, Data Analytics and Business Intelligence portfolio.

[GitHub Profile](https://github.com/Knocller)

---

Developed as part of my Data Analytics and Business Intelligence portfolio.
