# Amazon Warehouse Operations Audit — Q1 2025 (Power BI)

An end-to-end operational analytics dashboard built in **Power BI** to audit warehouse efficiency, labor safety, inventory health, supplier reliability, and return-sorting leaks across 6 fulfillment centers (`ABE7`, `ATL7`, `DFW7`, `IND7`, `PHX7`, `RNO7`).

---

## Business Problem
High-volume fulfillment networks often hide operational leaks behind top-level averages—such as high supplier ratings masking millions in unreceived stock, or broken return-sorting workflows restocking defective items. This 4-page executive report uncovers **10 core operational bottlenecks** across Q1 2025 so leadership can act on cost, safety, and revenue leaks.

---

## Key Insights Discovered
* **Split-Order Cost Leak:** **96.7%** of multi-item orders are split across multiple warehouses, driving up fulfillment and shipping costs.
* **Night Shift Safety & Speed Gap:** Night shifts run **32% slower** (79.51 UPH vs. 117.28 UPH on Day shifts) and carry the highest accident rate (**1.81 incidents per 100 shifts**), with `DFW7` accounting for **60% of all safety incidents**.
* **Inventory Surge & Supplier Shortages:** On-hand inventory surged **+64.9%** in Q1 (`$3.43M` to `$5.65M`), with every category exceeding the 90-day supply target—while high supplier delivery scores masked **$2.39M in inbound shortages** (75.03% actual fill rate).
* **Broken Return Sorting:** **48 defective/damaged items were restocked** while **75 good items were disposed/liquidated**. Internal operational mistakes drove **79.6% of total refunds ($23.1K)**, and overall order cancellations hit **17.2%** (`$52.36K` in lost revenue).

---

## Dashboard Preview

### 1. Executive Summary — Q1 2025 Operations Audit
![Executive Summary](images/01_executive_summary.png)

### 2. Warehouse & Robots — Speed, Cost & Safety Audit
![Warehouse and Robots](images/02_warehouse_and_robots.png)

### 3. Inventory & Suppliers — Overstock & Inbound Shortages
![Inventory and Suppliers](images/03_inventory_and_suppliers.png)

### 4. Returns & Orders — Broken Sorting, Cancellations & Problem SKUs
![Returns and Orders](images/04_returns_and_orders.png)

---

## Data Model & Architecture
Built using a **Multi-Fact Star Schema (Galaxy Schema)** with **5 Fact tables** and **5 Dimension tables** to support cross-domain operational analysis:

![Data Model](images/05_data_model_star_schema.png)

* **Fact Tables:** `Fact_InboundShipments`, `Fact_InventoryDaily`, `Fact_LaborProductivity`, `Fact_OrderLines`, `Fact_Returns`
* **Dimension Tables:** `Dim_Date`, `Dim_Employee`, `Dim_FulfillmentCenter`, `Dim_Product`, `Dim_Supplier`
* **DAX Measures:** 14 custom measures organized in a dedicated `_Measures` table, including semi-additive inventory valuation (`LASTDATE`), overtime-adjusted labor cost per unit, and dynamic DAX conditional formatting (`Return Cell Color`, `Return Font Color`). View all formulas in [`dax/measures.md`](dax/measures.md).

---

## Tools & Skills Used
* **Power BI Desktop** — Interactive 4-page dashboard design, slicers, and custom visual hierarchy
* **Data Modeling** — Multi-fact Star Schema design and relationship management
* **DAX** — `SUMX`, `CALCULATE`, `DIVIDE`, `RELATED`, `LASTDATE`, `FILTER`, `SWITCH`, and dynamic conditional formatting

---

## How to Use This Repository
1. Download [`Amazon_Warehouse_Operations_Audit.pbix`](Amazon_Warehouse_Operations_Audit.pbix) and open it in **Power BI Desktop**.
2. Or view the static export in [`Amazon_Warehouse_Operations_Audit.pdf`](Amazon_Warehouse_Operations_Audit.pdf) directly in your browser.
3. Inspect the complete DAX logic in [`dax/measures.md`](dax/measures.md).