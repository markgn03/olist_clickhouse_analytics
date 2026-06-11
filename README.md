# Real-Time E-Commerce Analytics with ClickHouse and Row-Level Security (RLS)

High-performance analytical infrastructure for processing e-commerce transactions (Olist dataset) using a columnar database and row-level data access governance.

## Business & Tech ROI
* Query Performance: Migrated analytical queries from transactional storage to ClickHouse, achieving a 0.003-second response time for regional sales aggregations.
* Efficiency: Implemented ClickHouse Materialized Views on the SummingMergeTree engine to pre-aggregate sales metrics on the fly during data insertion, eliminating computational overhead at runtime.
* Data Governance: Secured commercial data by implementing Row-Level Security (RLS) in Power BI using dynamic DAX filtering, restricting regional managers to their respective territories (e.g., SP, RJ) while maintaining full visibility for top management.

## Tech Stack
Docker | ClickHouse | Power BI Desktop | DAX (Row-Level Security) | Windows ODBC Driver

## Core Architecture
* docker-compose.yaml — Infrastructure setup (ClickHouse server configuration)
* data/ — Local raw data directory (ignored by git)
* default.mv_sales_by_region — Materialized View database layer for real-time aggregation
* olist_analytics.pbix — Power BI Dashboard with active RLS roles

## Security & Governance Implementation (RLS Showcase)
Data access is restricted at the row level inside the Power BI data model using optimized DAX rules:
* SP_Manager Role -> [customer_state] = "SP" (Filters dashboard to show São Paulo data only)
* RJ_Manager Role -> [customer_state] = "RJ" (Filters dashboard to show Rio de Janeiro data only)

## Visuals & RLS Proofs

### 1. Full Executive View (All Regions)
Full un-filtered dashboard showing complete nationwide e-commerce distribution.
![Full Executive View](images/dashboard_full.png)

### 2. Restricted Regional View (SP_Manager Role Active)
Row-Level Security in action. The dashboard automatically filters out all other states, recalculating metrics exclusively for São Paulo infrastructure.
![Restricted Regional View](images/dashboard_rls_sp.png)