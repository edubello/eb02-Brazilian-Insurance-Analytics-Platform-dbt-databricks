# 🛡️ Brazilian Insurance Analytics Platform

[🇧🇷 Português](README.md) | 🇺🇸 English

[![dbt Core](https://img.shields.io/badge/dbt-Core-FF694B?style=flat-square&logo=dbt&logoColor=white)](https://docs.getdbt.com/)
[![dbt + Databricks](https://img.shields.io/badge/dbt-Databricks%20SQL-FF694B?style=flat-square&logo=dbt&logoColor=white)](https://docs.getdbt.com/docs/core/connect-data-platform/databricks-setup)
[![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-blue?style=flat-square)](https://delta.io/)
[![PySpark](https://img.shields.io/badge/Language-PySpark-yellow?style=flat-square&logo=apachespark)](https://spark.apache.org/)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-Spark%20SQL%20%2F%20ANSI-02569B?style=flat-square&logo=databricks&logoColor=white)](https://docs.databricks.com/sql/)

[![Unity Catalog](https://img.shields.io/badge/Governance-Unity%20Catalog-FF3621?style=flat-square&logo=databricks&logoColor=white)](https://docs.databricks.com/data-governance/unity-catalog/)
[![Medallion Architecture](https://img.shields.io/badge/Architecture-Medallion%20(Bronze%20%7C%20Silver%20%7C%20Gold)-6C47FF?style=flat-square)](https://www.databricks.com/glossary/medallion-architecture)
[![Analytics Engineering](https://img.shields.io/badge/Practice-Analytics%20Engineering-0D9488?style=flat-square)](https://docs.getdbt.com/guides/best-practices)
[![Data Quality](https://img.shields.io/badge/Quality-Fail--Fast%20Gates%20%26%20Quarantine-D97706?style=flat-square)](#-data-quality-strategy-planned)

**Status:** 🚧 In progress (last updated: 2026-11-29)
**Current phase:** Data Discovery & Source Analysis ✅ completed → starting Bronze Layer

---

## 📌 About

A Data Engineering project built with **public SUSEP data** and **synthetic data** to simulate the real operations of Brazilian insurance companies.

The goal is to build a modern analytics platform using Medallion architecture (Bronze, Silver, Gold), Delta Lake, dbt, automated tests, CI/CD and dimensional modeling focused on strategic KPIs of the insurance market, gaining hands-on experience with dbt as a bridge between data engineering and analytics.

> ⚠️ Study and portfolio project. Synthetic data is generated exclusively for educational purposes.

---

## 🗺️ Project status

| Phase | Status | Description |
|-------|:------:|-------------|
| Discovery & Source Analysis | ✅ Done | Exploratory analysis, granularity, quality rules and relationships |
| Bronze Layer | 🔄 Next | Delta Lake ingestion (SUSEP + synthetic) |
| Silver Layer (dbt) | ⏳ Planned | Cleaning, standardization and validation |
| Gold Layer / Dimensional Modeling | ⏳ Planned | Star schema and marts |
| Data quality tests (dbt) | ⏳ Planned | Generic and custom tests |
| CI/CD (GitHub Actions) | ⏳ Planned | Automated `dbt build` and `dbt test` |
| Power BI | ⏳ Planned | Semantic model and dashboards |

**Legend:** ✅ done · 🔄 in progress / next · ⏳ planned

### Delivered in the Discovery phase

- Exploratory analysis of the sources
- Granularity validation
- Data quality rules identification
- Relationship mapping

### Next steps

1. Bronze Layer
2. dbt Silver Layer
3. Dimensional Modeling
4. Power BI

---

## 📚 Documentation

> Documentation is currently written in Portuguese.

- [ROADMAP](docs/ROADMAP.md)
- [ARCHITECTURE](docs/ARCHITECTURE.md)
- [SOURCE_ANALYSIS](docs/SOURCE_ANALYSIS.md)

---

### 🔍 Key Discovery Findings

#### 📐 Granularity

The main business table (`Ses_seguros.csv`) presented a consistent grain:

```text
1 row
=
1 month
+
1 insurer
+
1 line of business
```

No duplicate records were found for the combination `(damesano, coenti, coramo)`, validating the future fact table grain.

---

#### 🧹 Data Quality

Several data quality issues were identified during the exploration phase.

Key findings:

- trailing spaces in `Coenti` and `coramo`;
- 281 records initially classified as orphan records due to formatting inconsistencies;
- line-of-business codes without an immediate match in domain tables;
- presence of null values in part of the line-of-business codes.

Applying `TRIM()` fully resolved the orphan insurer records.

---

#### 🔗 Relationships

The primary relationships identified were:

```text
Ses_cias
    |
    |-- coenti
    |
Ses_seguros
    |
    |-- coramo
    |
Ses_ramos

ses_gruposramos
    |
    |-- GRACODIGO
```

These domains support the initial dimensions:

- Insurer
- Line of Business
- Line-of-Business Group
- Time

---

#### 🏗️ Architecture Decisions

Based on the Discovery findings, the following decisions were made:

- use `Ses_seguros.csv` as the primary fact table;
- standardize keys in the Silver Layer using `TRIM()`;
- model Insurer, Line of Business, Line-of-Business Group and Time dimensions;
- document unidentified line-of-business codes for future investigation;
- close the Discovery phase and begin Bronze Layer design.


📄 Full details available in [SOURCE_ANALYSIS](docs/SOURCE_ANALYSIS.md).


---

## 🎯 Business Problem

Insurance companies need to continuously monitor:

- Written premiums
- Paid claims
- Loss ratio
- Market share
- Growth by line of business
- Customer risk profile

SUSEP public data provides an aggregated view of the market, while synthetic data allows simulating detailed customer, policy and claims operations without exposing confidential information.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A["SUSEP<br/>(public data)"] --> B
    S["Synthetic data<br/>(customers, policies, claims)"] --> B

    B[("🥉 Bronze<br/>Delta Lake")] --> C["🥈 Silver<br/>dbt Staging"]
    C --> D["🥇 Gold<br/>Star Schema / Marts"]
    D --> E["Power BI<br/>Semantic model"]
    E --> F["Executive<br/>dashboards"]
```

> Target architecture, delivered incrementally according to the [status table](#️-project-status).

---

## ⚙️ Tech Stack

| Category | Technology | Status |
|----------|------------|:------:|
| Platform | Databricks | ✅ |
| Storage | Delta Lake | 🔄 |
| Processing | PySpark | 🔄 |
| Transformations | dbt (Databricks SQL) | ⏳ |
| Governance | Unity Catalog | ⏳ |
| Data quality | dbt tests | ⏳ |
| Version control | Git + GitHub | ✅ |
| CI/CD | GitHub Actions | ⏳ |
| Modeling | Star Schema | ⏳ |
| Analytics | Power BI | ⏳ |
| Languages | Python, SQL | ✅ |

---

## 📂 Project Structure

> Target structure. Folders not yet created will be added as each phase progresses.

```text
eb_02-Brazilian-Insurance-Analytics-Platform-dbt-databricks
├── data/
├── notebooks/
│   ├── bronze/
│   ├── silver/
│   └── gold/
├── dbt/
│   ├── models/
│   ├── tests/
│   ├── macros/
│   └── snapshots/
├── docs/
├── powerbi/
├── .github/
│   └── workflows/
└── README.md
```

---

## 🥉 Bronze Layer — ⏳ planned

**Goal:** ingest data without significant transformations, preserving the raw record.

**Sources**

- SUSEP: written premiums, claims, technical provisions, insurers
- Synthetic: customers, policies, claims, brokers

**Planned tables**

```text
bronze_susep_premios
bronze_susep_sinistros
bronze_clientes
bronze_apolices
bronze_sinistros
```

---

## 🥈 Silver Layer — ⏳ planned

**Goal:** standardize, clean and validate data.

**Planned rules:** deduplication, null handling, date standardization, relationship validation and business rules.

**Planned dbt models**

```text
stg_clientes
stg_apolices
stg_sinistros
stg_susep_premios
stg_susep_sinistros
```

---

## 🥇 Gold Layer — ⏳ planned

**Goal:** provide analysis-ready data.

**Dimensions:** `dim_cliente`, `dim_produto`, `dim_tempo`, `dim_seguradora`
**Facts:** `fact_apolice`, `fact_sinistro`, `fact_mercado`

**Preliminary dimensional model** (subject to change after Silver):

```mermaid
erDiagram
    DIM_CLIENTE   ||--o{ FACT_APOLICE  : holds
    DIM_PRODUTO   ||--o{ FACT_APOLICE  : classifies
    DIM_TEMPO     ||--o{ FACT_APOLICE  : issued_on
    DIM_SEGURADORA ||--o{ FACT_APOLICE : issues

    FACT_APOLICE  ||--o{ FACT_SINISTRO : generates
    DIM_TEMPO     ||--o{ FACT_SINISTRO : occurred_on

    DIM_SEGURADORA ||--o{ FACT_MERCADO : reports
    DIM_PRODUTO   ||--o{ FACT_MERCADO  : line_of_business
    DIM_TEMPO     ||--o{ FACT_MERCADO  : period
```

---

## 📊 Planned KPIs

**Market:** Market Share · YoY Growth · Insurer Ranking
**Operational performance:** Loss Ratio · Claim Frequency · Average Claim Ticket
**Customers:** Risk Profile · Fraud Score · Lifetime Value

---

## ✅ Data Quality Strategy (planned)

A **fail-fast with quarantine** approach: records violating critical rules either stop the pipeline or are diverted to a quarantine area for review, instead of contaminating downstream layers.

**Generic tests (dbt):** `unique`, `not_null`, `accepted_values`, `relationships`

**Planned custom tests**

- premium > 0
- age >= 18
- claim_date <= current_date
- policy linked to a valid customer

---

## 🔄 CI/CD (planned)

Automatic validation via GitHub Actions on every pull request:

```bash
dbt build
dbt test
```

Planned checks: SQL syntax, data quality, dependencies and model integrity.

---

## 📈 Dashboards (planned)

- **Executive view:** premium and claims evolution, loss ratio, market share
- **Operational view:** performance by product and insurer
- **Customer view:** risk distribution, portfolio segmentation, fraud indicators

---

## 🎓 Learning Goals

Databricks · Delta Lake · dbt · Data Quality · Dimensional Modeling · Analytics Engineering · Modern Data Engineering

---

## 🚀 How to Run

🚧 **Coming soon.** Run instructions will be added once the Bronze Layer is complete.

---

## 📚 Data Sources

- **Public data:** [SUSEP – Statistics System (SES)](https://www2.susep.gov.br/menuestatistica/ses/)
- **Synthetic data:** generated exclusively for educational and technical demonstration purposes.

---

## 👨‍💻 Author

**Eduardo Bello**

- LinkedIn: [linkedin.com/in/eduardo-bello](https://linkedin.com/in/eduardo-bello)
- GitHub: [github.com/edubello](https://github.com/edubello) 
⭐ If you found this project useful or interesting, consider leaving a star.
