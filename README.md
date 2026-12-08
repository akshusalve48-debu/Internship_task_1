# Sales & Revenue Analysis Dashboard

An interactive business intelligence dashboard built with **Microsoft
Power BI** to explore sales performance, revenue trends, product
performance, city-wise sales, and hourly purchasing patterns.

## Project Objective

The objective of this project is to analyze the provided sales dataset,
create meaningful KPIs, and present the results through interactive
Power BI visualizations. The dashboard is designed to help users
identify sales trends and understand which products, cities, and time
periods contribute most to revenue.

## Tools & Technologies

-   **Microsoft Power BI Desktop** -- dashboard creation and data
    visualization
-   **Power Query** -- data cleaning and transformation
-   **DAX** -- KPI and measure calculations
-   **CSV** -- source data format

## Dataset

**File:** `sales Data.csv`

The uploaded dataset contains **185,950 rows** and 11 columns:

  Column               Description
  -------------------- --------------------------------------
  `Unnamed: 0`         Index column; remove during cleaning
  `Order ID`           Order identifier
  `Product`            Product name
  `Quantity Ordered`   Number of units ordered
  `Price Each`         Price per unit
  `Order Date`         Date and time of the order
  `Purchase Address`   Customer purchase address
  `Month`              Month number
  `Sales`              Sales amount for the row
  `City`               City associated with the purchase
  `Hour`               Hour of purchase

The dataset contains 19 distinct products and 9 distinct cities. Sales
amounts are expressed in **US dollars (USD)**.

## Data Preparation

The dataset is imported into Power BI using **Get Data → Text/CSV** and
transformed in Power Query.

Recommended preparation steps:

1.  Remove the `Unnamed: 0` index column.
2.  Set `Order ID` to Text or Whole Number consistently.
3.  Set `Product`, `Purchase Address`, and `City` to Text.
4.  Set `Quantity Ordered`, `Month`, and `Hour` to Whole Number.
5.  Set `Price Each` and `Sales` to Decimal Number or Fixed Decimal
    Number.
6.  Convert `Order Date` to Date/Time using the correct locale if
    required.
7.  Investigate the 6 blank values in `Hour`. If appropriate, derive the
    hour from `Order Date`.
8.  Check for exact duplicate rows before removing them.

**Important:** An order can contain multiple product rows. Therefore,
repeated `Order ID` values are not necessarily duplicate records. Use
`DISTINCTCOUNT` when calculating the number of orders.

## Key Performance Indicators (KPIs)

Create the following measures in Power BI. Replace `'sales Data'` with
the actual table name shown in the Fields pane if it is different.

### Total Revenue

``` dax
Total Revenue =
SUM('sales Data'[Sales])
```

### Total Units Sold

``` dax
Total Units Sold =
SUM('sales Data'[Quantity Ordered])
```

### Total Orders

``` dax
Total Orders =
DISTINCTCOUNT('sales Data'[Order ID])
```

### Average Order Value

``` dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

### Total Products

``` dax
Total Products =
DISTINCTCOUNT('sales Data'[Product])
```

### Total Cities

``` dax
Total Cities =
DISTINCTCOUNT('sales Data'[City])
```

### Average Product Price

``` dax
Average Product Price =
AVERAGE('sales Data'[Price Each])
```

## Dashboard Visualizations

The report can include the following visuals:

  -----------------------------------------------------------------------
  Visual                  Fields                  Purpose
  ----------------------- ----------------------- -----------------------
  KPI Cards               Total Revenue, Total    Show overall
                          Units Sold, Total       performance
                          Orders, Average Order   
                          Value                   

  Column Chart            Month, Total Revenue    Compare monthly revenue

  Bar Chart               Product, Total Revenue  Identify top-performing
                                                  products

  Bar Chart               City, Total Revenue     Compare sales across
                                                  cities

  Column Chart            Product, Total Units    Compare product
                          Sold                    quantities

  Line Chart              Hour, Total Revenue     Analyze sales by
                                                  purchase hour

  Table                   Product, Quantity       Show detailed sales
                          Ordered, Price Each,    records
                          Sales                   
  -----------------------------------------------------------------------

### Interactive Slicers

Add slicers for:

-   Order Date
-   Month
-   City
-   Product
-   Hour

Slicers allow users to filter the report and explore different parts of
the dataset.

## Initial Findings

The following figures are calculated from the uploaded CSV and can be
used as checks when validating the Power BI measures:

  Metric                          Value
  ------------------- -----------------
  Total Revenue         \$34,492,035.97
  Total Units Sold              209,079
  Distinct Orders               178,437
  Distinct Products                  19
  Distinct Cities                     9

Additional observations from the dataset:

-   **Highest revenue month:** December
-   **Highest revenue product:** Macbook Pro Laptop
-   **Highest revenue city:** San Francisco
-   **Highest revenue purchase hour:** 7 PM (19:00)

These are descriptive findings from the supplied data, not forecasts or
explanations of why sales occurred.

## How to Run the Project

1.  Download or copy `sales Data.csv` into your project folder.
2.  Open Power BI Desktop.
3.  Select **Home → Get Data → Text/CSV**.
4.  Choose `sales Data.csv` and select **Transform Data**.
5.  Apply the data preparation steps described above.
6.  Select **Close & Apply**.
7.  Create the DAX measures in the KPI section.
8.  Add the recommended charts, cards, and slicers.
9.  Format the report and save it as `Sales_Revenue_Analysis.pbix`.

## Suggested Repository Structure

``` text
Sales-Revenue-Analysis/
│
├── data/
│   └── sales Data.csv
│
├── dashboard/
│   └── Sales_Revenue_Analysis.pbix
│
├── images/
│   └── dashboard_screenshot.png
│
└── README.md
```

The `.pbix` file and dashboard screenshot should be added after they
have been created.

## Expected Outcome

By completing this project, the learner will gain practical experience
in:

-   Importing CSV data into Power BI
-   Cleaning and transforming data with Power Query
-   Creating KPIs and calculated measures using DAX
-   Designing charts and interactive slicers
-   Analyzing revenue, products, cities, and purchase patterns
-   Communicating business insights through a dashboard

## Future Improvements

-   Add month-over-month and year-over-year comparisons where the date
    coverage supports them.
-   Create drill-through pages for product and city analysis.
-   Add dynamic titles and KPI comparisons.
-   Improve the report with a dedicated date table and time intelligence
    measures.
-   Publish the report to Power BI Service if access is available.

## Author

**Project:** Sales & Revenue Analysis Dashboard\
**Platform:** Microsoft Power BI\
**Dataset:** `sales Data.csv`
