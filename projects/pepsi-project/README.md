# Pepsi-Project (`amz-sales-driver` — MBO & MMM Kubeflow CI/CD)

- **Status:** Active (`2026-11-19` to `2026-12-17`)
- **Primary Repositories:** `pepsico-ecommerce/amz-sales-driver`, `pepsico-ecommerce/mlops-kubeflow-gh-actions`, `pepsico-ecommerce/amz-sales-driver-wiki`
- **Stack:** Python (`uv`, `pytest`, `ruff`), Google Meridian (`google-meridian[jax,schema]==1.7.1`), `cvxpy`, Kubeflow Pipelines (`kfp` / KServe), Snowflake / Snowpark, Azure ACR, GitHub Actions (`nonprod01` / `prod01` self-hosted runners & `ubuntu-latest`)

---

## Conversation Logs (`Pepsi-T3-01` – `Pepsi-T3-07`)

| Thread | Span (IST / UTC) | Messages | Images | Status | Log |
| :--- | :--- | ---: | ---: | :--- | :--- |
| **Pepsi-T3-01** | 2026-11-19 – 2026-11-30 | 38 | 1 | `completed` | [Pepsi-T3-01.md](./conversations/Pepsi-T3-01.md) |
| **Pepsi-T3-02** | 2026-11-20 – 2026-12-02 | 276 | 3 | `completed` | [Pepsi-T3-02.md](./conversations/Pepsi-T3-02.md) |
| **Pepsi-T3-03** | 2026-11-25 – 2026-12-03 | 103 | 0 | `completed` | [Pepsi-T3-03.md](./conversations/Pepsi-T3-03.md) |
| **Pepsi-T3-04** | 2026-11-26 – 2026-12-07 | 847 | 30 | `completed` | [Pepsi-T3-04.md](./conversations/Pepsi-T3-04.md) |
| **Pepsi-T3-05** | 2026-12-03 – 2026-12-10 | 504 | 6 | `failed` (quota) | [Pepsi-T3-05.md](./conversations/Pepsi-T3-05.md) |
| **Pepsi-T3-06** | 2026-12-10 | 23 | 0 | `failed` (stream) | [Pepsi-T3-06.md](./conversations/Pepsi-T3-06.md) |
| **Pepsi-T3-07** | 2026-12-10 – 2026-12-17 | 610 | 13 | `completed` | [Pepsi-T3-07.md](./conversations/Pepsi-T3-07.md) |

---

## Key Milestones Shipped
- **MBO Training CI/CD & Quality Gates:** Shipped `#1250` (`GALILEO_MODEL_TRAINING_METRICS`), `#1254`, `#1256`, `#1280`, `#1284` (`MBO_TRAINING_RELEASE_GATE_CHECKS`), `#1315` (`CIA-1454` Part 1), `#1323`, `#1342`, `#1268`, `#1269`, `#1245`, `#1403`, `#1402`, `#1414`; closed `CIA-1425`, `CIA-1426`, `CIA-1454`, `CIA-1455`, `CIA-1508`.
- **MMM on Kubeflow CI/CD (`#1128`):** Built `feature/mmm-kfp-cicd`, shipped and hardened `#1375` (`training_watch.py`), `#1371`, and `#1397` (`tools/kfp_local/**`), and prepared the two-PR `#1424` cutover plan (`DATA_SCIENCE_KF`).
- **MBO Scenario on KFP / KServe (`CIA-1506` / `CIA-1510`):** Built and iterated on `#1408` (solver pipeline + pod Snowflake auth via `MAAS_AZ_*` PEM & `mmm-snowflake-connection*` ConfigMap, no `peak`) and `#1409` (CI/CD deployment workflow).

## Project Docs
- [architecture.md](./architecture.md) — Core architectural patterns and design decisions
- [troubleshooting.md](./troubleshooting.md) — Bugs, root causes, and CI/CD & Snowflake fixes
