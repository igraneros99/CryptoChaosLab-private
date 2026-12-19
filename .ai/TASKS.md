# v8.0.0 Tasks — Zero-Mock / Live Infrastructure Proof

- [x] **V8-T1** — Zero-Trust NetworkPolicy (`charts/crypto-ledger/templates/networkpolicy.yaml` + `networkPolicy.enabled: true` in `charts/crypto-ledger/values.yaml`: default-deny ingress/egress with explicit allow rules for API, Relay, Worker, DB/PgBouncer, Redis, Anvil, Tempo, DNS 53, and Prometheus).
  Gate: `helm lint charts/crypto-ledger && helm template crypto-ledger charts/crypto-ledger | grep -q "kind: NetworkPolicy"`
- [x] **V8-T2** — Real Kyverno admission test script (`scripts/test_kyverno_admission.sh` + bad pod fixtures for root, `privileged: true`, missing `readOnlyRootFilesystem` asserting API server denial, plus 1 compliant pod fixture asserting allow).
  Gate: `bash -n scripts/test_kyverno_admission.sh && ls scripts/test_kyverno_admission.sh`
- [x] **V8-T3** — `.github/workflows/kyverno-admission.yml` (`workflow_dispatch`: ephemeral `kind` + Kyverno Helm install + apply `gitops/policies/kyverno/*.yaml` + run `scripts/test_kyverno_admission.sh`). Push to `feat/v8-zero-mock`, trigger, and watch until green.
  Gate: `gh run list --workflow=kyverno-admission.yml --branch feat/v8-zero-mock --limit 1 --json conclusion -q '.[0].conclusion' | grep -q success`
- [ ] **V8-T4** — Argo Rollouts canary & rollback drill script (`scripts/rollout_drill.sh`: verify `Rollout` Healthy, patch canary update, observe progression, verify rollback/abort restores healthy baseline).
  Gate: `bash -n scripts/rollout_drill.sh`
- [ ] **V8-T5** — `.github/workflows/rollout-drill.yml` (`workflow_dispatch`: ephemeral `kind` + Argo Rollouts + Helm install + run `bash scripts/rollout_drill.sh`). Push to `feat/v8-zero-mock`, trigger, and watch until green.
  Gate: `gh run list --workflow=rollout-drill.yml --branch feat/v8-zero-mock --limit 1 --json conclusion -q '.[0].conclusion' | grep -q success`
- [ ] **V8-T6** — Parameterized `.github/workflows/infra-drills.yml` (`workflow_dispatch` input `drill`: `evm-reorg` | `sealed-secrets` | `chaos` running `chaos/evm_reorg_drill.py`, `kubeseal` real decrypt test, and `scripts/k8s_chaos_suite.py` + `k6` with MTTR/RTO output under `chaos/out/`). Push and verify `evm-reorg`, `sealed-secrets`, and `chaos` runs all green.
  Gate: `test -f .github/workflows/infra-drills.yml && gh run list --workflow=infra-drills.yml --branch feat/v8-zero-mock --limit 1 --json conclusion -q '.[0].conclusion' | grep -q success`
- [ ] **V8-T7** — Live GameDay workflow `.github/workflows/gameday-live.yml` (`workflow_dispatch`: ephemeral `kind` + port-forwarded API + `python3 scripts/gameday.py` WITHOUT `--dry-run`, uploading `chaos/out/gameday_scorecard.json`). Push, trigger, and watch until green.
  Gate: `gh run list --workflow=gameday-live.yml --branch feat/v8-zero-mock --limit 1 --json conclusion -q '.[0].conclusion' | grep -q success`
- [ ] **V8-T8** — Final audit summary `V8_AUDIT_REPORT.md` listing every v8 workflow name, run ID, and green conclusion, plus honest `README.md` update for v8.0.0.
  Gate: `test -f V8_AUDIT_REPORT.md && ruff check . && helm lint charts/crypto-ledger`
