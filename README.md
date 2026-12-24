# Sales Analysis | Python, Pandas and Matplotlib

## Project overview

This beginner-level data analysis project uses Python to explore a small sales dataset. The Jupyter Notebook loads the CSV file, checks the data, validates revenue calculations, summarizes sales and creates visualizations.

The project demonstrates a repeatable analysis workflow rather than making broad claims about a real business.

## Business objective

Explore how sales revenue and sales volume vary by product and month in the sample dataset.

## Business questions

- What are the total revenue and units sold in the sample?
- Which product contributes the most revenue?
- How does revenue vary across the three months?
- Are the recorded revenue values consistent with quantity multiplied by price?

## Dataset

- **File:** [sales_data.csv](Sales_Analytics/data/sales_data.csv)
- **Records:** 6 transactions
- **Date range:** January–March 2026
- **Fields:** Date, Product, Category, Quantity, Price and Revenue
- **Category coverage:** Electronics only
- **Products:** Laptop, Mobile and Tablet

This is a small, illustrative practice dataset. It is not large or diverse enough to represent overall retail performance.

## Tools and skills demonstrated

- Python
- Pandas for data loading, cleaning and analysis
- Matplotlib for visualizations
- Jupyter Notebook
- CSV file handling using a relative path
- Data type inspection and conversion
- Missing-value checks
- Revenue validation (Quantity × Price)
- Grouping, aggregation and KPI calculation

## Key results from the sample

The notebook's source dataset contains the following results:

| Metric | Result |
|---|---:|
| Transactions | 6 |
| Units sold | 22 |
| Total revenue | $13,700 |
| Average revenue per transaction | $2,283.33 |

### Revenue by product

| Product | Revenue |
|---|---:|
| Laptop | $7,000 |
| Mobile | $5,500 |
| Tablet | $1,200 |

Laptop has the highest revenue in this six-transaction sample.

### Revenue by month

| Month | Revenue |
|---|---:|
| January 2026 | $4,500 |
| February 2026 | $4,200 |
| March 2026 | $5,000 |

March has the highest revenue among the three months in this sample. These results describe only the six records in the included CSV.

## Analysis workflow

1. Load the CSV dataset into a Pandas DataFrame.
2. Inspect the dataset structure, data types and missing values.
3. Convert the date and numeric columns to appropriate data types.
4. Validate the revenue values against quantity multiplied by price.
5. Calculate sales KPIs, including revenue and units sold.
6. Group sales by product and month.
7. Create charts to communicate the product and monthly summaries.

## Repository structure

```text
Sales-Analysis-PYTHON/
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

1. Download or clone this repository.
2. Install Python 3.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open [Sales_Analysis.ipynb](Sales_Analytics/notebooks/Sales_Analysis.ipynb) in Jupyter Notebook, JupyterLab or VS Code.
5. Run the notebook cells from top to bottom.

The notebook uses the CSV stored in the repository and is designed to avoid machine-specific file paths.

## Limitations and future improvements

- Six transactions are too few to support reliable business-wide conclusions.
- The dataset contains only one category and three products.
- Customer information, discounts, returns, costs and profit are not included.
- The three-month period is too short to identify dependable seasonal patterns.

A stronger next version should use a larger dataset covering more dates, products, categories and customers. Additional analysis could include profit, customer segments, repeat purchases and comparisons across product categories.

## Project files

- [Jupyter Notebook](Sales_Analytics/notebooks/Sales_Analysis.ipynb)
- [Source CSV dataset](Sales_Analytics/data/sales_data.csv)
- [Python dependencies](requirements.txt)
