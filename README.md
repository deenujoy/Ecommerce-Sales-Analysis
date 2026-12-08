# 🛒 Ecommerce Sales Analysis Dashboard

An interactive Excel dashboard that summarizes ecommerce sales performance across **payment modes, regions, and stores**, with slicers to filter by **year** and **product category**.

![Dashboard Preview](images/dashboard.png)

---

## 📌 Project Overview

The goal of this project is to turn raw ecommerce transaction data into a clear, one-page dashboard that helps answer questions such as:

- How many sales were made, and what is their total value and cost?
- Which payment mode is customers' favorite?
- Which regions and stores perform best?
- How do results change by year or product category?

---

## 📊 Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Sales (number of orders) | 2,000 |
| Total Value of Sales | 2,174,395 |
| Total Cost | 512,872 |
| Total Stock | 547,704 |
| Total Quantity | 4,964 |

---

## 🧩 Dashboard Components

| Component | Chart Type | What it shows |
|---|---|---|
| **Payment Mode Wise Sale** | Column chart | Number of sales by COD, Credit Card, and PayPal |
| **Region Wise Sale** | Pie chart | Sales distribution across East, North, South, and West |
| **Store Wise Sales** | Bar chart | Sales count for each of the 20 stores (STORE0 to STORE19) |
| **Years (Order_Date) slicer** | Slicer | Filter the dashboard by 2023, 2024, or 2025 |
| **Category slicer** | Slicer | Filter by Beauty, Clothing, Electronics, Home, or Sports |

---

## 🔍 Key Insights

- **Payment modes:** PayPal leads with 695 sales, followed by COD (660) and Credit Card (645). The split is fairly even, so no single mode dominates.
- **Regions:** North (596), East (590), and South (581) are almost equal, while **West is far behind with 233 sales**, which makes it the biggest opportunity for growth.
- **Stores:** STORE8 is the top performer with 127 sales, followed by STORE3 (114) and STORE17 (110). STORE5 has the fewest sales (83).
- Sales across stores range from 83 to 127, showing relatively balanced performance with a few clear leaders.

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**
- Data cleaning and preparation
- **Pivot Tables** for aggregation
- **Pivot Charts** (column, pie, bar)
- **Slicers** for interactive filtering
- Dashboard layout and formatting (KPI cards, themed design)

---

## 📁 Repository Structure

```
Ecommerce-Sales-Analysis/
│
├── Ecommerce_Sales_Analysis.xlsx   # Dashboard workbook (data, pivots, charts)
├── images/
│   └── dashboard.png               # Dashboard screenshot
└── README.md
```


## 👤 Author

**Deenu Joy**
Data Analyst


