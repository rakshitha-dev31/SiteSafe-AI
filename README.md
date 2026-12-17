# SiteSafe AI

Proactive pre-task construction safety intelligence built on Databricks, MLflow, and Unity Catalog.

SiteSafe AI transitions risk scoring from a post-incident reactive model to a **pre-task planning tool** that estimates fatality probability using only attributes available before work begins—preventing post-incident feature leakage and supporting real-time supervisor review.

## Key Capabilities

* **Pre-Task-Only Severity Model (`v2`)**: Trained exclusively on pre-work planning attributes (such as `fall_ht`, `building_stories`, `event_type_2`, `task_assigned_2`, `environmental_factor`, and `construction_end_use`), excluding post-incident injury and outcome fields.
* **Resilient Preprocessing Pipeline**: Uses `SimpleImputer` (median for numeric fields, most-frequent for categorical fields) and `OneHotEncoder(handle_unknown="ignore")` to handle missing planning fields and unseen categories during inference.
* **Calibrated Probability Scoring & Risk Bands**: Uses `.predict_proba()` to compute continuous fatality probability and maps scores into `LOW`, `MODERATE`, and `HIGH` risk bands with supervisor sign-off flags via `pre_task_risk_check()`.
* **Unity Catalog Delta Audit Logging**: Persists every pre-task safety check to `workspace.default.sitesafe_pretask_logs` using an explicit `StructType` schema so runs with or without generated safety briefs write cleanly.
* **Extensible RAG & Safety Brief Hooks**: `pre_task_risk_check()` accepts optional `rag_retriever_fn` (e.g., OSHA / 29 CFR Part 1926 lookup) and `brief_generator_fn` callables without requiring them for core risk scoring.

## Model Overview (`v2_pretask_only`)

* **MLflow Run ID**: `eccd5015f75e4db99236caf212f49a0e`
* **Algorithm**: `RandomForestClassifier` inside a scikit-learn `Pipeline` (`ColumnTransformer` + classifier)
* **Test Metrics**:
  * **ROC AUC**: `0.6389`
  * **Brier Score**: `0.2327`
  * **Precision (Fatal)**: `0.7818`
  * **Recall (Fatal)**: `0.5890`
  * **F1 Score (Fatal)**: `0.6719`
  * **Accuracy**: `0.5922`

> **Note on Interpreting v2 Metrics**: Dropping post-incident injury fields lowers historical discrimination compared to post-event models, while providing a realistic pre-work baseline probability (`47.96%` on an elevated sample task with an 18 ft fall height across 3 stories) for early risk triage.

## Core Workflow

1. **Train & Log v2 Model**: Load `workspace.default.osha_construction_clean`, keep only pre-task planning features, fit the preprocessing + Random Forest pipeline, and log metrics, parameters, signature, and model artifacts to MLflow (`pretask_severity_model_v2`).
2. **Score Pre-Task Risk (`pre_task_risk_check`)**:
   * `prob >= 0.45` $\rightarrow$ `HIGH` (`requires_supervisor_signoff = True`)
   * `0.25 <= prob < 0.45` $\rightarrow$ `MODERATE` (`requires_supervisor_signoff = True`)
   * `prob < 0.25` $\rightarrow$ `LOW` (`requires_supervisor_signoff = False`)
3. **Log Audit Trail (`log_pretask_audit`)**: Append `audit_id`, UTC timestamp, `model_version`, `mlflow_run_id`, `fatality_probability`, `risk_band`, `requires_supervisor_signoff`, serialized `task_context_json`, `regulations_json`, and `safety_brief` to `workspace.default.sitesafe_pretask_logs`.

## Unity Catalog & MLflow Artifacts

* **Source Table**: `workspace.default.osha_construction_clean`
* **Audit Log Table**: `workspace.default.sitesafe_pretask_logs`
* **Logged MLflow Run**: `eccd5015f75e4db99236caf212f49a0e` (`pretask_severity_model_v2`)

## Future Extensions

* Plug in an OSHA / `29 CFR Part 1926` RAG retriever (`rag_retriever_fn`) and LLM safety brief generator (`brief_generator_fn`) inside `pre_task_risk_check()` to populate `regulations_json` and `safety_brief` automatically.
