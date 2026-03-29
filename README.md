# 🛒 Chips-Customer-Purchase-Analysis

> Exploratory data analysis of retail chip purchases - uncovering buying patterns across customer life stages and spending tiers.

---

## 📌 Overview

This project analyzes a chips category retail dataset to understand **how different customer segments purchase chips**. Using transactional and demographic data, the analysis segments customers by life stage and price sensitivity, extracts product attributes (brand, pack size), and visualizes purchasing trends to derive actionable business insights.

---

## 📂 Repository Structure

```
chips-customer-purchase-analysis/
│
├── customer_purchase_analysis.ipynb   # Main analysis notebook
├── transactions.csv                   # Raw transaction records (3,000 rows)
├── customers.csv                      # Customer demographic data (500 customers)
├── customer_with_transaction.csv      # Merged & cleaned dataset (output)
└── README.md
```

---

## 📊 Datasets

### `transactions.csv`
| Column | Description |
|---|---|
| `DATE` | Transaction date (2023) |
| `CUSTOMER_ID` | Unique customer identifier |
| `PROD_NAME` | Product name (brand + size) |
| `PROD_QTY` | Number of units purchased |
| `TOT_SALES` | Total sales value (AUD) |

### `customers.csv`
| Column | Description |
|---|---|
| `CUSTOMER_ID` | Unique customer identifier |
| `LIFESTAGE` | Customer life stage (e.g., Young Families, Older Singles/Couples) |
| `PREMIUM_CUSTOMER` | Spending tier - Budget, Mainstream, or Premium |

---

## 🔍 Analysis Workflow

1. **Data Loading & Inspection** - Loaded `transactions.csv` (3,000 rows) and `customers.csv` (500 customers); confirmed structure and data types.

2. **Data Quality Checks** - Verified zero missing values across both datasets; confirmed no imputation was required.

3. **Outlier Detection** - Used boxplots to detect outliers in `PROD_QTY`; identified and removed anomalous bulk-purchase records (qty = 20).

4. **Feature Engineering**
   - Extracted `PACK_SIZE` (in grams) from product name using regex
   - Extracted `BRAND` from product name for brand-level analysis

5. **Data Merging** - Joined transaction and customer data on `CUSTOMER_ID` (inner join) to create a unified 3,000-row dataset.

6. **Customer Segmentation Analysis** — Analysed purchasing volume and spend by:
   - `LIFESTAGE` (6 categories: Young Families, Older Families, Older Singles/Couples, etc.)
   - `PREMIUM_CUSTOMER` (Budget, Mainstream, Premium)

7. **Brand Preference Analysis** - Compared brand popularity (Doritos, Red Rock Deli, Smiths, Pringles, Kettle) across segments.

8. **Export** - Saved the cleaned, merged dataset as `customer_with_transaction.csv`.

---

## 📈 Key Findings

- **Young Families** are the most frequent buyers, making up the largest share of both volume and transaction count.
- **Mainstream** customers dominate at 246 out of 500, followed by Budget (147) and Premium (107).
- **Doritos** and **Red Rock Deli** tied as the top brands by transaction count (624 each).
- Pack sizes and brand extraction from product names revealed clear premium vs. mainstream purchasing signals.
- No missing values or structural data issues were found — a clean dataset throughout.

---

## 🧰 Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data manipulation & merging |
| Matplotlib | Visualizations |
| Seaborn | Statistical plots (boxplots) |
| Google Colab | Development environment |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas matplotlib seaborn
```

### Run the Notebook
1. Clone the repository
2. Place `transactions.csv` and `customers.csv` in the root directory
3. Open `customer_purchase_analysis.ipynb` in Jupyter or Google Colab
4. Run all cells sequentially

---

## 💡 Potential Extensions

- Add time-series analysis of monthly sales trends across 2023
- Build a customer lifetime value (CLV) model by segment
- Apply clustering (K-Means) to discover data-driven customer segments
- Create an interactive dashboard using Plotly or Tableau

---

**Amit Yadav**

Built as part of a EDA learning project covering real-world retail analytics scenarios.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/amit-y-3408a2308)

---

## 📄 License

MIT License

Copyright (c) 2025 Amit Yadav

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
