# 📊 Bank Customer Churn Analysis | SQL + Power BI

## 📌 Project Overview

Customer churn is one of the most critical business challenges in the banking industry, as retaining existing customers is significantly more cost-effective than acquiring new ones. Understanding why customers leave enables organizations to improve customer satisfaction, reduce revenue loss, and design targeted retention strategies.

This project analyzes bank customer data using **MySQL** for business analysis and **Power BI** for interactive visualization. SQL was used to answer key business questions, while Power BI transformed the results into an executive dashboard that provides insights into customer demographics, churn behavior, customer segmentation, and risk analysis.

The dashboard enables stakeholders to identify high-risk customers, understand churn patterns, and make informed business decisions through interactive visualizations and KPI tracking.

---

# 📁 Repository Structure

```text
Bank-Customer-Churn-Analysis/
│
├── Bank_Churn.csv
├── Bank_customer_churn_analysis_power_bi_pdf.pdf
├── Bank_churn_sql_analysis.docx
├── Executive_overview.png
├── Customer_segmentation.png
├── customer_risk_analysis.png
├── README.md
```

---

# 📂 Dataset

The project uses a bank customer dataset containing demographic, financial, and banking-related information to analyze customer churn patterns.

The dataset includes:

- Customer demographics (Age, Gender, Geography)
- Financial attributes (Credit Score, Balance)
- Banking behavior (Tenure, Number of Products, Active Member Status)
- Customer churn status (Exited/Churned)

This information is used to identify customer segments, evaluate churn risk, and discover business opportunities for customer retention.

---

# ❓ Business Questions

The SQL analysis answers business questions such as:

1. What is the overall customer churn rate?
2. Which country has the highest number of churned customers?
3. Which age group contributes the most to customer churn?
4. How does customer churn vary by gender?
5. What is the relationship between customer activity status and churn?
6. How does customer tenure impact churn?
7. Which balance range has the highest churn?
8. How does credit score affect customer churn?
9. How many products do churned customers typically own?
10. Which customers are classified as high risk?
11. How are customers distributed across different risk categories?
12. Which geography contains the highest number of high-risk customers?

---

# ⚙️ Project Workflow

```text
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
| SQL | Data Analysis & Business Queries |
| MySQL | Database Management |
| Power BI | Dashboard Development |
| DAX | KPI & Measure Calculations |
| Microsoft Excel | Data Preparation |

---

# 📷 Dashboard Preview

## Executive Overview

![Executive Overview](Executive_overview.png)

---

## Customer Segmentation

![Customer Segmentation](Customer_segmentation.png)

---

## Customer Risk Analysis

![Customer Risk Analysis](customer_risk_analysis.png)

---

# 📈 Dashboard Features

## Executive Overview

Provides a high-level summary of customer churn across the bank, including:

- Total customers
- Total churned customers
- Average credit score
- Average account balance
- Customer distribution by country
- Churn by country
- Churn by gender
- Churn by age group
- Executive business insights

---

## Customer Segmentation

Analyzes customer characteristics to identify behavioral patterns influencing churn.

The dashboard includes:

- Churn by tenure
- Churn by active vs inactive customers
- Churn by balance bands
- Churn by credit score categories
- Churn by number of banking products

---

## Customer Risk Analysis

Identifies customers with the highest probability of churn using risk scoring.

Key analyses include:

- High-risk vs low-risk customers
- Risk point distribution
- High-risk customer distribution by geography
- High-risk customer table
- Balance distribution of high-risk customers
- Average risk score
- Average products per customer

---

# 📊 Key KPIs

| KPI | Value |
|------|------:|
| Total Customers | 10,000 |
| Churned Customers | 2,037 |
| Inactive Customers | 4,849 |
| Average Credit Score | 650.53 |
| Average Balance | ₹76.5K |
| Male Churn Share | 55.9% |
| Female Churn Share | 44.1% |
| High Risk Customers | 5,840 |
| High Balance Customers | 5,798 |
| Average Risk Score | 2.72 |
| Average Products per Customer | 1.53 |

---

# 🔍 Business Insights

- Nearly **20%** of customers have churned.
- Germany records the highest number of churned customers.
- Customers aged **41–50** contribute the highest churn.
- Male customers account for a larger share of churn compared to female customers.
- Inactive customers exhibit significantly higher churn than active customers.
- Customers with lower credit scores tend to churn more frequently.
- Customers owning a single banking product represent the largest proportion of churned customers.
- More than half of the customer base falls into the high-risk category.
- High account balance alone does not guarantee customer retention.

---

# 💡 Business Recommendations

- Develop personalized retention campaigns for high-risk customers.
- Increase engagement initiatives for inactive customers.
- Introduce loyalty programs for long-tenured customers.
- Improve customer experience for middle-aged customer segments.
- Offer tailored financial products to customers with lower credit scores.
- Monitor customers with multiple churn risk indicators using automated alerts.
- Expand customer relationship management strategies in regions with higher churn rates.
- Track churn KPIs regularly through Power BI dashboards for proactive decision-making.

---

# 🎯 Skills Demonstrated

- SQL
- MySQL
- Power BI
- DAX
- Data Cleaning
- Data Analysis
- KPI Development
- Business Intelligence
- Customer Segmentation
- Risk Analysis
- Dashboard Design
- Data Visualization
- Analytical Thinking
- Business Insights Generation
- Data Storytelling

---

# 📎 Project Resources

Access the complete project files below:

- 📊 **Power BI Dashboard (PDF)**  
  👉 [Open Dashboard](./Bank_customer_churn_analysis_power_bi_pdf.pdf)

- 📝 **SQL Analysis Document**  
  👉 [Open SQL Analysis](./Bank_churn_sql_analysis.docx)

- 📂 **Dataset**  
  👉 [Download Dataset](./Bank_Churn.csv)

---

# 📚 Learning Outcomes

This project demonstrates an end-to-end data analytics workflow by combining SQL-based business analysis with interactive Power BI dashboards. It showcases the ability to clean and analyze data, build meaningful KPIs, identify customer churn patterns, develop risk-based customer segmentation, and communicate actionable business insights through effective visualizations.

---

# 🚀 Future Enhancements

- Predictive customer churn model using Machine Learning
- Customer Lifetime Value (CLV) analysis
- Automated Power BI data refresh
- Interactive drill-through reports
- Customer retention prediction dashboard
- Time-series churn trend analysis
- Real-time database connectivity
- Advanced customer segmentation using clustering techniques

---

# 👨‍💻 About This Project

This project demonstrates a complete **Data Analytics** workflow—from data exploration and SQL-based business analysis to interactive Power BI dashboard development. It highlights practical skills in querying data, creating KPIs with DAX, designing business dashboards, and translating analytical findings into actionable recommendations. The project reflects the analytical, technical, and visualization capabilities expected of a Data Analyst while providing meaningful business insights for customer retention and decision-making.
