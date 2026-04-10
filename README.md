# Python Learning Exercises

## Overview

This repository brings together a small collection of Python practice projects focused on beginner-to-intermediate skills used in analytics and data preparation.

The notebooks in this repo cover core patterns such as loops, conditional logic, data structuring, validation, NumPy array operations, and pandas-based data manipulation. While these projects are smaller in scope than the portfolio’s end-to-end analytics projects, they are useful for demonstrating coding fundamentals and structured problem solving.

## Objective

The goal of this repository is to:

- strengthen core Python skills that support data work
- practice writing clear and readable notebook-based solutions
- build confidence with loops, functions, validation, and lightweight data manipulation
- create self-contained exercises that are easy to review and run

## Dataset

This repository does not rely on one central dataset.

Instead, the notebooks use:

- small examples created directly in code
- generated test data
- simple tables built inside notebooks
- selected public web tables for `pd.read_html` exercises

## Tools

- Python
- Jupyter Notebook
- NumPy
- pandas

Some exercises also use:

- `lxml` for HTML table reading with `pd.read_html`

## What This Project Does

This repository groups together three smaller practice projects:

- **Customer Feedback Mini Project** — loops, conditionals, validation, and nested-loop counting
- **NumPy and pandas Mini-Challenges** — array work, DataFrame basics, filtering, aggregation, and a small capstone
- **Python Automation, Validation, and Data Structuring** — loop automation, string parsing, helper functions, and lightweight record structuring

## Highlights

Across the notebooks in this repo, the focus is on:

- writing readable Python code
- breaking down small analytical problems into functions and steps
- practicing iteration and conditionals
- validating and structuring simple data
- building a solid foundation for more advanced data analysis work

## Outputs

This repository includes:

- notebook-based Python practice projects
- project-specific README files in each subfolder
- self-contained examples that can be run without complex setup

## Project Structure

```text
python-learning-exercises/
├── customer-feedback-mini-project/
│   ├── customer-feedback-mini-project.ipynb
│   └── README.md
├── data-wrangling-numpy-pandas/
│   ├── analysis.ipynb
│   └── README.md
├── python-automation-validation-structures/
│   ├── python-automation-validation-structures.ipynb
│   └── README.md
└── README.md
```

## How to Run

1. Open any notebook in Jupyter Notebook, JupyterLab, or VS Code.
2. Run the notebook from top to bottom.
3. Review the accompanying README in each subfolder for project-specific details.

Depending on the notebook, you may need:

```bash
pip install numpy pandas lxml
```

## Notes

- These projects are intentionally smaller and more practice-oriented than the portfolio’s larger analysis projects.
- All notebooks are designed to be easy to run and understand.
- Most of the example data is generated inside the notebooks or created directly in code.

## Future Improvements

Potential next steps for this repository include:

- adding lightweight tests for key functions
- standardizing notebook naming across all folders
- adding small visualizations to selected notebooks
- expanding the exercises into more realistic mini data-cleaning tasks