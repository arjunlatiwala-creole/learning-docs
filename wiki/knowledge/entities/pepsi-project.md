---
type: entity
verified: true
sources:
  - projects/pepsi-project/README.md
  - projects/pepsi-project/architecture.md
  - projects/pepsi-project/troubleshooting.md
  - projects/pepsi-project/conversations/Pepsi-T3-01.md
  - projects/pepsi-project/conversations/Pepsi-T3-02.md
  - projects/pepsi-project/conversations/Pepsi-T3-03.md
  - projects/pepsi-project/conversations/Pepsi-T3-04.md
  - projects/pepsi-project/conversations/Pepsi-T3-05.md
  - projects/pepsi-project/conversations/Pepsi-T3-06.md
  - projects/pepsi-project/conversations/Pepsi-T3-07.md
updated: 2026-12-17
---

# Pepsi-Project (`amz-sales-driver` — MBO & MMM Kubeflow CI/CD)

- **Status:** Active (`2026-11-19` to `2026-12-17`, `2,401` messages & `53` screenshots exported across `Pepsi-T3-01`–`07`)
- **Project Folder:** [`projects/pepsi-project/README.md`](../../../projects/pepsi-project/README.md)

## Key Technical Takeaways
- **MBO & MMM Modeling:** Google Meridian (`google-meridian[jax,schema]==1.7.1`) with `meridian.backend` abstraction; `cvxpy` scenario optimization; `GALILEO_MODEL_TRAINING_METRICS` & `MBO_TRAINING_RELEASE_GATE_CHECKS` quality gates.
- **Kubeflow & CI/CD:** 3-tier KFP execution (`kfp.Client` + pre-baked images), `training_watch.py` (`#1375`), `tools/kfp_local/**` (`#1371`, `#1397`), `mbo_scenario_pipeline.py` (`#1408`, `#1409`), and safe two-PR `#1424` `DATA_SCIENCE_KF` cutover.
- **Snowflake & Security:** Pod Snowflake auth via `MAAS_AZ_SNOWFLAKE_PRIVATE_KEY` PEM + `mmm-snowflake-connection*` ConfigMaps (`85da5b175`); live schema-drift and statistical-skew verification against Snowflake.
