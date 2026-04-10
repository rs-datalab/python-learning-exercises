# NumPy and pandas Mini-Challenges

## Overview

This notebook is a short, portfolio-focused practice project demonstrating core data analysis skills using NumPy and pandas.

It combines a set of mini-challenges with a small capstone project that builds and extends a simple bank client dataset. The goal is to practice common array and DataFrame operations that form part of everyday analytics work.

## Objective

The goal of this project is to:

- practice core NumPy operations such as array creation, slicing, and masking
- strengthen pandas skills for DataFrame construction, filtering, and aggregation
- apply small transformations to tabular data
- build a simple capstone dataset and run basic validation checks

## Dataset

This notebook does not rely on a single external dataset.

It uses:

- small arrays created directly in code
- simple DataFrames created inside the notebook
- tabular data read from public webpages using `pd.read_html`
- a small bank client capstone dataset built manually

## Tools

- Python
- NumPy
- pandas
- Jupyter Notebook
- lxml

## What This Project Does

The notebook includes three main parts:

- NumPy mini-challenges covering array creation, indexing, slicing, masking, and conditional replacement
- pandas mini-challenges covering DataFrame creation, filtering, aggregation, transformation, and HTML table extraction
- a small bank client capstone that builds, extends, and checks a simple client dataset

## Highlights

This project demonstrates:

- NumPy array creation and manipulation
- boolean masking
- pandas DataFrame construction
- filtering and aggregation
- applying functions to columns
- basic validation checks
- reading tables from HTML

## Outputs

The notebook produces:

- worked examples of NumPy and pandas tasks
- a combined bank client dataset
- summary statistics for annual salary
- examples of HTML table extraction into pandas

## Project Structure

```text
data-wrangling-numpy-pandas/
├── analysis.ipynb
└── README.md
```

## How to Run

1. Open `analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Install the required dependencies if needed:
   ```bash
   pip install numpy pandas lxml
   ```
3. Run all notebook cells from top to bottom.

## Notes

- Some websites may block automated table extraction with `pd.read_html`.
- If `pd.read_html` returns a 403 error, that usually reflects the website’s policy rather than an issue with pandas.
- This project focuses on foundational data analysis operations rather than a single business case.

## Future Improvements

Potential next steps include:

- adding small visualizations to the capstone section
- introducing cleaner function-based organization
- expanding the capstone into a more realistic mini client analysis
- replacing live HTML reads with a saved sample table for full reproducibility