# ⚡ EV Market Analysis Dashboard

An end-to-end Electric Vehicle (EV) Market Analysis project built using SQL, Power BI, and Data Analytics techniques to uncover insights into EV sales performance, battery technology, customer ratings, market trends, and brand competitiveness.

---

## 📌 Project Overview

The Electric Vehicle industry is rapidly transforming the global automotive market. This project analyzes EV market data to identify:

- Top-performing EV brands and models
- Sales trends and market growth
- Battery and range performance
- Customer satisfaction analysis
- Revenue and market share insights
- Geographic distribution of EV manufacturers

The findings are visualized through an interactive Power BI dashboard with dynamic filtering and vehicle-level exploration.

---

## 🎯 Business Objectives

- Analyze EV sales performance across brands.
- Identify top-selling electric vehicles.
- Compare battery capacity and driving range.
- Evaluate customer ratings and satisfaction.
- Discover market share leaders.
- Create an interactive dashboard for business decision-making.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|--------|---------|
| SQL Server | Data Analysis |
| Power BI | Dashboard Development |
| Excel / CSV | Data Source |
| DAX | KPI Calculations |
| Power Query | Data Transformation |

---

## 📂 Dataset Features

The dataset contains information such as:

- Brand
- Model
- Price
- Battery Capacity (kWh)
- Driving Range (Miles)
- Annual Sales
- Customer Rating
- Market Segment
- Country of Origin
- Vehicle Specifications

---

## 📊 Dashboard Features

### 🚗 Dynamic Vehicle Explorer

Select any vehicle from the vehicle selector panel to dynamically update:

- Vehicle Image
- Price
- Battery Capacity
- Driving Range
- Annual Sales
- Customer Rating
- Specifications

---

### 📈 KPI Cards

Key Performance Indicators include:

- Total EV Models
- Total Market Sales
- Average Battery Capacity
- Average Driving Range
- Average Customer Rating

---

### 📉 Sales Analysis

- Top Selling Models
- Brand-wise Sales Performance
- Annual Sales Trends
- Revenue Analysis

---

### 🌎 Market Insights

- Market Share by Brand
- Country-wise EV Distribution
- Segment Analysis
- Brand Competitiveness

---

### 🤖 AI Insights

Advanced calculated measures provide:

- Best Performing Vehicle
- Highest Rated EV
- Longest Range Vehicle
- Market Leaders
- Sales Growth Indicators

---

## 📷 Dashboard Preview

### Overview Page

- Dynamic KPI Cards
- Market Share Analysis
- Sales Trends
- Vehicle Performance Metrics

### Vehicle Detail Page

- Vehicle Image
- Specifications
- Battery Analysis
- Rating Comparison
- Competitor Comparison

---

## 📌 SQL Analysis Performed

### Top Selling Models

```sql
SELECT model,
       SUM(annual_sales_units) AS total_sales
FROM ev_data
GROUP BY model
ORDER BY total_sales DESC;
```

### Market Share Analysis

```sql
SELECT brand,
       SUM(annual_sales_units) AS sales,
       ROUND(
          100.0 * SUM(annual_sales_units) /
          SUM(SUM(annual_sales_units)) OVER(),
          2
       ) AS market_share
FROM ev_data
GROUP BY brand;
```

### Revenue Analysis

```sql
SELECT brand,
       SUM(price_usd * annual_sales_units) AS revenue
FROM ev_data
GROUP BY brand;
```

---

## 📈 Key Insights

- Identified leading EV manufacturers by sales volume.
- Determined highest-rated electric vehicles.
- Compared battery performance across brands.
- Analyzed customer preferences and market segments.
- Evaluated vehicle value using price-to-range ratios.

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/CodeWithMalik1/Ev_Market_Analysis.git
```

### Open Power BI Dashboard

```text
EV_Market_Analysis.pbix
```

### Load Dataset

```text
EV_Dataset.csv
```

### Refresh Data

Click:

```text
Home → Refresh
```

---

## 📊 Project Outcomes

✔ Interactive Power BI Dashboard

✔ Advanced SQL Analysis

✔ Dynamic Vehicle Filtering

✔ Market Share Insights

✔ Sales Trend Analysis

✔ Customer Rating Analysis

✔ Business Intelligence Reporting

---

## 🔮 Future Enhancements

- EV Sales Forecasting using Machine Learning
- Charging Station Analysis
- Predictive Demand Modeling
- Real-Time Data Integration
- Advanced AI Insights

---

## 👨‍💻 Author

**Malik Mohammed**

- Data Analyst
- Power BI Developer
- SQL Developer

GitHub:
https://github.com/CodeWithMalik1

---

## ⭐ If you found this project useful, please give it a star!
