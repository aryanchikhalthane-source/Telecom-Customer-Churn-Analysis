# 📉 Telecom Customer Churn Analysis – Excel Dashboard

An interactive Excel dashboard that analyzes customer churn for a telecom company. It uses **Pivot Tables, Pivot Charts and Slicers** to show who is leaving, why they leave, and which customer segments are most at risk.

![Dashboard Preview](images/dashboard.png)

> 💡 Save your dashboard screenshot as `images/dashboard.png` in the repo so the preview above displays.

---

## 📌 Project Overview

Customer churn is one of the biggest revenue risks for a telecom business. This project explores a customer dataset of **7,043 records** to answer questions such as:

- How many customers have churned, and what is the overall churn rate?
- Why are customers leaving (competitors, price, service, attitude)?
- Which contract types, internet types, age groups and tenure groups churn the most?
- Which cities contribute the most churn?

---

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total Customers | **7,043** |
| Total Churned Customers | **1,869** |
| Churn Rate | **26.54%** |
| New Joiners | **454** |

---

## 🔍 Key Insights

1. **Competitors are the #1 reason for churn.** 841 of the 1,869 churned customers (about 45%) left for a competitor. Dissatisfaction (321), Attitude (314), Price (211) and Other (182) follow.
2. **Contract type matters a lot.** Month-to-Month customers churn at **45.84%**, compared with **10.71%** for One Year and just **2.55%** for Two Year contracts.
3. **New customers are the most at risk.** Customers in their first 0–6 months churn at about **54.7%**, falling to about **14%** for customers above 24 months.
4. **Fiber Optic users churn the most** among internet types, at about **40.7%**, versus Cable (25.7%) and DSL (18.6%).
5. **Older customers churn more.** Customers above 60 have the highest churn rate (about **36.5%**).
6. **San Diego is the biggest hotspot** with 185 churned customers, more than double the next city, Los Angeles (78).

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**
- **Pivot Tables & Pivot Charts**
- **Slicers** (Gender, Married) for interactive filtering
- **KPI cards** for headline metrics
- **Combo charts** (column + line on a secondary axis) for churn count vs. churn rate
- **Doughnut and bar charts** for category comparisons
- Data cleaning and grouping (Age Group, Tenure Group)

---

## 📁 Repository Structure

```
├── Telecom-Customer-Churn-Dataset (2).xlsx            # Raw dataset
├── Telecom-Customer-Churn-Dataset (2) Dashboard.xlsx  # Dashboard with pivots, charts & slicers
├── images/
│   └── dashboard.png                                   # Dashboard screenshot
└── README.md
```

**Dashboard workbook sheets**

| Sheet | Purpose |
|---|---|
| `Pivots` | Pivot tables that feed all the charts |
| `Dashboard` | Final interactive dashboard |
| `Sheet1` | Cleaned source data |

---

## 🗂️ Dataset Description

The dataset has **7,043 rows and 37 columns**, covering:

- **Demographics:** Gender, Age, Age Group, Married, Number of Dependents
- **Location:** City, Zip Code, Latitude, Longitude
- **Account info:** Tenure in Months, Tenure Group, Contract, Offer, Paperless Billing, Payment Method, Number of Referrals
- **Services:** Phone Service, Internet Service, Internet Type, Online Security, Online Backup, Device Protection Plan, Premium Tech Support, Streaming TV / Movies / Music, Unlimited Data
- **Financials:** Monthly Charge, Total Charges, Total Refunds, Total Extra Data Charges, Total Long Distance Charges, Total Revenue
- **Target:** Customer Status (`Stayed`, `Churned`, `Joined`), Churn Category, Churn Reason

---

## 📈 Dashboard Components

| Visual | What it shows |
|---|---|
| KPI Cards | Total Customers, Total Churn, Churn Rate, New Joiners |
| Slicers | Filter the whole dashboard by Gender and Marital Status |
| Total Churn by Churn Category | Bar chart of why customers left |
| Churn & Churn Rate by Tenure Group | Combo chart across tenure buckets |
| Churn Rate by Contract Type | Doughnut chart comparing contracts |
| Churn Rate by Internet Type | Doughnut chart (Fiber Optic, Cable, DSL, None) |
| Churn & Churn Rate by Age Group | Combo chart across age buckets |
| Top 15 Cities by Total Churn | Ranked bar chart |

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Telecom-Customer-Churn-Dataset (2) Dashboard.xlsx` in Microsoft Excel.
3. Go to the **Dashboard** sheet.
4. Use the **Gender** and **Married** slicers to filter the dashboard.
5. Check the **Pivots** sheet to see how each chart is built.

> Slicers require Excel 2013 or later (desktop version recommended).
