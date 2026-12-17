# Wenlei Zheng
Data and AI developer (École Polytechnique & HEC Paris) who builds reliable data pipelines and turns business problems into scientific models and agent workflows. Seeking a full-time position starting January 2027, Paris.

## Education
**École Polytechnique & HEC Paris** (ranked 2nd worldwide, QS 2026; GPA 3.75/4.0) — Paris
MSc Data Science and AI for Business, 2024.09 – 2026.12
Courses: Machine Learning, Optimization, Time Series Analysis, Gen AI, Deep Learning, Causal Inference.

**University of Birmingham** (ranked 68, QS 2027; GPA 3.82/4.0) — UK & China
BSc (Hons) Applied Mathematics with Economic Statistics, 2020.09 – 2024.06

## Professional experience
**Qonto SA** (French fintech unicorn) — Paris · Data Engineer Intern, until 2026.11
- Reduced multi-country model maintenance by consolidating 400+ dbt models on Snowflake into shared staging layers and reusable macros, so the same logic is no longer maintained and run separately per country.
- Improved pipeline reliability by migrating a daily Airflow ingestion job within a ~20-pipeline codebase and adding dry-run validation that catches data issues before production release.
- Accelerated delivery of data requests by building an agentic Claude pipeline that automates the ticket-to-delivery workflow (spec → SQL → quality checks → PR), with human-in-the-loop gates.
- Improved reliability of loss calculations by rebuilding the loss-estimation model on ~40K loans with unified default logic and automated tests, monitored daily via Elementary reports.
- Delivered production Metabase dashboards giving Risk & Compliance teams audit-ready visibility into risk activities and geographical credit exposure across markets.
- Eliminated manual formatting errors in regulatory submissions with a typed Python generator for fixed-width files, backed by 60+ unit tests and an independent field-level validator.

**PartnerRe Ltd.** (global reinsurance company) — Paris · Data Scientist Intern, 2025.03 – 2025.09
- Supported large-scale actuarial valuation by analyzing and aggregating life insurance portfolio data under multiple economic scenarios.
- Improved efficiency of portfolio segmentation by developing clustering models in Python and benchmarking them against the existing production methodology.
- Enhanced investigation prioritization with machine learning (Decision Trees, Random Forest) for anomaly detection and driver analysis with stronger interpretability.
- Streamlined actuarial validation by building automated exception-detection tools in R Shiny that flag material deviations against predefined thresholds.

## Independent projects
- **Databricks Lakehouse E-commerce Analytics** (2026.06 – 2026.09): turned real UK retail transactions into KPI marts (revenue, AOV, retention, country and product performance) through a Bronze-Silver-Gold lakehouse with explicit data quality checks.
- **Schneider Electric · Polycarbonate Price Forecasting, Top 2** (2026.01 – 2026.03): multi-horizon (3/6/9-month) price forecasts for virgin and recycled polycarbonate across 4 grades, helping procurement quantify when recycled material is cost-effective.
- **SME Banking Risk & Compliance Analytics** (2026.01 – 2026.03): synthetic alert pipeline, reusable SQL risk views and a static dashboard to help prioritise investigation cases for non-technical users.

## Skills
- **Data & engineering:** SQL, Snowflake, dbt, Airflow, Metabase, AWS, CI/CD, Databricks, Docker, Git, PySpark
- **Programming:** Python (LangChain, FastAPI, scikit-learn, PyTorch, TensorFlow), R, SPSS
- **ML & AI:** supervised/unsupervised learning, predictive modeling, classification, clustering, feature engineering, time series, model evaluation, LLM, RAG, prompt engineering, AI agents, agentic workflows
- **Languages:** Chinese (native), English (C2), French (A2)
- **Certification:** Microsoft Certified: SQL AI Developer Associate
