# 📊 Financial Health Analysis Dashboard
### An Interactive Power BI Project for Financial Performance, Profitability, Cash Flow & Forecasting

---

## 📌 Project Overview

The **Financial Health Analysis Dashboard** is an end to end Business Intelligence and Financial Analytics project developed using Microsoft Power BI.

The project focuses on analyzing the financial health and business performance of 12 companies using historical financial statement data from 2009 to 2023.

It provides insights into revenue growth, profitability, financial ratios, shareholder equity, cash flow performance, and future financial trends.

The project also incorporates a **2024–2026 financial forecasting model** using Linear Regression to explore potential future financial performance.

The primary objective is to transform raw financial datasets into meaningful business insights through data cleaning, financial calculations, analytical reporting, and interactive Power BI visualizations.

---

## 🎯 Project Objectives

- Analyze financial performance across multiple companies.
- Evaluate revenue, gross profit, net income, and EBITDA.
- Measure profitability using financial ratios.
- Examine liquidity and debt to equity positions.
- Analyze operating, investing, and financing cash flows.
- Identify loss making companies and negative cash flow observations.
- Forecast financial performance for 2024–2026.
- Develop an interactive dashboard to support data-driven business decisions.

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| DAX | Financial KPIs and calculated measures |
| Power Query | Data cleaning and transformation |
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation |
| Excel / CSV | Dataset management |
| Linear Regression | Financial forecasting |

---

## 📂 Project Structure

```text
Financial-Health-Analysis-Dashboard/
│
├── Cleaned_Data/
│   ├── Cash_Flow.csv
│   ├── Company_Master.csv
│   ├── Date_Year.csv
│   ├── Financial_Performance.csv
│   ├── Financial_Position.csv
│   ├── Financial_Ratios.csv
│   └── Forecast_Series.csv
│
├── PowerBI/
│   └── Financial_Health_Dashboard.pbix
│
├── Reports/
│   ├── Financial_Health_Analysis_Report.docx
│   └── Business_Insights_Report.docx
│
└── README.md
```

---

## 📊 Dashboard Features

### 1. Financial Performance Analysis

- Total Revenue
- Gross Profit
- Net Income
- EBITDA
- Earnings Per Share (EPS)
- Revenue Growth Analysis
- Company-wise Performance Comparison

### 2. Profitability Analysis

- Gross Profit Margin
- Net Profit Margin
- Return on Equity (ROE)
- Return on Assets (ROA)
- Return on Investment (ROI)
- Company-wise Profitability Comparison

### 3. Financial Position Analysis

- Current Ratio
- Debt to Equity Ratio
- Shareholder Equity
- Liquidity Analysis
- Financial Leverage Analysis

### 4. Cash Flow Analysis

- Cash Flow from Operating Activities
- Cash Flow from Investing Activities
- Cash Flow from Financing Activities
- Operating Cash Flow to Net Income Ratio
- Company-wise Cash Flow Comparison

### 5. Financial Forecasting

The project includes a financial forecasting model covering:

- Revenue Forecast
- Gross Profit Forecast
- Net Income Forecast
- EBITDA Forecast
- Operating Cash Flow Forecast

**Forecasting Period:** 2024–2026

**Methodology:** Ordinary Least Squares (OLS) Linear Trend Regression, calculated separately for eligible companies and financial metrics.

---

## 📈 Key Project Statistics

| Metric | Result |
|---|---:|
| Companies Analyzed | 12 |
| Historical Company-Year Records | 161 |
| Total Revenue | 12,213,879 |
| Total Gross Profit | 6,018,738 |
| Total Net Income | 1,976,534 |
| Total EBITDA | 3,248,018 |
| Aggregate Net Profit Margin | 16.2% |
| Dashboard Pages | 2 |
| DAX Measures | 43 |
| Active Data Relationships | 10 |

---

## 🔍 Key Business Insights

### Financial Performance
- Apple leads in cumulative revenue, with approximately 2.97 million.
- Amazon ranks second in cumulative revenue, with approximately 2.64 million.
- Revenue growth reached 25.1% in 2021 before slowing to 8.7% in 2022.

### Profitability
- Microsoft demonstrates the highest average net profit margin at 27.4%.
- Google follows with an average net profit margin of 22.9%.
- A total of 25 company-year observations report negative net income.

### Financial Position
- NVIDIA has the highest average current ratio at 5.07.
- Google demonstrates a low positive debt to equity ratio of 0.05.

### Cash Flow
- Operating cash flow is approximately 1.69 times net income in aggregate.
- 16 company year observations report negative operating cash flow.
- Cash flow analysis highlights differences in cash generation across companies.

### Forecasting
- The modelled 2026 revenue forecast reaches approximately 2,136,896.
- This represents approximately 30.4% growth compared with comparable 2022 actual revenue.
- The forecasting model provides directional financial scenarios rather than guaranteed financial outcomes.

---

## 🔮 Forecasting Methodology

The forecasting model uses an Ordinary Least Squares (OLS) linear trend approach.

Historical financial data is used to estimate future values for five key financial metrics:

1. Revenue
2. Gross Profit
3. Net Income
4. EBITDA
5. Operating Cash Flow

The model generates projections for 2024, 2025, and 2026.

Forecast values are clearly separated from historical actual values to maintain transparency and avoid confusion.

**Note:** Forecasts are based on historical trends and do not incorporate management guidance, macroeconomic changes, or unexpected market conditions. Therefore, they should be interpreted as directional scenarios, not guaranteed predictions.

---

## 📁 Project Files & Resources

The complete project package is available through Google Drive.

It includes:

- Power BI Dashboard (.pbix)
- Seven cleaned and structured CSV datasets
- Financial Health Analysis Report
- Business Insights Report

### 🔗 Access the Complete Project

📂 **[View Complete Financial Health Analysis Dashboard – Google Drive](https://drive.google.com/drive/folders/19C2TbNqmJqyFAu4v9Vi0ehMZBnlgffoe?usp=sharing)**

---

## 📑 Project Deliverables

| Deliverable | Description |
|---|---|
| Power BI Dashboard | Interactive financial analytics dashboard |
| Cleaned Datasets | Structured and processed financial data |
| Financial Analysis Report | Detailed financial performance analysis |
| Business Insights Report | Business findings and recommendations |
| README Documentation | Project overview and technical documentation |

---

## ⚠️ Data Limitations

- The dataset contains 12 companies with different historical coverage periods.
- 2023 contains data for only Microsoft and NVIDIA, so 2022 is used for broadly comparable company level aggregate analysis.
- The dataset does not contain complete Total Assets, Total Liabilities, or Cash Balance information.
- Sears Holdings (SHLDQ) has historical data only up to 2018 and is excluded from forecasting.
- Forecasting is based on historical linear trends and does not include external economic or management guidance.
- Missing source values have not been artificially imputed.

---

## 💡 Business Value

This project demonstrates how financial analytics and business intelligence tools can transform complex financial datasets into actionable business insights.

It helps identify financial performance trends, evaluate profitability, understand cash flow patterns, compare company performance, and explore potential future financial scenarios.

The dashboard also demonstrates the importance of data quality, transparent financial calculations, and meaningful visual storytelling in business decision-making.

---

## 👩‍💻 Author

**Sabiha Parveen**

Aspiring Data Analyst | AI & ML Enthusiast

**Technical Skills:**
- Python
- SQL
- Microsoft Power BI
- DAX
- Excel
- Pandas
- NumPy
- Data Analytics
- Data Visualization
- Financial Analysis

---

⭐ **If you find this project interesting, feel free to explore the repository and share your feedback!**

**Thank you for visiting my project.**
