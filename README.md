# Online Retail II: Sales and Customer Analysis

SQL-driven analysis of two years of transactions (Dec 2009 – Dec 2011) from a UK-based online gift wholesaler: data cleaning, sales trends, customer behavior, and RFM customer segmentation.

## Data
Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D. Licensed under CC BY 4.0.

The data file is not included in this repository. To run the notebooks, download `online_retail_II.xlsx` from the link above and place it in the project folder.

## Notebooks
| Notebook | Purpose |
|---|---|
| `01_Data_Setup.ipynb` | Loads both Excel sheets (1,067,371 rows) and builds a SQLite database. Run once. |
| `02_Analysis.ipynb` | Data exploration, cleaning, sales overview, customer behavior, and RFM segmentation, mostly in SQL. |

## Key Findings
- **Cleaning:** 94% of rows kept after removing duplicates, cancellations, stock adjustments and non-product codes; two very large cancelled orders were caught during analysis and excluded. 22.6% of rows have no customer ID. These rows are included in sales totals, but customer and RFM metrics cover identified customers only. 
- **Wholesale profile:** about £19.4M in revenue; an average order of ~£491 with ~279 units at £1.76 per unit.
- **Seasonality:** sales build from August to a November peak, as wholesalers stock up for the holidays.
- **Markets:** the UK provides 85% of revenue; export customers place fewer but larger orders.
- **Customers:** a 72.3% repeat purchase rate.
- **RFM:** Champions are 23% of identified customers but generate 70% of their revenue; the At Risk segment holds £1.6M in past revenue, a strong win-back opportunity.

## Tools
SQL (SQLite), Python (pandas, matplotlib), Jupyter notebooks in VS Code