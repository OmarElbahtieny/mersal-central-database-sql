# D.B_Mersal: Central Database

**Microsoft SQL Server · Mersal Foundation · Information Center · In progress**

I designed and built D.B_Mersal, a central SQL Server database that brings the foundation's scattered Excel service files into one governed model. Every file loads the same safe way, and every report counts cases and services by the same rules.

| | |
|---|---|
| **Organization** | Mersal Foundation · Information Center |
| **My role** | Designed & built it, solo |
| **Stack** | SQL Server 2025 · SSMS · PowerShell · Python · Excel · Power BI (DAX) |
| **Rows loaded** | 640,000+ |
| **Schemas** | 7 layers |
| **Indexes** | ~27 beyond primary keys |
| **Status** | In progress |

![SQL Server database diagram: the central service table linked by foreign keys to the beneficiary table and to its lookup tables](screenshots/sqldb-diagram.png)

*Part of the schema. The central service table links by real foreign keys to the beneficiary table and to its lookups. Column names only; no data.*

## The brief

Mersal Foundation's service history lived in Excel files, roughly one per service: 21 historical files covering about ten years, plus the 2026 file. Columns differed from file to file, the same Arabic name was spelled several ways, and some services were recorded in two files. Every report meant consolidating by hand, and the rules for what counts as a case lived in people's heads.

The goal: one central database that loads any file safely, keeps the counting rules in one place, and is ready for reports and Power BI.

> **Built on:** the [ten-year data model](https://github.com/OmarElbahtieny/mersal-ten-years-data-model). The 21 historical service files finished and approved there were this database's first load; the 2026 file followed.

## What made it hard

- **Files that don't match:** different column names and orders, and Arabic names spelled several ways.
- **Counting rules:** what counts as a case or a service had to mean the same thing in every report.
- **Safe reloads:** monthly updates must never duplicate or half-load data.
- **Trust:** every figure must be traceable to the file and row it came from.

## What I built

| Area | What it does | Tech |
|---|---|---|
| **Database design** | Seven layered schemas, from reference data and beneficiaries to services and reporting. Primary keys, UNIQUE constraints, real foreign keys, and about 27 indexes. | SQL Server |
| **A safe, repeatable load** | A PowerShell script reads every Excel file in a folder, matching columns by name, and loads it into the central tables the same way every time. | PowerShell |
| **Reloads without duplicates** | Loading a corrected file replaces its old rows, so monthly updates never double-count. | Idempotent load |
| **Traceable numbers** | Every row keeps its source file, Excel row number and load batch. Rejected rows are reported and warnings are logged, never silently dropped. | Data lineage |
| **Business rules in SQL** | One reporting view holds the counting logic, written once, so every report counts cases and services the same way. | SQL views |
| **Ready for analysis** | A library of queries for cases, services and cost by year, month and category, plus a Power BI DAX measure that follows the same rules. | CTEs · ROLLUP · DAX |

## How data flows

```text
Excel files  →  PowerShell loader  →  Central tables  →  Reporting views  →  Queries & Power BI
```

![PowerShell load script Load-Services.ps1 in VS Code](screenshots/sqldb-loader.png)

*The loader. Load-Services.ps1 reads each Excel file and loads it into the database.*

## Results so far

- **640,000+ service rows** in one database. The first load, the 21 historical files, took 634,405 rows and reported 25 rejected ones instead of dropping them.
- **Row counts reconciled** with every source file.
- **One source of truth:** every report reads the same view, with no manual consolidation.

![ROLLUP query on the reporting view with its results blurred](screenshots/sqldb-rollup-blurred.png)

*One query, the whole picture. Cases, services and cost by service category, with a grand total from ROLLUP. Figures blurred: internal data.*

## Still on the desk

- [ ] **Finishing the interactive Power BI dashboard** for the ten years of data.
- [ ] **More data:** demographics, family composition and approvals.
- [ ] **Reconciling totals** with an approved annual report.
- [ ] **Monthly refresh** is run by hand today, as new data reaches the Information Center.

## About the data

This repository holds documentation and screenshots only. No data, database backups or scripts with internal details are included, to protect Mersal Foundation's internal data and its beneficiaries' privacy. Row counts are shown with permission.

---

Read the full case on the portfolio: **[The Healthcare Data Gazette](https://omarelbahtieny.github.io/case-sql-database.html)**

Omar Essa ElBahtieny · Healthcare Data Analyst · Cairo
