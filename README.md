# Customer Cohort Analysis (Power BI)

This Power BI project analyzes customer acquisition, retention, and churn behavior over a 25-month period (December 2009 – December 2011).

## 📊 Key Metrics
* **Total Customers:** 5,878
* **Total Orders:** 37K
* **Timeframe:** Dec 2009 – Dec 2011 (Months 0–24)

## 📁 Report Pages
1. **Overview:** High-level KPI card for total orders alongside monthly and daily breakdowns of active vs. new customers.
2. **Cohort Performance:** Heatmap matrix showing the exact count of returning customers per monthly acquisition cohort across subsequent months.
3. **Retention:** Percentage-based cohort matrix tracking customer retention rates from Month 0 (100%) through Month 24.
4. **Churned:** Cohort matrix displaying the raw number of lost customers per acquisition cohort over time.
5. **Churned %:** Cohort matrix showing the cumulative churn percentage per cohort across Months 0–24.
6. **Churned Rate Trend:** Line chart illustrating the overall churn rate progression by months since the first transaction.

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
