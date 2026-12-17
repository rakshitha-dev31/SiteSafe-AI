# SiteSafe AI

**SiteSafe AI** is an end-to-end Construction Safety Intelligence prototype built on Databricks (`workspace.default`). It combines ML-driven incident severity prediction with a grounded RAG assistant over OSHA construction incident abstracts and **29 CFR Part 1926** regulations to generate actionable, citation-backed **Pre-Task Safety Briefs**.

## Project Structure

| Notebook | Stage | Summary |
| :--- | :--- | :--- |
| `01_setup_ingestion_eda` | Day 1 — Ingestion & EDA | Ingested 4,847 raw OSHA rows and 6 CFR HTML files into Unity Catalog; cleaned and filtered to **1,027 construction records** (`workspace.default.osha_construction_clean`). Profiled hazard skew (**70.89% Fatal**, Falls **49.95%**, Struck-by **21.52%**). |
| `02_ml_severity_model` | Day 2 — Severity ML | Audited feature leakage (excluded `fat_cause`, `project_cost`, and free-text narratives). Trained Baseline Logistic Regression vs. Improved Random Forest logged in MLflow with signatures and SHAP explainability. |
| `03_rag_knowledge_base` | Day 3 — RAG Pipeline | Parsed **29 CFR Part 1926** (Subparts K, L, M, P, X, CC) and OSHA incident abstracts into **16,321 deduplicated chunks** (`workspace.default.sitesafe_rag_chunks_clean`) with TF-IDF retrieval and Foundation Model synthesis. |
| `04_pre_task_risk_check` | Day 4 — Integration | Unified the MLflow severity model and RAG assistant into `pre_task_risk_check()` to produce a severity estimate, regulatory citations, similar historical incidents, and a 3-step pre-task checklist. |

## Severity Model Performance (`n_test = 206`)

| Metric | Baseline Logistic Regression | Improved Random Forest | Change |
| :--- | :---: | :---: | :---: |
| **Accuracy** | 0.7670 | **0.8107** | +0.0437 |
| **Precision (Fatal)** | 0.8451 | **0.8591** | +0.0140 |
| **Recall (Fatal)** | 0.8219 | **0.8767** | +0.0548 |
| **F1 Score (Fatal)** | 0.8333 | **0.8678** | +0.0345 |
| **ROC AUC** | 0.8064 | **0.8403** | +0.0339 |

## Key Notes & Future Work
* **Pre-task calibration (v2):** The current Random Forest uses post-incident injury descriptors (`nature_of_injury`, `part_of_body_2`) which are strong drivers in SHAP but unknown before work begins. A v2 model trained exclusively on pre-work context (`event_type_2`, `fall_ht`, `building_stories`, `task_assigned_2`, `environmental_factor`, `construction_end_use`) would improve pre-task probability calibration.
* **Audit Logging:** Optional Delta table logging (`workspace.default.sitesafe_pretask_logs`) can be enabled to persist every generated Pre-Task Safety Brief.

## Data Sources
* OSHA HSE Incident Abstracts (2015–2017)
* 29 CFR Part 1926 (Subparts K, L, M, P, X, CC)
