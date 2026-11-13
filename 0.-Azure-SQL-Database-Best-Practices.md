# Azure SQL Database Best Practices

## 1. Infrastructure & Cost Optimization

* **Compute & Tier Sizing (DTU vs. vCore):** Starting small (e.g., Standard S2 / 50 DTUs for Dev) and scaling up prevents over-provisioning. While DTU-based **Premium** tiers (P1 / 125 DTUs) provide strong I/O and local SSD storage for heavy ETL workloads, the **vCore purchasing model** (General Purpose or Business Critical) allows independent scaling of compute and storage, easier migration paths, and Azure Hybrid Benefit cost savings.

---

## 2. Physical Storage & Indexing Strategy

* **Staging & Dimensions (`stg.*`, `dim.*`):** Use Clustered Primary Keys on natural/surrogate keys to optimize point lookups and `MERGE` joins, and add non-clustered indexes on foreign/lookup keys (like `EmployeeID` in `dim.People` or `ClientID` in `dim.Client`) to speed up staging view lookups.
* **Large Fact Tables (`fact.Invoice`):** When fact tables grow into the multi-million-row range, transition from a rowstore Clustered Primary Key to a **Clustered Columnstore Index (CCI)** (paired with a non-clustered primary key) and **Date-based Table Partitioning** (e.g., partitioning by `InvoiceDateSID` by year or quarter) to accelerate Power BI analytical aggregations and compress storage.

---

## 3. Automated Maintenance & Monitoring

* **Index & Statistics Maintenance:** Because Azure SQL Database lacks a built-in SQL Server Agent, schedule a weekly maintenance job using **Azure Automation Runbooks**, **Elastic Jobs**, or an **Azure Data Factory (ADF)** stored procedure activity (such as Ola Hallengren's `IndexOptimize` script) to handle index reorganization/rebuilds and `UPDATE STATISTICS`.
* **Query Performance Insight & Automatic Tuning:** Alongside **Query Performance Insight**, enable **Automatic Tuning** (`FORCE_LAST_GOOD_PLAN` and `CREATE_INDEX`) in the Azure Portal so Azure SQL can automatically detect and remediate query plan regressions caused by parameter sniffing or skewed ETL loads.

---

## 4. Data Warehouse Modeling & Governance

* **Data Warehouse Modeling Standards:** Enforce soft deletes (`IsDeleted`), audit timestamps (`ETL_InsertDate`, `ETL_UpdateDate`), SCD Type 1 (`dim.Client`, `dim.Project`, `dim.Currency`), SCD Type 2 (`dim.People`), and `INT IDENTITY` surrogate keys across all core tables.