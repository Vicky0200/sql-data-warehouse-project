# SQL Data Warehouse & Analytics Project

Welcome to my **SQL Data Warehouse and Analytics Project** repository! 🚀  
This end-to-end project demonstrates how to design, build, and query a modern data warehouse from scratch using **SQL Server** and **Medallion Architecture**—transforming raw CRM and ERP datasets into a clean, business-ready **Star Schema** for analytical reporting.

---

## 🏗️ Data Architecture

The data warehouse follows the **Medallion Architecture** pattern with **Bronze**, **Silver**, and **Gold** layers:

![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer:** Stores raw, unprocessed data ingested directly from source CSV files (CRM & ERP) into SQL Server tables using batch full-load (`TRUNCATE` & `BULK INSERT`).
2. **Silver Layer:** Performs data cleansing, standardization, normalization, deduplication, and derived column enrichment to prepare reliable datasets for modeling.
3. **Gold Layer:** Exposes business-ready data modeled into a **Star Schema** (Fact and Dimension views) optimized for analytical queries and BI reporting.

---

## 📖 Project Overview

Key engineering components implemented in this project:

1. **Data Architecture:** Designed a three-tier Medallion Architecture separating raw ingestion, cleansed storage, and analytical presentation.
2. **ETL Pipelines:** Built automated SQL Stored Procedures to extract, transform, and load data across layers with execution logging and error handling.
3. **Data Modeling:** Integrated CRM and ERP entities into a clean Star Schema (`dim_customers`, `dim_products`, `fact_sales`).
4. **Data Quality & Testing:** Validated transformations across layers using dedicated SQL quality checks (nulls, duplicates, referential integrity, and standardization rules).
5. **Analytics & Reporting:** Developed SQL queries to analyze customer behavior, product performance, and sales trends.

---

## 🛠️ Tech Stack & Tools

- **Database Engine:** Microsoft SQL Server Express
- **IDE & Query Tool:** SQL Server Management Studio (SSMS) & VS Code
- **Architecture & Modeling:** Draw.io (Data Architecture, Data Flow, Star Schema)
- **Version Control:** Git & GitHub
- **Project Planning:** Notion

---

## 🚀 Project Requirements

### 1. Building the Data Warehouse (Data Engineering)

**Objective:** Consolidate sales data from multiple operational sources into a unified SQL Server data warehouse to enable fast, reliable analytical reporting.

**Specifications:**
- **Data Sources:** Ingest raw data from two source systems (**CRM** and **ERP**) provided as CSV files.
- **Data Quality:** Identify and resolve missing values, formatting inconsistencies, and invalid records before modeling.
- **Integration:** Combine CRM and ERP tables into a unified analytical model.
- **Scope:** Focus on the latest dataset snapshot (no historical slowly changing dimensions required).
- **Documentation:** Maintain clear architecture diagrams, naming conventions, and a data catalog for stakeholders.

### 2. Analytics & Reporting (Data Analysis)

**Objective:** Deliver SQL-based analytical insights covering:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

---

## 📂 Repository Structure

```text
sql-data-warehouse-project/
│
├── datasets/                           # Raw source CSV files (source_crm & source_erp)
│
├── docs/                               # Architecture diagrams & project documentation
│   ├── data_architecture.png           # High-level Medallion Architecture diagram
│   ├── data_flow.png                   # End-to-end data lineage diagram
│   ├── data_models.png                 # Gold layer Star Schema diagram
│   ├── data_catalog.md                 # Metadata & field descriptions for Gold views
│   └── naming_conventions.md           # Naming standards for schemas, tables, and columns
│
├── scripts/                            # SQL scripts organized by layer
│   ├── init_database.sql               # Database and schema initialization script
│   ├── bronze/                         # DDL & Stored Procedures for raw CSV ingestion
│   ├── silver/                         # DDL & Stored Procedures for cleansing & transformation
│   └── gold/                           # DDL for analytical Star Schema views
│
├── tests/                              # SQL scripts for data quality & integrity checks
│
├── README.md                           # Project documentation
└── LICENSE                             # MIT License
```

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

---

## 👨‍💻 About Me

Hi, I'm **Vicky Kumar**, a **BCA student** passionate about **SQL, Database Management Systems (DBMS), Data Engineering, and Software Development**. I enjoy building structured, first-principles backend and data projects that bridge raw data with actionable insights.

Feel free to connect with me:

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vicky0200)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vickykumar0200)
