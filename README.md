# Operations MIS & Commercial Control Tower (2023–2026)

An interactive, two-page **Power BI** Control Tower built for **Apex Global Logistics** (simulated enterprise portfolio) to unify commercial revenue tracking with day-to-day customs clearance, port SLA monitoring, and carrier benchmarking across **28,200 shipments**.

---

## Dashboard Preview

### Page 1: Executive Control Tower
![Executive Control Tower](Screenshot%202026-11-28%20182946.png)

### Page 2: Monthly & Carrier Deep-Dive
![Monthly & Carrier Deep-Dive](Screenshot%202026-11-28%20183008.png)

---

## Business Problem
In freight forwarding and supply chain operations, top-line billing growth often masks operational leakage. Port congestion, customs clearance delays, and client duty holds trigger heavy demurrage penalties that erode operating margins. This Control Tower connects **executive financial KPIs** with **granular operational exceptions** so leadership and ops teams can act from a single view.

---

## Key Insights & Metrics (2023–2026)
* **Commercial Performance:** ₹763.81 Cr in total invoiced revenue and ₹85.72 Cr in net gross profit (**11.22% operating margin**), with 2025 YoY growth of **+17.7%**.
* **47-Month Trajectory:** Monthly billing averaged **₹16.25 Cr/mo**, peaking at **₹20.00 Cr in Dec 2025**.
* **Demurrage Leakage:** **₹23.42 Cr** total detention/demurrage impact across 4 Indian gateways, with **JNPT (Nhava Sheva)** alone accounting for **₹10.50 Cr** (44.8% of total leakage).
* **SLA & Customs Speed:** **64.6%** overall On-Time Delivery (OTD) SLA and **2.47 Days** average customs TAT (ICEGATE / BOE Out-of-Charge).
* **Primary Delay Drivers:** Client Duty Payment Delays (1,702), Physical Inspections (1,689), and Port Congestion (1,689) lead operational bottlenecks.
* **Carrier Benchmarking:** Tracks **29,164 TEUs** and **2,99,522 MT** across 9 partners—Ocean lines (Evergreen, Hapag-Lloyd, Maersk, MSC, CMA CGM) drive ₹109–113 Cr each at ~18.5d avg transit TAT, while Air Cargo partners clear in **4.0d**.
* **Actionable Ops:** Automated **Priority Exception Watchlist** surfaces active ₹85,000 high-demurrage holds (7d+) for immediate intervention.

---

## Technical Architecture
* **Tools Used:** Microsoft Power BI Desktop, Power Query (M), DAX, Star Schema Data Modeling.
* **ETL & Data Cleaning (Power Query):**
  * Cleaned raw ERP shipment exports: removed duplicates, standardized text casing, handled null values, and normalized transport modes (`Ocean` vs. `Air`).
  * Built a Star Schema linking the cleaned fact table to a dedicated `Dim_Calendar` table for 47-month time-intelligence analysis.
* **DAX & Dashboard UX:**
  * Dynamic KPI cards with conditional subtitles (e.g., auto-detecting peak billing month `Dec 2025`).
  * Dual-axis 47-month revenue vs. gross profit area chart with custom `₹ Cr` axis formatting.
  * Custom tie-breaker ranking logic for the Priority Exception Watchlist.
  * Synced cross-page slicers (`Year`, `Pillar`, `Port`, `Mode`), page navigation buttons, and a one-click **Reset** bookmark.

---

## How to Use
1. Download the `.pbix` file from this repository (if uploaded) and open it in **Microsoft Power BI Desktop**.
2. Use the top slicers to filter by Year, Service Pillar, Gateway Port, or Mode, and switch between pages using the top-left navigation buttons.

---

*Disclaimer: This project is built on a simulated 28,200-row logistics dataset ("Apex Global Logistics") created solely for portfolio and analytics demonstration purposes.*
