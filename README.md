# Elevate-labs-internship
This project involves a comprehensive data cleaning process to ensure the accuracy and reliability of the analysis. The following steps were performed on the raw sales dataset:
Handled Missing Values: Identified and removed rows with missing data in the Product, Price, and Manager columns to prevent errors in calculations.
Removed Duplicate Rows: Eliminated all duplicate entries to ensure the integrity and uniqueness of each record in the dataset.
Standardized Text Data: Cleaned categorical columns like Manager by trimming extra whitespace to ensure consistent and accurate grouping.
Corrected Date Formatting: Converted the Date column to a consistent dd-mm-yyyy datetime format for proper time-series analysis.
Renamed Column Headers: Standardized all column names to a uniform format (lowercase with underscores) for easier and more consistent access in code.
Fixed Incorrect Data Types: Corrected the data types for key numerical columns, converting Price and Quantity from text to numeric types to enable mathematical operations.
