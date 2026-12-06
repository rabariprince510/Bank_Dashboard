# 🏦 Banking Analytics & Performance Dashboard

A Power BI-based Banking Analytics Dashboard designed to analyze banking operations, monitor deposit and loan performance, and evaluate branch-level business performance through interactive visualizations and key performance indicators (KPIs).

The dashboard provides a consolidated view of banking activities, helping users understand deposit growth, loan portfolio performance, transaction trends, and branch-wise performance.

## 📌 Project Overview

This project focuses on analyzing banking data using Microsoft Power BI. It transforms banking-related data into meaningful business insights through interactive dashboards, KPI cards, charts, tables, and filters.

The dashboard is divided into three major analytical sections:

- **Deposits vs Targets:** Analyzes total deposits, deposit targets, achievement percentage, and year-over-year growth.
- **Loan Portfolio:** Monitors the total loan book, active loans, EMI collections, and loan growth.
- **Branch Performance:** Evaluates branch-level transactions, transaction values, deposits, loans, and branch rankings.

The report allows users to filter information by financial year, quarter, month, region, zone, and city.

## 🎯 Project Objectives

- Analyze overall banking deposit performance.
- Compare actual deposits against predefined targets.
- Monitor loan portfolio and EMI collection performance.
- Evaluate transaction trends over time.
- Identify high-performing and low-performing branches.
- Compare banking performance across different regions and zones.
- Track important business KPIs using interactive dashboards.
- Support data-driven business decisions through visual analytics.

## 📊 Dashboard Pages

### 1. Deposits vs Targets

This page focuses on analyzing deposit performance and comparing actual deposits with predefined targets.

**Key Performance Indicators (KPIs):**
- Total Deposits (Cr)
- Deposit Target (Cr)
- Achievement Percentage (%)
- Year-over-Year Growth (%)

**Visualizations:**
- Donut Chart: Deposit distribution by product.
- Line and Clustered Column Chart: Monthly deposit performance compared with deposit targets.
- Map Visualization: City-wise deposit performance.
- Matrix/Table: Branch-wise deposit performance, targets, variance, and achievement percentage.

**Filters:**
- Financial Year
- Quarter
- Month Year
- Region
- Zone
- City

### 2. Loan Portfolio

This page provides insights into the bank's loan portfolio and EMI collection performance.

**Key Performance Indicators (KPIs):**
- Total Loan Book (Cr)
- Active Loans
- EMI Collection (Cr)
- Loan Growth (%)

**Visualizations:**
- Treemap: Loan distribution by product.
- Line Chart: Monthly EMI collection trends.
- Clustered Bar Chart: Loan book comparison across product categories.
- Matrix/Table: Branch-wise loan book, EMI collection, and EMI-to-outstanding percentage.

**Filters:**
- Financial Year
- Quarter
- Month Year
- Region
- Zone
- City

### 3. Branch Performance

This page focuses on evaluating the operational and financial performance of different bank branches.

**Key Performance Indicators (KPIs):**
- Total Transactions
- Total Transaction Value (Cr)
- Average Transactions per Branch
- Total Branches

**Visualizations:**
- Donut Chart: Transaction distribution by transaction type.
- Line Chart: Monthly transaction trends.
- Clustered Column Chart: Deposit and loan comparison by region.
- Table: Branch ranking with deposits, loan book, transaction count, and achievement percentage.

**Filters:**
- Financial Year
- Quarter
- Month Year
- Region
- Zone
- City

## 📈 Key Business Metrics

| Metric | Description |
|---|---|
| Total Deposits | Total deposit amount collected by the bank |
| Deposit Target | Target deposit amount |
| Achievement % | Percentage of deposit target achieved |
| YoY Growth % | Year-over-year deposit growth |
| Total Loan Book | Total outstanding loan portfolio |
| Active Loans | Number of active loans |
| EMI Collection | Total EMI amount collected |
| EMI to Outstanding % | EMI collection relative to outstanding loans |
| Loan Growth % | Growth in the loan portfolio |
| Total Transactions | Total number of banking transactions |
| Transaction Value | Total monetary value of transactions |
| Avg Txn per Branch | Average transactions per branch |
| Branch Rank | Ranking of branches based on the defined ranking measure |
| Variance | Difference between actual deposits and deposit targets |

## 🗂️ Data Model

The project contains the following tables:

| Table Name | Purpose |
|---|---|
| FactTransactions | Stores transactional data |
| DimBranch | Contains branch-related information |
| DimDate | Contains date and financial calendar information |
| DimProduct | Contains banking product information |
| _Measures | Stores DAX measures used in the dashboard |

The model follows a dimensional data modeling approach, with transaction data supported by branch, date, and product dimensions.

This structure helps organize banking data and supports analysis across multiple business dimensions.

## 🛠️ Tools & Technologies Used

- **Microsoft Power BI Desktop:** Dashboard development and data visualization.
- **Power Query:** Data preparation and transformation.
- **DAX (Data Analysis Expressions):** Creation of calculated measures and KPIs.
- **Data Modeling:** Organization of fact and dimension tables.
- **Interactive Visualizations:** Cards, donut charts, treemaps, line charts, maps, matrices, and slicers.
- **Power BI Theme:** Custom navy-themed dashboard design.

## ⚙️ Power BI Features Implemented

- Interactive dashboard navigation.
- KPI cards for important business metrics.
- Dynamic filtering using slicers.
- Time-based analysis using financial year, quarter, and month.
- Region-wise, zone-wise, and city-wise analysis.
- Product-wise deposit and loan analysis.
- Branch-level performance comparison.
- DAX-based business calculations.
- Custom dashboard theme and formatting.
- Multiple report pages for different analytical requirements.

## 💡 Key Insights & Business Applications

The dashboard can help banking management and analysts:

- Understand whether deposit targets are being achieved.
- Monitor deposit growth over different financial periods.
- Identify products contributing to deposit and loan portfolios.
- Analyze EMI collection performance.
- Compare loan portfolios across banking products.
- Identify branches with strong transaction activity.
- Evaluate regional and branch-level performance.
- Monitor operational and financial KPIs in one place.

## 🚀 How to Run the Project

Follow these steps to explore the dashboard:

1. Download or clone this repository.
2. Locate the `Bank_dashboard.pbix` file.
3. Install Microsoft Power BI Desktop.
4. Open the `.pbix` file using Power BI Desktop.
5. Wait for the report and its data model to load.
6. Navigate between the three dashboard pages.
7. Use the available slicers to filter and analyze banking performance.

**Note:** If the report uses external data sources, configure the required data source connections and refresh the dataset when necessary.

## 📁 Project Structure

```text
Banking-Analytics-Dashboard/
│
├── Bank_dashboard.pbix
│
└── README.md
```

## 🔮 Future Enhancements

- Add customer segmentation and customer behavior analysis.
- Introduce non-performing asset (NPA) analysis.
- Analyze loan default and repayment trends.
- Add customer demographic analysis.
- Implement advanced time-intelligence calculations.
- Publish the dashboard to Power BI Service.
- Configure scheduled dataset refresh.
- Introduce row-level security (RLS) for branch-level access.

## 👨‍💻 Project Information

**Project Name:** Banking Analytics & Performance Dashboard

**Technology:** Microsoft Power BI

**File Format:** `.pbix`

**Domain:** Banking & Financial Analytics

**Project Type:** Business Intelligence & Data Visualization

---

# Screenshots of the project is given below:

<img width="1366" height="768" alt="Screenshot (521)" src="https://github.com/user-attachments/assets/9315212d-1c40-46a3-8fda-408ba23cdfbf" />
<img width="1366" height="768" alt="Screenshot (522)" src="https://github.com/user-attachments/assets/a1e06190-40e5-49e3-a6b2-0ee3500ba41d" />
<img width="1366" height="768" alt="Screenshot (523)" src="https://github.com/user-attachments/assets/9707fbc3-6a38-4f05-b366-c13ae4142b7a" />

# Video of the project is given below:



https://github.com/user-attachments/assets/d5e498e2-9b22-4922-b0e1-5a175aa629de







⭐ If you find this project useful, consider giving this repository a star!

**Developed using Microsoft Power BI.**
