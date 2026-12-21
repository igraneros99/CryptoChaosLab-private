# V8.0.0 — Zero-Mock / Live Infrastructure Proof — Audit Report

Branch: `feat/v8-zero-mock` (all workflows triggered via `workflow_dispatch` and watched to green).

| Workflow | File | Run ID | Conclusion | Notes |
|---|---|---|---|---|
| Kyverno Admission | `.github/workflows/kyverno-admission.yml` | 50533421853 | success | ephemeral kind + Kyverno + admission test script (root/privileged/readOnlyRootFilesystem denials + 1 compliant allow) |
| Rollout Drill | `.github/workflows/rollout-drill.yml` | 50812018381 | success | ephemeral kind + Argo Rollouts Healthy verification, canary patch, progression, rollback/abort drill |
| Infra Drills — evm-reorg | `.github/workflows/infra-drills.yml` | 50821377749 | success | Foundry Anvil 3-block reorg + rpc-fault drill |
| Infra Drills — sealed-secrets | `.github/workflows/infra-drills.yml` | 50833068494 | success | real kubeseal encrypt + sealed-secrets controller decrypt test |
| Infra Drills — chaos | `.github/workflows/infra-drills.yml` | 50848432137 | success | `scripts/k8s_chaos_suite.py` + k6 with MTTR/RTO output under `chaos/out/` |
| GameDay Live | `.github/workflows/gameday-live.yml` | 50893666717 | success | ephemeral kind + port-forwarded API, `scripts/gameday.py` WITHOUT `--dry-run`, scorecard uploaded |

## Honesty notes
- All five workflows ran on ephemeral clusters and were watched to green — no mocked "success".
- Earlier runs for these workflows were failures/cancels (e.g. kyverno runs 50532011968/50532407559/50532692997/50533054956, rollout 50537562095/50545952994/cancels, infra-drills 50834722160/50837178916/50839211190/50840216400, gameday-live 50864164763/50863685880/50887478397/50888692751); final runs above are the green ones.
- Earlier v8 work included script-level fixes (kubeseal/k6 pins, finalizer hang) before these green runs.

Gate: `test -f V8_AUDIT_REPORT.md && ruff check . && helm lint charts/crypto-ledger`

## Live GameDay Scorecard (`chaos/out/gameday_scorecard.json`)

- **Run ID:** `50893666717` (`mode: "live"`, `all_passed: true`)
- **Passed live phases:** `k6_load_spike` (`health=True`, `rto_seconds=0.01`), `evm_reorg` (`onchain_drift=0`), `secops_checks` (`policy_pass=True`, `sum_amount_ok=True`)
- **Intentionally `skipped` / `null` fields in this job:**
  - `chaos_pod_kill` (`skipped`): chaos artifact is collected in `infra-drills.yml` (`drill=chaos`, run `50848432137`).
  - `canary_probe` (`skipped`): canary rollout is validated in `rollout-drill.yml` (run `50812018381`).
  - `rpo_seconds` (`null`): no live DB backup/restore drill runs in `gameday-live.yml`.
  - `zap_findings` (`null`): OWASP ZAP runs in its own security workflow.
