# Data Dictionary & Formula Reference

**Workbook:** `Amazon_India_Executive_Dashboard_Full.xlsx`  
**Primary Data Sheet:** `Raw Data` (10,000 transaction records | Jan 2024 – Aug 2026)  
**Currency:** Indian Rupees (`₹` / INR)

---

## 1. Source Dataset Schema (`Raw Data` Columns A–N)

| Col | Field Name | Data Type | Description & Business Logic |
| :--- | :--- | :--- | :--- |
| **A** | `Order_ID` | Text / ID | Unique transaction identifier for each customer order (e.g., `ORD-10001`). |
| **B** | `Order_Date` | Date (`YYYY-MM-DD`) | Date on which the customer placed the order. |
| **C** | `Month` | Text (`YYYY-MM`) | Year-month bucket used for time-series trending and Pivot Table grouping. |
| **D** | `Category` | Text | High-level product department (*Electronics & Mobiles*, *Home & Kitchen*, *Apparel & Fashion*, *Beauty & Personal Care*, *Pantry & Groceries*). |
| **E** | `Product` | Text | Specific SKU or item name purchased within the category. |
| **F** | `Quantity` | Integer | Number of units purchased in the order line item. |
| **G** | `Unit_Price_INR` | Currency (`₹`) | Selling price per single unit in Indian Rupees. |
| **H** | `Total_Sales_INR` | Currency (`₹`) | Gross order value (`Quantity × Unit_Price_INR`). |
| **I** | `Profit_INR` | Currency (`₹`) | Net realized profit in INR (`₹0` for Cancelled and Returned orders). |
| **J** | `Order_Status` | Text | Final or current fulfillment state: `Delivered`, `Shipped`, `Returned`, or `Cancelled`. |
| **K** | `Payment_Method` | Text | Customer checkout mode: `UPI`, `Credit/Debit Card`, `Cash on Delivery (COD)`, `Net Banking`, or `Amazon Pay Later`. |
| **L** | `Fulfillment` | Text | Logistics execution model: `Amazon (FBA)`, `Seller Flex`, or `Merchant (FBM)`. |
| **M** | `Ship_City` | Text | Destination delivery city. |
| **N** | `Ship_State` | Text | Destination Indian state (covers 10 major active markets). |

---

## 2. Engineered Helper Columns (`Raw Data` Columns O–R)

To enable multi-year slicing, margin tracking, and revenue leakage reporting without modifying the original records, four formula-driven columns were appended:

| Col | Field Name | Data Type | Excel Formula Logic | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **O** | `Year` | Integer | `=YEAR(B2)` | Extracts calendar year (`2024`, `2025`, `2026`) for annual YoY comparisons. |
| **P** | `Quarter` | Text | `="Q"&ROUNDUP(MONTH(B2)/3,0)` | Maps each order into fiscal/calendar quarters (`Q1`–`Q4`). |
| **Q** | `Profit_Margin_Pct` | Percentage | `=IF(H2>0, I2/H2, 0)` | Calculates order-level net profit margin (`0.0%` on lost/returned orders). |
| **R** | `Revenue_Lost_INR` | Currency (`₹`) | `=IF(OR(J2="Cancelled", J2="Returned"), H2, 0)` | Captures gross revenue lost due to pre-delivery cancellations or post-delivery returns. |

---

## 3. Core Dashboard KPI Definitions (`KPI Summary` & `Executive Dashboard`)

| KPI Name | Calculation Definition | Workbook Value |
| :--- | :--- | :--- |
| **Total Sales** | `=SUM('Raw Data'!H2:H10001)` | **₹15,57,89,894** |
| **Total Profit** | `=SUM('Raw Data'!I2:I10001)` | **₹3,31,67,008** |
| **Total Orders** | `=COUNTA('Raw Data'!A2:A10001)` | **10,000** |
| **Total Units Sold** | `=SUM('Raw Data'!F2:F10001)` | **24,926** |
| **Average Order Value (AOV)** | `Total Sales / Total Orders` | **₹15,579** |
| **Profit Margin %** | `Total Profit / Total Sales` | **21.29%** |
| **Delivered Orders** | `=COUNTIF('Raw Data'!J2:J10001, "Delivered")` | **8,147** (`81.47%`) |
| **Shipped Orders** | `=COUNTIF('Raw Data'!J2:J10001, "Shipped")` | **868** (`8.68%`) |
| **Returned Orders & Rate %** | `=COUNTIF('Raw Data'!J2:J10001, "Returned") / Total Orders` | **485** (`4.85%`) |
| **Cancelled Orders & Rate %** | `=COUNTIF('Raw Data'!J2:J10001, "Cancelled") / Total Orders` | **500** (`5.00%`) |
| **Total Revenue Lost** | `=SUM('Raw Data'!R2:R10001)` | **₹1,56,48,743** |

---

## 4. Data Notes & Assumptions
* **Dataset Origin:** Simulated Amazon India e-commerce dataset created for business intelligence, executive reporting, and portfolio demonstration purposes.
* **Profit Recognition Rule:** Profit is recognized strictly on `Delivered` and active `Shipped` orders; `Returned` and `Cancelled` transactions reflect `₹0` realized profit and contribute to `Revenue_Lost_INR`.