# Sales Data Analysis -- Practical Exam

## Exam Overview

You are given a sales dataset named `sales(1).csv` containing **30 sales
records** and the following 9 columns:

  Column           Description
  ---------------- -----------------------------------------------------
  `order_id`       Unique order identifier
  `date`           Order date
  `city`           City where the order was made
  `category`       Product category
  `product`        Product name
  `quantity`       Number of units sold
  `unit_price`     Selling price per unit
  `unit_cost`      Cost per unit
  `discount_pct`   Discount percentage (for example, `0.10` means 10%)

## General Instructions

-   Use the provided CSV file as the original source.
-   **Do not clean, modify, delete, or replace any rows or values.**
-   Do not remove unusual values or records, even if they look different
    from the others.
-   Perform the analysis using Python and Pandas.
-   Use Matplotlib for charts where requested.
-   Write clear titles and labels for all outputs.
-   Submit your work in a GitHub repository.

------------------------------------------------------------------------

## Task 1 -- Sales and Profit Calculations

**Objective:** Calculate sales revenue, total cost, and profit for each
order.

### Requirements

1.  Load the CSV file into a Pandas DataFrame.
2.  Display:
    -   The first 5 rows.
    -   The number of rows and columns.
    -   The column names and data types.
3.  Create the following calculated columns without changing the
    original columns:
    -   `gross_sales` = `quantity * unit_price`
    -   `discount_amount` = `gross_sales * discount_pct`
    -   `net_sales` = `gross_sales - discount_amount`
    -   `total_cost` = `quantity * unit_cost`
    -   `profit` = `net_sales - total_cost`
4.  Calculate and display:
    -   Total gross sales.
    -   Total discount amount.
    -   Total net sales.
    -   Total cost.
    -   Total profit.
5.  Identify the order with the highest profit and display its details.

**Expected output:** A table containing the calculated columns and a
summary of the overall sales and profit.

------------------------------------------------------------------------

## Task 2 -- Business Performance Analysis

**Objective:** Compare sales performance across cities, categories, and
products.

### Requirements

1.  Group the data by `city` and calculate:
    -   Total quantity sold.
    -   Total net sales.
    -   Total profit.
2.  Group the data by `category` and calculate:
    -   Total quantity sold.
    -   Total net sales.
    -   Total profit.
3.  Group the data by `product` and calculate:
    -   Total quantity sold.
    -   Total net sales.
    -   Total profit.
4.  Answer the following questions using your results:
    -   Which city generated the highest net sales?
    -   Which category generated the highest profit?
    -   Which product had the highest quantity sold?
    -   Which city generated the lowest profit?

**Expected output:** Three summary tables (city, category, and product)
followed by answers supported by the calculated results.

------------------------------------------------------------------------

## Task 3 -- Time-Based Analysis and Data Visualization

**Objective:** Explore sales over time and communicate findings
visually.

### Requirements

1.  Convert the `date` column to a Pandas datetime type for analysis. Do
    not alter the source CSV file.
2.  Extract the month from `date`.
3.  Group the data by month and calculate:
    -   Total net sales.
    -   Total profit.
    -   Total quantity sold.
4.  Create at least **3 charts**:
    -   A line chart showing monthly net sales.
    -   A bar chart comparing net sales by city.
    -   A bar chart comparing profit by category.
5.  Add a suitable title, axis labels, and readable category/month
    labels to each chart.
6.  Write **3 business observations** based on the tables and charts.
    Each observation must refer to a result in your analysis.

**Expected output:** A monthly summary table, three charts, and three
written observations.

------------------------------------------------------------------------

## GitHub Submission Requirements

Create a GitHub repository and organize your files as follows:

``` text
sales-data-analysis/
│
├── sales(1).csv
├── sales_analysis.ipynb
└── README.md
```

Your notebook must include: - Python code for all three tasks. - The
outputs of the calculations. - All requested charts. - Written answers
and observations.

Your `README.md` should briefly describe the project, the dataset, the
tools used, and how to run the notebook.

## Evaluation Criteria

  Area                                            Marks
  ------------------------------------------- ---------
  Task 1 -- Sales and profit calculations            30
  Task 2 -- Business performance analysis            30
  Task 3 -- Time analysis and visualization          30
  Code organization and GitHub submission            10
  **Total**                                     **100**

**Reminder:** This exam focuses on analysis, calculations, grouping, and
visualization. Data cleaning is not part of the required tasks.
