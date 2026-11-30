# 📦 Supply Chain & Inventory Optimization Model (Microsoft Excel)

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Supply Chain Analytics](https://img.shields.io/badge/Domain-Supply_Chain_%26_Inventory-0052CC?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end quantitative inventory management and business intelligence model built in **Microsoft Excel** for *Apex Hardware Solutions*. This project applies the **80/20 Pareto Principle (ABC Classification)** alongside core supply chain formulas (**Safety Stock**, **Reorder Point**, and **Economic Order Quantity**) to eliminate stockouts, reduce excess working capital, and automate replenishment decisions.

---

## 🎯 Business Problem & Objective

* **Scenario:** *Apex Hardware Solutions* manages a catalog of **40 core SKUs** across four product categories (*Electrical, Hand Tools, Power Tools, and Safety Gear*).
* **The Challenge:** Without systematic reorder thresholds, the company faced recurring stockouts on high-revenue tools while simultaneously tying up warehouse space and working capital in slow-moving, overstocked inventory.
* **The Objective:** Build a dynamic, self-updating Excel analytical engine and executive dashboard that classifies inventory value, calculates mathematically optimal order quantities, and flags immediate procurement actions.

---

## 🧮 Methodology & Quantitative Framework

### 1. ABC Inventory Classification (Pareto Analysis)
SKUs were ranked by **Annual Consumption Value** ($\text{Annual Demand} \times \text{Unit Cost}$) and segmented using cumulative spend thresholds:
* **Class A (Top ~80% of Spend):** High-value items requiring strict inventory tracking, frequent cycle counts, and tight supplier lead-time management.
* **Class B (Next ~15% of Spend):** Moderate-value items managed through standard automated reorder triggers.
* **Class C (Bottom ~5% of Spend):** Low-cost, high-volume consumables managed via bulk ordering to minimize administrative overhead.

### 2. Core Inventory Control Formulas
* **Safety Stock (Buffer Inventory):** Protects against demand spikes during supplier lead times:
  $$\text{Safety Stock} = (\text{Max Daily Sales} \times \text{Lead Time}) - (\text{Avg Daily Sales} \times \text{Lead Time})$$
* **Reorder Point (ROP):** Identifies the exact unit threshold that triggers a new purchase order:
  $$\text{ROP} = (\text{Avg Daily Sales} \times \text{Lead Time}) + \text{Safety Stock}$$
* **Economic Order Quantity (EOQ):** Determines the optimal order batch size to minimize combined ordering and holding costs:
  $$\text{EOQ} = \sqrt{\frac{2 \times \text{Annual Demand} \times \text{Order Cost}}{\text{Unit Cost} \times \text{Holding Cost \%}}}$$

### 3. Automated Stock Action Rules
Using nested `IF` logic and conditional formatting, every SKU is assigned a real-time operational status:
* 🔴 **`REORDER NOW`**: $\text{Current Stock} \le \text{ROP}$ *(Immediate purchase order required to prevent stockout)*
* 🟢 **`OPTIMAL`**: $\text{ROP} < \text{Current Stock} \le (\text{ROP} + \text{EOQ})$ *(Healthy inventory level)*
* 🟡 **`OVERSTOCKED`**: $\text{Current Stock} > (\text{ROP} + \text{EOQ})$ *(Excess working capital; pause reorders)*

---

## 📊 Key Findings & Strategic Recommendations

1. **High Spend Concentration (Pareto Effect):** Class A items represent **57.5% of SKU volume** (23 SKUs) but drive **78.7% of total annual spend**, confirming that procurement negotiations should prioritize Class A suppliers first.
2. **Immediate Stockout Mitigation:** **3 critical SKUs** (`7.5%` of catalog) have fallen below their Reorder Point and require immediate purchase orders.
3. **Working Capital Recovery:** **11 SKUs** (`27.5%` of catalog) are currently overstocked. Halting replenishment on these items until stock normalizes will free up warehouse capacity and cash flow.

---

## 🖥️ Workbook Architecture & Dashboard Features

The Excel workbook is structured into four clean, interconnected tabs:
1. **`Overview`**: Executive summary, project methodology, and dynamic `COUNTIF`/`SUMIF` summary tables breaking down spend and action counts.
2. **`Dashboard`**: Interactive BI view featuring:
   * **ABC Pareto Combo Chart:** Dual-axis visualization displaying individual SKU spend alongside cumulative percentage and an explicit **80% Class A threshold line**.
   * **Stock Action Breakdown Chart:** Visual distribution of `OPTIMAL`, `OVERSTOCKED`, and `REORDER NOW` items.
   * **Interactive Slicers:** Filter buttons for `Category` and `ABC_Class` enabling instant executive drill-downs.
3. **`ABC_Analysis`**: The core calculation engine formatted as an official Excel Table with conditional formatting and frozen headers.
4. **`inventory_optimization_dataset`**: Raw baseline dataset preserved for auditability.

---

## 📸 Dashboard Preview

![Executive Dashboard](images/dashboard_preview.png)


## 🛠️ Skills & Excel Capabilities Demonstrated

 * Supply Chain Analytics: ABC Analysis, Safety Stock, Reorder Point (ROP), Economic Order Quantity (EOQ).

 * Excel Formulas & Logic: IF, SUMIF, COUNTIF, SQRT, ROUND, absolute/relative cell referencing.

 * Data Modeling & UX: Structured Excel Tables (Ctrl + T), Conditional Formatting, Dynamic Slicers, Multi-Axis Combo Charts, Executive Reporting Layout.

## 📂 Repository Structure

```text
├── README.md                                  # Project documentation & analytical summary
├── Apex_Hardware_Inventory_Model.xlsx         # Complete interactive Excel workbook
└── inventory_optimization_dataset.csv         # Raw input dataset (40 SKUs)
