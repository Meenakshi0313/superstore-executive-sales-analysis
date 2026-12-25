# Superstore Executive Sales & Discount Leakage Analysis

[![Tableau Public](https://img.shields.io/badge/Tableau_Public-Interactive_Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/meenakshi.singh1303/viz/Superstore_Executive_Sales_Analysis/ExecutiveOverviewFinancialHealth)
[![Analytics](https://img.shields.io/badge/Analytics-Profitability_%26_Discounting-2E7D32?style=for-the-badge)]()
[![Case Study](https://img.shields.io/badge/Case_Study-View_Summary-334155?style=for-the-badge)](images/case-study-superstore.png)

An interactive two-page Tableau dashboard (`1200x900`) built to evaluate revenue growth, regional profitability, and margin erosion caused by discounting across segments, shipping modes, and product sub-categories.

🔗 **[Explore the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/meenakshi.singh1303/viz/Superstore_Executive_Sales_Analysis/ExecutiveOverviewFinancialHealth)**  
**Tech Stack:** Tableau Desktop / Public · Data Preparation (`data/clean_superstore.csv`)

---

## 🎯 Key Business Findings

- **Headline Financial Health:** Tracks **$2.30M** in sales, **$286.82K** in profit (**12.49%** profit margin), and **5,009** orders, led by **Phones** ($330.01K), **Chairs** ($328.45K), and **Storage** ($223.84K) in the overview.
- **Discount Leakage & Margin Erosion:** Average discount sits at **15.62%** with **26.31%** loss-making orders and **3.96** average shipping days. Heavy discounting (`20%+`) drives **-$134.96K** in losses, compared to **$320.99K** profit at `0%` discount and **$100.79K** at `1% - 20%`.
- **Sub-Category & Channel Concentration:** **Tables** (**-$17.31K**), **Bookcases** (**-$3.47K**), and **Supplies** (**-$1.19K**) anchor the profit-loss ranking, while **Standard Class** leads revenue across **Consumer** ($710.14K), **Corporate** ($409.04K), and **Home Office** ($239.04K).
- **Interactive Controls & UX:** Collapsible left filter drawer (`Year`, `Region`, `Segment` on Page 1; `Year`, `Sub-Category`, `Ship Mode`, `Discount Tier` on Page 2), custom tooltips, and page navigation buttons.

---

## 🖼️ Dashboard Previews

### Page 1: Executive Overview & Financial Health
*Tracks **$2.30M** sales, **$286.82K** profit, **12.49%** margin, and **5,009** orders alongside a regional profit/sales map, monthly sales & profit trend, top 10 products, and category/sub-category bars.*

<details open>
<summary>🔍 Click here to view Executive Overview & Financial Health</summary>

![Executive Overview & Financial Health](images/1_Executive_Overview.png)

</details>

### Page 2: Discount Leakage & Deep-Dive Analysis
*Highlights **15.62%** average discount, **-$134.96K** heavy-discount loss, **26.31%** loss-making orders, and **3.96** average shipping days, paired with discount-tier profitability, sub-category profit/loss ranking, segment/shipping matrix, and discount-vs.-profit scatter.*

<details>
<summary>🔍 Click here to view Discount Leakage & Deep-Dive Analysis</summary>

![Discount Leakage & Deep-Dive Analysis](images/2_Deep-Dive_Analysis.png)

</details>

---

## 🗄️ Dataset & Preparation

- **Source:** Superstore sales dataset (`data/clean_superstore.csv`), filtered dynamically by year (e.g., 2017 view) and dimensional slices.
- **Calculated Metrics:** Profit margin ratios, discount tiers, heavy-discount loss tracking, loss-making order share, and shipping turnaround metrics.

---

## 📁 Repository Structure

```text
├── data/
│   └── clean_superstore.csv                 # Source CSV dataset
├── images/
│   ├── 1_Executive_Overview_2.png           # High-resolution dashboard screenshots
│   └── 2_Deep-Dive_Analysis.png
├── tableau/
│   └── Superstore_Executive_Sales_Analysis.twbx  # Packaged Tableau workbook
├── LICENSE                                  # MIT License
└── README.md                                # Project documentation and overview
