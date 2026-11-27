# CodSoft Data Analytics Internship — Task 1: Data Cleaning & Preprocessing

## Overview
This repository contains **Task 1** of my Data Analytics Internship at **CodSoft**, focused on cleaning and preprocessing raw data using Python and Pandas.

## Key Steps Performed
- **Data Inspection:** Loaded the Titanic dataset and examined column types, summary structure, and row counts.
- **Duplicate Removal:** Identified and removed duplicate records to maintain data integrity.
- **Missing Value Handling:** Dropped high-null columns (`deck`), imputed numerical missing values (`age`) using the median, and filled categorical missing values (`embarked`, `embark_town`) using the mode.
- **Data Standardization:** Standardized data types and formatting, then exported the clean dataset to `cleaned_titanic_data.csv`.

## Tools & Libraries Used
- Python 3
- Google Colab
- Pandas & NumPy
- Seaborn

## Files in This Repository
- `Task1_Data_Cleaning.ipynb` — Complete Google Colab notebook with code and outputs.
- `cleaned_titanic_data.csv` — Final preprocessed dataset ready for analysis.
-
