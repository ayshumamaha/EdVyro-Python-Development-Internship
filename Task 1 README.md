# Command-Line Expense Tracker

## Project Overview

This project involves developing a command-line expense tracker using Python.

The application allows users to record expenses, validate entries, save records to CSV or JSON files and generate monthly and category-wise summaries.

## Objectives

- Develop a menu-driven command-line application.
- Record expense date, category, amount and note.
- Reject empty and negative amounts.
- Validate expense dates.
- Save records in CSV or JSON format.
- Load previously saved expenses.
- Calculate monthly expense totals.
- Calculate category-wise spending.
- Identify the largest individual expense.
- Test application functions using pytest.

## Tools and Technologies

- Python
- CSV or JSON
- Datetime
- Pytest

## Expense Record Structure

Each expense contains:

| Field | Description |
|---|---|
| Date | Date of the expense |
| Category | Expense category |
| Amount | Expense value |
| Note | Short expense description |

## Application Features

### Add Expense

Allows users to enter a new expense with the required details.

### Input Validation

Checks date formats, empty categories and invalid amounts. Empty and negative amounts are rejected.

### Save Expenses

Stores expense records in CSV or JSON format.

### Load Expenses

Loads previously saved records when the application starts.

### Monthly Summary

Calculates total expenses for a selected month.

### Category-Wise Summary

Groups expenses by category and calculates the total spent in each category.

### Largest Expense

Identifies and displays the expense with the highest amount.

## Project Workflow

1. Start the application.
2. Display the main menu.
3. Accept the user's selected operation.
4. Validate expense information.
5. Save new expense records.
6. Load existing records.
7. Generate requested summaries.
8. Display the results.
9. Exit the application.

## Testing

Pytest is used to test:

- Expense creation.
- Date validation.
- Empty and negative amount rejection.
- File saving and loading.
- Monthly total calculation.
- Category-wise totals.
- Largest expense identification.
- Empty-file handling.

## Expected Outcome

A functional command-line expense tracker with persistent storage, input validation, expense summaries and automated tests.

## Author
M. Ayshwarya
