# 📊 Bank Customer Churn Analysis | SQL + Power BI

Customer churn is one of the most expensive problems a retail bank can face — acquiring a new customer costs significantly more than retaining an existing one, and every churned account represents lost revenue, lost cross-sell potential, and a signal that something in the customer experience broke down.

This project analyzes a 10,000-customer dataset from a multinational bank operating across **France, Germany, and Spain** to understand *who* is churning, *why* they're churning, and *where* the business should focus retention efforts. The workflow moves through SQL-based exploratory analysis to answer targeted business questions, followed by an interactive Power BI dashboard built for executive decision-making.

**Objective:** Identify the customer segments and risk factors most associated with churn, and translate those findings into actionable retention strategies for bank leadership.

**Outcome:** A 3-page interactive Power BI dashboard (Executive Overview, Customer Segmentation, Customer Risk Analysis) surfacing that **~20% of customers have churned**, with churn concentrated among customers aged 41–50, single-product holders, and Fair/Poor credit bands — enabling the bank to prioritize retention spend where it matters most.

---

# 📁 Repository Structure

```
Bank-Customer-Churn-Analysis/
│
├── Bank_Churn.csv
├── Bank_customer_churn_analysis_power_bi_pdf.pdf
├── Executive_overview.png
├── Customer_segmentation.png
├── customer_risk_analysis.png
├── SQL Business Questions.docx
└── README.md
```

---

# 📂 Dataset

The dataset (`Bank_Churn.csv`) contains 10,000 bank customer records with the following attribute categories:

- **Customer Demographics:** Age, Geography (France, Germany, Spain), Gender
- **Financial Attributes:** Account Balance, Estimated Salary, Credit Score
- **Banking Behavior:** Number of Products Held, Tenure (years with bank), Active/Inactive Membership Status
- **Churn Status:** Whether the customer exited the bank (churned) or remains an active customer

---

# ❓ Business Questions

1. What is the overall customer churn rate, and how many customers are inactive?
2. Which country has the highest number of churned customers?
3. Which age group is most likely to churn?
4. Is there a gender-based difference in churn behavior?
5. Does a higher account balance correlate with customer retention?
6. Which balance band and credit score band show the highest churn?
7. How does the number of products held affect churn likelihood?
8. Does account tenure influence a customer's likelihood of churning?
9. What proportion of customers fall into a "High Risk" churn category?
10. Which geography has the highest concentration of high-risk customers?

---

# ⚙️ Project Workflow

```
Dataset
   ↓
Data Cleaning
   ↓
SQL Analysis
   ↓
Business Questions
   ↓
Power BI Dashboard
   ↓
Business Insights
   ↓
Business Recommendations
```

---

# 🛠 Tools & Technologies

| Tool | Purpose |
|------|---------|
| SQL / MySQL | Data querying, business question analysis |
| Power BI | Interactive dashboard development |
| DAX | Calculated measures and KPIs |
| Power Query | Data transformation and modeling |
| Excel | Initial data review and validation |

---

# 📷 Dashboard Preview

## Executive Overview

![Executive Overview](Executive_overview.png)

## Customer Segmentation

![Customer Segmentation](Customer_segmentation.png)

## Customer Risk Analysis

![Customer Risk Analysis](customer_risk_analysis.png)

---

# 📈 Dashboard Features

### Executive Overview
A high-level summary page for leadership, showing total customers, churned customers, inactive customers, average balance, and average credit score, broken down by country, age group, and gender to give a quick pulse on overall churn health.

### Customer Segmentation
A deeper behavioral view segmenting churned customers by balance band, credit score band, number of products held, active/inactive status, and tenure — designed to identify *which* customer profiles are most vulnerable to attrition.

### Customer Risk Analysis
A forward-looking risk view that scores customers on a risk scale, identifies high-risk accounts by geography and balance, and surfaces a detailed table of the highest-risk customers for targeted retention outreach.

---

# 📊 Key KPIs

| KPI | Value |
|-----|-------|
| Total Customers | 10,000 |
| Churned Customers | 2,037 |
| Inactive Customers | 4,849 |
| Average Balance | ₹76.5K |
| Average Credit Score | 650.53 |
| High Risk Customers | 5,840 (58.4%) |
| High Balance Customers | 5,798 |
| Average Risk Score | 2.72 |
| Average Products Per Customer | 1.53 |

---

# 🔍 Business Insights

- **Germany has the highest churn volume** (814 customers), closely followed by France (810), while Spain trails at 413 — despite France having the largest overall customer base (5,014).
- **Customers aged 41–50 churn the most** (788 customers), suggesting this life-stage segment may be underserved by current retention or product offerings.
- **Male customers churn at a higher rate** (55.9%) compared to female customers (44.1%).
- **Single-product customers are the most likely to churn** (1,409 out of ~2,037), indicating low product engagement is a strong churn predictor.
- **High balance does not guarantee retention** — the 80K+ balance band accounts for the largest share of churned customers (1,408), challenging the assumption that high-value customers are automatically loyal.
- **Fair and Poor credit bands dominate churn** (685 and 520 respectively), pointing to a link between credit health and attrition risk.
- **58.4% of the customer base is classified as high risk**, with France carrying the largest share of high-risk customers by geography (2,654).

---

# 💡 Business Recommendations

- Launch targeted retention campaigns for customers holding only one product, offering bundled products or incentives to increase engagement.
- Prioritize proactive outreach to high-balance customers, since balance alone is not preventing churn.
- Design age-specific retention programs for the 41–50 segment, such as loyalty benefits or dedicated relationship management.
- Investigate service or engagement gaps in Germany and France, the two highest-churn markets.
- Build a credit-health-aware retention model, since Fair/Poor credit band customers show elevated churn.
- Use the high-risk customer list to drive a prioritized outbound retention program for the highest-value at-risk accounts.

---

# 🎯 Skills Demonstrated

- SQL
- MySQL
- Power BI
- DAX
- Data Cleaning
- KPI Development
- Business Intelligence
- Customer Segmentation
- Risk Analysis
- Dashboard Design
- Data Visualization
- Analytical Thinking

---

# 📚 Learning Outcomes

This project strengthened my ability to translate raw transactional data into a structured analytical workflow — from writing SQL queries that answer specific business questions, to modeling that data in Power BI, to designing DAX measures that power an executive-ready dashboard. It also sharpened my ability to move beyond reporting numbers and toward telling a business story: connecting churn patterns to root causes and translating those causes into recommendations a bank's leadership could act on.

---

# 🚀 Future Enhancements

- Build a predictive churn model to flag at-risk customers before they exit
- Integrate machine learning for automated risk scoring
- Add Customer Lifetime Value (CLV) analysis to prioritize retention spend
- Set up automated Power BI dataset refresh
- Add interactive drill-through reports for individual customer profiles

---

# 👨‍💻 About This Project

This project demonstrates end-to-end Data Analytics capability — from raw data cleaning and SQL-based business analysis to interactive Power BI dashboard development and executive-level business storytelling. It reflects the kind of structured, insight-to-action thinking expected of a Data Analyst working with real business stakeholders, and is part of my ongoing portfolio of applied analytics projects.
