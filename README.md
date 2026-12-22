# Insurance Analytics Platform

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white) 
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-FFF000?logo=PostgreSQL&logoColor=black) 
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) 
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) 
![Status](https://img.shields.io/badge/Status-In%20Progress-success)

## Overview

### Fictional Business Scenario

This project simulates a real-world assignment in which a newly hired Data Engineer at an insurance company is tasked with designing and implementing a production-ready analytics platform.  The objective is to build an end-to-end data engineering solution that ingests raw insurance data, applies data quality and transformation processes, organizes data using a Medallion Architecture (Bronze, Silver, Gold), and delivers curated datasets for business intelligence and reporting in Power BI.  Throughout the project, industry best practices are applied for data engineering, dimensional modeling, version control, documentation, and analytics development.

> *To be completed.*
---

## Objectives

> *To be completed.*

---

## Business Problem

> *To be completed.*

---

## Methodology

In our approach, each module answers one question:

Module        Question
Ingestion     How do we acquire the data?
Profiling     What does the data look like?
Validation    Can we trust the data?
Bronze        How do we preserve the raw truth?
Silver        How do we clean and standardize it?
Gold          How do we make it useful for analytics?
PostgreSQL    How do we store it for efficient querying?
Power BI      How do we communicate insights?

---

## Architecture

                 Kaggle
                    │
                    ▼
          Python Ingestion
                    │
                    ▼
            External Landing
                    │
                    ▼
        Profiling & Validation
                    │
                    ▼
        Bronze → Silver → Gold
                    │
                    ▼
        PostgreSQL Data Warehouse
                    │
                    ▼
           Power BI Dashboard

---

## Roadmap

- [x] Project structure
- [x] Git version control
- [x] Python development environment
- [x] Kaggle ingestion pipeline
- [x] Data profiling framework
- [ ] Data validation framework
- [ ] Medallion Architecture (Bronze, Silver, Gold)
- [ ] PostgreSQL data warehouse implementation
- [ ] Power BI dashboard

---

## Planned Technology Stack

- [x] Git
- [x] Python
- [x] GitHub
- [ ] Pandas
- [ ] PostgreSQL
- [ ] SQL
- [ ] Power BI
- [ ] Docker Compose

---

## Possible Future Extensions

- Polars performance optimization
- DuckDB for local analytical processing
- Microsoft Fabric integration
- Automated testing

---

## Project Structure

```text
Insurance-Analytics-Platform/
├── architecture/
├── config/
├── data/
├── docker/
├── docs/
├── images/
├── models/
├── notebooks/
├── pipelines/
├── powerbi/
├── scripts/
├── sql/
├── tests/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Data Pipeline

> *To be completed.*

---

## Data Model

> *To be completed.*

---

## Data Dictionary

> *To be completed.*

---

## Power BI Dashboard

> *Screenshots will be added.*

---

## Data Quality

> *To be completed.*

---

## Future Enhancements

> *To be completed.*

---

## License

This project is licensed under the MIT License.

## Skills Demonstrated

- Data Engineering
- ETL Development
- Data Validation
- Data Modeling
- Dimensional Modeling
- SQL
- Python
- Power BI
- Microsoft Fabric (planned)
- Git & GitHub