# Pepsi-Project — Architecture & Design Decisions

## 1. Google Meridian Backend Abstraction
- `google-meridian[jax,schema]==1.7.1` requires importing `from meridian import backend` / `backend.tfd` (`MERIDIAN_BACKEND=tensorflow|jax`) rather than importing `tensorflow`, `tensorflow_probability`, or `tf_keras` directly.

## 2. Monorepo CI/CD & Path Isolation
- **Shared vs. Orchestration Code:** Keep lightweight metric/gate helpers (~20 lines) in `orchestration/utils/` instead of `shared_sales_driver/`, which triggers 4-retailer CI.
- **KFP Local Tooling (`#1371`, `#1397`):** `tools/kfp_local/**` must appear in both `filter` and `kfp_filter` in `.github/workflows/unit_test_shared_sales_driver.yaml`.
- **3-Tier KFP CI/CD:** GitHub Actions acts as the control plane (`kfp.Client` / `training_watch.py`), while KFP pods run pre-baked images (avoiding dynamic `packages_to_install` timeouts).

## 3. MBO Quality Gate & Release Architecture
- **Read-Only vs. Writes:** Keep evaluation/gate PRs read-only where possible (`#1231`) and isolate Snowflake table writes (`MBO_TRAINING_RELEASE_GATE_CHECKS`) behind `--save-checks` (`#1284`).
- **R^2 Gate (`#1365`):** Dropped `#1274` (time-series data leakage) in favor of the MBO Training Metrics Quality Gate (`MAX_R2_WORSENING = 0.02`).
- **Model Support Catalog (`#1268`, `#1269`):** `galileo_model_support_catalog` lookup + `model_run_id` must land before per-run folders.

## 4. MBO Scenario on Kubeflow & Pod Snowflake Auth (`#1408`, `#1409`)
- **Solver Pipeline (`#1408`):** Uses `GALILEO_LOCAL_GRID_POOL_PROCESSES=2`, `run_env`, `SNOWFLAKE_ACCOUNT`, and `project_dir: .` loader (`mbo_scenario_pipeline.py`).
- **Pod Snowflake Auth (`85da5b175`):** Parses `MAAS_AZ_SNOWFLAKE_PRIVATE_KEY` PEM directly via `cryptography` in `snowflake_auth_service.py` (no `peak` dependency), and reads `KF_SNOWFLAKE_ACCOUNT`/`_ROLE`/`_WAREHOUSE` from env-specific `mmm-snowflake-connection*` ConfigMaps while keeping `database`/`schema` from `SNOWFLAKE_ENVS[env]`.

## 5. Safe MMM Cutover to `DATA_SCIENCE_KF` (`#1424`)
- Never mutate global `SCHEMA = "DATA_SCIENCE"` (`orchestration/constants.py:19`); add dedicated `SF_OUTPUT_SCHEMA = "DATA_SCIENCE_KF"` + `schema=` parameter on `get_training_data_results_table_name()`.
- Split into **PR 1** (schema swap + `release.yaml` gate) -> final SF & KFP releases -> **PR 2** (remove 3 SF workflows, update `delete-release-if-nothing-deployed`, GitHub Admin updates branch protection).
