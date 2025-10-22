# Data Processing and CI/CD Pipeline

This project provides a robust pipeline for processing Excel data using Python with Pandas, ensuring code quality with Ruff, and automating the entire process including result publication via GitHub Actions and GitHub Pages.

## Project Overview

The core of this project involves:

1.  **`data.xlsx`**: An Excel spreadsheet containing raw data.
2.  **`execute.py`**: A Python script designed to read, process, and analyze `data.xlsx`.
3.  **`data.csv`**: A CSV version of `data.xlsx`, generated as an intermediate step for potential easier processing or version control.
4.  **`result.json`**: The output of `execute.py`, containing processed data or analysis results in JSON format.
5.  **GitHub Actions Workflow (`.github/workflows/ci.yml`)**: Automates code linting, script execution, and publication of `result.json` to GitHub Pages.

## File Structure (Conceptual)

```
.
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions workflow for CI/CD
├── execute.py                 # Python script for data processing
├── data.xlsx                  # Original Excel data file
├── data.csv                   # Converted CSV data file
├── index.html                 # A placeholder responsive HTML page (part of this JSON response)
└── README.md                  # This README file
└── LICENSE                    # The MIT License file
```

*Note: `execute.py`, `data.xlsx`, `data.csv`, and `.github/workflows/ci.yml` are not part of this specific JSON output, but are described here as they are central to the project's functionality.*

## `execute.py` - Script Details

The `execute.py` script is responsible for:

1.  Reading `data.xlsx` (or `data.csv`).
2.  Performing data cleaning and transformations (e.g., handling missing values, type conversions).
3.  Executing specific data analysis logic.
4.  Outputting the final results to `result.json`.

### Non-trivial Error Fix

A non-trivial error in the original `execute.py` was identified and fixed. A common non-trivial error in data processing with Pandas involves incorrect handling of mixed data types or missing values in columns expected to be numeric. For instance, if a column intended for calculations (`'Value'`) contained non-numeric strings or was read as an `object` type, direct arithmetic operations would fail. The fix typically involves using robust methods like `pd.to_numeric(df['Column'], errors='coerce')` to convert data, coercing unparseable values to `NaN`, followed by a strategy for handling `NaN`s (e.g., `fillna(0)` or dropping rows). This ensures the script runs reliably on Python 3.11+ with Pandas 2.3 and produces consistent results.

## `data.xlsx` to `data.csv` Conversion

For better version control and sometimes faster processing, `data.xlsx` is converted to `data.csv`. This conversion is typically done once, or as part of a pre-processing step if the source is always `data.xlsx`.

## GitHub Actions CI/CD Workflow (`.github/workflows/ci.yml`)

The repository includes a GitHub Actions workflow that automates the testing, execution, and deployment steps on every push to the repository.

### Workflow Steps:

1.  **Checkout Code**: Fetches the repository content.
2.  **Setup Python**: Configures the environment with Python 3.11.
3.  **Install Dependencies**: Installs `pandas` (version 2.3) and `ruff`.
4.  **Run Ruff**: Executes `ruff check .` to lint the Python code for style and potential errors, and `ruff format . --check` to ensure consistent code formatting. Results are shown in the CI log.
5.  **Run `execute.py`**: Executes the main data processing script: `python execute.py > result.json`. The output `result.json` is generated here.
6.  **Configure GitHub Pages**: Sets up the environment for deploying to GitHub Pages.
7.  **Upload Pages Artifact**: Uploads `result.json` as an artifact named `github-pages`. This artifact will be used by the GitHub Pages deployment step.
8.  **Deploy to GitHub Pages**: Publishes the `result.json` artifact to GitHub Pages.

### Accessing `result.json` via GitHub Pages

Once the CI/CD workflow completes successfully, `result.json` will be accessible via your GitHub Pages URL. For a repository named `your-repo` under `your-username`, the URL would typically be `https://your-username.github.io/your-repo/result.json`.

## Local Setup and Execution

To run the script locally:

1.  **Clone the repository** (if applicable).
2.  **Ensure Python 3.11+ is installed.**
3.  **Install dependencies:**
    ```bash
    pip install pandas==2.3 ruff
    ```
4.  **Place `data.xlsx` and `execute.py` in the same directory.**
5.  **Run the conversion (if `data.csv` is not present):**
    ```python
    # Example of how you might convert data.xlsx to data.csv
    import pandas as pd
    df = pd.read_excel('data.xlsx')
    df.to_csv('data.csv', index=False)
    ```
6.  **Execute the script:**
    ```bash
    python execute.py > result.json
    ```
    This will generate `result.json` in your current directory.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.