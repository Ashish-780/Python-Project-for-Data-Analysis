# Python Data Cleaning Project

A structured data cleaning and preprocessing pipeline built in Python using `pandas`, `numpy`, `matplotlib`, and `seaborn`. This project transforms a raw, inconsistent customer dataset (`messy_raw_data.csv`) into a clean, analysis-ready format by handling whitespace, missing values, formatting discrepancies, duplicates, data types, and statistical outliers.

---

## 📊 Dataset Overview

* **Input File:** `messy_raw_data.csv`
* **Initial Shape:** `10,200` rows × `12` columns
* **Final Cleaned Shape:** `8,996` rows × `13` columns (includes engineered `Date_Difference` feature)

### Columns
| Column Name | Final Data Type | Description |
| :--- | :--- | :--- |
| `Customer_ID` | `string` | Unique customer identifier |
| `Name` | `string` | Customer's full name |
| `Gender` | `string` | Standardized gender (`male`, `female`) |
| `Age` | `Int64` | Cleaned customer age in years (nullable integer) |
| `City` | `string` | Standardized Indian city name (lowercase) |
| `Signup_Date` | `datetime64[us]` | Date the customer signed up |
| `Last_Purchase_Date` | `datetime64[us]` | Date of the customer's most recent purchase |
| `Purchase_Amount` | `float64` | Transaction amount after IQR outlier filtering |
| `Feedback_Score` | `float64` | Customer satisfaction rating (1.0 – 10.0) |
| `Email` | `string` | Customer email address |
| `Phone_Number` | `int64` | Customer contact number |
| `Country` | `string` | Standardized country name (`india`) |
| `Date_Difference` | `int64` | Engineered feature: days elapsed between `Signup_Date` and `Last_Purchase_Date` |

---

## 🧹 Data Cleaning Workflow

The notebook executes the following sequential preprocessing steps:

### 1. Data Loading & Whitespace Trimming
* Loaded `messy_raw_data.csv` using `pd.read_csv(..., skipinitialspace=True)`.
* Stripped leading and trailing spaces from all column headers.
* Collapsed multiple consecutive internal spaces into single spaces across all text columns using regex (`\s+`).

### 2. Exploratory Data Analysis (EDA)
* Inspected schema, non-null counts, and memory usage (`df.info()`), alongside summary statistics (`df.describe()`).
* Quantified missing values (~7%–10% across columns such as `Customer_ID`, `Gender`, `Age`, `City`, `Last_Purchase_Date`, `Purchase_Amount`, `Feedback_Score`, and `Country`).
* Identified `15` exact row-level duplicates and repeated `Customer_ID` entries.
* Audited categorical inconsistencies (e.g., `m`, `M`, `MALE`, `female`; `IND`, `InDia`, `India`).

### 3. Handling Missing Values & Invalid Ages
* **Dropped Missing IDs:** Removed `1,023` records lacking a `Customer_ID` (`9,177` rows remaining).
* **Age Extraction & Validation:** Extracted numeric values from text strings (e.g., `"51.0 years"` → `51`), replaced implausible values (`< 0` or `> 120`, such as `-10`) with `NaN`, and converted the column to pandas nullable integer (`Int64`).
* **Imputation:**
  * `Age` & `Purchase_Amount`: Imputed with column **medians** (`43` and `24,330.0`, respectively) to avoid skew from extreme values.
  * `Feedback_Score`, `Gender`, `City`, & `Country`: Imputed with each column's **mode**.
  * `Last_Purchase_Date`: Imputed using forward-fill (`ffill()`).

### 4. Standardizing Categorical Formatting
* **`Gender`:** Lowercased, stripped whitespace, and mapped abbreviations (`f` → `female`, `m` → `male`).
* **`City`:** Normalized casing and spacing into 6 standardized cities (`kolkata`, `hyderabad`, `chennai`, `bangalore`, `mumbai`, `delhi`).
* **`Country`:** Mapped `IND` to `india` and normalized casing to a single uniform category (`india`).

### 5. Deduplication
* Removed exact duplicate rows across all columns (`df.drop_duplicates()`).
* Deduplicated on `Customer_ID` (`keep='first'`), reducing the dataset to `9,000` unique customers.

### 6. Data Type Correction
* Converted `Signup_Date` and `Last_Purchase_Date` from string objects to `datetime64[us]` using `pd.to_datetime()`.

### 7. Outlier Detection & Feature Engineering
* Visualized distributions of `Age`, `Purchase_Amount`, and `Feedback_Score` via box plots before and after filtering.
* Applied the **Interquartile Range (IQR)** method (`[Q1 - 1.5 * IQR, Q3 + 1.5 * IQR]`) to `Purchase_Amount`, removing `4` extreme outliers (such as `9,999,999.0`) and resulting in `8,996` clean records.
* Created `Date_Difference` (`Last_Purchase_Date - Signup_Date`) in days to inspect date consistency and customer tenure.

---

## 🛠️ Tech Stack & Prerequisites

* **Python 3.x** (tested on Python 3.14.6)
* **Libraries:**
  * `pandas`
  * `numpy`
  * `matplotlib`
  * `seaborn`
  * `jupyter` / `ipykernel`

Install the required dependencies using:
```bash
pip install pandas numpy matplotlib seaborn jupyter