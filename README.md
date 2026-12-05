# Customer Cohort Analysis (Power BI)

This Power BI project analyzes customer acquisition, retention, and churn behavior over a 25-month period (December 2009 – December 2011).

## 📊 Key Metrics
* **Total Customers:** 5,878
* **Total Orders:** 37K
* **Timeframe:** Dec 2009 – Dec 2011 (Months 0–24)

## 📁 Report Pages
1. **Overview:** High-level KPI card for total orders alongside monthly and daily breakdowns of active vs. new customers.
   <img width="1573" height="960" alt="image" src="https://github.com/user-attachments/assets/082f46cb-675d-4b2f-ad6a-46165be84c9c" />

3. **Cohort Performance:** Heatmap matrix showing the exact count of returning customers per monthly acquisition cohort across subsequent months.
   <img width="1475" height="846" alt="image" src="https://github.com/user-attachments/assets/1f09d610-6ac4-4d38-92af-4d79bf6fd53f" />

5. **Retention:** Percentage-based cohort matrix tracking customer retention rates from Month 0 (100%) through Month 24.
   <img width="1564" height="899" alt="image" src="https://github.com/user-attachments/assets/572d74d9-fc07-4e05-a43e-8f8e8498fc83" />

7. **Churned:** Cohort matrix displaying the raw number of lost customers per acquisition cohort over time.
   <img width="1646" height="867" alt="image" src="https://github.com/user-attachments/assets/3f745c3e-a2f3-4a6a-87ae-84fa6d64b01b" />

9. **Churned %:** Cohort matrix showing the cumulative churn percentage per cohort across Months 0–24.
    <img width="1551" height="891" alt="image" src="https://github.com/user-attachments/assets/ab8c6471-0b67-45a0-be4c-937be461565e" />

11. **Churned Rate Trend:** Line chart illustrating the overall churn rate progression by months since the first transaction.
    <img width="1735" height="982" alt="image" src="https://github.com/user-attachments/assets/0b81b7c0-6476-4c12-9eba-a08dd9ec5588" />


## 💡 Key Insights
* **First-Month Drop-Off:** Across all cohorts, average retention drops to **23%** in Month 1 (an average **77% churn rate**).
* **Top Performing Cohort:** The **2009-12** cohort (955 new customers) maintained the strongest long-term engagement, retaining **35%–50%** of its customers through Year 1 and **20%** by Month 24.
* **Stabilization:** After the steep initial drop in Month 1, churn increases gradually from **77%** to **85%** by Month 10, eventually reaching **97%** by Month 24.

## 🛠️ Tools & Features Used
* **Power BI Desktop**
* **DAX Measures:** Dynamic cohort grouping (`First Order` month), active/new customer counts, retention percentages, and churn calculations.
* **Visualizations:** Conditional formatting heatmaps, matrix tables, KPI cards, and trend line charts.

## 🚀 How to Use
1. Download the `.pbix` file from this repository.
2. Open it using **Power BI Desktop**.
3. Navigate through the bottom tabs to explore overview metrics, cohort counts, retention percentages, and churn trends.
