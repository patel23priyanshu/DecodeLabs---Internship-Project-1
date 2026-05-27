# DecodeLabs Internship Project 1  
# Data Analytics Project - Data Cleaning & Preprocessing

## Project Overview
This project performs comprehensive data cleaning and exploratory data analysis (EDA) on an e-commerce dataset. The notebook processes raw order data, identifies data quality issues, and produces a cleaned dataset ready for analysis.

## Dataset Information
- **Source File**: `Dataset for Data Analytics.xlsx`
- **Output File**: `Cleaned_Data.xlsx`

## Project Workflow

### 1. **Data Loading & Exploration**
- Import required libraries: NumPy and Pandas
- Load the Excel dataset into a Pandas DataFrame
- Display dataset dimensions and basic information
- Explore column names and data types
- Generate summary statistics

### 2. **Data Quality Checks**
- **Duplicate Detection**: Check for duplicate Order IDs
- **Missing Values**: Identify null and NaN values across all columns
- **Data Type Validation**: Verify proper data types for all columns

### 3. **Data Cleaning Steps**

#### Missing Value Handling
- **CouponCode Column**: Filled 309 NaN values with "Not Applied" (representing customers who didn't use any coupon)

#### Text Formatting
- Removed extra spaces from text columns using `.str.strip()`
- Converted text to proper case (Title Case) for consistency
- Applied to columns:
  - Product
  - PaymentMethod
  - OrderStatus
  - ReferralSource

#### Date Validation
- Verified date format in the Date column
- Checked for any coercion errors during conversion

#### Numeric Precision
- Rounded `UnitPrice` and `TotalPrice` to 2 decimal places for consistent formatting

### 4. **Data Export**
- Save the cleaned dataset to `Cleaned_Data.xlsx`
- Maintains all rows and columns with applied transformations

## Key Findings
- **Duplicate Order IDs**: Checked using `df['OrderID'].duplicated().sum()`
- **Missing Data**: Originally contained 309 NaN values in CouponCode column (now resolved)
- **Data Types**: Verified all columns for appropriate data types

## Files in This Project
| File | Description |
|------|-------------|
| `data_cleaning.ipynb` | Main Jupyter notebook with all analysis and cleaning steps |
| `Dataset for Data Analytics.xlsx` | Original raw dataset |
| `Cleaned_Data.xlsx` | Processed and cleaned dataset (output) |
| `README.md` | This documentation file |

## How to Use

1. **Prerequisites**
   - Python 3.x
   - Pandas
   - NumPy

2. **Installation**
   ```bash
   pip install pandas numpy
   ```

3. **Running the Notebook**
   - Open `data_cleaning.ipynb` in Jupyter Notebook or VS Code
   - Run all cells sequentially to process the data
   - The cleaned dataset will be saved as `Cleaned_Data.xlsx`

## Data Cleaning Summary

| Task | Column(s) | Action |
|------|-----------|--------|
| Fill Missing Values | CouponCode | Replaced 309 NaN with "Not Applied" |
| Remove Whitespace | Multiple | Used `.str.strip()` |
| Format Text | Product, PaymentMethod, OrderStatus, ReferralSource | Converted to Title Case |
| Validate Dates | Date | Checked for conversion errors |
| Round Prices | UnitPrice, TotalPrice | Rounded to 2 decimal places |

## Output
After executing all cells, the cleaned dataset includes:
- All original rows and columns
- Properly formatted text fields
- No missing values in CouponCode
- Consistent decimal formatting for prices
- Validated date entries

---

