# B2B Retail Customer Intelligence

> **Status: Work in Progress** — This repository is actively under development. Pipeline components, modeling notebooks, and dashboarding are being built iteratively.

End-to-end B2B customer intelligence and machine learning pipeline for churn prediction and customer segmentation, built with Apache Airflow, Docker, BigQuery, and Looker Studio.

## Objectives

- **Automated Data Pipeline:** Build a reproducible, modular ETL pipeline orchestrated with Apache Airflow and Docker to clean, validate, and load raw transactional data into Google BigQuery.
- **Customer Segmentation:** Group customers (including wholesale/B2B buyers) using clustering techniques to uncover distinct purchasing behaviors and value tiers.
- **Churn Prediction:** Develop machine learning models to identify customers at risk of churning and support proactive retention strategies.
- **Interactive Analytics:** Publish customer intelligence metrics and model outputs in Looker Studio for accessible stakeholder reporting.

## Dataset Source

- **Name:** [Online Retail II — UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/online+retail+II)
- **Period:** December 1, 2009 – December 9, 2011 (`Year 2009-2010` and `Year 2010-2011` sheets)
- **Size:** 1,067,371 transaction rows (approx. 43.5 MB, `.xlsx`)
- **Context:** Real transactional data from a UK-based, registered non-store online retailer selling unique all-occasion giftware. Many customers are wholesalers, making it well suited for B2B customer analytics.
- **Key Schema Fields:** `InvoiceNo` (prefix `C` indicates cancellations/returns), `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice` (GBP), `CustomerID`, and `Country`.
- **License & Citation:** Creative Commons Attribution 4.0 International (CC BY 4.0).
  - Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| Language & Processing | Python (modular cleaning & validation scripts) |
| Orchestration | Apache Airflow |
| Containerization | Docker |
| Data Warehouse | Google BigQuery |
| Machine Learning | Customer segmentation (clustering) & churn prediction |
| Visualization | Looker Studio |

## Project Roadmap

- [x] Define project scope, objectives, and dataset selection
- [ ] Complete modular data cleaning and validation scripts orchestrated via Airflow DAG
- [ ] Load curated datasets into Google BigQuery (`online_retail_project`)
- [ ] Feature engineering, customer segmentation, and churn prediction modeling
- [ ] Build and publish Looker Studio dashboard
- [ ] Finalize documentation, model evaluation metrics, and usage instructions
