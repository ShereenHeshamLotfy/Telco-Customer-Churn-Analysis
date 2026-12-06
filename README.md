# 📊 Telecom Churn Analysis Dashboard

## 🎯 Project Overview

Welcome to the **Telecom Churn Analysis** repository!

This project focuses on tracking and analyzing customer churn for a telecommunications company. By examining demographic factors, subscription services, usage patterns, and geographical data, this interactive Power BI dashboard uncovers actionable insights to help minimize customer attrition and maximize revenue retention.

---

## 🔗 Data Source

- **Dataset:** Telecom Customer Churn
- **Source:** Kaggle
- **Dataset Link:** [Telecom Customer Churn Dataset](https://www.kaggle.com/datasets/ylchang/telco-customer-churn-1113)

---

## 🏗️ Data Preparation & Feature Engineering

Rather than performing heavy cleaning on already structured data, the focus was placed on **Data Preparation**, **Structural Modeling**, and **Feature Engineering** to improve the analytical model.

### 🔹 Data Preparation Steps

- **📍 Location Data:** Merged customer location data with population datasets using **Zip Code** as a relational key to integrate population metrics without disrupting the schema.
- **✂️ Column Optimization:** Removed redundant or unnecessary columns, such as combined latitude/longitude fields and administrative counters, to streamline the model.
- **🏷️ Reclassification:** Transformed binary flags (`Yes`/`No`) into descriptive categories (`Churned`/`Not Churned`) to facilitate accurate visual counting.

### ➕ Custom DAX Columns & Groups Created

- **📅 Tenure Groups:** Segmented customers into distinct loyalty tiers (`0-1 Year`, `1-3 Years`, `3-5 Years`, `5+ Years`) to analyze churn behavior over time.
- **🎂 Age Groups:** Categorized customer ages into brackets (`<30`, `30-45`, `45-60`, `60+`) for demographic targeting.
- **⚠️ Churn Risk Tiers:** Developed a segmented risk scoring system (`Low Risk <30`, `Medium Risk 30-70`, `High Risk >70`) based on customer churn scores.
- **⭐ Satisfaction Metrics:** Created specific measures to count customer distribution across satisfaction ratings (1 to 5 stars).

---

## ⭐ Star Schema & Data Modeling

To ensure optimal performance and analytical clarity, the dataset was restructured into a **Star Schema** with one-to-one (`1:1`) relational connections centered around the fact table.

### 🔹 Data Model Structure

- **🧾 Central Fact Table:** `Telco_Churn_Fact`

- **🌐 Dimension Tables:**
  - `Telco_Churn_Status` (Tracking churn labels, scores, and satisfaction)
  - `Telco_customer_demographics` (Customer profile attributes)
  - `Telco_Services_Dim` (Subscription and usage details)
  - `Telco_Customer_Location` (Geographical distribution and population metrics)

### 📸 Data Model Architecture

<img width="1085" height="736" alt="Star Schema Data Model" src="https://github.com/user-attachments/assets/7d19dded-6b7a-49ea-82cd-c8d0a411596f" />

---

## 🖼️ Dashboard Showcase

The interactive Power BI dashboard is designed with a seamless navigation system using **vertical tabbed bookmarks** to provide an intuitive user experience.

### 1. 🏠 Executive Overview & Navigation

<img width="1309" height="716" alt="Executive Overview" src="https://github.com/user-attachments/assets/c1fc80af-65b4-4c76-a4aa-ae9222200845" />

### 2. 📈 General Insights & Top Churn Reasons

#### Key Performance Indicators (KPIs)

| KPI | Value |
|:---|---:|
| Total Customers | 7,043 |
| Total Revenue | 21.37M |
| Total Charges | 16.06M |
| Total Churned Customers | 1,869 |
| Overall Churn Rate | 26.54% |

<img width="1285" height="728" alt="General Insights Dashboard" src="https://github.com/user-attachments/assets/b3ec7d05-f03f-491b-bd47-7de7fd4d1343" />

### 3. 👥 Customer Demographics Breakdown

- Customer distribution by gender is almost equal:
  - **Male:** 50.48%
  - **Female:** 49.52%
- The largest age group is customers aged **30–45**, with approximately **2.1K** customers.
- Customers aged **45–60** and above 60 each represent approximately **1.8K** customers.
- Customers under 30 represent approximately **1.4K** customers.

<img width="1293" height="723" alt="Customer Demographics Dashboard" src="https://github.com/user-attachments/assets/b395a4cf-2945-4326-83d6-130c618062e9" />

### 4. 📱 Services & Contract Analysis

- Month-to-month contracts represent the largest contract category (**51.26%**).
- Two-year contracts account for **26.74%**.
- One-year contracts represent **22.01%**.
- Most customers have phone service (**6.36K**).
- Fiber Optic is the most common internet service type (**43.09%**).
- Approximately **5.52K** customers have internet service.
- Most customers do not have multiple lines (**4.07K**).

<img width="1298" height="727" alt="Services and Contract Dashboard" src="https://github.com/user-attachments/assets/9bb64983-0e40-448a-8170-94ba28f906be" />

### 5. 💰 Churn & Revenue Impact

- **67.02%** of customers stayed with the company.
- **26.54%** churned.
- **6.45%** represent newly joined customers.
- Non-churned customers generated approximately **18M** in revenue, compared to approximately **4M** from churned customers.
- The highest churn concentration appears among customers with shorter tenure, particularly those in their first year.

#### Churn Score Distribution

| Risk Level | Number of Customers |
|:---|---:|
| Medium Risk | 3.6K |
| High Risk | 2.6K |
| Low Risk | 0.9K |

<img width="1295" height="719" alt="Churn and Revenue Dashboard" src="https://github.com/user-attachments/assets/8a6896ce-dd50-4ce2-8538-c1ac27731e70" />

### 6. ⚠️ Detailed Churn Reasons Grid

#### Top 5 Specific Churn Reasons

| Churn Reason | Number of Customers |
|:---|---:|
| Competitor had better devices | 313 |
| Competitor made better offers | 311 |
| Attitude of support person | 220 |
| Don't know | 130 |
| Competitor offered more data | 117 |

<img width="1293" height="719" alt="Detailed Churn Reasons Dashboard" src="https://github.com/user-attachments/assets/416925bf-4af7-4ce5-9726-2e0b5427729b" />

### 7. 🌍 Geographical Analysis

- **San Diego** has the highest number of churned customers (**185**).
- **Los Angeles** comes second with **78** churned customers.
- Other cities with noticeable churn include **San Francisco, San Jose, and Sacramento**.

<img width="1300" height="728" alt="Geographical Churn and Revenue Dashboard" src="https://github.com/user-attachments/assets/de54f83f-17ae-44a0-8926-e8121a900e46" />

---

## 🔍 Key Insights Summary

- **Customer Churn:** The overall churn rate is **26.54%**, representing 1,869 customers.
- **Customer Demographics:** Gender distribution is nearly equal, while the 30–45 age group represents the largest age segment.
- **Contract Types:** Month-to-month contracts dominate the customer base, accounting for **51.26%**.
- **Competitor Impact:** Competitor-related reasons are the leading category of customer churn.
- **Customer Satisfaction:** Support personnel attitude is a notable contributor to customer dissatisfaction.
- **Revenue Impact:** Churned customers account for approximately **4M** in revenue.
- **Customer Tenure:** Customers with shorter tenure, particularly during their first year, show a higher concentration of churn.
- **Geographical Distribution:** San Diego and Los Angeles have the highest churn counts among the highlighted cities.

---

## ⚠️ Key Problems Identified

1. **High Customer Churn:** The company is losing **26.54%** of its customers, indicating a significant customer retention problem.

2. **Strong Competitor Influence:** Competitors are the leading reason for churn, mainly due to better devices, more attractive offers, and additional data.

3. **Customer Service Issues:** Negative attitudes from support personnel and service providers contribute to customer dissatisfaction.

4. **Short-Term Contract Risk:** Month-to-month contracts represent the largest contract segment (**51.26%**), suggesting potential customer retention challenges.

5. **Early Customer Churn:** Customers with shorter tenure, especially during their first year, show a higher concentration of churn.

6. **Pricing Concerns:** Price-related reasons contribute to customer loss, indicating that some customers may consider the company's services less competitive.

7. **Revenue Loss:** Customer churn results in a considerable revenue impact, with approximately **4M** in revenue associated with churned customers.

8. **Geographical Concentration:** Certain cities, particularly San Diego and Los Angeles, experience higher customer churn and may require targeted retention strategies.

---

## 🚀 Strategic Recommendations

### 1. Improve Customer Retention Strategies
- Introduce loyalty programs and exclusive benefits.
- Provide personalized retention offers to reduce churn.

### 2. Strengthen Competitive Offers
- Review competitors' pricing, devices, and data packages.
- Provide more attractive and competitive services.

### 3. Enhance Customer Support
- Train customer service representatives.
- Improve response times and monitor customer satisfaction.

### 4. Encourage Long-Term Contracts
- Offer discounts and additional benefits.
- Encourage customers to move from month-to-month contracts to one-year or two-year contracts.

### 5. Focus on New Customers
- Develop effective onboarding programs.
- Introduce special offers during the first year to reduce early-stage churn.

### 6. Review Pricing Strategies
- Introduce flexible pricing plans.
- Provide targeted discounts for customers at risk of leaving due to price concerns.

### 7. Use Predictive Churn Analysis
- Identify high-risk customers using churn scores.
- Proactively contact customers before they decide to leave.

### 8. Apply Geographical Retention Strategies
- Focus on cities with higher churn rates, such as San Diego and Los Angeles.
- Investigate local customer needs and service issues.

---

## 📝 Conclusion

The analysis reveals that competitor offers, customer service issues, pricing concerns, and short-term contracts are important factors associated with customer churn.

With an overall churn rate of **26.54%**, the company should prioritize customer retention, improve service quality, strengthen its competitive position, and focus on high-risk customers, especially those in their first year.

Implementing these recommendations can help reduce customer churn, improve customer satisfaction, and protect the company's revenue.

---

## 📌 Note

The findings are based on the metrics and visualizations available in the dashboard. The identified relationships represent observed patterns and should not be interpreted as proven causal relationships.
