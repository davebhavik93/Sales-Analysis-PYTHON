# Sales Analysis | Python and Pandas

A beginner-level sales analysis project using Python, Pandas and Matplotlib. The notebook loads the CSV stored in this repository, calculates summary metrics and creates visualizations.

## Business objective

A small business wants a quick view of sales activity by product and month. This project demonstrates how an analyst can load a structured sales file, validate its fields, calculate revenue metrics and summarize product performance.

## Dataset

- **File:** `Sales_Analytics/data/sales_data.csv`
- **Records:** 6
- **Columns:** Date, Product, Category, Quantity, Price and Revenue.
- **Coverage:** January–March 2026.
- **Scope:** A small practice dataset, not a representative sample of a real retail business.

## Tools

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Current sample results

Calculated from the six rows in the committed CSV:

| Metric | Result |
|---|---:|
| Transactions | 6 |
| Units sold | 22 |
| Revenue | $13,700 |
| Average revenue per transaction | $2,283.33 |

Revenue by product:

| Product | Revenue |
|---|---:|
| Laptop | $7,000 |
| Mobile | $5,500 |
| Tablet | $1,200 |

Because the dataset contains only six rows, these figures demonstrate the workflow and should not be treated as reliable business-wide trends.

## Project structure

```text
PYTHONPROJECT1/
└── Sales_Analytics/
    ├── data/
    │   └── sales_data.csv
    ├── notebooks/
    │   └── Sales_Analysis.ipynb
    └── reports/
```

## How to run

1. Install Python 3.
2. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `Sales_Analytics/notebooks/Sales_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Run the notebook from top to bottom. It reads the repository CSV using a relative path and does not depend on a local Windows directory.

## Analysis workflow

1. Load the CSV with Pandas.
2. Inspect column names, data types and missing values.
3. Convert dates and numeric fields to suitable types.
4. Validate revenue against quantity multiplied by price.
5. Calculate transaction, quantity and revenue KPIs.
6. Summarize revenue by product and month.
7. Visualize product and monthly revenue.

## Limitations and next steps

- Six records are not enough to make broad claims about customer or product behaviour.
- The current sample contains only one product category.
- The next iteration should use a larger, documented dataset and add data-quality tests, category comparisons and a short business recommendation.

## Project file

[Open the Jupyter Notebook](Sales_Analytics/notebooks/Sales_Analysis.ipynb)
