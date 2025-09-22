# Mall Customers Dataset - Data Cleaning

## 📌 Overview
This repository contains the **cleaned version** of the Mall Customers dataset.  
The dataset was cleaned and preprocessed using Python (Pandas).

## 🧹 Steps Performed

### 1. Load Dataset
- Imported the dataset using `pandas.read_csv()`.

### 2. Initial Inspection
- Checked shape, column names, data types, missing values, and descriptive statistics.

### 3. Standardize Column Names
- Converted all column names to lowercase and snake_case.
- Removed special characters (e.g., `Annual Income (k$)` → `annual_income_k`).

### 4. Remove Duplicates
- Checked for duplicate rows using `.duplicated()`.
- Found 0 duplicates.

### 5. Handle Missing Values
- Checked for missing values using `.isnull().sum()`.
- No missing values were found.

### 6. Clean and Standardize Gender Column
- Converted values to lowercase.
- Replaced variations like `M` → `male`, `F` → `female`.

### 7. Convert Data Types
- Converted `customerid` and `age` to integers.

### 8. Outlier Treatment
- Detected outliers in `annual_income_k` using IQR method.
- Found 2 outliers and capped them to the upper bound.

### 9. Save Cleaned Dataset
- Exported the cleaned dataset as `mall_customers_cleaned.csv`.

## 📊 Summary

| Metric              | Value        |
|--------------------|-------------|
| Original Shape     | 200 rows × 5 columns |
| Final Shape       | 200 rows × 5 columns |
| Duplicates Removed| 0 |
| Missing Values    | 0 |
| Outliers Capped   | 2 (annual_income_k) |

## 📂 Files Included
- `mall_customers_cleaned.csv` → Cleaned dataset
- `README.md` → This file (cleaning summary)

## 🚀 Tools Used
- Python 3.12
- Pandas Library

---
**Author:** Ayush Rawat  
**Date:** 2025-09-22
