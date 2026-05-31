# Synthetic Sales Data Analysis & Preprocessing

This repository contains a Jupyter Notebook dedicated to loading, inspecting, analyzing, and cleaning a large-scale synthetic sales dataset containing 400,000 records. The workflow covers initial data validation, financial feature engineering, and robust type casting to prepare the dataset for downstream reporting or machine learning.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset Summary](#dataset-summary)
- [Key Features & Analysis](#key-features--analysis)
- [Data Cleaning & Preprocessing Steps](#data-cleaning--preprocessing-steps)
- [Requirements & Installation](#requirements--installation)

---

## Project Overview
The primary objective of this notebook is to ingest raw sales data, evaluate its structural integrity (checking for nulls and duplicates), perform baseline financial profiling, and standardise text and numeric fields. 

---

## Dataset Summary
The dataset (`synthetic_sales_data_400k.csv`) consists of 400,000 rows and initially contains the following schema:

*   **Product Information:** `Product_ID`, `Product_Category`, `Unit_Cost`, `Unit_Price`
*   **Temporal Data:** `Sale_Date`
*   **Sales Performance:** `Sales_Rep`, `Region`, `Sales_Amount`, `Quantity_Sold`
*   **Customer & Transaction Metadata:** `Customer_Type`, `Discount`, `Payment_Method`, `Sales_Channel`, `Region_and_Sales_Rep`

### Initial Data Quality Assessment
*   **Missing Values:** 0 missing values across all columns.
*   **Duplicate Records:** 0 exact duplicate rows found.

---

## Key Features & Analysis

### 1. Descriptive Statistics
Baseline statistical distributions (mean, standard deviation, min, max, and quartiles) were calculated for primary metrics including `Sales_Amount`, `Quantity_Sold`, `Unit_Cost`, `Unit_Price`, and `Discount`.

### 2. Financial Feature Engineering
To deepen the business insights, the following financial metrics were engineered from the raw data:
*   **Total Cost:** Calculated as `Unit_Cost * Quantity_Sold`.
*   **Gross Profit:** Derived via `Sales_Amount - Total_Cost`.
*   **Profit Margin Percentage:** Calculated using `(Gross_Profit / Sales_Amount) * 100`.

---

## Data Cleaning & Preprocessing Steps
To establish a strict, production-ready dataset, the pipeline applies the following data standardizations:

1.  **Column Standardization:** Converts all column headers to lowercase, strips trailing whitespaces, and replaces spaces with underscores (e.g., `Product_ID` $\rightarrow$ `product_id`).
2.  **Date Conversion:** Transforms the `sale_date` string column into a proper datetime format (`pd.to_datetime`) with error coercing.
3.  **Text Case Normalization:** String columns (`sales_rep`, `region`, `product_category`, `customer_type`, `payment_method`, `sales_channel`) are stripped of whitespace and forced to lowercase to eliminate inconsistent entries.
4.  **ID Padding:** standardizes `product_id` strings by padding them with leading zeros to ensure a consistent 5-character width format.
5.  **Numeric Enforcements:** Explicitly converts `quantity_sold` to integers, and safely casts financial fields (`sales_amount`, `unit_cost`, `unit_price`, `discount`) into numeric float values.

---

## Requirements & Installation

### Environment Setup
This project runs on Python 3.12+ and relies primarily on the `pandas` data library.

To install the required dependencies, ensure you have your Conda or local virtual environment activated and run:

```bash
pip install pandas
