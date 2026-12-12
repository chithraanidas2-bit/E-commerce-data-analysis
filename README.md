# E-commerce-data-analyisis
Entri mini project
## Stage 1: Excel Data Pre-processing & Pivot Analysis

### 1. Dataset Overview
- **Source File:** `ecomm.data.csv` (1,000 rows, purchase dates from `2022-01-01` to `2024-09-26`).
- **Objective:** Clean raw e-commerce transaction data, standardize formats, create calculated fields for analysis, perform sorting and filtering checks, and summarize insights using Pivot Tables.

### 2. Step-by-Step Cleaning & Transformation Workflow
1. **Duplicate Check:** Inspected the dataset using **Data > Remove Duplicates** and confirmed `0` duplicate rows.
2. **Handling Missing & Invalid Values:**
   - **Price (`Cleaned_Price`):** Filled `20` missing values using the **Category-wise Median**.
   - **Rating (`Cleaned_Rating`):** Filled `133` missing values using the **Median** (`4`).
   - **Quantity Sold (`Cleaned_Quantity`):** Replaced negative and zero values (`78` negative records and `13` zero records) with `0` to prevent distorted sales totals.
3. **Standardizing Formats & Column Names:**
   - Formatted `PurchaseDate` consistently as `dd-mm-yyyy`.
   - Standardized column headers and numeric/text formatting across columns.
   - Copied formula-driven results using **Paste Special > Values** to lock cleaned values and avoid formula shifts.
4. **Creating Calculated Fields:**
   - **`Net_Sales`:** Calculated net revenue after discount using `=(Cleaned_Price * Cleaned_Quantity) * (1 - Discount/100)`.
   - **`Age_Group`:** Grouped `CustomerAge` into brackets (`18-24`, `25-34`, `35-44`, `45-54`, `55+`) using nested `IF` logic.
   - **`Month_Year`:** Extracted `YYYY-MM` (e.g., `2022-01`) from `PurchaseDate` for month-level trend analysis.
5. **Filtering and Sorting:**
   - Sorted `Net_Sales` from **Largest to Smallest** across the full table (`A` to `O`) to inspect top-performing transactions.
   - Applied **Data > Filter** (such as filtering `Cleaned_Quantity > 0` to view valid sales records) to verify subsets without altering underlying records.
6. **Creating Pivot Tables:**
   - Created a dedicated Pivot Table worksheet (`Insert > PivotTable`) with clear section headings:
     - **Category-wise Net Sales:** `Category` in **Rows** and `Sum of Net_Sales` in **Values**.
     - **Age Group vs Category Sales:** `Age_Group` in **Rows**, `Category` in **Columns**, and sales/quantity in **Values** to compare purchasing patterns across age groups and categories.
