# 📉 Customer Churn Analysis — Databel (Tableau Project)

## 🧭 Project Overview
Customer churn is a critical challenge for subscription-based businesses. In this project, I analyzed customer data from a telecom company (Databel) to identify **key drivers of churn** and provide **actionable business recommendations**.

The analysis was conducted using **Tableau**, focusing on customer behavior across demographics, geography, plans, and service usage.

---

## 🎯 Objectives
- Calculate and validate churn metrics  
- Identify **key churn drivers**  
- Segment customers based on risk  
- Provide **data-driven recommendations** to reduce churn  

---

## 📊 Key Metrics
- **Total Customers:** ~6,800+  
- **Churn Rate:** **27%**  
- **Churn Definition:** Customers labeled `"Yes"` in *Churn Label*

---

## 🔍 Key Insights

### 1. 🥇 Competitors Drive Churn
- ~**50% of churn** is due to competitors  
- Indicates **strong competitive pressure**

---

### 2. 🌎 Geographic Risk
- **California churn rate: 63.24%**
- More than **2x the average**

👉 High-priority region for intervention  

---

### 3. 👥 Demographics
- **Senior citizens churn ~10% more than average**
- **70+ age group** has highest churn rate  
- However: smaller segment → lower total impact  

---

### 4. 👨‍👩‍👧 Group Contracts Reduce Churn
- **Group churn rate: 6.51% (very low)**  
- **Group size = 6 → lowest churn**  

BUT:
- **75% of customers are NOT in a group**

👉 Major opportunity for retention  

---

### 5. 📊 Data Plan Insights
- Customers on **Unlimited Plans churn more**  

Example:
- <5GB users on unlimited plan → **34.71% churn**

👉 Customers likely **overpaying for unused value**

---

### 6. 🌍 International Plan Issue
- Customers who:
  - Have international plan  
  - BUT don’t use it  

➡️ **Extremely high churn**

- Segment size: **177 customers**

👉 Product–usage mismatch  

---

### 7. 📄 Contract Type Risk
- **Month-to-Month contracts → highest churn**

Critical segment:
- **1,141 churners**
- Month-to-month + Direct Debit  

👉 Largest churn contributor  

---

### 8. ☎️ Customer Service Signals
- High-risk segment:
  - **1.47 calls/customer**

👉 Indicates service or billing issues  

---

### 9. ⏳ Early Lifecycle Risk
- Customers:
  - Not in group  
  - Tenure ≤ 12 months  

➡️ **Churn rate: 53%**

👉 First year is critical  

---

### 10. 💰 Pricing Inefficiency
- Non-unlimited users (<5GB):
  - Avg extra charges: **$4.34**

👉 Customers paying extra instead of upgrading  

---

## 🛠️ Tools & Techniques

- **Tool:** Tableau  
- **Techniques Used:**
  - Calculated fields (Churn Rate, Binary Churn)
  - Parameters for dynamic metric selection
  - Dual-axis charts
  - Geographic maps
  - Highlight tables
  - Segmentation analysis

---

## 📈 Dashboards Created

1. **Overview Dashboard**
   - KPIs (Churn Rate, Total Customers)
   - Churn Reasons
   - Churn Categories
   - Geographic Map

2. **Age & Group Analysis**
   - Age bins + churn trends
   - Group size vs churn
   - Dynamic parameter filtering

3. **Contract & Payment Insights**
   - Scatter plot (Contract vs Payment)
   - Customer service KPIs

4. **Data Plan & International Usage**
   - Data usage vs churn
   - International plan mismatch analysis

---

## 🚀 Business Recommendations

### 1. Compete More Effectively
- Reassess pricing and offers  
- Focus on high-risk regions (e.g., California)

---

### 2. Expand Group Plans
- Promote multi-line subscriptions  
- Incentivize family/group plans  

---

### 3. Fix Plan Mismatches
- Identify low-usage unlimited users  
- Recommend appropriate plan downgrades  

---

### 4. Optimize International Plans
- Detect unused plans  
- Suggest cheaper alternatives  

---

### 5. Reduce Contract Risk
- Encourage long-term contracts  
- Provide incentives for commitment  

---

### 6. Improve Customer Experience
- Investigate high service call volumes  
- Address billing/support issues  

---

### 7. Focus on Early Retention
- Improve onboarding experience  
- Target customers within first 12 months  

---

## 💡 Key Takeaway

> **Churn is predictable and preventable when analyzed through the right lens.**

This project demonstrates how combining:
- Data exploration  
- Segmentation  
- Visualization  

can lead to **actionable business insights**.

---

## 📎 Project Files
- Tableau Workbook (.twbx)
- Dataset (if shareable)
- Dashboard Screenshots

---

## 🙌 Author
**Jeseena Parveen K**  
Data Analyst | Power BI | Tableau | SQL | Python  

Feel free to connect or provide feedback!
