# E-Commerce Sales Performance Dashboard 📊

An interactive, multi-page Power BI report analysing end-to-end sales performance for an e-commerce business — covering sales targets, customer demographics, order trends, and geographic distribution.

---

## 📁 Project Structure

```
ecommerce-sales-powerbi/
│
├── E-Commerce_orders.pbix       # Power BI report file
├── screenshots/
│   ├── page1_sales_overview.png
│   ├── page2_customer_orders.png
│   ├── page3_trend_analysis.png
│   └── page4_geo_map.png
└── README.md
```

---

## 📌 Dashboard Pages

### Page 1 — Sales Overview
- Sales POC target achievement (Target Met vs Exceeded)
- 2023 Sales Target breakdown by team (Alpha, Beta, Gamma, Delta, Epsilon)
- Sales vs Target by Sales Manager (combo chart)
- Customer-level sales matrix by country
- Average Sales Difference KPI card

### Page 2 — Customer & Order Analysis
- Monthly order count and order value trends
- Order value and Sales POC distribution by product category
- Customer count by category and gender
- Average age by category
- Order source channel mix (App / Website / WhatsApp) by country
- Geographic maps: customer count and average order value by country

### Page 3 — Sales Trend (Filtered View)
- Interactive slicers: Sales Manager, Sales POC, Sales Team, Date Range
- KPI gauge: Actual vs Target sales with % gap
- Average Total Sales vs Average Total Target over time

### Page 4 — Geographic Breakdown
- Pie-chart map showing order value by country and sales manager
- Full manager-level sales matrix across all 14 countries

---

## 📊 Key Metrics & Findings

| Metric | Value |
|---|---|
| Total Sales (2023) | ~₹12.27M |
| Annual Sales Target | ~₹12.6M |
| Target Gap | -21.73% (avg per POC) |
| Top Sales Manager | Noah Meier (₹1.40M) |
| Top Country by Sales | USA (₹4.27M) |
| Top Country by Orders | USA |
| Dominant Order Channel | Website + App |

---

## 🛠 Tools & Techniques

- **Power BI Desktop** — report design and publishing
- **DAX** — custom measures including:
  - `% Target Completion`
  - `Sales Difference` (Actual − Target)
  - `Average Order Value`
  - `YoY Sales Trend`
- **Data Modelling** — relationships across orders, customers, sales hierarchy
- **Power Query** — data cleaning and transformation

---

## 💡 Business Insights

- Overall sales trailed the 2023 annual target by **21.73%**, with most POCs in the "Target Not Met" bucket.
- **Noah Meier** leads all managers at ₹1.40M in total sales, nearly 3× the average.
- **USA and France** are the top two markets, contributing the majority of global revenue.
- **Website and App** are the dominant order channels across all 14 countries; WhatsApp has a visible but smaller share.
- Customer age is relatively consistent across product categories (avg ~53–55 years), suggesting a mature buyer base.
- **Category D** generates the highest order value despite not leading in order volume.

---

## 👤 Author

**D Santosh Achary** — Data Analyst  
acharydsantosh@gmail.com
