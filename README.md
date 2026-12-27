# multi_market_forecast_service
CORPORATE PROJECT DOCUMENTATION • README
Automotive Intelligence Platform
Vehicle Price & Demand Forecasting System — End-to-End Pipeline, Grounded AI & Serving Layer
System Classification: Modular Decision-Support & Forecasting System (ML Pipeline + Grounded GenAI
Assistant + REST API + Interactive BI Dashboard)
1. Problem Statement
Multi-market automotive planning teams face noisy pricing, currency mismatches across regions (India,
Germany, United Kingdom, United States), zero-inflated demand records, and data-leakage risks in timeseries forecasting. In addition, ad-hoc AI assistants frequently hallucinate metrics or make unsupported
causal claims when queried by executives.
2. Solution Architecture
Audit & Governance: Read-only profiling (audit_data.py) detects nulls, duplicates, mixed dates, and
numeric anomalies before transformation.
Traceable Cleaning: Preserves raw columns, standardizes currencies/text, logs key collisions, and
outputs auditable logs (clean_data.py).
Leakage-Safe Feature Engineering: Builds cohort-grouped lags and rolling statistics strictly shifted in
time (features_and_baselines.py).
Dual-Target Modeling: Decouples FX-normalized price forecasting from native demand forecasting
using rolling-origin validation (train_models.py).
Explainability & Uncertainty: Computes permutation MAE importance and 80% empirical residual
intervals (explain_and_assistant.py).
Grounded GenAI Layer: Routes queries to allowlisted CSV/JSON evidence tools with provenance
metadata and explicit refusals (market_assistant.py).
Serving Layer: Exposes cached Streamlit analytics (dashboard_app.py) and FastAPI endpoints for
/health, /metrics, /forecasts, and /ask (api_service.py).
3. Results & Operational Outcomes
Dimension Outcome / Deliverable
Accuracy Metrics Evaluated via WAPE and sMAPE alongside MAE/RMSE to handle zero/lowvolume cohorts reliably.
Validation Rigor Rolling-origin cross-validation and chronological holdout testing prevent future
leakage.
Risk Communication 80% prediction bands and top-driver rankings replace overconfident single-point
estimates.
Automotive Intelligence Platform — README Page 1 of 2
Dimension Outcome / Deliverable
AI Safety Refuses out-of-coverage cohorts and unsupported causal claims; attaches as-of
date and model version.
Deployment Readiness Standardized module naming, startup lifecycle management, and Colab/API
execution paths.
4. Technology Stack
Layer Technologies
Data & Math Python, pandas, NumPy
Machine Learning scikit-learn (RandomForestRegressor, HistGradientBoostingRegressor,
Pipelines, Permutation Importance)
Visualization matplotlib
Application & API Streamlit (cached UI), FastAPI, Uvicorn, Pydantic
Evidence & Ops JSON evidence packages, CSV artifacts, Google Colab compatible workflows
5. Upcoming 5 Project Insights
1. Live FX & Macro Feeds: Replacing placeholder FX multipliers with dated central-bank rates will
separate true pricing power from currency drift.
2. Segment-Level Calibration: High-volume commuter bikes and niche passenger cars behave
differently; cohort-specific intervals will tighten coverage.
3. Promotion & Inventory Elasticity: Tracking discount and stock regimes over time will clarify when
incentives pull forward future demand.
4. Drift & Retraining Triggers: Automated WAPE/sMAPE monitoring on new monthly batches will flag
regime shifts before executive reviews.
5. Role-Based Evidence Views: Pairing finance-native currency views with supply-chain unit bands will
speed cross-functional sign-off.
Governance Note: Current build uses synthetic sample data and placeholder FX rates for demonstration; verify
production feeds before external reporting.
Automotive Intelligence Platform — README Page 2 of 2




