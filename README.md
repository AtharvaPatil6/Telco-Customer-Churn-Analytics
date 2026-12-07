# 📊 Telco Customer Churn & Retention Analysis (Excel • Power BI • Python)

## 📌 Project Overview
Customer retention is one of the highest-leverage growth drivers in subscription businesses. Using the **Telco Customer Churn dataset (7,043 customers, 21 attributes)**, this end-to-end project investigates **who is churning, why they are leaving, and how much monthly recurring revenue is at risk**, combining exploratory analysis in **Excel**, executive reporting in **Power BI**, and predictive modeling in **Python**.

---

## 🎯 Key Business Metrics & Findings
* **Overall Churn Rate:** **26.54%** (**1,869** out of **7,043** customers churned), resulting in **$139,131 in Monthly Recurring Revenue (MRR) lost**.
* **Contract Type Is the #1 Driver:** **Month-to-month** customers churn at **42.7%**, compared to **11.3%** for One-year and **2.8%** for Two-year contracts.
* **First-Year & High-Bill Danger Zone:** Over half of all churn (**53.5%**, or **999 customers**) happens within the **first 12 months (`tenure 0–11`)**, spiking sharply when monthly bills exceed **$70**.
* **High-Risk Segment Bottleneck:** Customers combining **Month-to-month contracts + Fiber optic internet** experience a **54.61% churn rate**—and Fiber optic users alone account for over **82% ($114.3K)** of total monthly revenue lost.
* **Early Onboarding Friction:** **546 customers** (~29% of all churn) cancelled in their **very first month (`tenure = 1`)** on Month-to-month plans paying via **Electronic check**.
* **Demographic Neutrality:** Churn rates across Male and Female customers are virtually identical (~26%), confirming that **billing structure and service tier—not demographics—drive churn**.

---

## 🛠️ Tools & Technical Workflow

### 1. Data Cleaning & Exploratory Analysis (Microsoft Excel)
* **Data Hygiene:** Identified and cleaned **11 blank/whitespace entries** in `TotalCharges` corresponding to new customers (`tenure = 0`) and standardized numeric/currency formatting.
* **Visual & Pivot Analysis:**
  * Built Pivot Tables and Clustered Bar/Column Charts analyzing baseline churn distribution and gender neutrality.
  * Created a **$10-bin Histogram** of `MonthlyCharges` revealing a bimodal customer split (~$20 basic phone users vs. $70–$105 Fiber optic tier).
  * Built a **Tenure × Monthly Charges Heatmap** using Pivot Table grouping and Red-Yellow-Green conditional formatting to isolate first-year high-bill churn hotspots.

### 2. Interactive Executive Dashboard (Power BI & DAX)
* **Power Query ETL:** Handled `null` values in `TotalCharges` and enforced strict numeric data types across billing and tenure columns.
* **Custom DAX Measures:** Created dynamic KPIs for `Total Customers`, `Churned Customers`, `Churn Rate %`, and `Monthly Revenue Lost`.
* **Interactive Reporting:** Designed an executive dashboard with KPI cards, interactive slicers (`Contract`, `InternetService`, `PaymentMethod`), tenure trend charts, and a conditional risk matrix.

### 3. Predictive Churn Modeling (Python)
* **Preprocessing (`Pandas` & `scikit-learn`):** Handled missing numeric values, dropped non-predictive identifiers (`customerID`), applied one-hot encoding (`pd.get_dummies`), and performed a stratified 80/20 train-test split.
* **Classification Modeling:** Scaled features with `StandardScaler` and trained a class-balanced **Logistic Regression** classifier (`class_weight="balanced"`) to prioritize **Recall** on minority-class churners.

---

## 📸 Dashboard Preview

### Executive Overview (All Customers)
![Executive Overview Dashboard](overview_dashboard.jpg)

### High-Risk Segment Deep Dive (Interactive Filtering)
![High-Risk Segment Dashboard](high_risk_segment.jpg)

---

## 💡 Actionable Business Recommendations
1. **Target Month 1–3 Onboarding Incentives:** Offer discounted upgrades from **Month-to-month to 1-year contracts** (or free Tech Support / Online Security add-ons) during the first 90 days for customers paying **$70+/month**.
2. **Audit Fiber Optic Pricing & Service Experience:** Investigate service quality and pricing tiers for Fiber optic subscribers, where churn reaches **54.61%** on flexible contracts.
3. **Incentivize Auto-Pay Migration:** Reduce billing friction for **Electronic check** users by offering a small one-time bill credit for switching to automatic bank transfer or credit card payments.

---

## 📂 Repository Structure
* `Telco_Churn_Analysis.xlsx` — Cleaned dataset, Pivot Tables, Histogram, and Tenure × Charges Heatmap
* `Telco_Churn_Dashboard.pbix` — Interactive Power BI Desktop report with custom DAX measures
* `telco_churn_prediction.ipynb` — Python data cleaning, encoding, and baseline churn classification notebook
* `overview_dashboard.png` & `high_risk_segment.png` — Dashboard screenshots
