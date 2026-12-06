# 📊 Teleco Churn Analysis Dashboard

## 🎯 Project Overview
Welcome to the Teleco Churn Analysis repository! This project focuses on tracking and analyzing customer churn for a telecommunications company. By examining various demographic factors, subscription services, usage patterns, and geographical data, this dashboard uncovers actionable insights to help minimize customer attrition and maximize revenue retention.

---

## 🔗 Data Source
- **Dataset:** Downloaded from Kaggle (Telecom Customer Churn).
- **Insert Link Here:** [https://www.kaggle.com/datasets/ylchang/telco-customer-churn-1113]

---

## 🏗️ Data Preparation & Feature Engineering
Rather than performing heavy cleaning on already structured data, the focus was placed on **Data Preparation**, **Structural Modeling**, and **Feature Engineering** to elevate the analysis:

- **📍 Location Data:** Merged customer location data with population datasets using **Zip Code** as a relational key to integrate population metrics without disrupting the schema.
- **✂️ Column Optimization:** Removed redundant or unnecessary columns (such as combined latitude/longitude fields and administrative counters) to streamline the model.
- **🏷️ Reclassification:** Transformed binary flags (`Yes`/`No`) into descriptive categories (`Churned`/`Not Churned`) to facilitate accurate visual counting.

### ➕ Custom DAX Columns & Groups Created:
- **📅 Tenure Groups:** Segmented customers into distinct loyalty tiers (`0-1 Year`, `1-3 Years`, `3-5 Years`, `5+ Years`) to analyze churn behavior over time.
- **🎂 Age Groups:** Categorized customer ages into brackets (`<30`, `30-45`, `45-60`, `60+`) for demographic targeting.
- **⚠️ Churn Risk Tiers:** Developed a segmented risk scoring system (`Low Risk <30`, `Medium Risk 30-70`, `High Risk >70`) based on customer churn scores.
- **Satisfaction Metrics:** Built specific measures to count customer distribution across satisfaction ratings (1 to 5 stars).

---

## ⭐ Star Schema & Data Modeling
To ensure optimal performance and analytical clarity, the dataset was restructured into a valid **Star Schema** with one-to-one (`1:1`) relational connections centered around the fact table:

- **🧾 Central Fact Table:** `Telco_Churn_Fact`
- **🌐 Dimension Tables:** 
  - `Telco_Churn_Status` (Tracking churn labels, scores, and satisfaction)
  - `Telco_customer_demographics` (Customer profile attributes)
  - `Telco_Services_Dim` (Subscription and usage details)
  - `Telco_Customer_Location` (Geographical distribution and population metrics)

### 📸 Data Model Architecture
![Star Schema]
<img width="1085" height="736" alt="image" src="https://github.com/user-attachments/assets/7d19dded-6b7a-49ea-82cd-c8d0a411596f" />

---

## 🖼️ Dashboard Showcase
The interactive Power BI dashboard is designed with a seamless navigation system using vertical tabbed bookmarks for an intuitive user experience.

### 📸 Executive Overview & Navigation
<img width="1309" height="716" alt="image" src="https://github.com/user-attachments/assets/c1fc80af-65b4-4c76-a4aa-ae9222200845" />


### 📸 General Insights & Top Churn Reasons
<img width="1285" height="728" alt="image" src="https://github.com/user-attachments/assets/b3ec7d05-f03f-491b-bd47-7de7fd4d1343" />


### 📸 Customer Demographics Breakdown
<img width="1293" height="723" alt="image" src="https://github.com/user-attachments/assets/b395a4cf-2945-4326-83d6-130c618062e9" />


### 📸 Services & Contract Analysis
<img width="1298" height="727" alt="image" src="https://github.com/user-attachments/assets/9bb64983-0e40-448a-8170-94ba28f906be" />


### 📸 Churn & Revenue Impact
<img width="1295" height="719" alt="image" src="https://github.com/user-attachments/assets/8a6896ce-dd50-4ce2-8538-c1ac27731e70" />


### 📸 Detailed Churn Reasons Grid
<img width="1293" height="719" alt="image" src="https://github.com/user-attachments/assets/416925bf-4af7-4ce5-9726-2e0b5427729b" />


### 📸 Geographical Analysis
<img width="1300" height="728" alt="image" src="https://github.com/user-attachments/assets/de54f83f-17ae-44a0-8926-e8121a900e46" />

---

## ⚠️ Problems Encountered & Solutions

### 1. 📉 Disappearing Relationship Wires in Model View
- **Problem:** Relationship lines between tables were not visible in the interface despite active connections.
- **Solution:** Verified that the issue was purely graphical layout caching. Navigating back to the main layout view and adjusting table positions forced a refresh, restoring visual confirmation of the `1:1` schema links.

### 2. 🔀 Tied Rankings in Top N Filters
- **Problem:** Applying a "Top 5" filter on high-value customers returned more than 5 results due to identical `CLTV` values creating ties at the boundary.
- **Solution:** Developed a composite DAX ranking measure combining `CLTV` and `Churn Score` to act as a tie-breaker, ensuring precise limitation to the top 5 records.

### 3. ©️ Dashboard Template vs. Original Analysis
- **Problem:** Utilizing an existing dashboard layout template raised concerns regarding originality.
- **Solution:** Overcame this by ensuring the underlying data model (Star Schema), calculated DAX columns, and specific business storytelling were entirely custom-built to address unique company retention questions.

---

## 💡 Business Insights
- **🔌 Service Vulnerability:** Customers without online security and technical support services exhibit higher churn rates, indicating that product adoption anchors retention.
- **🏙️ Geographical Concentration:** High-revenue cities like **San Diego** and **Los Angeles** suffer from significant customer loss counts, making them critical zones for localized intervention.
- **🥊 Competitive Pressure:** The primary drivers of churn are competitor-led (better devices and offers), suggesting a need for competitive retention pricing or loyalty rewards.

---

## 🚀 Strategic Recommendations

1. **🛡️ Targeted Bundling:** Introduce proactive promotional bundles offering free Technical Support or Device Protection to high-risk (`Medium` to `High Risk`) tenure groups before their contracts renew.
2. **💰 High-Value Retention Campaigns:** Focus retention specialist teams specifically on `San Diego` and `Los Angeles` customers to protect large revenue streams from migrating to competitors.
3. **🔄 Contract Migration Incentives:** Create smooth transition pathways for `Month-to-Month` subscribers to move into `One Year` or `Two Year` contracts through loyalty discounts, reducing short-term churn vulnerability.
