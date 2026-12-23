# Sales Analysis | Python and Pandas

A reproducible beginner-level data analysis project using Python, Pandas and Matplotlib. The notebook reads the CSV committed to this repository, checks data quality, calculates sales KPIs and visualizes product and monthly revenue.

## Business question

How do revenue and sales volume vary across products and months in the sample sales dataset?

## Dataset

- **Source:** [sales_data.csv](Sales_Analytics/data/sales_data.csv)
- **Rows:** 6 transactions
- **Fields:** Date, Product, Category, Quantity, Price and Revenue
- **Coverage:** January–March 2026
- **Scope:** A small practice dataset containing only Electronics transactions. It demonstrates an analysis workflow, not broad business trends.

## Tools and skills demonstrated

- Python, Pandas and Matplotlib
- Loading CSV data with relative paths
- Inspecting data types and missing values
- Converting dates and numeric columns
- Validating revenue against quantity × price
- Grouping, aggregating and calculating KPIs
- Creating product and monthly revenue visualizations

## Project structure

```text
PYTHONPROJECT1/
├── README.md
├── requirements.txt
└── Sales_Analytics/
    ├── data/
    │   └── sales_data.csv
    ├── notebooks/
    │   └── Sales_Analysis.ipynb
    └── reports/
```

## How to run

1. Clone or download this repository.
2. Install Python 3.
3. Install dependencies with `pip install -r requirements.txt`.
4. Open [Sales_Analysis.ipynb](Sales_Analytics/notebooks/Sales_Analysis.ipynb) in Jupyter Notebook, JupyterLab or VS Code.
5. Run the notebook cells from top to bottom. It searches relative paths for the repository CSV and does not require a user-specific Windows path.

## Analysis workflow

1. Load the committed CSV.
2. Inspect dataset structure and missing values.
3. Convert date and numeric fields to suitable types.
4. Check whether recorded revenue equals quantity multiplied by price.
5. Calculate transaction, unit and revenue KPIs.
6. Summarize revenue by product and month.
7. Visualize product and monthly revenue.

## Sample results

The six committed records represent **22 units** and **$13,700 in revenue**. These are sample-level calculations only; the notebook recalculates the metrics directly from the CSV each time it runs.

## Limitations and next steps

- Six transactions are insufficient for reliable business-wide conclusions.
- All records belong to one category, Electronics.
- The dataset does not include customer details, discounts, returns or product costs.
- A stronger next version would use a larger dataset, add customer and profitability analysis, and publish a Power BI dashboard.

## Project files

- [Analysis notebook](Sales_Analytics/notebooks/Sales_Analysis.ipynb)
- [Source dataset](Sales_Analytics/data/sales_data.csv)
- [Dependencies](requirements.txt)
