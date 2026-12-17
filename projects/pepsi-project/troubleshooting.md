# Pepsi-Project — Troubleshooting & Lessons Learned

## 1. Empirical Verification Over Synthetic Mocks
- **PR `#1252` Unequal Brand-Set Skew (`Pepsi-T3-02`):** Symmetrical unit mocks missed a `+0.43%` vs `+0.10%` distortion that surfaced in live Snowflake (`QDUVAUK-OC78027`) when brand sets differed across runs.
- **PR `#1265` Shared Scenario Service Race:** Bash/SPCS concurrency caused premature suspension despite passing unit tests.
- **PR `#1271` DDL Bug:** `SUM()` on `VARCHAR` columns failed only against real SQL execution.
- **PR `#1324` Column-Order Drift:** Live Snowflake scratch-table checks showed `3/4` MMM tables failed column-order alignment (`NUMBER -> VARCHAR`, Kroger dropping `10` columns).

## 2. GitHub Actions & CI/CD Pitfalls
- **`training_watch.py:317` HTTP 404 / `URLError` (`#1375`, `Pepsi-T3-06`/`07`):** Missing `urllib.error.URLError` handling caused watch crashes on deleted/missing KFP runs; fixed by mapping `404` -> `RUN_NOT_FOUND` (`"failed"`, cleaning up `mmm_kfp-watch-state`) and other HTTP/URL errors -> `STATE_UNAVAILABLE` (`"running"`), plus non-dict JSON guard.
- **Bash `--env-file` `PYTHONPATH` (`#1245`, `Pepsi-T3-07`):** Caught missing `PYTHONPATH` propagation and `InterpolationResolutionError` during independent review.
- **`arm-watch` Quoting Bug (`Pepsi-T3-04`):** Fixed in `f9b78e2aa` before `Stress Test -> mmm_kfp` (`46669898949`) passed.
- **Staging Namespace `400` (`48844293260`, `Pepsi-T3-07`):** `mmm_kfp_release.yaml` failed on staging Kubeflow namespace permissions before succeeding on re-run.

## 3. Tooling & Verification Blind Spots Fixed
- **GitHub SSR vs. React Hydration:** `gh pr view` and SSR HTML miss checks, reviewers, approvals, and merge-box state; upgraded `scripts/github_reader.py` to Playwright `live` mode and removed `ctx[:240]` comment truncation.
- **Slack Thread Replies:** Parent-only Slack sync missed critical directives (e.g., James's Dec 9 `11:00 PM IST` thread reply postponing the MMM Kubeflow cutover); sync must fetch thread replies explicitly.
- **Local Test Environment:** `uv run --frozen pytest` and `uv run --group kubeflow` fail without VPN/JFrog (`peak==0.1.19`) and `kfp.kubernetes`; use `.venv/bin/python -m pytest` for local unit tests.
