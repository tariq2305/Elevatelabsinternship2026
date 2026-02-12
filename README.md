# 🧹 Data Cleaning & Standardization Pipeline

A professional data preprocessing repository designed to handle messy datasets. This project focuses on transforming inconsistent raw data into a structured, analysis-ready format using **Python (Pandas)**.

## 🚀 Key Features


### 1. Handling Missing Values
Identifies "holes" in the dataset and handles them permanently to avoid errors in downstream analysis.
* **Detection:** Uses `.isnull().sum()` to locate gaps.
* **Removal:** Uses `.dropna(inplace=True)` to remove incomplete records.
* **Imputation:** Filling nulls with mean/median where data loss is not an option.



### 2. Standardizing Text Values
Normalizes categorical strings to ensure data consistency across the entire dataset.
* **Title:** Uses `.str.title()` and `.str.strip()` to fix irregular casing and hidden spaces.
* **Country Names:** Standardizes variations (e.g., "USA", "U.S.A.", "united states") into a single "United States" format using mapping dictionaries.
* **Gender:** Normalizes values to a standard lowercase or capitalized format.



### 3. Date Format Transformation
Converts varying date strings into a uniform, sortable datetime format.
* **Conversion:** Uses `pd.to_datetime()` with `errors='coerce'` to handle messy strings like "September 24, 2021".
* **Standardization:** Reformats dates to the consistent `dd-mm-yyyy` standard using `.dt.strftime()`.

### 4. Schema & Header Cleaning
Ensures the DataFrame is easy to navigate and code-friendly.
* **Renaming:** Transforms column headers to **lowercase** and replaces **spaces with underscores**.
* **Fixing Duplicates:** Identifies and renames duplicate column names (e.g., `date_added` vs `date`).
* **Handling Unnamed Columns:** Renames "Unnamed: 0" columns to meaningful identifiers like `id_number`.


### 5. Data Type Correction (Dtypes)
Ensures variables are stored in their mathematically correct format.
* **Numeric:** Extracts numbers from strings (e.g., "25 years" → 25) and converts them to `int` or `float`.
* **Datetime:** Ensures time-based calculations are possible by moving from `object` to `datetime64`.

---

## 🛠️ Tech Stack
* **Language:** Python 3.12.3
* **Library:** Pandas
* **Environment:** VS Code

