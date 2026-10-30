# Architecture

## File Structure

```text
azure_sql_database/
├── StoredProcedures/
│   └── etl/
│       ├── usp_Merge_Dim_Client.sql       # Idempotent MERGE procedure performing SCD Type 1 updates and soft-delete logic for client master data.
│       ├── usp_Merge_Dim_Currency.sql     # Idempotent MERGE procedure managing currency exchange rates in the conformed currency dimension.
│       ├── usp_Merge_Dim_People.sql       # Stored procedure implementing SCD Type 2 logic (versioning rows via ValidFrom/ValidTo) for employee records.
│       ├── usp_Merge_Dim_Project.sql      # Stored procedure performing SCD Type 1 updates for project attributes and resolving outrigger keys.
│       └── usp_Merge_Fact_Invoice.sql     # Stored procedure loading transactional billing facts into fact.Invoice using composite business key matching.
├── Tables/
│   ├── dim/
│   │   ├── Client.sql                     # SCD Type 1 dimension table storing standardized client metadata (Client Code, Name, Parent Client ID).
│   │   ├── Currency.sql                   # SCD Type 1 dimension table storing ISO currency pairs and period exchange rates.
│   │   ├── Date.sql                       # SCD Type 0 static calendar dimension populated with YYYYMMDD integer smart keys and time attributes.
│   │   ├── People.sql                     # SCD Type 2 dimension table tracking historical demographic and organizational changes for employees.
│   │   └── Project.sql                    # SCD Type 1 dimension table storing project, phase, and task hierarchies alongside role-playing outrigger keys.
│   ├── fact/
│   │   └── Invoice.sql                    # Central transactional fact table recording financial billing activity, foreign surrogate keys, and balances.
│   └── stg/
│       ├── MasterData_Currency.sql        # Staging landing table for raw exchange rate reference data.
│       ├── Sage_People.sql                # Staging landing table for raw employee HR data ingested from Sage HR.
│       ├── Vantage_Client.sql             # Staging landing table for raw client records from Deltek Vantagepoint.
│       ├── Vantage_Invoice.sql            # Staging landing table for raw invoice and billing transactions from Deltek Vantagepoint.
│       ├── Vantage_People.sql             # Staging landing table for raw employee financial and rate data from Deltek Vantagepoint.
│       └── Vantage_Project.sql            # Staging landing table for raw project Work Breakdown Structure (WBS) data from Deltek Vantagepoint.
└── Views/
    ├── pbi/
    │   ├── vw_Dim_Client.sql              # Exposes active non-deleted clients (IsDeleted = 0) with business-friendly column headers for Power BI.
    │   ├── vw_Dim_Currency.sql            # Exposes active currency reference data for reporting relationships.
    │   ├── vw_Dim_People.sql              # Exposes active current employee records (IsCurrent = 1 and IsDeleted = 0) with formatted full names.
    │   ├── vw_Dim_Project.sql             # Exposes non-deleted projects and role-playing outrigger keys ready for Power BI star schema relationships.
    │   └── vw_Fact_Invoice.sql            # Exposes transactional invoice facts and measure attributes for Power BI report modeling.
    └── stg/
        ├── vw_Dim_Client.sql              # Cleanses and standardizes raw client records prior to merging into dim.Client.
        ├── vw_Dim_Currency.sql            # Extracts unique ISO currency pairs and reformats period rates for dim.Currency.
        ├── vw_Dim_People.sql              # Merges and deduplicates raw Sage HR and Deltek Vantagepoint employee data into a unified staging stream.
        ├── vw_Dim_Project.sql             # Resolves surrogate keys (SIDs) for clients, active SCD2 people outriggers, and dates for project loading.
        └── vw_Fact_Invoice.sql            # Resolves foreign surrogate keys (ProjectSID, ClientSID, CurrencySID, DateSIDs) for invoice fact ingestion.
```

## Logical Entity-Relationship Diagram (Kimball Star Schema)

```text
                       ┌──────────────────────────────┐
                       │          dim.Date            │
                       ├──────────────────────────────┤
                       │ PK  DateSID (INT)            │
                       │     FullDate                 │
                       │     Year / Quarter / Month   │
                       └──────────────┬───────────────┘
                                      │
           ┌──────────────────────────┴──────────────────────────┐
           │ (StartDateSID,                                      │ (InvoiceDateSID,
           │  EndDateSID,                                        │  InvoiceDueDateSID)
           │  ContractDateSID)                                   │
           ▼                                                     ▼
┌─────────────────────────────────┐                    ┌──────────────────────────┐
│           dim.Project           │                    │       fact.Invoice       │
├─────────────────────────────────┤                    ├──────────────────────────┤
│ PK  ProjectSID                  ├───────────────────►│ PK  InvoiceSID           │
│ SK  SourceSystem,               │   (FK ProjectSID)  │ SK  SourceSystem,        │
│     DeltekProjectID,            │                    │     ProjectSID,          │
│     DeltekPhaseID,              │                    │     InvoiceNumber        │
│     DeltekTaskID                │                    │ FK  ProjectSID           │
│ FK  ProjectClientSID            │                    │ FK  ClientSID            │
│ FK  BillingClientSID            │                    │ FK  TransactionCurrencySID◄──────┐
│ FK  ProjectDirectorPeopleSID    │                    │ FK  InvoiceDateSID       │       │
│ FK  ProjectManagerPeopleSID     │                    │ FK  InvoiceDueDateSID    │       │
│ FK  BillerPeopleSID             │                    │     InvoiceDescription   │       │
│ FK  ServiceLineManagerPeopleSID │                    │     InvoiceBalance       │       │
│ FK  TechDisciplineManagerSID    │                    └────────────┬─────────────┘       │
│ FK  ProjectAdminPeopleSID       │                                 │                     │
│ FK  ProposalManagerPeopleSID    │                                 │                     │
│ FK  StartDateSID                │                                 │                     │
│ FK  EndDateSID                  │                                 │                     │
│ FK  ContractDateSID             │                                 │                     │
│     ProjectName                 │                                 │                     │
└────────────────┬────────────────┘                                 │                     │
                 │                                                  │                     │
                 │ (7 Role-Playing Outriggers)                      │                     │
                 ▼                                                  ▼                     │
┌─────────────────────────────────┐                    ┌──────────────────┐               │
│           dim.People            │                    │    dim.Client    │               │
├─────────────────────────────────┤                    ├──────────────────┤               │
│ PK  PeopleSID                   │                    │ PK  ClientSID    │◄──────────────┤
│ NK  EmployeeID                  │                    │ NK  ClientID     │ (ProjectClientSID,
│     FirstName, LastName, Email  │                    │     ClientName   │  BillingClientSID,
│     JobTitle, Org Structure     │                    │     City, Country│  ClientSID)
│     SCD2: ValidFrom, ValidTo    │                    └──────────────────┘               │
│     SCD2: IsCurrent, IsDeleted  │                                                       │
└─────────────────────────────────┘                                                       │
                                                                                          │
                                                       ┌──────────────────┐               │
                                                       │   dim.Currency   │               │
                                                       ├──────────────────┤               │
                                                       │ PK  CurrencySID  ├───────────────┘
                                                       │ NK  CurrencyCode │ (TransactionCurrencySID)
                                                       │     CurrencyName │
                                                       └──────────────────┘
```

## Data Warehouse Object Lineage Architecture

```text
[ RAW STAGING TABLES ]        [ PREPARATION STAGING VIEWS ]      [ CONFORMED DIM / FACT ]          [ POWER BI REPORTING VIEWS ]

stg.Vantage_Client       ───► stg.vw_Dim_Client         ───► dim.Client (SCD1)          ───► pbi.vw_Dim_Client
                                                                 ▲
stg.MasterData_Currency  ───► stg.vw_Dim_Currency       ───► dim.Currency (SCD1)        ───► pbi.vw_Dim_Currency
                                                                 ▲
stg.Vantage_People       ───┐                                    │
stg.Sage_People          ───┴►stg.vw_Dim_People         ───► dim.People (SCD2)          ───► pbi.vw_Dim_People
                                                                 ▲
stg.Vantage_Project      ───► stg.vw_Dim_Project        ───► dim.Project (SCD1)         ───► pbi.vw_Dim_Project
                                                                 ▲
stg.Vantage_Invoice      ───► stg.vw_Fact_Invoice       ───► fact.Invoice (Fact)        ───► pbi.vw_Fact_Invoice
                                                                 ▲
                                                                 │
                                                      [ ETL MERGE PROCEDURES ]
                                                      etl.usp_Merge_Dim_Client
                                                      etl.usp_Merge_Dim_Currency
                                                      etl.usp_Merge_Dim_People
                                                      etl.usp_Merge_Dim_Project
                                                      etl.usp_Merge_Fact_Invoice
```

# Concepts

## Kimball

Kimball refers to the Dimensional Modeling methodology created by Ralph Kimball. It is one of the most widely adopted architectures for designing enterprise Data Warehouses and Business Intelligence (BI) systems.
* The core philosophy of the Kimball approach is bottom-up and user-centric: the data warehouse should be designed around business processes (like sales, invoicing, or inventory) and formatted so end users and BI tools (like Power BI or Tableau) can query and understand it easily.

### 4 Core Steps of Kimball Modeling

Every Kimball design process follows four sequential steps:
* Select the Business Process: Identify the operational activity you want to model (e.g., Invoicing, Project Management, Retail Sales).
* Declare the Grain: Define exactly what one single row in the fact table represents (e.g., One individual invoice line item, One daily account snapshot). Declaring the grain first is critical—it prevents mixing granularities in the same table.
* Identify the Dimensions: Determine the context or "verbs/nouns" surrounding the business process—the Who, What, Where, When, and Why (e.g., dim.Client, dim.Project, dim.Date, dim.Currency).
* Identify the Facts: Determine the numerical measurements or metrics generated by the business process (e.g., InvoiceBalance, ContractAmount, PaidAmount).

## Dimension Table

Dimension Table is a foundational table in a Kimball star schema data warehouse that provides context, descriptive attributes, and background detail for a business process.
* While Fact Tables hold the numerical measurements (metrics like invoice amounts or timesheet hours), Dimension Tables store the "verbs and nouns"—the Who, What, Where, When, and Why surrounding those numbers.

### Conformed Dimension

Conformed Dimension is a single, standardized dimension table designed to be shared and reused across multiple fact tables and business processes across an entire enterprise.
* In Kimball dimensional modeling, conformed dimensions are the "glue" that holds an enterprise data warehouse together. Without conformed dimensions, you end up with isolated data silos; with them, you can perform cross-functional reporting across different areas of the business.

### Outrigger Dimension

An Outrigger Dimension is a dimension table that joins directly to another dimension table rather than joining directly to a fact table.
* In a classic Kimball Star Schema, all dimension tables connect directly to the central fact table like the points of a star. An outrigger breaks this strict rule slightly, creating a mini-relationship between two dimensions.

## Slowly Changing Dimension (SCD)

Slowly Changing Dimension (SCD) is a Kimball data warehousing concept used to manage and track changes to dimension attributes over time.
* In operational source systems (like Deltek or PeopleHR), when an employee changes their job title or a client updates their billing address, the database usually overwrites the old record. In a data warehouse, simply overwriting data can break historical reporting. SCD strategies define how the data warehouse retains or overwrites historical context when operational data changes.

### SCD Type 0

Slowly Changing Dimension Type 0 (SCD Type 0) is a dimensional modeling technique where dimension attributes never change. Once an attribute value is inserted into the data warehouse, it remains permanently static and immutable.
* While types 1, 2, and 3 define different ways to process updates, SCD Type 0 explicitly forbids updates.

### SCD Type 1

Slowly Changing Dimension Type 1 (SCD Type 1) is a data warehousing technique where changed attribute values in a dimension table directly overwrite existing values.
* Unlike SCD Type 2—which creates a new row to preserve historical changes—SCD Type 1 maintains no history. The database table simply reflects the current, most up-to-date state of the source system.

### SCD Type 2

Slowly Changing Dimension Type 2 (SCD Type 2) is a dimensional modeling technique used in data warehousing to preserve complete historical accuracy when dimension attributes change over time.
* Instead of overwriting old data (Type 1), a Type 2 update adds a new row with a new surrogate key every time a tracked attribute changes. It uses effective date ranges (ValidFrom / ValidTo) and status flags to isolate current records from past versions.

### SCD Type 3

Slowly Changing Dimension Type 3 (SCD Type 3) is a dimensional modeling technique where historical changes are tracked by adding new columns to the existing table, rather than adding new rows (Type 2) or overwriting data (Type 1).
* SCD Type 3 is designed to preserve limited history—specifically, comparing a Current Value against a Prior/Previous Value for an attribute within the exact same record.

## Fact Table

Fact Table is the central table in a Kimball star schema data warehouse. It stores the numerical measurements, metrics, and facts produced by a specific business process (such as issuing an invoice, logging a timesheet, or recording an expense).
* While Dimension Tables provide context (Who, What, Where, When), the Fact Table contains the quantitative values that you aggregate, sum, average, or calculate in reports (How Much, How Many).

### Transactional Fact Table

Transactional Fact Table is the most common and fundamental type of fact table in Kimball dimensional modeling. It records a single line item or event at the exact moment and place it occurs in a business process.
* Every row in a transactional fact table represents an atomic transaction—such as issuing an invoice, recording a timesheet entry, swipe of a credit card, or making a bank deposit.

## Surrogate Key and Natural Key

### Surrogate Key

Surrogate Key is an artificial, system-generated primary key—typically an auto-incrementing integer (INT IDENTITY(1,1)) or a hash key—assigned to every record in a data warehouse table.
* Unlike a Natural Key (or Business Key, such as Deltek's ClientID or an employee's Social Security Number), a surrogate key has no business meaning outside the data warehouse environment.

### Natural Key

Natural Key (also frequently called a Business Key or Domain Key) is an identifier that already exists in the real world or within an operational source system (such as Deltek Vantagepoint or PeopleHR). It uniquely identifies a business entity in the operational domain before that data ever reaches the data warehouse.
* Unlike a Surrogate Key—which is an artificial integer created inside the warehouse—a natural key carries explicit operational meaning to business users.

## Benefits of Specific Designs

### Benefits of Surrogate Key

1. Fundamental Requirement for SCD Type 2 (Historical Tracking)
This is the single most important reason for surrogate keys. Under Slowly Changing Dimension (SCD) Type 2, when an attribute changes (e.g., an employee changes departments or job titles), you insert a new row into the dimension table to capture the new state while preserving history.
* A single natural key (EmployeeID = 'EMP-100') now exists on multiple rows in dim.People.
* Natural keys can no longer serve as unique primary keys.
* A surrogate key (PeopleSID = 101 for Junior level, PeopleSID = 205 for Senior level) allows the data warehouse to uniquely identify each historical snapshot and point fact transactions to the exact version active at that point in time.

2. High-Performance Query Joins & Storage Efficiency
* Integer Joins: Surrogate keys use standard fixed-width integers (INT = 4 bytes or BIGINT = 8 bytes). Natural keys are often long, variable strings (VARCHAR(32) or NVARCHAR(50)).
* Storage Compression: In fact tables containing tens of millions of rows, storing a 4-byte integer foreign key instead of a 32-byte string natural key saves gigabytes of memory and storage.
* Power BI VertiPaq Optimization: Power BI’s in-memory engine compresses and builds relationships exponentially faster on integer surrogate keys than on string business keys.

3. Multi-Source System Integration (Disambiguation)
When integrating multiple ERP or HR sources (e.g., Deltek Vantagepoint and PeopleHR):
* Both systems might independently use the same key value (e.g., Deltek uses client code 1001 and PeopleHR uses employee ID 1001).
* Combining them into a shared dimension table using natural keys causes primary key collisions.
* Surrogate keys assign unique warehouse identifiers (ClientSID = 1, PeopleSID = 2) regardless of source system overlaps.

4. Shielding the Data Warehouse from Source ERP Changes
Source systems frequently undergo operational changes outside your control:
* An ERP migration renumbers customer IDs.
* A corporate merger updates account code structures.
* A system admin reuses or recycles a deleted employee number.
If facts and dimensions are joined on natural keys, source changes break your historical reports. Surrogate keys act as an insulation layer—upstream natural key changes require an update only in the dimension mapping, leaving millions of historical fact rows untouched.

5. Graceful Handling of "Unknown" or "Late-Arriving" Data
In fact processing, an invoice might arrive referencing a ClientID that hasn't been ingested into dim.Client yet.
* With surrogate keys, you can point the fact row to a pre-defined -1 (Unknown Client) surrogate key row in dim.Client.
* This prevents foreign key constraint failures and allows fact loading to proceed seamlessly without dropping valid financial transactions.

### Benefits of No Foreign Key

**1. Superior ETL/ELT Write Performance**
* Eliminates Validation Bottlenecks: In an OLTP database, every INSERT or UPDATE into a child table forces the database engine to perform a synchronous index lookup on every referenced parent table. For a bulk load of 10 million rows into fact.Invoice, that means 30 to 40 million extra key checks across dim.Project, dim.Client, dim.Date, and dim.Currency. Removing FKs removes this write-amplification entirely.
* Unlocks Massively Parallel Processing (MPP): Cloud data warehouses (Snowflake, BigQuery, Redshift, Azure Synapse) distribute data across independent storage nodes. Enforcing foreign key constraints across distributed nodes requires heavy inter-node network communication and locking, which destroys scaling efficiency.
* Faster Index Maintenance: Dropping FK constraints removes the non-clustered index lookup dependency trees, allowing Azure SQL Database and Azure Data Factory (ADF) to utilize fast bulk-insert methods (bcp, BULK INSERT, or ADF High-Throughput Copy).

**2. Pipeline Resilience and Concurrency**
* Eliminates Strict Execution Dependency: With physical FKs, pipelines must run in a strict rigid sequence (dim.Client $\to$ dim.Project $\to$ fact.Invoice). Without physical FK constraints, ADF pipelines can run dimension loads and fact loads concurrently in parallel, significantly shortening the nightly ETL batch window.
* Prevents Pipeline Failures on Late-Arriving Data: If an invoice arrives from Deltek referencing a brand-new ClientID or ProjectID that hasn't synced into dim.Client yet, an enforced FK instantly throws a constraint error and fails the entire pipeline execution. Without physical FKs, the pipeline safely inserts the row, mapping the missing key to an "Unknown" surrogate key (-1) so business operations are not blocked.
* Simplifies Data Wipes and Reloads: Truncating or re-ingesting a dimension table during staging or bug fixes does not require dropping, disabling, or re-enabling constraints across downstream fact tables.

**3. Simplified Schema Maintenance and Evolution**
* Flexibility Across Multiple Source Systems: When consolidating multiple ERP systems (e.g., Deltek for Americas and SAP for Europe), natural keys between systems often overlap or lag behind. No physical FKs allow the data warehouse to ingest staging and fact records without waiting for enterprise master data management (MDM) reconciliation to complete.
* Easier Schema Migrations: DDL updates, partitioning schemes, and column modifications can be executed on individual tables without managing complex constraint dependency chains.

### Benefits of Soft-Delete

**1. Preserves Historical Data & Report Accuracy**
* Prevents Broken Foreign Keys & Orphan Facts: If a project manager deletes an obsolete project from Deltek, hard-deleting ProjectSID = 105 from dim.Project breaks every historical row in fact.Invoice that references that project. Soft-deleting retains ProjectSID = 105 in the dimension, ensuring historical invoices still group and aggregate correctly in reports.
* Accurate Historical Point-in-Time Reporting: Financial audits require reporting results as they were at the close of a fiscal period. If records are hard-deleted, re-running a prior year's revenue or balance sheet report produces incorrect numbers because past entities no longer exist. Soft-delete keeps historical records intact for accurate retrospectives.

**2. Enables Incremental ETL Delta Load Detection**
* Tracking Deletes Across Source Systems: Source relational databases or API endpoints rarely broadcast DELETE triggers to downstream pipelines. When a record disappears from the source system, your Azure Data Factory (ADF) pipeline can identify missing keys during a full or delta sync and execute a simple UPDATE dim.Client SET IsDeleted = 1 statement.
* Avoids Heavy Table Re-ingestion: Without soft-deletes, detecting deleted source records requires performing expensive full table scans (EXCEPT or NOT IN logic) across entire historical fact and dimension datasets on every load run.

**3. Immediate Data Recovery & Audit Traceability**
* Instant "Undo" Capability: Accidental deletes by operational users in Deltek or bugs in ETL transformation scripts can easily destroy data. With soft-delete, recovering data requires a simple SQL script:
```sql
UPDATE dim.Project SET IsDeleted = 0 WHERE ProjectSID = 105;
```
This avoids restoring entire database backups or point-in-time snapshots.
* Compliance and Governance: Regulations (such as GDPR, HIPAA, or SOX financial compliance) often demand complete audit trails showing when records were marked inactive, who modified them, and what state they were in at any point in time.

**4. Simplified Downstream Consumer Filtering**
Exposing soft-deleted records to reporting tools allows data architects to separate operational active entities from inactive historical entities using database Views:
```sql
-- Exposes active clients for standard operational reports:
CREATE VIEW [reporting].[v_ActiveClient] AS
SELECT * 
FROM [dim].[Client]
WHERE [IsDeleted] = 0;

-- Exposes ALL clients for historical audit reports:
CREATE VIEW [reporting].[v_AllClientHistory] AS
SELECT * 
FROM [dim].[Client];
```
### Benefits of ETL & Lineage Metadata

In Kimball dimensional modeling and enterprise data warehousing, ETL & Lineage Metadata columns—such as SourceSystem, ETL_InsertDate, ETL_UpdateDate, and ETL_JobRunID—are non-business system attributes embedded directly into every dimension and fact table.
* While business stakeholders focus on revenue, employee counts, and project balances, data engineers, system auditors, and BI admins depend on ETL metadata to keep the warehouse reliable, recoverable, and compliant.

**1. End-to-End Pipeline Traceability & Debugging**
When data anomalies or missing figures appear in Power BI reports, ETL_JobRunID provides instant, deterministic root-cause analysis:
* Direct Pipeline Linking: In Azure Data Factory (ADF), @pipeline().RunId generates a unique 36-character GUID for every pipeline execution. Storing this GUID directly on table rows creates a 1:1 bridge between database records and ADF execution logs.
* Rapid Fault Isolation: If 50,000 bad invoice rows are loaded due to a corrupted API response, querying WHERE ETL_JobRunID = 'c1234567-...' instantly pinpoints the exact execution run, timestamp, and source files responsible.

**2. Multi-Source Conflict Resolution (SourceSystem)**
When consolidating enterprise data from multiple source systems—such as Deltek ERP, PeopleHR, and Active Directory—data collision and ambiguity are major risks:
* Conformed Identity Disambiguation: Storing SourceSystem ensures that if Deltek uses EMP-100 and PeopleHR also uses EMP-100 for two completely different people, the composite unique key (SourceSystem, EmployeeID) prevents primary key collisions.
* Lineage Transparency: Reports can easily distinguish between employee attributes coming directly from HR systems versus ERP finance modules.

**3. Optimized Incremental Loads & Delta Watermarking**
Without metadata tracking timestamps, refreshing data requires performing expensive full-table scans or wiping and reloading tables completely:
* Watermark Queries: Pipelines can query MAX(ETL_UpdateDate) to fetch only rows modified since the last pipeline run:
```sql
SELECT * FROM [stg].[Invoices] 
WHERE [SourceLastModifiedDate] > (SELECT MAX([ETL_UpdateDate]) FROM [fact].[Invoice]);
```
* Performance Efficiency: Reduces pipeline execution times from hours to seconds and significantly reduces Azure SQL compute costs (DTUs/vCores).

**4. Audit, Regulatory Compliance, and Governance**
Data privacy laws (e.g., GDPR) and financial reporting regulations (e.g., SOX) require organizations to demonstrate data provenance and data integrity:
* Immutable Timestamps: ETL_InsertDate using SYSUTCDATETIME() provides an unalterable, UTC-standardized audit record of exactly when a financial transaction or employee record entered the data warehouse.
* SCD Type 2 Verification: When combined with ValidFrom/ValidTo in dim.People, insert and update timestamps prove to external auditors exactly when an employee's job title or salary rate was updated in the reporting system.

5. Efficient Remediation and Disaster Recovery
If a upstream API or flat file sends bad data, metadata allows targeted data cleaning without restoring entire database backups:
* Granular Deletes/Rollbacks: You can remove or rollback data loaded during a failed pipeline run without impacting valid historical data:
```sql
DELETE FROM [fact].[Invoice] 
WHERE [ETL_JobRunID] = 'failed_pipeline_run_guid';
```

# Design and Implement Kimball Star Schema Data Warehouse in Azure SQL Database

## Create Raw Staging Tables

### stg.Vantage_Client

```sql
IF OBJECT_ID('stg.Vantage_Client', 'U') IS NOT NULL
    DROP TABLE [stg].[Vantage_Client];
GO

CREATE TABLE [stg].[Vantage_Client](
    [ClientID]           [VARCHAR](32)    NOT NULL,
    [Client]             [NVARCHAR](20)   NULL, -- ClientCode
    [Name]               [NVARCHAR](100)  NULL, -- ClientName
    [Type]               [NVARCHAR](10)   NULL, -- ClientType
    [Status]             [VARCHAR](1)     NOT NULL, -- ActiveStatus
    [ExportInd]          [VARCHAR](1)     NOT NULL,
    [CurrentStatus]      [NVARCHAR](50)   NULL,
    [CustomCurrencyCode] [NVARCHAR](3)    NULL, -- CurrencyCode
    [ClientInd]          [VARCHAR](1)     NOT NULL,
    [VendorInd]          [VARCHAR](1)     NOT NULL,
    [LinkedVendor]       [NVARCHAR](20)   NULL,
    [ParentID]           [VARCHAR](32)    NULL, -- ClientParentID
    [CreateDate]         [DATETIME]       NULL,
    [ModDate]            [DATETIME]       NULL,
    
    -- Enforces uniqueness & creates Clustered Index for fast MERGE joins
    CONSTRAINT [PK_stg_Vantage_Client] PRIMARY KEY CLUSTERED ([ClientID] ASC)
) ON [PRIMARY];
GO
```
### stg.MasterData_Currency

```sql
IF OBJECT_ID('stg.MasterData_Currency', 'U') IS NOT NULL
    DROP TABLE [stg].[MasterData_Currency];
GO

CREATE TABLE [stg].[MasterData_Currency](
    [FromCode]    [VARCHAR](10) NOT NULL, -- Source Currency (e.g., 'EUR')
    [ToCode]      [VARCHAR](10) NOT NULL, -- Target Currency (e.g., 'USD')
    [PeriodRates] [VARCHAR](50) NULL,     -- Rate multiplier string (casted in view)
    
    -- Enforces uniqueness & Option A data quality gate on currency pair
    CONSTRAINT [PK_stg_MasterData_Currency] PRIMARY KEY CLUSTERED (
        [FromCode] ASC, 
        [ToCode] ASC
    )
) ON [PRIMARY];
GO
```

### stg.Vantage_People
```sql
CREATE TABLE [stg].[Vantage_People](
    -- Natural Key (Option A Quality Gate)
    [Employee]               [NVARCHAR](50)  NOT NULL, 
    
    -- Identity & Demographics
    [FirstName]              [NVARCHAR](50)  NULL,
    [LastName]               [NVARCHAR](50)  NULL,
    [PreferredName]          [NVARCHAR](50)  NULL,
    [EMail]                  [NVARCHAR](100) NULL,
    [Title]                  [NVARCHAR](100) NULL,
    
    -- Organization & Structure
    [EmployeeCompany]        [NVARCHAR](50)  NULL,
    [Region]                 [NVARCHAR](50)  NULL,
    [Supervisor]             [NVARCHAR](50)  NULL,
    
    -- Lifecycle & Dates
    [TerminationDate]        [DATETIME]      NULL,
    
    -- Financial Rates & Ratios
    [JobCostRate]            [DECIMAL](19,4) NULL,
    [PayRate]                [DECIMAL](19,4) NULL,
    [UtilizationRatio]       [DECIMAL](19,4) NULL,

    -- Quality Gate Constraint
    CONSTRAINT [PK_stg_Vantage_People] PRIMARY KEY CLUSTERED (
        [Employee] ASC
    )
) ON [PRIMARY];
GO
```

### stg.Sage_People
```sql
CREATE TABLE [stg].[Sage_People](
    -- Primary Key & Business Codes
    [Employee ID]                                 [NVARCHAR](50)  NOT NULL,
    [Deltek Employee Code]                        [NVARCHAR](50)  NULL,
    
    -- Identity & Demographics
    [First Name]                                  [NVARCHAR](50)  NULL,
    [Last Name]                                   [NVARCHAR](50)  NULL,
    [Preferred Name]                              [NVARCHAR](50)  NULL,
    [Gender]                                      [NVARCHAR](20)  NULL,
    [Work Email Address]                          [NVARCHAR](100) NULL,
    
    -- Employment & Job Attributes
    [Internal Job Title]                          [NVARCHAR](100) NULL,
    [Employment Status]                           [NVARCHAR](50)  NULL,
    [Employment Type]                             [NVARCHAR](50)  NULL,
    [Current Employment: FTE]                     [NVARCHAR](20)  NULL,
    
    -- Organizational Breakdown
    [Company]                                     [NVARCHAR](50)  NULL,
    [Region]                                      [NVARCHAR](50)  NULL,
    [Country]                                     [NVARCHAR](50)  NULL,
    [Office]                                      [NVARCHAR](100) NULL,
    [Technical Discipline]                        [NVARCHAR](100) NULL,
    [Primary Service Line]                        [NVARCHAR](100) NULL,
    
    -- Lifecycle Dates (Stored as Raw Text for View Parsing)
    [Start Date]                                  [NVARCHAR](30)  NULL,
    [Termination Date]                            [NVARCHAR](30)  NULL,

    -- Quality Gate Constraint
    CONSTRAINT [PK_stg_Sage_People] PRIMARY KEY CLUSTERED (
        [Employee ID] ASC
    )
) ON [PRIMARY];
GO
```

### stg.Vantage_Project
```sql
CREATE TABLE [stg].[Vantage_Project](
    -- Composite Natural Keys (WBS1 = Project, WBS2 = Phase, WBS3 = Task)
    [WBS1]                          [NVARCHAR](30)  NOT NULL, 
    [WBS2]                          [NVARCHAR](30)  NOT NULL DEFAULT (''),
    [WBS3]                          [NVARCHAR](30)  NOT NULL DEFAULT (''),
    
    -- Project Descriptive Attributes
    [Name]                          [NVARCHAR](40)  NULL,
    [LongName]                      [NVARCHAR](255) NULL,
    
    -- Client Foreign Keys
    [ClientID]                      [NVARCHAR](32)  NULL,
    [BillingClientID]               [NVARCHAR](32)  NULL,
    
    -- Personnel Key References (Deltek Employee Codes)
    [Principal]                     [NVARCHAR](20)  NULL, -- Project Director
    [ProjMgr]                       [NVARCHAR](20)  NULL, -- Project Manager
    [Biller]                        [NVARCHAR](20)  NULL, -- Biller
    [ProposalManager]               [NVARCHAR](20)  NULL, -- Proposal Manager
    [ServiceLineManager]            [NVARCHAR](20)  NULL,
    [TechnicalDisciplineManager]    [NVARCHAR](20)  NULL,
    [ProjectAdministrator]          [NVARCHAR](20)  NULL,
    
    -- Project Lifecycle Dates
    [StartDate]                     [DATETIME2](3)  NULL,
    [EndDate]                       [DATETIME2](3)  NULL,
    [ContractDate]                  [DATETIME2](3)  NULL,

    -- Option A Quality Gate Constraint (Composite PK)
    CONSTRAINT [PK_stg_Vantage_Project] PRIMARY KEY CLUSTERED (
        [WBS1] ASC,
        [WBS2] ASC,
        [WBS3] ASC
    )
) ON [PRIMARY];
GO
```

### stg.Vantage_Invoice
```sql
CREATE TABLE [stg].[Vantage_Invoice](
    -- Composite Natural Business Key (Option A Quality Gate)
    [InvoiceNumber]         [NVARCHAR](12)  NOT NULL,
    [WBS1]                  [NVARCHAR](30)  NOT NULL,
    [WBS2]                  [NVARCHAR](30)  NOT NULL DEFAULT (''),
    [WBS3]                  [NVARCHAR](30)  NOT NULL DEFAULT (''),
    
    -- Client & Currency Foreign Natural Keys
    [ClientID]              [NVARCHAR](32)  NULL,
    [currencyCodeBill]      [NVARCHAR](3)   NULL,
    [currencyCodeProj]      [NVARCHAR](3)   NULL,
    
    -- Dates & Text Attributes
    [InvoiceDate]           [DATETIME2](3)  NULL,
    [DueDate]               [DATETIME2](3)  NULL,
    [InvComment]            [NVARCHAR](255) NULL,
    
    -- Financial Balance
    [InvoiceBalance]        [DECIMAL](19,4) NULL,

    -- Option A Quality Gate Constraint
    CONSTRAINT [PK_stg_Vantage_Invoice] PRIMARY KEY CLUSTERED (
        [InvoiceNumber] ASC,
        [WBS1] ASC,
        [WBS2] ASC,
        [WBS3] ASC
    )
) ON [PRIMARY];
GO
```

## Create Preparation Staging Views

### stg.vw_Dim_Client
```sql
CREATE OR ALTER VIEW [stg].[vw_Dim_Client] AS
SELECT
    [ClientID]           AS [ClientID],
    [Client]             AS [ClientCode],
    [Name]               AS [ClientName],
    [Type]               AS [ClientType],
    [Status]             AS [ActiveStatus],
    [ExportInd]          AS [ExportInd],
    [CurrentStatus]      AS [CurrentStatus],
    [CustomCurrencyCode] AS [CurrencyCode],
    [ClientInd]          AS [ClientInd],
    [VendorInd]          AS [VendorInd],
    [LinkedVendor]       AS [LinkedVendor],
    [ParentID]           AS [ClientParentID],
    [CreateDate]         AS [CreateDate],
    [ModDate]            AS [ModDate]
FROM [stg].[Vantage_Client];
GO
```
### stg.vw_Dim_Currency
```sql
CREATE OR ALTER VIEW [stg].[vw_Dim_Currency] AS
SELECT 
    UPPER(TRIM([FromCode]))                  AS [FromCurrency],
    UPPER(TRIM([ToCode]))                    AS [ToCode],
    TRY_CAST([PeriodRates] AS DECIMAL(18,6)) AS [PeriodRates]
FROM [stg].[MasterData_Currency];
GO
```

### stg.vw_Dim_People
```sql
CREATE OR ALTER VIEW [stg].[vw_Dim_People] AS
SELECT
    -- Business Keys
    COALESCE(UPPER(TRIM(s.[Deltek Employee Code])), UPPER(TRIM(v.[Employee]))) AS [EmployeeID],
    UPPER(TRIM(s.[Employee ID]))                                               AS [SageEmployeeID],
    UPPER(TRIM(v.[Supervisor]))                                                AS [SupervisorEmployeeID],
    
    -- Identity & Demographics
    COALESCE(TRIM(s.[First Name]), TRIM(v.[FirstName]))                        AS [FirstName],
    COALESCE(TRIM(s.[Last Name]), TRIM(v.[LastName]))                          AS [LastName],
    COALESCE(TRIM(s.[Preferred Name]), TRIM(v.[PreferredName]), TRIM(v.[FirstName])) AS [PreferredName],
    TRIM(s.[Gender])                                                           AS [Gender],
    COALESCE(LOWER(TRIM(s.[Work Email Address])), LOWER(TRIM(v.[EMail])))       AS [Email],
    
    -- Employment & Job Attributes
    COALESCE(TRIM(s.[Internal Job Title]), TRIM(v.[Title]))                    AS [JobTitle],
    TRIM(s.[Employment Status])                                                AS [EmploymentStatus],
    TRIM(s.[Employment Type])                                                  AS [EmploymentType],
    TRY_CONVERT(DECIMAL(19,4), s.[Current Employment: FTE])                    AS [FTE],
    
    -- Organizational Structure
    COALESCE(TRIM(s.[Company]), TRIM(v.[EmployeeCompany]))                     AS [CompanyCode],
    COALESCE(TRIM(s.[Region]), TRIM(v.[Region]))                              AS [Region],
    TRIM(s.[Country])                                                          AS [Country],
    TRIM(s.[Office])                                                           AS [Office],
    TRIM(s.[Technical Discipline])                                             AS [TechnicalDiscipline],
    TRIM(s.[Primary Service Line])                                             AS [PrimaryServiceLine],
    
    -- Lifecycle Dates
    TRY_CONVERT(DATE, s.[Start Date], 103)                                     AS [HireDate],
    COALESCE(TRY_CONVERT(DATE, s.[Termination Date], 103), CAST(v.[TerminationDate] AS DATE)) AS [TerminationDate],
    
    -- Financial Rates & Utilization Metrics
    v.[JobCostRate]                                                            AS [JobCostRate],
    v.[PayRate]                                                                AS [PayRate],
    v.[UtilizationRatio]                                                       AS [UtilizationRatio],
    
    -- System Lineage Origin
    CASE 
        WHEN v.[Employee] IS NOT NULL AND s.[Employee ID] IS NOT NULL THEN 'Vantagepoint + Sage'
        WHEN v.[Employee] IS NOT NULL THEN 'Vantagepoint'
        ELSE 'Sage HR'
    END                                                                        AS [SourceSystem]

FROM [stg].[Vantage_People] v
FULL OUTER JOIN [stg].[Sage_People] s
    ON UPPER(TRIM(v.[Employee])) = UPPER(TRIM(s.[Deltek Employee Code]));
GO
```

### stg.vw_Dim_Project
```sql
CREATE OR ALTER VIEW [stg].[vw_Dim_Project] AS
SELECT
    -- Business Keys & Composite Grain
    UPPER(TRIM(p.[WBS1]))                                           AS [DeltekProjectID],
    ISNULL(UPPER(TRIM(p.[WBS2])), '')                               AS [DeltekPhaseID],
    ISNULL(UPPER(TRIM(p.[WBS3])), '')                               AS [DeltekTaskID],
    
    -- Descriptive Attributes
    COALESCE(TRIM(p.[LongName]), TRIM(p.[Name]))                    AS [ProjectName],
    
    -- Resolved Client SIDs (Fallback to Unknown Key -1)
    ISNULL(cli.[ClientSID], -1)                                     AS [ProjectClientSID],
    ISNULL(bcli.[ClientSID], -1)                                    AS [BillingClientSID],
    
    -- Resolved Role-Playing People SIDs (Fallback to Unknown Key -1)
    ISNULL(dir.[PeopleSID], -1)                                     AS [ProjectDirectorPeopleSID],
    ISNULL(pm.[PeopleSID], -1)                                      AS [ProjectManagerPeopleSID],
    ISNULL(bil.[PeopleSID], -1)                                     AS [BillerPeopleSID],
    ISNULL(slm.[PeopleSID], -1)                                     AS [ServiceLineManagerPeopleSID],
    ISNULL(tdm.[PeopleSID], -1)                                     AS [TechnicalDisciplineManagerPeopleSID],
    ISNULL(pa.[PeopleSID], -1)                                      AS [ProjectAdministratorPeopleSID],
    ISNULL(prop.[PeopleSID], -1)                                    AS [ProposalManagerPeopleSID],
    
    -- Resolved Role-Playing Date SIDs (Format YYYYMMDD, Fallback to -1)
    ISNULL(CAST(CONVERT(VARCHAR(8), p.[StartDate], 112) AS INT), -1)    AS [StartDateSID],
    ISNULL(CAST(CONVERT(VARCHAR(8), p.[EndDate], 112) AS INT), -1)      AS [EndDateSID],
    ISNULL(CAST(CONVERT(VARCHAR(8), p.[ContractDate], 112) AS INT), -1) AS [ContractDateSID],
    
    -- Lineage
    'Deltek'                                                        AS [SourceSystem]

FROM [stg].[Vantage_Project] p

-- Client Dimension Lookups
LEFT JOIN [dim].[Client] cli 
    ON UPPER(TRIM(p.[ClientID])) = cli.[ClientID] AND cli.[IsDeleted] = 0
LEFT JOIN [dim].[Client] bcli 
    ON UPPER(TRIM(p.[BillingClientID])) = bcli.[ClientID] AND bcli.[IsDeleted] = 0

-- Role-Playing People Dimension Lookups (Current Active Record)
LEFT JOIN [dim].[People] dir 
    ON UPPER(TRIM(p.[Principal])) = dir.[EmployeeID] AND dir.[IsCurrent] = 1 AND dir.[IsDeleted] = 0
LEFT JOIN [dim].[People] pm 
    ON UPPER(TRIM(p.[ProjMgr])) = pm.[EmployeeID] AND pm.[IsCurrent] = 1 AND pm.[IsDeleted] = 0
LEFT JOIN [dim].[People] bil 
    ON UPPER(TRIM(p.[Biller])) = bil.[EmployeeID] AND bil.[IsCurrent] = 1 AND bil.[IsDeleted] = 0
LEFT JOIN [dim].[People] slm 
    ON UPPER(TRIM(p.[ServiceLineManager])) = slm.[EmployeeID] AND slm.[IsCurrent] = 1 AND slm.[IsDeleted] = 0
LEFT JOIN [dim].[People] tdm 
    ON UPPER(TRIM(p.[TechnicalDisciplineManager])) = tdm.[EmployeeID] AND tdm.[IsCurrent] = 1 AND tdm.[IsDeleted] = 0
LEFT JOIN [dim].[People] pa 
    ON UPPER(TRIM(p.[ProjectAdministrator])) = pa.[EmployeeID] AND pa.[IsCurrent] = 1 AND pa.[IsDeleted] = 0
LEFT JOIN [dim].[People] prop 
    ON UPPER(TRIM(p.[ProposalManager])) = prop.[EmployeeID] AND prop.[IsCurrent] = 1 AND prop.[IsDeleted] = 0;
GO
```

### stg.vw_Fact_Invoice
```sql
CREATE OR ALTER VIEW [stg].[vw_Fact_Invoice] AS
SELECT
    -- Business Key
    UPPER(TRIM(i.[InvoiceNumber]))                                  AS [InvoiceNumber],
    
    -- Resolved Foreign Dimension SIDs (Fallback to Unknown Key -1)
    ISNULL(p.[ProjectSID], -1)                                      AS [ProjectSID],
    ISNULL(c.[ClientSID], -1)                                       AS [ClientSID],
    ISNULL(cur.[CurrencySID], -1)                                   AS [TransactionCurrencySID],
    
    -- Role-Playing Date SIDs (YYYYMMDD Format, Fallback to -1)
    ISNULL(CAST(CONVERT(VARCHAR(8), i.[InvoiceDate], 112) AS INT), -1) AS [InvoiceDateSID],
    ISNULL(CAST(CONVERT(VARCHAR(8), i.[DueDate], 112) AS INT), -1)     AS [InvoiceDueDateSID],
    
    -- Descriptive Text & Financial Balance
    TRIM(i.[InvComment])                                            AS [InvoiceDescription],
    ISNULL(i.[InvoiceBalance], 0.00)                                AS [InvoiceBalance],
    
    -- Lineage
    'Deltek'                                                        AS [SourceSystem]

FROM [stg].[Vantage_Invoice] i

-- Project Dimension Lookup (Composite Deltek Key Match)
LEFT JOIN [dim].[Project] p
    ON p.[SourceSystem]     = 'Deltek'
   AND p.[DeltekProjectID] = UPPER(TRIM(i.[WBS1]))
   AND p.[DeltekPhaseID]   = ISNULL(UPPER(TRIM(i.[WBS2])), '')
   AND p.[DeltekTaskID]    = ISNULL(UPPER(TRIM(i.[WBS3])), '')
   AND p.[IsDeleted]       = 0

-- Client Dimension Lookup
LEFT JOIN [dim].[Client] c
    ON c.[ClientID]  = UPPER(TRIM(i.[ClientID]))
   AND c.[IsDeleted] = 0

-- Currency Dimension Lookup (Fallback to Project Currency if Billing Currency is NULL)
LEFT JOIN [dim].[Currency] cur
    ON cur.[CurrencyCode] = COALESCE(UPPER(TRIM(i.[currencyCodeBill])), UPPER(TRIM(i.[currencyCodeProj])))
   AND cur.[IsDeleted]    = 0;
GO
```

## Create Conformed Dimension Tables

### dim.Date

**Create SCD Type 0 Conformed Dimension Table**
```sql
CREATE TABLE [dim].[Date] (
    [DateSID]           INT         NOT NULL, -- Smart Key: YYYYMMDD
    [Date]              DATE        NOT NULL,
    [Day]               TINYINT     NOT NULL,
    [Weekday]           TINYINT     NOT NULL,
    [WeekDayName]       VARCHAR(10) NOT NULL,
    [Month]             TINYINT     NOT NULL,
    [MonthName]         VARCHAR(10) NOT NULL,
    [Quarter]           TINYINT     NOT NULL,
    [Year]              INT         NOT NULL,
    [IsWeekend]         BIT         NOT NULL,
    [FirstDateofMonth]  DATE        NULL,
    [LastDateofMonth]   DATE        NULL,
    
    -- ETL & Lineage Metadata
    [SourceSystem]      VARCHAR(30) NOT NULL DEFAULT ('CalendarGen'),
    [ETL_InsertDate]    DATETIME2   NOT NULL DEFAULT (SYSUTCDATETIME()),
    
    CONSTRAINT [PK_Dim_Date] PRIMARY KEY CLUSTERED ([DateSID] ASC)
);
GO
```

### dim.Currency

**Create SCD Type 1 Conformed Dimension Table**
```sql
CREATE TABLE [dim].[Currency](
    [CurrencySID]    [INT] IDENTITY(1,1) NOT NULL,
    [FromCurrency]   [VARCHAR](10)       NOT NULL,
    [ToCurrency]     [VARCHAR](10)       NOT NULL,
    [PeriodRates]    [DECIMAL](18, 6)    NULL,
    [SourceSystem]   [VARCHAR](20)       NOT NULL,
    [IsDeleted]      [BIT]               NOT NULL,
    [ETL_InsertDate] [DATETIME2](7)      NOT NULL,
    [ETL_UpdateDate] [DATETIME2](7)      NOT NULL,
    [ETL_JobRunID]   [VARCHAR](36)       NULL,
    
    CONSTRAINT [PK_dim_Currency] PRIMARY KEY CLUSTERED ([CurrencySID] ASC),
    CONSTRAINT [UQ_dim_Currency_Pair] UNIQUE ([FromCurrency], [ToCurrency], [SourceSystem])
) ON [PRIMARY];
GO
```

### dim.Client

**Create SCD Type 1 Conformed Dimension Table**
```sql
CREATE TABLE [dim].[Client] (
    [ClientSID]      INT IDENTITY(1,1) NOT NULL,
    [ClientID]       VARCHAR(32)       NOT NULL,
    [ClientCode]     NVARCHAR(20)      NULL,
    [ClientName]     NVARCHAR(100)     NULL,
    [ClientType]     NVARCHAR(10)      NULL,
    [ActiveStatus]   VARCHAR(1)        NOT NULL DEFAULT ('A'),
    [ClientParentID] VARCHAR(32)       NULL,
    [IsDeleted]      BIT               NOT NULL DEFAULT (0),
    
    -- ETL & Lineage Metadata
    [SourceSystem]   VARCHAR(30)       NOT NULL DEFAULT ('Deltek'),
    [ETL_InsertDate] DATETIME2         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_UpdateDate] DATETIME2         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_JobRunID]   VARCHAR(36)       NULL,
    
    CONSTRAINT [PK_Dim_Client] PRIMARY KEY CLUSTERED ([ClientSID] ASC),
    CONSTRAINT [UC_Dim_Client] UNIQUE NONCLUSTERED ([SourceSystem] ASC, [ClientID] ASC)
);
GO
```

### dim.People

**Create SCD Type 2 Conformed Dimension Table**
```sql
CREATE TABLE [dim].[People](
    -- Kimball Surrogate Key
    [PeopleSID]              [INT] IDENTITY(1,1) NOT NULL,
    
    -- Business Keys
    [EmployeeID]             [NVARCHAR](50)      NOT NULL,
    [SageEmployeeID]         [NVARCHAR](50)      NULL,
    [SupervisorEmployeeID]   [NVARCHAR](50)      NULL,
    
    -- Identity & Demographics
    [FirstName]              [NVARCHAR](50)      NULL,
    [LastName]               [NVARCHAR](50)      NULL,
    [PreferredName]          [NVARCHAR](50)      NULL,
    [Gender]                 [NVARCHAR](20)      NULL,
    [Email]                  [NVARCHAR](100)     NULL,
    
    -- Employment & Job Attributes
    [JobTitle]               [NVARCHAR](100)     NULL,
    [EmploymentStatus]       [NVARCHAR](50)      NULL,
    [EmploymentType]         [NVARCHAR](50)      NULL,
    [FTE]                    [DECIMAL](19,4)     NULL,
    
    -- Organizational Structure
    [CompanyCode]            [NVARCHAR](50)      NULL,
    [Region]                 [NVARCHAR](50)      NULL,
    [Country]                [NVARCHAR](50)      NULL,
    [Office]                 [NVARCHAR](100)     NULL,
    [TechnicalDiscipline]    [NVARCHAR](100)     NULL,
    [PrimaryServiceLine]     [NVARCHAR](100)     NULL,
    
    -- Lifecycle Dates
    [HireDate]               [DATE]              NULL,
    [TerminationDate]        [DATE]              NULL,
    
    -- Financial Rates & Utilization Metrics
    [JobCostRate]            [DECIMAL](19,4)     NULL,
    [PayRate]                [DECIMAL](19,4)     NULL,
    [UtilizationRatio]       [DECIMAL](19,4)     NULL,
    
    -- SCD Type 2 Range Columns
    [ValidFrom]              [DATETIME2]         NOT NULL,
    [ValidTo]                [DATETIME2]         NULL,
    [IsCurrent]              [BIT]               NOT NULL DEFAULT (1),
    [IsDeleted]              [BIT]               NOT NULL DEFAULT (0),
    
    -- ETL & Lineage Metadata
    [SourceSystem]           [VARCHAR](30)       NOT NULL DEFAULT ('PeopleHR'),
    [ETL_InsertDate]         [DATETIME2]         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_UpdateDate]         [DATETIME2]         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_JobRunID]           [VARCHAR](36)       NULL,

    -- Primary Key Constraint
    CONSTRAINT [PK_dim_People] PRIMARY KEY CLUSTERED (
        [PeopleSID] ASC
    )
) ON [PRIMARY];
GO
```

### dim.Project

**Create SCD Type 1 Conformed Dimension Table**
```sql
CREATE TABLE [dim].[Project] (
    [ProjectSID]                           INT IDENTITY(1,1) NOT NULL,
    [DeltekProjectID]                      NVARCHAR(30)      NOT NULL,
    [DeltekPhaseID]                        NVARCHAR(30)      NOT NULL,
    [DeltekTaskID]                         NVARCHAR(30)      NOT NULL,
    [ProjectName]                          NVARCHAR(255)     NULL,
    [ProjectClientSID]                     INT               NULL,
    [BillingClientSID]                     INT               NULL,
    
    -- Role-Playing People Outriggers (References dim.People)
    [ProjectDirectorPeopleSID]             INT               NULL,
    [ProjectManagerPeopleSID]              INT               NULL,
    [BillerPeopleSID]                      INT               NULL,
    [ServiceLineManagerPeopleSID]          INT               NULL,
    [TechnicalDisciplineManagerPeopleSID]  INT               NULL,
    [ProjectAdministratorPeopleSID]        INT               NULL,
    [ProposalManagerPeopleSID]             INT               NULL,
    
    -- Role-Playing Dates (References dim.Date)
    [StartDateSID]                         INT               NULL,
    [EndDateSID]                           INT               NULL,
    [ContractDateSID]                      INT               NULL,
    [IsDeleted]                            BIT               NOT NULL DEFAULT (0),
    
    -- ETL & Lineage Metadata
    [SourceSystem]                         VARCHAR(30)       NOT NULL DEFAULT ('Deltek'),
    [ETL_InsertDate]                       DATETIME2         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_UpdateDate]                       DATETIME2         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_JobRunID]                         VARCHAR(36)       NULL,
    
    CONSTRAINT [PK_Dim_Project] PRIMARY KEY CLUSTERED ([ProjectSID] ASC),
    CONSTRAINT [UC_Dim_Project] UNIQUE NONCLUSTERED ([SourceSystem] ASC, [DeltekProjectID] ASC, [DeltekTaskID] ASC, [DeltekPhaseID] ASC)
);
GO
```

## Create Transactional Fact Table

### fact.Invoice
```sql
CREATE TABLE [fact].[Invoice] (
    [InvoiceSID]             INT IDENTITY(1,1) NOT NULL,
    [InvoiceNumber]          NVARCHAR(12)      NOT NULL,
    [ProjectSID]             INT               NULL,
    [ClientSID]              INT               NULL,
    [TransactionCurrencySID] INT               NULL,
    [InvoiceDateSID]         INT               NULL,
    [InvoiceDueDateSID]      INT               NULL,
    [InvoiceDescription]     NVARCHAR(255)     NULL,
    [InvoiceBalance]         DECIMAL(19,4)     NULL,
    
    -- ETL & Lineage Metadata
    [SourceSystem]           VARCHAR(30)       NOT NULL DEFAULT ('Deltek'),
    [ETL_InsertDate]         DATETIME2         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_UpdateDate]         DATETIME2         NOT NULL DEFAULT (SYSUTCDATETIME()),
    [ETL_JobRunID]           VARCHAR(36)       NULL,
    
    CONSTRAINT [PK_Fact_Invoice] PRIMARY KEY CLUSTERED ([InvoiceSID] ASC),
    CONSTRAINT [UC_Fact_Invoice] UNIQUE NONCLUSTERED ([SourceSystem] ASC, [ProjectSID] ASC, [InvoiceNumber] ASC)
);
GO
```

## Create ETL Merge Procedures

### etl.usp_Merge_Dim_Client

```sql
CREATE OR ALTER PROCEDURE [etl].[usp_Merge_Dim_Client]
    @JobRunID VARCHAR(36) = NULL
AS
BEGIN
    SET NOCOUNT ON;

    MERGE INTO [dim].[Client] WITH (HOLDLOCK) AS TARGET
    USING [stg].[vw_Dim_Client] AS SOURCE
    ON (TARGET.[ClientID] = SOURCE.[ClientID] AND TARGET.[SourceSystem] = 'Deltek')

    -- 1. UPDATE MATCHED RECORDS (SCD Type 1 + Soft-Delete Re-activation)
    WHEN MATCHED AND (
        ISNULL(TARGET.[ClientCode], '')       <> ISNULL(SOURCE.[ClientCode], '')
     OR ISNULL(TARGET.[ClientName], '')       <> ISNULL(SOURCE.[ClientName], '')
     OR ISNULL(TARGET.[ClientType], '')       <> ISNULL(SOURCE.[ClientType], '')
     OR TARGET.[ActiveStatus]                 <> SOURCE.[ActiveStatus]
     OR TARGET.[ExportInd]                    <> SOURCE.[ExportInd]
     OR ISNULL(TARGET.[CurrentStatus], '')    <> ISNULL(SOURCE.[CurrentStatus], '')
     OR ISNULL(TARGET.[CurrencyCode], '')     <> ISNULL(SOURCE.[CurrencyCode], '')
     OR TARGET.[ClientInd]                    <> SOURCE.[ClientInd]
     OR TARGET.[VendorInd]                    <> SOURCE.[VendorInd]
     OR ISNULL(TARGET.[LinkedVendor], '')     <> ISNULL(SOURCE.[LinkedVendor], '')
     OR ISNULL(TARGET.[ClientParentID], '')   <> ISNULL(SOURCE.[ClientParentID], '')
     OR TARGET.[IsDeleted]                    = 1
    ) 
    THEN UPDATE SET 
        TARGET.[ClientCode]     = SOURCE.[ClientCode],
        TARGET.[ClientName]     = SOURCE.[ClientName],
        TARGET.[ClientType]     = SOURCE.[ClientType],
        TARGET.[ActiveStatus]   = SOURCE.[ActiveStatus],
        TARGET.[ExportInd]      = SOURCE.[ExportInd],
        TARGET.[CurrentStatus]  = SOURCE.[CurrentStatus],
        TARGET.[CurrencyCode]   = SOURCE.[CurrencyCode],
        TARGET.[ClientInd]      = SOURCE.[ClientInd],
        TARGET.[VendorInd]      = SOURCE.[VendorInd],
        TARGET.[LinkedVendor]   = SOURCE.[LinkedVendor],
        TARGET.[ClientParentID] = SOURCE.[ClientParentID],
        TARGET.[IsDeleted]      = 0,
        TARGET.[ETL_UpdateDate] = SYSUTCDATETIME(),
        TARGET.[ETL_JobRunID]   = @JobRunID

    -- 2. INSERT NEW RECORDS
    WHEN NOT MATCHED BY TARGET THEN 
        INSERT (
            [ClientID], 
            [ClientCode], 
            [ClientName],
            [ClientType],
            [ActiveStatus],
            [ExportInd],
            [CurrentStatus],
            [CurrencyCode],
            [ClientInd],
            [VendorInd],
            [LinkedVendor],
            [ClientParentID],
            [SourceSystem],
            [IsDeleted],
            [ETL_InsertDate],
            [ETL_UpdateDate],
            [ETL_JobRunID]
        ) 
        VALUES (
            SOURCE.[ClientID], 
            SOURCE.[ClientCode], 
            SOURCE.[ClientName],
            SOURCE.[ClientType],
            SOURCE.[ActiveStatus],
            SOURCE.[ExportInd],
            SOURCE.[CurrentStatus],
            SOURCE.[CurrencyCode],
            SOURCE.[ClientInd],
            SOURCE.[VendorInd],
            SOURCE.[LinkedVendor],
            SOURCE.[ClientParentID],
            'Deltek',
            0,
            SYSUTCDATETIME(),
            SYSUTCDATETIME(),
            @JobRunID
        )

    -- 3. SOFT-DELETE REMOVED SOURCE RECORDS
    WHEN NOT MATCHED BY SOURCE AND TARGET.[SourceSystem] = 'Deltek' AND TARGET.[IsDeleted] = 0 THEN
        UPDATE SET 
            TARGET.[IsDeleted]      = 1,
            TARGET.[ETL_UpdateDate] = SYSUTCDATETIME(),
            TARGET.[ETL_JobRunID]   = @JobRunID;

END;
GO
```

### etl.usp_Merge_Dim_Currency

```sql
CREATE OR ALTER PROCEDURE [etl].[usp_Merge_Dim_Currency]
    @JobRunID VARCHAR(36) = NULL
AS
BEGIN
    SET NOCOUNT ON;

    MERGE INTO [dim].[Currency] WITH (HOLDLOCK) AS TARGET
    USING [stg].[vw_Dim_Currency] AS SOURCE
    ON (
        TARGET.[FromCurrency] = SOURCE.[FromCurrency] 
    AND TARGET.[ToCurrency]   = SOURCE.[ToCurrency]
    AND TARGET.[SourceSystem] = 'MasterData'
    )

    -- 1. UPDATE MATCHED RECORDS (SCD Type 1)
    WHEN MATCHED AND (
        ISNULL(TARGET.[PeriodRates], 0) <> ISNULL(SOURCE.[PeriodRates], 0)
     OR TARGET.[IsDeleted]              = 1
    ) 
    THEN UPDATE SET 
        TARGET.[PeriodRates]    = SOURCE.[PeriodRates],
        TARGET.[IsDeleted]      = 0,
        TARGET.[ETL_UpdateDate] = SYSUTCDATETIME(),
        TARGET.[ETL_JobRunID]   = @JobRunID

    -- 2. INSERT NEW RECORDS
    WHEN NOT MATCHED BY TARGET THEN 
        INSERT (
            [FromCurrency],
            [ToCurrency],
            [PeriodRates],
            [SourceSystem],
            [IsDeleted],
            [ETL_InsertDate],
            [ETL_UpdateDate],
            [ETL_JobRunID]
        ) 
        VALUES (
            SOURCE.[FromCurrency],
            SOURCE.[ToCurrency],
            SOURCE.[PeriodRates],
            'MasterData',
            0,
            SYSUTCDATETIME(),
            SYSUTCDATETIME(),
            @JobRunID
        )

    -- 3. SOFT-DELETE REMOVED SOURCE RECORDS
    WHEN NOT MATCHED BY SOURCE AND TARGET.[SourceSystem] = 'MasterData' AND TARGET.[IsDeleted] = 0 THEN
        UPDATE SET 
            TARGET.[IsDeleted]      = 1,
            TARGET.[ETL_UpdateDate] = SYSUTCDATETIME(),
            TARGET.[ETL_JobRunID]   = @JobRunID;

END;
GO
```

### etl.usp_Merge_Dim_People
```sql
CREATE OR ALTER PROCEDURE [etl].[usp_Merge_Dim_People]
    @JobRunID VARCHAR(36) = NULL
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    DECLARE @ExecutionTime DATETIME2 = SYSUTCDATETIME();

    BEGIN TRANSACTION;

    BEGIN TRY
        ----------------------------------------------------------------------
        -- Step 1: Soft-Delete records in dim.People that no longer exist in staging
        ----------------------------------------------------------------------
        UPDATE d
        SET 
            d.[IsDeleted]      = 1,
            d.[ETL_UpdateDate] = @ExecutionTime,
            d.[ETL_JobRunID]   = @JobRunID
        FROM [dim].[People] d
        LEFT JOIN [stg].[vw_Dim_People] s 
            ON d.[EmployeeID] = s.[EmployeeID]
        WHERE d.[IsCurrent] = 1
          AND d.[IsDeleted] = 0
          AND s.[EmployeeID] IS NULL;

        ----------------------------------------------------------------------
        -- Step 2: Expire existing current records where SCD Type 2 attributes changed
        ----------------------------------------------------------------------
        UPDATE d
        SET 
            d.[ValidTo]        = @ExecutionTime,
            d.[IsCurrent]      = 0,
            d.[ETL_UpdateDate] = @ExecutionTime,
            d.[ETL_JobRunID]   = @JobRunID
        FROM [dim].[People] d
        INNER JOIN [stg].[vw_Dim_People] s 
            ON d.[EmployeeID] = s.[EmployeeID]
        WHERE d.[IsCurrent] = 1
          AND d.[IsDeleted] = 0
          AND (
                 ISNULL(d.[SageEmployeeID], '')       <> ISNULL(s.[SageEmployeeID], '')
              OR ISNULL(d.[SupervisorEmployeeID], '') <> ISNULL(s.[SupervisorEmployeeID], '')
              OR ISNULL(d.[FirstName], '')            <> ISNULL(s.[FirstName], '')
              OR ISNULL(d.[LastName], '')             <> ISNULL(s.[LastName], '')
              OR ISNULL(d.[PreferredName], '')        <> ISNULL(s.[PreferredName], '')
              OR ISNULL(d.[Gender], '')               <> ISNULL(s.[Gender], '')
              OR ISNULL(d.[Email], '')                <> ISNULL(s.[Email], '')
              OR ISNULL(d.[JobTitle], '')             <> ISNULL(s.[JobTitle], '')
              OR ISNULL(d.[EmploymentStatus], '')     <> ISNULL(s.[EmploymentStatus], '')
              OR ISNULL(d.[EmploymentType], '')       <> ISNULL(s.[EmploymentType], '')
              OR ISNULL(d.[FTE], -1)                  <> ISNULL(s.[FTE], -1)
              OR ISNULL(d.[CompanyCode], '')          <> ISNULL(s.[CompanyCode], '')
              OR ISNULL(d.[Region], '')               <> ISNULL(s.[Region], '')
              OR ISNULL(d.[Country], '')              <> ISNULL(s.[Country], '')
              OR ISNULL(d.[Office], '')               <> ISNULL(s.[Office], '')
              OR ISNULL(d.[TechnicalDiscipline], '')  <> ISNULL(s.[TechnicalDiscipline], '')
              OR ISNULL(d.[PrimaryServiceLine], '')   <> ISNULL(s.[PrimaryServiceLine], '')
              OR ISNULL(d.[HireDate], '1900-01-01')   <> ISNULL(s.[HireDate], '1900-01-01')
              OR ISNULL(d.[TerminationDate], '1900-01-01') <> ISNULL(s.[TerminationDate], '1900-01-01')
              OR ISNULL(d.[JobCostRate], -1)          <> ISNULL(s.[JobCostRate], -1)
              OR ISNULL(d.[PayRate], -1)              <> ISNULL(s.[PayRate], -1)
              OR ISNULL(d.[UtilizationRatio], -1)     <> ISNULL(s.[UtilizationRatio], -1)
          );

        ----------------------------------------------------------------------
        -- Step 3: Insert new versions (brand new keys or expired SCD Type 2 rows)
        ----------------------------------------------------------------------
        INSERT INTO [dim].[People] (
            [EmployeeID],
            [SageEmployeeID],
            [SupervisorEmployeeID],
            [FirstName],
            [LastName],
            [PreferredName],
            [Gender],
            [Email],
            [JobTitle],
            [EmploymentStatus],
            [EmploymentType],
            [FTE],
            [CompanyCode],
            [Region],
            [Country],
            [Office],
            [TechnicalDiscipline],
            [PrimaryServiceLine],
            [HireDate],
            [TerminationDate],
            [JobCostRate],
            [PayRate],
            [UtilizationRatio],
            [ValidFrom],
            [ValidTo],
            [IsCurrent],
            [IsDeleted],
            [SourceSystem],
            [ETL_InsertDate],
            [ETL_UpdateDate],
            [ETL_JobRunID]
        )
        SELECT
            s.[EmployeeID],
            s.[SageEmployeeID],
            s.[SupervisorEmployeeID],
            s.[FirstName],
            s.[LastName],
            s.[PreferredName],
            s.[Gender],
            s.[Email],
            s.[JobTitle],
            s.[EmploymentStatus],
            s.[EmploymentType],
            s.[FTE],
            s.[CompanyCode],
            s.[Region],
            s.[Country],
            s.[Office],
            s.[TechnicalDiscipline],
            s.[PrimaryServiceLine],
            s.[HireDate],
            s.[TerminationDate],
            s.[JobCostRate],
            s.[PayRate],
            s.[UtilizationRatio],
            @ExecutionTime           AS [ValidFrom],
            NULL                     AS [ValidTo],
            1                        AS [IsCurrent],
            0                        AS [IsDeleted],
            s.[SourceSystem],
            @ExecutionTime           AS [ETL_InsertDate],
            @ExecutionTime           AS [ETL_UpdateDate],
            @JobRunID                AS [ETL_JobRunID]
        FROM [stg].[vw_Dim_People] s
        LEFT JOIN [dim].[People] d 
            ON s.[EmployeeID] = d.[EmployeeID] 
           AND d.[IsCurrent] = 1 
           AND d.[IsDeleted] = 0
        WHERE d.[EmployeeID] IS NULL;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH
END;
GO
```

### etl.usp_Merge_Dim_Project
```sql
CREATE OR ALTER PROCEDURE [etl].[usp_Merge_Dim_Project]
    @JobRunID VARCHAR(36) = NULL
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    DECLARE @ExecutionTime DATETIME2 = SYSUTCDATETIME();

    BEGIN TRANSACTION;

    BEGIN TRY
        ----------------------------------------------------------------------
        -- Step 1: Soft-Delete records no longer present in staging
        ----------------------------------------------------------------------
        UPDATE d
        SET 
            d.[IsDeleted]      = 1,
            d.[ETL_UpdateDate] = @ExecutionTime,
            d.[ETL_JobRunID]   = @JobRunID
        FROM [dim].[Project] d
        LEFT JOIN [stg].[vw_Dim_Project] s 
            ON d.[SourceSystem]     = s.[SourceSystem]
           AND d.[DeltekProjectID] = s.[DeltekProjectID]
           AND d.[DeltekPhaseID]   = s.[DeltekPhaseID]
           AND d.[DeltekTaskID]    = s.[DeltekTaskID]
        WHERE d.[IsDeleted] = 0
          AND s.[DeltekProjectID] IS NULL;

        ----------------------------------------------------------------------
        -- Step 2: MERGE (SCD Type 1 In-Place Update & Insert)
        ----------------------------------------------------------------------
        MERGE INTO [dim].[Project] AS TARGET
        USING [stg].[vw_Dim_Project] AS SOURCE
            ON TARGET.[SourceSystem]     = SOURCE.[SourceSystem]
           AND TARGET.[DeltekProjectID] = SOURCE.[DeltekProjectID]
           AND TARGET.[DeltekPhaseID]   = SOURCE.[DeltekPhaseID]
           AND TARGET.[DeltekTaskID]    = SOURCE.[DeltekTaskID]

        -- UPDATE existing active record in place if attributes or SIDs changed
        WHEN MATCHED AND (
               ISNULL(TARGET.[ProjectName], '')                          <> ISNULL(SOURCE.[ProjectName], '')
            OR ISNULL(TARGET.[ProjectClientSID], -1)                     <> ISNULL(SOURCE.[ProjectClientSID], -1)
            OR ISNULL(TARGET.[BillingClientSID], -1)                     <> ISNULL(SOURCE.[BillingClientSID], -1)
            OR ISNULL(TARGET.[ProjectDirectorPeopleSID], -1)             <> ISNULL(SOURCE.[ProjectDirectorPeopleSID], -1)
            OR ISNULL(TARGET.[ProjectManagerPeopleSID], -1)              <> ISNULL(SOURCE.[ProjectManagerPeopleSID], -1)
            OR ISNULL(TARGET.[BillerPeopleSID], -1)                      <> ISNULL(SOURCE.[BillerPeopleSID], -1)
            OR ISNULL(TARGET.[ServiceLineManagerPeopleSID], -1)          <> ISNULL(SOURCE.[ServiceLineManagerPeopleSID], -1)
            OR ISNULL(TARGET.[TechnicalDisciplineManagerPeopleSID], -1)  <> ISNULL(SOURCE.[TechnicalDisciplineManagerPeopleSID], -1)
            OR ISNULL(TARGET.[ProjectAdministratorPeopleSID], -1)        <> ISNULL(SOURCE.[ProjectAdministratorPeopleSID], -1)
            OR ISNULL(TARGET.[ProposalManagerPeopleSID], -1)             <> ISNULL(SOURCE.[ProposalManagerPeopleSID], -1)
            OR ISNULL(TARGET.[StartDateSID], -1)                         <> ISNULL(SOURCE.[StartDateSID], -1)
            OR ISNULL(TARGET.[EndDateSID], -1)                           <> ISNULL(SOURCE.[EndDateSID], -1)
            OR ISNULL(TARGET.[ContractDateSID], -1)                      <> ISNULL(SOURCE.[ContractDateSID], -1)
            OR TARGET.[IsDeleted]                                        <> 0
        )
        THEN UPDATE SET
            TARGET.[ProjectName]                          = SOURCE.[ProjectName],
            TARGET.[ProjectClientSID]                     = SOURCE.[ProjectClientSID],
            TARGET.[BillingClientSID]                     = SOURCE.[BillingClientSID],
            TARGET.[ProjectDirectorPeopleSID]             = SOURCE.[ProjectDirectorPeopleSID],
            TARGET.[ProjectManagerPeopleSID]              = SOURCE.[ProjectManagerPeopleSID],
            TARGET.[BillerPeopleSID]                      = SOURCE.[BillerPeopleSID],
            TARGET.[ServiceLineManagerPeopleSID]          = SOURCE.[ServiceLineManagerPeopleSID],
            TARGET.[TechnicalDisciplineManagerPeopleSID]  = SOURCE.[TechnicalDisciplineManagerPeopleSID],
            TARGET.[ProjectAdministratorPeopleSID]        = SOURCE.[ProjectAdministratorPeopleSID],
            TARGET.[ProposalManagerPeopleSID]             = SOURCE.[ProposalManagerPeopleSID],
            TARGET.[StartDateSID]                         = SOURCE.[StartDateSID],
            TARGET.[EndDateSID]                           = SOURCE.[EndDateSID],
            TARGET.[ContractDateSID]                      = SOURCE.[ContractDateSID],
            TARGET.[IsDeleted]                            = 0,
            TARGET.[ETL_UpdateDate]                       = @ExecutionTime,
            TARGET.[ETL_JobRunID]                         = @JobRunID

        -- INSERT new business key combination
        WHEN NOT MATCHED THEN
        INSERT (
            [DeltekProjectID],
            [DeltekPhaseID],
            [DeltekTaskID],
            [ProjectName],
            [ProjectClientSID],
            [BillingClientSID],
            [ProjectDirectorPeopleSID],
            [ProjectManagerPeopleSID],
            [BillerPeopleSID],
            [ServiceLineManagerPeopleSID],
            [TechnicalDisciplineManagerPeopleSID],
            [ProjectAdministratorPeopleSID],
            [ProposalManagerPeopleSID],
            [StartDateSID],
            [EndDateSID],
            [ContractDateSID],
            [IsDeleted],
            [SourceSystem],
            [ETL_InsertDate],
            [ETL_UpdateDate],
            [ETL_JobRunID]
        )
        VALUES (
            SOURCE.[DeltekProjectID],
            SOURCE.[DeltekPhaseID],
            SOURCE.[DeltekTaskID],
            SOURCE.[ProjectName],
            SOURCE.[ProjectClientSID],
            SOURCE.[BillingClientSID],
            SOURCE.[ProjectDirectorPeopleSID],
            SOURCE.[ProjectManagerPeopleSID],
            SOURCE.[BillerPeopleSID],
            SOURCE.[ServiceLineManagerPeopleSID],
            SOURCE.[TechnicalDisciplineManagerPeopleSID],
            SOURCE.[ProjectAdministratorPeopleSID],
            SOURCE.[ProposalManagerPeopleSID],
            SOURCE.[StartDateSID],
            SOURCE.[EndDateSID],
            SOURCE.[ContractDateSID],
            0,
            SOURCE.[SourceSystem],
            @ExecutionTime,
            @ExecutionTime,
            @JobRunID
        );

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH
END;
GO
```

### etl.usp_Merge_Fact_Invoice
```sql
CREATE OR ALTER PROCEDURE [etl].[usp_Merge_Fact_Invoice]
    @JobRunID VARCHAR(36) = NULL
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    DECLARE @ExecutionTime DATETIME2 = SYSUTCDATETIME();

    BEGIN TRANSACTION;

    BEGIN TRY
        ----------------------------------------------------------------------
        -- MERGE into fact.Invoice using UC_Fact_Invoice natural grain
        ----------------------------------------------------------------------
        MERGE INTO [fact].[Invoice] AS TARGET
        USING [stg].[vw_Fact_Invoice] AS SOURCE
            ON TARGET.[SourceSystem]  = SOURCE.[SourceSystem]
           AND TARGET.[ProjectSID]    = SOURCE.[ProjectSID]
           AND TARGET.[InvoiceNumber] = SOURCE.[InvoiceNumber]

        -- UPDATE existing active fact record if metrics or references changed
        WHEN MATCHED AND (
               ISNULL(TARGET.[ClientSID], -1)              <> ISNULL(SOURCE.[ClientSID], -1)
            OR ISNULL(TARGET.[TransactionCurrencySID], -1) <> ISNULL(SOURCE.[TransactionCurrencySID], -1)
            OR ISNULL(TARGET.[InvoiceDateSID], -1)         <> ISNULL(SOURCE.[InvoiceDateSID], -1)
            OR ISNULL(TARGET.[InvoiceDueDateSID], -1)      <> ISNULL(SOURCE.[InvoiceDueDateSID], -1)
            OR ISNULL(TARGET.[InvoiceDescription], '')    <> ISNULL(SOURCE.[InvoiceDescription], '')
            OR ISNULL(TARGET.[InvoiceBalance], -1)         <> ISNULL(SOURCE.[InvoiceBalance], -1)
        )
        THEN UPDATE SET
            TARGET.[ClientSID]              = SOURCE.[ClientSID],
            TARGET.[TransactionCurrencySID] = SOURCE.[TransactionCurrencySID],
            TARGET.[InvoiceDateSID]         = SOURCE.[InvoiceDateSID],
            TARGET.[InvoiceDueDateSID]      = SOURCE.[InvoiceDueDateSID],
            TARGET.[InvoiceDescription]    = SOURCE.[InvoiceDescription],
            TARGET.[InvoiceBalance]        = SOURCE.[InvoiceBalance],
            TARGET.[ETL_UpdateDate]         = @ExecutionTime,
            TARGET.[ETL_JobRunID]           = @JobRunID

        -- INSERT new invoice fact records
        WHEN NOT MATCHED THEN
        INSERT (
            [InvoiceNumber],
            [ProjectSID],
            [ClientSID],
            [TransactionCurrencySID],
            [InvoiceDateSID],
            [InvoiceDueDateSID],
            [InvoiceDescription],
            [InvoiceBalance],
            [SourceSystem],
            [ETL_InsertDate],
            [ETL_UpdateDate],
            [ETL_JobRunID]
        )
        VALUES (
            SOURCE.[InvoiceNumber],
            SOURCE.[ProjectSID],
            SOURCE.[ClientSID],
            SOURCE.[TransactionCurrencySID],
            SOURCE.[InvoiceDateSID],
            SOURCE.[InvoiceDueDateSID],
            SOURCE.[InvoiceDescription],
            SOURCE.[InvoiceBalance],
            SOURCE.[SourceSystem],
            @ExecutionTime,
            @ExecutionTime,
            @JobRunID
        );

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH
END;
GO
```

## Create PowerBI Reporting Views

### pbi.vw_Dim_Client

```sql
CREATE OR ALTER VIEW [pbi].[vw_Dim_Client] AS
SELECT 
    [ClientSID]          AS [Client SID],
    [ClientID]           AS [Client ID],
    [ClientCode]         AS [Client Code],
    [ClientName]         AS [Client Name],
    [ClientType]         AS [Client Type],
    [ActiveStatus]       AS [Active Status],
    [ExportInd]          AS [Export Indicator],
    [CurrentStatus]      AS [Current Status],
    [CurrencyCode]       AS [Currency Code],
    [ClientInd]          AS [Client Indicator],
    [VendorInd]          AS [Vendor Indicator],
    [LinkedVendor]       AS [Linked Vendor],
    [ClientParentID]     AS [Client Parent ID]
FROM [dim].[Client]
WHERE [IsDeleted] = 0;
GO
```

### pbi.vw_Dim_Currency

```sql
CREATE OR ALTER VIEW [pbi].[vw_Dim_Currency] AS
SELECT 
    [CurrencySID]  AS [Currency SID],
    [FromCurrency] AS [From Currency],
    [ToCurrency]   AS [To Currency],
    [PeriodRates]  AS [Exchange Rate]
FROM [dim].[Currency]
WHERE [IsDeleted] = 0;
GO
```

### pbi.vw_Dim_People
```sql
CREATE OR ALTER VIEW [pbi].[vw_Dim_People] AS
SELECT
    -- Surrogate Key (Primary Key for Power BI Model Relationships)
    [PeopleSID]                 AS [People Key],
    
    -- Business Keys
    [EmployeeID]                AS [Employee Code],
    [SageEmployeeID]            AS [Sage Employee Code],
    [SupervisorEmployeeID]      AS [Supervisor Employee Code],
    
    -- Identity & Demographics
    [FirstName]                 AS [First Name],
    [LastName]                  AS [Last Name],
    [PreferredName]             AS [Preferred Name],
    COALESCE([PreferredName], [FirstName]) + ' ' + [LastName] AS [Full Name],
    [Gender]                    AS [Gender],
    [Email]                     AS [Email Address],
    
    -- Employment & Job Attributes
    [JobTitle]                  AS [Job Title],
    [EmploymentStatus]          AS [Employment Status],
    [EmploymentType]            AS [Employment Type],
    [FTE]                       AS [FTE],
    
    -- Organizational Structure
    [CompanyCode]               AS [Company Code],
    [Region]                    AS [Region],
    [Country]                   AS [Country],
    [Office]                    AS [Office Location],
    [TechnicalDiscipline]       AS [Technical Discipline],
    [PrimaryServiceLine]        [Primary Service Line],
    
    -- Lifecycle Dates
    [HireDate]                  AS [Hire Date],
    [TerminationDate]           AS [Termination Date],
    
    -- Financial Rates & Metrics
    [JobCostRate]               AS [Job Cost Rate],
    [PayRate]                   AS [Pay Rate],
    [UtilizationRatio]          AS [Utilization Target Ratio],
    
    -- SCD Type 2 Audit Metadata
    [ValidFrom]                 AS [Record Effective Date],
    [SourceSystem]              AS [Source System]

FROM [dim].[People]
WHERE [IsCurrent] = 1 
  AND [IsDeleted] = 0;
GO
```

### pbi.vw_Dim_Project
```sql
CREATE OR ALTER VIEW [pbi].[vw_Dim_Project] AS
SELECT
    -- Surrogate Key (Primary Key for Power BI Model Relationships)
    [ProjectSID]                           AS [Project Key],
    
    -- Composite Natural Business Keys
    [DeltekProjectID]                      AS [Project Code],
    [DeltekPhaseID]                        AS [Phase Code],
    [DeltekTaskID]                         AS [Task Code],
    
    -- Core Project Attributes
    [ProjectName]                          AS [Project Name],
    
    -- Client Role-Playing Dimension Keys
    [ProjectClientSID]                     AS [Project Client Key],
    [BillingClientSID]                     AS [Billing Client Key],
    
    -- People Role-Playing Dimension Keys (Outriggers to dim.People)
    [ProjectDirectorPeopleSID]             AS [Project Director People Key],
    [ProjectManagerPeopleSID]              AS [Project Manager People Key],
    [BillerPeopleSID]                      AS [Biller People Key],
    [ServiceLineManagerPeopleSID]          AS [Service Line Manager People Key],
    [TechnicalDisciplineManagerPeopleSID]  AS [Technical Discipline Manager People Key],
    [ProjectAdministratorPeopleSID]        AS [Project Administrator People Key],
    [ProposalManagerPeopleSID]             AS [Proposal Manager People Key],
    
    -- Role-Playing Date Keys (Outriggers to dim.Date)
    [StartDateSID]                         AS [Start Date Key],
    [EndDateSID]                           AS [End Date Key],
    [ContractDateSID]                      AS [Contract Date Key],
    
    -- Lineage Metadata
    [SourceSystem]                         AS [Source System]

FROM [dim].[Project]
WHERE [IsDeleted] = 0;
GO
```

### pbi.vw_Fact_Invoice
```sql
CREATE OR ALTER VIEW [pbi].[vw_Fact_Invoice] AS
SELECT
    -- Fact Primary Key
    [InvoiceSID]             AS [Invoice Key],
    
    -- Degenerate Business Keys & Attributes
    [InvoiceNumber]          AS [Invoice Number],
    [InvoiceDescription]    AS [Invoice Description],
    
    -- Dimension Foreign Keys (For Power BI Star Schema Relationships)
    [ProjectSID]             AS [Project Key],
    [ClientSID]              AS [Client Key],
    [TransactionCurrencySID] AS [Transaction Currency Key],
    [InvoiceDateSID]         AS [Invoice Date Key],
    [InvoiceDueDateSID]      AS [Invoice Due Date Key],
    
    -- Financial Fact Measures
    [InvoiceBalance]        AS [Invoice Balance],
    
    -- Lineage Metadata
    [SourceSystem]           AS [Source System]

FROM [fact].[Invoice];
GO
```


