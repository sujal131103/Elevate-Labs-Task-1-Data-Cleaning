# Task 1: Data Cleaning and Preprocessing

## Objective

The objective of this task was to clean and preprocess the **Medical Appointment No Shows** dataset using **Python** and **Pandas**. The dataset was examined for missing values, duplicate records, incorrect data types, and inconsistent formatting to prepare it for further analysis.

## Dataset Information

* **Dataset:** Medical Appointment No Shows
* **Source:** Kaggle
* **Rows:** 110,527
* **Columns:** 14

## Tools and Libraries

* Python
* Pandas
* Jupyter Notebook

## Data Cleaning Steps Performed

* Imported the dataset using Pandas.
* Explored the dataset using `head()`, `info()`, and `describe()`.
* Checked for missing values using `isnull().sum()`.
* Checked for duplicate records using `duplicated().sum()`.
* Standardized column names where required.
* Converted date columns to the datetime format.
* Identified and removed invalid age values.
* Verified data types after preprocessing.
* Exported the cleaned dataset as `medicalapp_cleaned.csv`.

## Results

| Item               | Result                |
| ------------------ | --------------------- |
| Total Records      | 110,527               |
| Total Columns      | 14                    |
| Missing Values     | 0                     |
| Duplicate Records  | 0                     |
| Invalid Age Values | Removed               |
| Date Columns       | Converted to datetime |

## Project Files

* `Medical_Appointment_Data_Cleaning.ipynb`
* `medicalapp.csv`
* `medicalapp_cleaned.csv`
* `README.md`

## Conclusion

The dataset was successfully cleaned and preprocessed using Python and Pandas. The final dataset is free from missing values and duplicate records, has corrected data types, and is ready for exploratory data analysis (EDA), visualization, or machine learning applications.

## Conclusion

The dataset was successfully cleaned and preprocessed using Python and Pandas. The cleaned dataset is ready for exploratory data analysis, visualization, and machine learning tasks.



