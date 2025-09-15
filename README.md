

# Mutual Fund Lakehouse Analytics Project

## Project Overview

This project delivers a robust Lakehouse solution for mutual fund analytics, supporting end-to-end ingestion, cleansing, enrichment, analytics, and reporting. 

---

## Milestones & Features

- **Milestone :**  
  - Data ingestion, cleansing, enrichment, partitioning, and governance implemented.
  - Delta Lake used for ACID transactions and time travel.
  - Data dictionary and lineage documented.
  - Modularize workflow with Databricks Jobs.
  - Build a data pipeline monitoring/reporting
  - Plot the performance of up to 3 selected funds.

- 

---

## Data Dictionary (Key Tables)

| Table         | Description                         |
|---------------|-------------------------------------|
| AMC           | Asset management company master     |
| FundCategory  | Mutual fund category master         |
| MutualFund    | Mutual fund master (with ISINs)     |
| NavHistory    | Daily NAV and price history         |

---

## Usage Guide

1. **Run Milestone Notebooks:**  
   Execute milestone1–milestone6 notebooks in order for full pipeline execution.

2. **Return Calculations:**  
   Use provided functions to compute monthly, yearly, and since-inception returns for each fund.

3. **Visualize Fund Performance:**  
   Select up to 3 funds and plot their performance for the last 3 months using built-in charts.

4. **Monitor Pipeline:**  
   Review pipeline status, data volumes, anomalies, and error logs after each run.

---

## Governance & Security
- **everything in RBAC is documented only
- **RBAC** enforced across all layers (Bronze, Silver, Gold, Error, Metadata).
- **Audit logging** and **data lineage** tracked for compliance.
- **Partitioning** and **Delta Lake** optimize performance and enable historical analysis.

---

## Contact

For support contact me adityapra14037@gmail.com

