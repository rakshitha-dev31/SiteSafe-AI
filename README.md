# SiteSafe AI

Proactive pre-task construction safety intelligence built on Databricks, Delta Lake / Unity Catalog, and MLflow.

SiteSafe AI helps site engineers and safety reviewers evaluate pre-work risk using planning attributes (avoiding post-incident feature leakage), retrieve grounded guidance from OSHA incident reports (2015–2017) and OSHA **29 CFR Part 1926** regulations, and log pre-task checks for traceability.

## Key Capabilities

* **Pre-Task-Only Severity Model (`v2_pretask_only`)**: Trained on pre-work planning attributes (such as `fall_ht`, `building_stories`, `event_type_2`, `task_assigned_2`, `environmental_factor`, and `construction_end_use`) rather than post-incident injury fields.
* **Resilient Preprocessing Pipeline**: Uses `SimpleImputer` (median for numeric fields, most-frequent for categorical fields) and `OneHotEncoder(handle_unknown="ignore")` to handle missing planning values and unseen categories during inference.
* **Calibrated Probability Scoring & Risk Bands**: Uses `.predict_proba()` in `score_pretask_severity()` and maps probabilities into `LOW`, `MODERATE`, and `HIGH` risk bands with supervisor sign-off flags in `pre_task_risk_check()`.
* **Unity Catalog Delta Audit Logging**: Persists pre-task risk checks to `workspace.default.sitesafe_pretask_logs` via `log_pretask_audit()` with an explicit `StructType` schema so runs with or without generated safety briefs write reliably.
* **Grounded RAG Assistant & 12-Question Evaluation**: Chunks OSHA incident narratives and 29 CFR Part 1926 excerpts with incident IDs and section metadata, enforces inline citations and abstention when facts are missing from the knowledge base, and evaluates 10 starter questions plus 2 unanswerable test questions.

## Model Overview (`v2_pretask_only`)

* **MLflow Run ID**: `eccd5015f75e4db99236caf212f49a0e`
* **Algorithm**: `RandomForestClassifier` within a scikit-learn `Pipeline` (`ColumnTransformer` + classifier)
* **Test Metrics**:
  * **ROC AUC**: `0.6389`
  * **Brier Score**: `0.2327`
  * **Precision (Fatal)**: `0.7818`
  * **Recall (Fatal)**: `0.5890`
  * **F1 Score (Fatal)**: `0.6719`
  * **Accuracy**: `0.5922`

## Suggested Notebook Structure

* **Pre-Task Model, Risk Check & Audit Logging Notebook**:
  1. Loads `workspace.default.osha_construction_clean` and enforces pre-task feature selection (blocking post-incident leakage columns).
  2. Trains and logs `pretask_severity_model_v2` to MLflow (`eccd5015f75e4db99236caf212f49a0e`).
  3. Runs `score_pretask_severity()`, `get_risk_band()`, `pre_task_risk_check()`, and `log_pretask_audit()` into `workspace.default.sitesafe_pretask_logs`.
* **RAG Assistant & 12-Question Evaluation Notebook (Days 3–4)**:
  1. Chunks OSHA incident narratives and 29 CFR Part 1926 subparts while retaining incident IDs and CFR section numbers in metadata.
  2. Indexes chunks for retrieval and runs `answer_safety_question()` with citation and abstention rules.
  3. Runs the 12-question evaluation set (`Q01`–`Q10` starter questions + `Q11`–`Q12` unanswerable questions) and exports the review sheet for scoring retrieval accuracy and groundedness.

## Unity Catalog & MLflow Artifacts

* **Cleaned Incident Table**: `workspace.default.osha_construction_clean`
* **Pre-Task Audit Log Table**: `workspace.default.sitesafe_pretask_logs`
* **Logged MLflow Run**: `eccd5015f75e4db99236caf212f49a0e`

## Limitations & Important Notes

* **Decision-Support Prototype**: SiteSafe AI is a decision-support prototype and does not replace a qualified safety professional or formal job hazard review.
* **Jurisdictional Scope**: Incident and regulatory sources are US-based (OSHA / 29 CFR Part 1926) and would need adaptation for local frameworks such as India's BOCW Act and relevant IS codes.
