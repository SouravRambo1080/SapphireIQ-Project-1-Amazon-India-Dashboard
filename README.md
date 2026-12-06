# SapphireIQ-Project-1-Amazon-India-Dashboard
# 📊 Amazon India Sales & Profit Executive Dashboard

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analytics-Business%20Intelligence-FF9900?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Records-10%2C000%20Orders-blue?style=for-the-badge)

An end-to-end **Business Intelligence & Management Reporting Dashboard** built in Microsoft Excel to analyze **10,000+ e-commerce transactions** across Amazon India (Jan 2024 – Aug 2026). 

Designed specifically with **non-technical stakeholders** in mind, this workbook translates raw transactional logs into clean visual KPIs, native Pivot Tables, and actionable executive insights covering sales trends, profitability, product velocity, order fulfillment leaks, payment preferences, and regional performance.

---

## 🎯 Business Context & Problem Statement

In a fast-moving retail environment, leadership needs a unified, jargon-free view of commercial health without sifting through thousands of spreadsheet rows. 

This project solves four core management questions:
1. **Overall Performance:** How are revenue, net profit, order volume, and profit margins trending over time?
2. **Product & Category Drivers:** Which product lines generate the highest top-line revenue versus order volume?
3. **Order Funnel & Revenue Leakage:** What percentage of orders succeed, and how much revenue is lost due to returns and cancellations?
4. **Channel & Geographic Strategy:** Which payment gateways, fulfillment models (FBA, Seller Flex, FBM), and Indian states drive business growth?

---

## 📈 Key Executive Insights (At a Glance)

| Metric | Performance | Key Takeaway |
| :--- | :--- | :--- |
| **Total Revenue** | **₹15.58 Crore** (`₹15,57,89,894`) | Strong multi-year performance across 32 months |
| **Total Net Profit** | **₹3.32 Crore** (`₹3,31,67,008`) | Consistent **21.29%** net profit margin |
| **Total Orders & Units** | **10,000 Orders** \| **24,926 Units** | Average basket size of **2.49 units/order** |
| **Average Order Value (AOV)** | **₹15,579** | Anchored by high-ticket Electronics & Mobiles |
| **Order Fulfillment Rate** | **81.47% Delivered** (`8.68%` In-Transit) | **9.85% combined order loss** (`4.85%` Returns, `5.00%` Cancellations) |
| **Revenue Lost to Leakage** | **₹1.56 Crore** (`₹1,56,48,743`) | **79.4%** of lost value originates from Electronics returns/cancellations |

### 🔍 Strategic Highlights
* **Category Concentration:** **Electronics & Mobiles** drives **79.3% (`₹12.36 Cr`)** of total revenue, led by *Laptop Backpacks*, *Power Banks*, and *5G Smartphones*. Meanwhile, **Apparel & Fashion** ranks 2nd in order volume (`2,580 orders`), serving as a high-frequency customer acquisition engine.
* **Digital Payment Dominance:** **UPI** accounts for **50.4% (`₹7.85 Cr`)** of all sales and nearly half of total order volume, outpacing Credit/Debit Cards (`19.9%`) and Cash on Delivery (`14.8%`).
* **Fulfillment Efficiency:** **Amazon FBA** generates **69.0% (`₹10.75 Cr`)** of revenue, while **Seller Flex** delivers the highest operational margin at **21.84%**.
* **Regional Powerhouses:** The top 3 states—**Maharashtra (`19.0%`)**, **Karnataka (`15.7%`)**, and **Delhi (`14.4%`)**—contribute **49.0% (`₹7.63 Cr`)** of total business revenue.

---

## 🗂️ Workbook Architecture

The Excel file (`Amazon_India_Executive_Dashboard_Full.xlsx`) is structured into **12 organized tabs**:

1. **`Executive Dashboard`** — Visual management summary featuring **12 dynamic KPI cards**, **7 embedded charts** (trend lines, stacked order-status bars, category/product comparisons, payment/fulfillment breakdowns, and state-wise performance), and plain-English management takeaways.
2. **`Pivot Tables`** — Contains **6 native Excel PivotTables** linked to the source dataset for dynamic slicing and drill-down analysis.
3. **`KPI Summary`** — Formula-driven (`SUM`, `COUNTA`, `COUNTIF`) master metric table powering the executive cards.
4. **`Monthly Trend`**, **`Category Performance`**, **`Top 10 Products`**, **`Order Status`**, **`Category Returns & Cancels`**, **`Payment Method`**, **`Fulfillment`**, and **`State Performance`** — Granular analytical tables formatted with Indian Rupee (`₹`) currency and percentage standards.
5. **`Raw Data`** — 10,000 cleaned transaction records enriched with calculated columns (`Year`, `Quarter`, `Profit_Margin_Pct`, and `Revenue_Lost_INR`).

---

## 🛠️ Tools & Techniques Used

* **Microsoft Excel:** Dynamic Excel Formulas (`SUM`, `COUNTIF`, `COUNTA`, `IF`), Conditional Formatting, Custom Number Formatting (`₹#,##0`), and Data Validation.
* **Pivot Tables & Charts:** Multi-dimensional aggregation across time, geography, payment channels, and product hierarchies.
* **Dashboard UI/UX Design:** Executive color palette (Amazon Navy `#131921`, Amazon Orange `#FF9900`, and semantic status indicators) designed for zero-training readability.

---

## 🚀 How to Use This Repository

1. **Clone or Download** this repository:
   ```bash
   git clone https://github.com/your-username/amazon-india-sales-dashboard.git
   ```
2. **Open the Workbook:** Launch `Amazon_India_Executive_Dashboard_Full.xlsx` in Microsoft Excel (2016 or newer / Microsoft 365).
3. **Explore Interactive Slicers (Optional):**
   * Navigate to the **`Pivot Tables`** tab and click inside any PivotTable.
   * Go to **PivotTable Analyze → Insert Slicer** and select `Category`, `Order_Status`, `Payment_Method`, `Fulfillment`, or `Ship_State`.
   * Right-click each slicer → **Report Connections** → check all PivotTables to filter metrics dynamically.

---

## 💡 Business Recommendations

1. **Curb High-Value Returns in Electronics:** Introducing stricter pre-dispatch quality checks, clearer product sizing/spec guides, and enhanced packaging in *Electronics & Mobiles* could recover **₹23+ Lakhs** in gross sales for every **1% drop** in return rates.
2. **Reduce Apparel Pre-Delivery Cancellations:** *Apparel & Fashion* experiences the highest cancellation rate (**5.74%**). Faster dispatch SLAs and order-confirmation nudges can protect top-line conversion.
3. **Scale Seller Flex & Regional Hubs:** With **Seller Flex** achieving a **21.84%** profit margin and Tier-1 states (*Maharashtra, Karnataka, Delhi*) generating nearly half of all revenue, expanding regional inventory placement can improve delivery speed and margins simultaneously.

---

## 📂 Repository Structure

```text
amazon-india-sales-dashboard/
│
├── data/
│   └── Amazon_India_Executive_Dashboard_Full.xlsx   # Complete workbook with Raw Data, Pivots & Dashboard
├── docs/
│   ├── Business_Requirements.pdf                    # Project scope & stakeholder KPIs
│   └── Executive_Summary.md                         # Written management brief & insights
├── images/
│   ├── dashboard_overview.png                       # Screenshot of the Executive Dashboard tab
│   └── pivot_tables_view.png                        # Screenshot of the Native Pivot Engine
├── .gitignore                                       # Ignores temporary Excel lock files (~$*.xlsx)
└── README.md                                        # Project documentation
```

---

## 👤 Author

**[Your Name]**  
*Data Analyst | Business Intelligence & Excel Reporting*  
* [LinkedIn](https://www.linkedin.com/in/your-profile)  
* [GitHub](https://github.com/your-username)  
* [Portfolio / Email](mailto:your.email@example.com)

---
*Disclaimer: This dataset represents a simulated e-commerce dataset created for analytical, portfolio, and business intelligence demonstration purposes.*
