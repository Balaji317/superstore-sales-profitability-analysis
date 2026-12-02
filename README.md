# superstore-sales-profitability-analysis
# Superstore Sales, Margin & Discount Analysis

End-to-end retail data analysis project using **Python (`pandas`, `sqlite3`, `matplotlib`, `seaborn`)** in Google Colab and **Microsoft Excel** to uncover margin leakage, discounting impact, and regional/sub-category performance across `9,994` transaction records.

## Key Findings
- **Overall Performance:** `$2,297,200.86` total sales and `$286,397.02` total profit (`12.47%` overall profit margin), with `1,871` out of `9,994` line items (`18.72%`) generating losses.
- **Discounting & Margin Erosion:** Orders with `0%` discount achieve a `29.51%` profit margin, whereas medium (`21%–40%`) and heavy (`>40%`) discounts turn unprofitable (`-15.30%` and `-77.40%` margins respectively).
- **Loss-Making Sub-Categories:** **Tables** (`-$17,725.48`), **Bookcases** (`-$3,472.56`), and **Supplies** (`-$1,189.10`) drag down profitability, while **Copiers** (`+$55,617.82`), **Phones** (`+$44,515.73`), and **Accessories** (`+$41,936.64`) lead profit.

## Visual Summary
![Superstore Insights](superstore_insights.png)

## Repository Contents
- `Superstore_Sales_Profitability_Analysis.ipynb` — Data cleaning, feature engineering, SQL queries (`SQLite`), and visualizations.
- `Superstore_Analysis_Report.xlsx` — Cleaned dataset table, SQL summary sheets, and Pivot Tables/charts.
- `Screenshot 2026-12-02` — Sub-category profit and discount-tier margin chart.
