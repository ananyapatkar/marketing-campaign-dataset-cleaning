# Marketing Campaign Data Cleaning and Preprocessing

## Project Overview

This project focuses on cleaning and preprocessing the Marketing Campaign (Customer Personality Analysis) dataset using Python and Pandas. The objective is to transform raw data into a clean, structured, and analysis-ready dataset by handling missing values, duplicate records, inconsistent formats, and data quality issues.

## Dataset

The dataset contains customer demographic information, purchasing behavior, campaign responses, and product spending details. It is commonly used for customer segmentation and marketing analytics.

## Tools Used

* Python
* Pandas
* NumPy

## Data Cleaning Steps Performed

### 1. Data Inspection

* Loaded the dataset using Pandas.
* Examined dataset structure using:

  * `head()`
  * `shape`
  * `info()`
  * `describe()`

### 2. Column Name Standardization

* Converted all column names to lowercase.
* Removed spaces and ensured consistent naming conventions.

### 3. Missing Value Handling

* Identified missing values using `isnull().sum()`.
* Filled missing values in the `income` column using median imputation.

### 4. Duplicate Record Removal

* Checked for duplicate records using `duplicated()`.
* Removed duplicates using `drop_duplicates()`.

### 5. Date Format Conversion

* Converted `dt_customer` from object datatype to datetime format.
* Standardized date formatting for consistency.

### 6. Text Standardization

* Standardized categorical columns such as:

  * education
  * marital_status
* Removed inconsistencies and corrected category labels.

### 7. Data Type Validation

* Verified and corrected data types where necessary.
* Ensured numeric columns were stored as integers/floats and date columns as datetime objects.

### 8. Data Quality Checks

* Created an age feature from year_birth.
* Identified unrealistic age values and validated records.
* Detected potential income outliers using the IQR method.

### 9. Feature Engineering

Created additional useful features:

* age
* total_children
* total_spent
* total_purchases
* age_group

### 10. Final Validation

* Confirmed no missing values remain.
* Verified duplicate records were removed.
* Validated data types and dataset consistency.

## Outcome

The dataset is now clean, consistent, and ready for:

* Exploratory Data Analysis (EDA)
* Data Visualization
* Customer Segmentation
* Machine Learning Applications

## Output

Cleaned Dataset:

```text
marketing_campaign_cleaned.csv
```

