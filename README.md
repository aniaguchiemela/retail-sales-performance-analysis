# Retail Sales Performance Analysis (2023)

Analysis of 2023 retail transactions: revenue and quantity by product category, average price per unit, and monthly patterns.

## Dataset
- Source:  https://github.com/YasirAwan4831/week-1-retail-sales-excel-analysis.git
- File: `retail_sales_dataset.csv` (1,000 transactions; 998 dated 2023)
- Not included in this repository. To reproduce, download the file and place it in `data/raw/`.

## Project structure
Retail_Sales/
├── notebooks/ # 01_retail_sales_analysis.ipynb
├── visualizations/ # four charts used in the report
└── reports/ # 01_retail_sales_report.md


## How to run
1. Place `retail_sales_dataset.csv` in `data/raw/`.
2. Install dependencies: `pip install pandas matplotlib`
3. Open the notebook and choose **Restart and Run All**.

## Key findings
- Electronics earns the most revenue (156,875); Clothing sells the most units (894).
- Clothing's average price per unit is lowest (174.03), which explains why its volume does not produce the top revenue.

See `reports/01_retail_sales_report.md` for full findings and limitations.