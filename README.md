# FUTURE_DS_02
Data Analytics Internship of Future Interns (Task 2)
# 📊 Customer Retention & Churn Analysis — Telco Dataset

> **Task 2 | Data Analytics Internship Project**  
> An end-to-end customer churn analysis using Power BI and the Telco Customer Churn dataset.

---

## 🖼️ Dashboard Preview

![Customer Retention & Churn Analysis Dashboard](dashboard_preview.png)

---

## 📌 Project Overview

This project analyzes customer churn and retention patterns for a telecommunications company. The goal is to identify the key drivers of churn, understand customer behavior across different segments, and surface actionable business recommendations to improve customer loyalty and reduce attrition.

---

## 📂 Files in This Repository

| File | Description |
|------|-------------|
| `TASK_2.pbix` | Power BI dashboard file |
| `Telco-Customer-Churn.csv` | Raw dataset used for analysis |
| `Customer_Retention_Analysis_Report.docx` | Full written analysis report |
| `dashboard_preview.png` | Screenshot of the final dashboard |

---

## 📈 Key Metrics

| Metric | Value |
|--------|-------|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| **Churn Rate** | **26.54%** |
| Retention Rate | 73.46% |

---

## 🔍 Key Insights

### 📋 Contract Type
- **Month-to-Month** customers churn at the highest rate (1,655 churned).
- One-Year and Two-Year contract holders are far more loyal (166 and 48 churned respectively).
- Lower switching costs on flexible plans drive higher attrition.

### ⏳ Tenure
- The **first 12 months** are the most critical — 1,037 customers churned within this period.
- Churn drops significantly as tenure increases beyond 24 months.

### 🌐 Internet Service
- **Fiber Optic** users account for the majority of churned customers (1,297).
- DSL customers churn at lower rates (459), and customers with no internet service barely churn (113).

### 💳 Payment Method
- **Electronic Check** is the highest churn payment method (1,071 churned customers).
- Auto-Pay users (bank transfer, credit card) show significantly stronger retention.

### 👤 Demographics
- **Senior Citizens** churn at a rate of 42% vs. 24% for non-seniors.
- Churn is nearly equal across genders (Female: 49.76%, Male: 50.24%).
- Customers **without dependents** are more likely to churn (1,543 vs. 326).

---

## 💡 Business Recommendations

1. **Strengthen Onboarding** — Launch engagement campaigns in the first 90 days to reduce early churn.
2. **Promote Long-Term Contracts** — Offer discounts or bundled perks to move customers off monthly plans.
3. **Increase Value-Added Service Adoption** — Push Online Security, Tech Support, Device Protection, and Backup services to improve stickiness.
4. **Encourage Auto-Pay Enrollment** — Incentivize automatic payments through discounts or loyalty rewards.
5. **Improve Fiber Customer Experience** — Run satisfaction surveys and investigate service-quality concerns among Fiber users.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Dashboard development & data visualization
- **Microsoft Excel / CSV** — Data preparation
- **DAX** — Calculated measures and KPIs
- **Dataset** — [Telco Customer Churn (IBM Sample Data)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `TASK_2.pbix` in **Power BI Desktop**.
3. The dataset is embedded; no additional setup required.
4. Use the **Contract** and **InternetService** slicers to filter views interactively.

---

## 📚 Dataset Description

The Telco Customer Churn dataset contains information on 7,043 customers including:
- Demographics (gender, senior citizen status, dependents, partner)
- Account info (contract type, tenure, payment method, monthly/total charges)
- Services subscribed (internet, security, backup, streaming, etc.)
- Churn label (Yes/No)

---

## 🙋 About This Project

This was completed as **Task 2** of a Data Analytics internship. The project covers the full analytics workflow — from raw data exploration to insight generation and dashboard storytelling in Power BI.

---

*Feel free to fork, star ⭐, or reach out with questions!*
