# Task 3 - Data Visualization Dashboard

## Internship Task

This project implements **Task 3: Data Visualization Dashboard** using Python, Pandas, Matplotlib, and Seaborn.

## Objectives

- Create meaningful data visualizations.
- Design bar charts, line charts, pie charts, histograms, and scatter plots.
- Customize charts with titles, labels, legends, and readable formatting.
- Present useful insights through clear visualizations.
- Add a bonus heatmap for region/category comparison.

## Dataset

The project contains `data/sales_data.csv` with 300 sales transactions.

### Columns

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Date | Order date |
| Region | Sales region |
| Category | Product category |
| Product | Product name |
| Quantity | Number of items sold |
| Discount | Discount applied |
| Sales | Final sales amount |
| Profit | Profit generated |

The CSV is included in the repository so the project can be reproduced directly.

## Visualizations

1. Bar Chart - Total Sales by Region
2. Line Chart - Monthly Sales Trend
3. Pie Chart - Sales Distribution by Category
4. Histogram - Distribution of Order Sales
5. Scatter Plot - Sales vs Profit
6. Heatmap - Sales by Region and Category

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- VS Code / Jupyter Notebook

## Project Structure

```text
TASK_3_DATA_VISUALIZATION_DASHBOARD/
│
├── data/
│   └── sales_data.csv
│
├── src/
│   └── dashboard.py
│
├── outputs/
│   ├── 01_sales_by_region.png
│   ├── 02_monthly_sales_trend.png
│   ├── 03_sales_by_category.png
│   ├── 04_sales_distribution.png
│   ├── 05_sales_vs_profit.png
│   └── 06_region_category_heatmap.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

### Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd TASK_3_DATA_VISUALIZATION_DASHBOARD
```

### Install libraries

```bash
pip install -r requirements.txt
```

### Run the project

```bash
python src/dashboard.py
```

The charts will be displayed and saved inside the `outputs` folder.

## Insights to Discuss

After running the project, use the charts to discuss:

- Which region has the highest sales.
- Which category contributes the most sales.
- How sales change month by month.
- The distribution of order values.
- The relationship between sales and profit.
- Which region-category combinations perform strongly.

## Author

**Vikas Singh**

B.Tech CSE (AI & ML)

## Internship

**Task 3 - Data Visualization Dashboard**

> Note: The included sales dataset is a reproducible demo dataset created specifically for this internship visualization task.
