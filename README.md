# 💰 Sales & Profit Analysis — Superstore

> End-to-end EDA on **9,994 orders across 49 states, 4 regions, and 3 categories** — uncovering **$2,86,397 in profit patterns** using Python and Power BI.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![PowerBI](https://img.shields.io/badge/PowerBI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

---

## 📌 Project Overview

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the Superstore Sales dataset — a real-world retail dataset with 9,994 orders across 49 US states. The analysis uncovers profit drivers, regional performance gaps, product category trends, and discount impact on profitability — presented through Python visualizations and an interactive Power BI dashboard.

---

## 🎯 Problem Statement

Retail businesses often struggle to identify which regions, products, and customer segments are profitable vs loss-making. This analysis answers critical business questions:
- Which regions and states generate the most profit?
- Which product categories are most/least profitable?
- How does discounting impact profit margins?
- Which customer segments drive the most revenue?

---

## 📊 Dataset Summary

| Metric | Value |
|--------|-------|
| **Total orders** | 9,994 |
| **Total Sales** | $22,97,200 |
| **Total Profit** | $2,86,397 |
| **Unique products** | 1,850 |
| **Unique customers** | 793 |
| **States covered** | 49 |
| **Regions** | 4 (West, East, Central, South) |
| **Categories** | 3 (Office Supplies, Furniture, Technology) |
| **Null values** | 0 (perfectly clean dataset) |
| **Date range** | 2017 |

**Features:**
`Order ID` `Order Date` `Ship Date` `Ship Mode` `Customer Name` `Segment` `Region` `State` `Category` `Sub-Category` `Product Name` `Sales` `Quantity` `Discount` `Profit`

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Matplotlib & Seaborn | EDA visualizations |
| Power BI | Interactive business dashboard |
| Jupyter Notebook | Development environment |

---

## 🔍 Project Workflow

```
Raw Data → EDA → Regional Analysis → Category Analysis → Discount Impact → Profit Insights → Power BI Dashboard
```

### 1. Data Overview & Cleaning
- Loaded 9,994 order records across 21 columns
- Confirmed **zero null values** — no cleaning required
- Parsed date columns and created time-based features

### 2. Sales & Profit Analysis
- Total revenue: **$22,97,200** across all orders
- Total profit: **$2,86,397** (~12.5% profit margin)
- Identified top-performing and loss-making products

### 3. Regional Performance
| Region | Orders | Insight |
|--------|--------|---------|
| West | 3,203 | Highest order volume |
| East | 2,848 | Second highest |
| Central | 2,323 | Lowest profit margin |
| South | 1,620 | Lowest volume |

### 4. Category Analysis
| Category | Orders | Insight |
|----------|--------|---------|
| Office Supplies | 6,026 | Highest volume, moderate margin |
| Furniture | 2,121 | Highest revenue, lowest margin |
| Technology | 1,847 | Highest profit margin |

### 5. Discount Impact Analysis
- High discounts (>30%) consistently result in **negative profit margins**
- Technology category maintains profitability even with moderate discounts
- Furniture category shows the highest discount-to-loss correlation

---

## 💡 Key Business Insights

- 🏆 **West region** generates the highest total sales and profit
- ⚠️ **Central region** has the worst profit margin despite moderate sales volume
- 💻 **Technology** is the most profitable category per order
- 🪑 **Furniture** — high sales but frequently sold at a loss due to high discounts
- 📦 **Office Supplies** — highest volume but thin margins; needs pricing review
- 🎯 Discounts above **30%** are a major profit killer across all categories
- 👥 **Corporate segment** drives the highest average order value

---

## 📁 Project Structure

```
sales-profit-analysis/
│
├── data/
│   └── Superstore.csv              # Raw dataset (9,994 orders)
│
├── notebooks/
│   └── sales_profit_analysis.ipynb # Main EDA notebook
│
├── dashboard/
│   └── superstore_dashboard.pbix   # Power BI dashboard
│
├── plots/                          # Saved visualization charts
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Tania94-hub/sales-profit-analysis.git

# 2. Navigate to the project folder
cd sales-profit-analysis

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 4. Launch Jupyter Notebook
jupyter notebook notebooks/sales_profit_analysis.ipynb
```

---

## 📈 Results Summary

```
✅ Total Orders Analyzed   : 9,994
✅ Total Sales             : $22,97,200
✅ Total Profit            : $2,86,397
✅ States Covered          : 49
✅ Regions                 : 4
✅ Product Categories      : 3
✅ Unique Products         : 1,850
✅ Unique Customers        : 793
✅ Null Values             : 0
✅ Dashboard               : Power BI Interactive Report
```

---

## 🙋‍♀️ About the Author

**Tania Banerjee** — Data Analyst with 5+ years of experience at Wipro, skilled in Python, SQL, Power BI, and Business Intelligence.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/tania-banerjee)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Tania94-hub)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:diya1994.banerjee@gmail.com)

---

<p align="center">⭐ If you found this useful, please star the repo! ⭐</p>
<p align="center">Made with ❤️ by Tania Banerjee</p>
