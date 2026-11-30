# OIBSIP Data Analytics — Level 1, Task 3: Data Cleaning

## Project Overview
This project demonstrates data cleaning and preparation using Python. A messy concert-tour dataset is transformed into a cleaner, analysis-ready dataset through data-quality inspection, duplicate removal, standardization, data type correction, and outlier detection.

## Objective
To identify and address data quality issues systematically, document the cleaning decisions, and export a cleaned dataset suitable for further analysis.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset
The dataset contains concert tour information, including:
- Ranking
- Artist
- Tour title
- Actual gross revenue
- Adjusted gross (in 2022 dollars)
- Year(s)
- Number of shows
- Average gross
- Reference information

## Workflow

### 1. Import Libraries
Pandas and NumPy are used for data manipulation, cleaning, and numerical operations.

### 2. Load and Inspect the Dataset
The CSV file is loaded using Pandas. The dataset shape and initial records are examined to understand the data.

### 3. Data Quality Report
The dataset is inspected for:
- Missing values
- Duplicate rows
- Column data types
- Potential data-quality issues

### 4. Missing Value Handling
Missing values in the `Peak` and `All Time Peak` ranking columns are preserved rather than replaced with mean or median values, since doing so could create artificial rankings. Nullable integer types are used for these columns after conversion.

### 5. Duplicate Removal
Duplicate records are identified and removed using Pandas' `drop_duplicates()` method. The number of duplicates removed is recorded.

### 6. Standardization and Data Type Correction
Cleaning and standardization include:
- Trimming whitespace and standardizing column names.
- Cleaning text fields such as `Artist`, `Tour title`, `Year(s)`, and `Ref.`.
- Removing footnote annotations from ranking values.
- Converting ranking columns to nullable integer types.
- Removing currency symbols and commas from revenue fields and converting them to numeric values.
- Correcting numeric data types where appropriate.
- Keeping `Year(s)` as text because it may contain year ranges.

### 7. Outlier Detection
The Interquartile Range (IQR) method is used to detect potential outliers in numerical columns.

The IQR is calculated as:

`IQR = Q3 - Q1`

Potential outliers are values below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`.

Detected outliers are retained because unusually high concert revenue or show counts may represent genuine records rather than errors.

### 8. Before-and-After Quality Comparison
The project compares data-quality indicators before and after cleaning, including:
- Row count
- Total missing values
- Duplicate rows
- Numeric data type accuracy

### 9. Export Cleaned Dataset
The cleaned dataset is exported to:

`cleaned_concert_data.csv`

The original dataset is not overwritten.

### 10. Final Verification
The notebook displays the cleaned dataset preview, final shape, missing-value counts, and data types to verify the results.

## Output
- **Notebook:** `OIBSIP Data Analytics Level-1 Task-3 Data Cleaning.ipynb`
- **Cleaned CSV:** `cleaned_concert_data.csv`

## How to Run
1. Download or clone this project.
2. Place the original CSV dataset in the same folder as the notebook.
3. Open the notebook using Jupyter Notebook or JupyterLab.
4. Update the input filename in the loading cell if your CSV filename differs.
5. Run the notebook cells in order.
6. The cleaned CSV will be saved in the notebook's working directory.

## Notes
- The input CSV filename used in the notebook is `my_file (1).csv`; change it if your file has a different name.
- Missing ranking values are not artificially imputed.
- Potential outliers are flagged using the IQR method but are not removed.

## Author
OIBSIP Data Analytics Internship — Level 1, Task 3
