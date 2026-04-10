# Customer Feedback Mini Project

## Overview

This notebook is a beginner-friendly Python mini project built around a simple customer feedback scenario. It demonstrates how to use for-loops, conditional logic, and nested loops to summarize and validate small datasets.

The project is designed to be self-contained, easy to read, and easy to run without external files.

## Objective

The goal of this project is to:

- practice categorizing values with conditional logic
- use for-loops to summarize simple datasets
- validate submitted IDs against a trusted list
- use nested loops to aggregate customer purchase totals

## Dataset

This project does not rely on external datasets.

All test data is created directly inside the notebook, including:

- customer satisfaction scores
- verified customer IDs
- feedback IDs
- purchase histories

## Tools

- Python
- Jupyter Notebook

## What This Project Does

The notebook includes three small tasks:

- groups customer satisfaction scores from 1 to 10 into Negative, Neutral, and Positive categories
- compares submitted feedback IDs against a list of verified customer IDs
- counts how many customers spent at least $100 in total using a nested-loop purchase check

## Highlights

This project demonstrates:

- Python fundamentals
- variables and lists
- functions
- for-loops
- `if / elif / else` logic
- nested loops
- readable console-style outputs
- notebook-style explanation with Markdown

## Outputs

This notebook produces clear printed outputs showing:

- counts of negative, neutral, and positive scores
- number and percentage of unverified IDs
- count of customers spending $100 or more

## Project Structure

```text
customer-feedback-mini-project/
├── customer-feedback-mini-project.ipynb
└── README.md
```

## How to Run

1. Open `customer-feedback-mini-project.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Run all cells from top to bottom.

## Notes

- This project is intentionally beginner-focused.
- All test data is generated inside the notebook.
- The main purpose is to demonstrate Python fundamentals in a realistic mini-scenario rather than perform advanced analysis.

## Future Improvements

Potential next steps include:

- adding input validation for unexpected values
- adding more formal tests for the helper functions
- visualizing the score categories with a simple chart
- extending the scenario with file-based input data