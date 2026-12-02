# Automating-Data-Tasks-with-Python-Building-Blocks


## Overview

This project is a beginner-friendly Python notebook for Meridian Analytics, a public health consulting firm that analyzes how grant funds are awarded and disbursed. The notebook uses Python lists, dictionaries, loops, conditional statements, `while` loops, and functions to answer common grant-analysis questions.

## Business Questions

The notebook addresses four practical questions:

1. What was the total amount awarded in FY2022, including totals by program area?
2. How many of the largest awards are needed to cover a target share of the total funding?
3. Which grants paid out less than 95% of their awarded amount?
4. How can each calculation be packaged into reusable Python logic?

## Topics Demonstrated

- Variables, numeric types, strings, Booleans, and arithmetic
- Percentage-growth calculations
- Lists, indexing, slicing, and `zip()`
- `for` loops and running totals
- `if` statements and filtering
- `while` loops and ranked values
- Dictionaries and key-value pairs
- Lists of dictionaries representing grant records
- Functions, parameters, return values, and missing values using `None`
- Rounding and basic validation of results

## Notebook Sections

### 1. Variables, Types, and Arithmetic

Calculates year-over-year growth from FY2022 to FY2023 and examines the data types of the resulting variables.

### 2. Lists and Loops

Stores program areas and FY2022 awards, calculates a running total, and identifies program areas with awards above $8 million.

### 3. While Loops

Ranks awards from largest to smallest and determines how many awards are needed to reach half of the FY2022 total.

### 4. Dictionaries

Creates individual grant records, applies an amendment, stores multiple grant records, and totals awarded amounts by program area and region.

### 5. Functions

Defines a reusable `disbursement_rate()` function and applies it to closed grants while handling missing disbursement values.

### 6. Practice Exercises

The final exercises ask you to write reusable code that:

- Calculates Mental Health funding growth
- Counts program areas below a funding threshold
- Totals awards by region
- Uses a `while` loop to reach 80% of total funding

## Data Included

The notebook uses two main data structures:

- `program_areas`: a list of five public health program areas
- `fy2022_awards`: a list of FY2022 award amounts in the same order as `program_areas`
- `sample_grants`: a list of seven grant dictionaries with IDs, program areas, regions, awarded amounts, disbursed amounts, and statuses

## How to Run the Notebook

1. Open `notebook(1).ipynb` in Jupyter Notebook, JupyterLab, or Visual Studio Code.
2. Run the cells from top to bottom using **Shift + Enter**.
3. Keep variable names consistent between cells because later exercises depend on earlier variables.
4. Review each printed result and compare it with the checks provided in the exercise instructions.

## Expected Check Results

Important expected results include:

| Analysis | Expected result |
| --- | ---: |
| FY2022 total | `$49,450,000` |
| Mental Health growth | `10.1%` |
| Areas below $9 million | `3` |
| Northeast awarded total | `$13,800,000` |
| Largest awards needed for 80% | `4` |

## Important Data-Entry Notes

To match the exercise checks exactly, confirm the following values in the notebook:

- Primary Care FY2022 award should be `16_500_000`.
- G001 awarded amount should be `4_800_000` when testing `disbursement_rate()`.
- Use one consistent spelling for the program area: `Preventive Services` or `Preventative Services`.

## Learning Objective

By completing this notebook, you practice turning a business question into small, readable Python steps. The same patterns can later be applied to larger datasets loaded from CSV files or analyzed with pandas.
