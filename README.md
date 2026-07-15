# synent-task5-Sales_Data_Analysis-naheelqunaibi
# Sales Data Analysis: Superstore Business Performance

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrame-150458?logo=pandas)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Data%20Visualization-3776AB?logo=seaborn)](https://seaborn.pydata.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle)](https://www.kaggle.com/)

## Project Overview

This project conducts an in-depth **Sales Data Analysis** using the **Superstore Sales Dataset** from Kaggle. The primary objective is to analyze business performance by identifying monthly revenue trends, top-selling products, and profit drivers. The analysis provides actionable business insights supported by clear data visualizations.

**Key Objectives:**
*   To analyze **monthly revenue trends** and identify seasonal patterns.
*   To determine **top-selling product categories and sub-categories**.
*   To perform a comprehensive **profit analysis** across categories and products.
*   To investigate the **impact of discounts** on profitability.
*   To generate a **business insights report** with data-driven recommendations.

## Dataset

The analysis is based on the **Superstore Sales Dataset**, which contains over 10,000 order records with the following key fields:

*   **Order Date & Ship Date**: Dates of order and shipment.
*   **Ship Mode**: Shipping method (e.g., Standard Class, First Class).
*   **Customer Segment**: Consumer, Corporate, Home Office.
*   **Product Category & Sub-Category**: Product classification (e.g., Technology, Furniture, Office Supplies).
*   **Sales & Quantity**: Revenue and units sold per order.
*   **Discount**: Discount applied to each order.
*   **Profit**: Profit generated per order.

## Key Findings

### Monthly Revenue Trends
*   A clear **seasonal pattern** is observed, with **December** consistently outperforming the annual average.
*   Revenue shows a **steady growth** trend from 2011 to 2014.
*   **Highest revenue month**: November 2026 ($118,455)
*   **Lowest revenue month**: February 2023 ($4,520)

### Top-Selling Products
*   **Top Category by Revenue**: Technology ($839,893)
*   **Top Sub-Category by Revenue**: Chairs ($335,768)
*   **Revenue vs Quantity**: High-revenue sub-categories like **Chairs, Phones, and Copiers** generate significant sales volume, while niche sub-categories like **Machines** have higher average order values but lower quantity.

### Profit Analysis
*   **Total Profit**: $292,296.81
*   **Most Profitable Category**: Technology ($146,543)
*   **Least Profitable Category**: Furniture ($19,730)
*   **Best Sub-Category (Profit)**: Copiers ($56,094)
*   **Worst Sub-Category (Loss)**: Tables (-$17,753)

### Impact of Discounts
*   **Correlation between Discount and Profit**: -0.22 (Strong Negative)
*   Higher discounts significantly reduce profit margins. Orders with **20%+ discounts** show a sharp decline in average profit.
*   **Strategic recommendation**: Optimize discount strategies to protect profit margins.

### Monthly Profit Trends
*   Monthly profit shows **significant volatility**, with some months generating high profit and others incurring losses.
*   **Highest profit month**: December 2025 ($17,926)
*   **Lowest profit month**: January 2024 (-$3,190)

## Technologies Used

*   **Python 3.8+** – Core programming language.
*   **Pandas** – Data manipulation and analysis.
*   **Seaborn** – Statistical data visualization.
*   **Matplotlib** – Creating custom plots.
*   **NumPy** – Numerical operations.
*   **KaggleHub** – Downloading the dataset directly from Kaggle.

    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
