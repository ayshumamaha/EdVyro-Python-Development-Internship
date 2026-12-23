# Data Cleaning Script

## Project Overview

This project involves developing a reusable Python data-cleaning script for a fictional stationery shop orders dataset.

The script uses Pandas to inspect raw order records, identify data quality issues, apply documented cleaning rules and generate a cleaned CSV file.

It also produces a cleaning summary and calculates delivered-order revenue by city.

## Objectives

- Load the raw orders dataset.
- Preserve original values during initial inspection.
- Identify missing and inconsistent data.
- Create a problem log before cleaning.
- Develop separate functions for individual cleaning operations.
- Standardise dates, city names, prices and order statuses.
- Handle blank quantities using a documented decision.
- Remove exact duplicates only.
- Save the cleaned dataset as `orders_clean.csv`.
- Report row counts before and after cleaning.
- Calculate delivered-order revenue by city.
- Test cleaning functions using pytest.

## Tools and Technologies

- Python
- Pandas
- NumPy
- CSV
- Datetime
- Pytest

## Dataset Description

The fictional stationery shop orders dataset contains fields such as:

- Order ID.
- Order date.
- Customer details.
- City.
- Product information.
- Quantity.
- Price.
- Order status.

## Project Workflow

1. Load the raw dataset using `dtype=str`.
2. Inspect rows, columns and value frequencies.
3. Identify data quality issues.
4. Create a problem log before cleaning.
5. Standardise date formats.
6. Standardise city names.
7. Clean and convert price values.
8. Standardise order statuses.
9. Handle blank quantities using a documented rule.
10. Remove exact duplicate rows only.
11. Validate the cleaned dataset.
12. Save the result as `orders_clean.csv`.
13. Generate the before-and-after row count summary.
14. Calculate delivered-order revenue by city.

## Cleaning Functions

The script uses separate reusable functions for:

- Date standardisation.
- City standardisation.
- Price cleaning.
- Order-status standardisation.
- Blank quantity handling.
- Exact duplicate removal.

## Revenue Calculation

Revenue is calculated using:

$$
\text{Revenue} = \text{Quantity} \times \text{Price}
$$

Only delivered orders are included in the city-wise revenue analysis.

## Testing

Pytest is used to verify:

- Date standardisation.
- City name cleaning.
- Price conversion.
- Order-status standardisation.
- Blank quantity handling.
- Exact duplicate removal.
- Preservation of non-identical records.
- Cleaned CSV generation.
- Delivered-order revenue calculations.

## Expected Outcome

A reusable cleaning script, a cleaned `orders_clean.csv` file, a problem log, a before-and-after cleaning summary and a delivered-order revenue report grouped by city.

## Author
M. Ayshwary
