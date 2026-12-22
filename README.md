# CryptoChaosLab — Cloud-Native HA & Chaos Engineering Lab (v9.0.0 Forensic Audit & Hardening)

Double-entry crypto custody ledger on a multi-node `kind` Kubernetes cluster: FastAPI API + worker with Transactional Outbox, PostgreSQL (`StatefulSet` PVC) fronted by PgBouncer, KEDA-scaled worker on Redis (`settlement_queue`), on-chain EVM settlement/reorg via Foundry Anvil (`LedgerVault.sol`), offensive SecOps (OWASP ZAP, blackhat QA, Kyverno/OPA policy-as-code, Cosign), automated GameDay resilience scorecard, and ArgoCD GitOps with Sealed Secrets — all gated by `make test-all`, `make test-fuzz`, `ruff check .`, `helm lint`, and `make gameday`.

## Architecture

```mermaid
flowchart TB
  UI[Client / UI<br/>http://localhost:8088/ui/mission-control] --> API[crypto-ledger-api<br/>Argo Rollouts canary<br/>FastAPI :8088]
  API --> PG[PostgreSQL StatefulSet PVC<br/>+ PgBouncer ]
  API --> OUTBOX[outbox_events]
  OUTBOX --> RELAY[Outbox relay<br/>SELECT FOR UPDATE SKIP LOCKED]
  RELAY --> REDIS[Redis Sentinel<br/>settlement_queue]
  REDIS --> WORKER[crypto-ledger-worker<br/>KEDA ScaledObject 1..6]
  WORKER --> ANVIL[Foundry Anvil<br/>LedgerVault.sol<br/>:8545]
  WORKER --> AZ[Azurite audit-snapshots<br/>:10000]
  API --> OTLP[Grafana Tempo OTLP<br/>:4318]
  WORKER --> OTLP
  PROM[Prometheus :9090] -.scrape.- API
  GRAF[Grafana :3000] -.datasource.- PROM
  GRAF -.datasource.- OTLP
  ARGO[ArgoCD :8090] -.GitOps sync.- ALL[cryptochaoslab namespace]
  ARGO -.applies.- POLICY[Kyverno / OPA policies]
  SEAL[Sealed Secrets] -.encrypt.- ARGO
```

## Quickstart & Commands

| Command | What it proves |
|---|---|
| `make up` | OpenTofu: kind multi-node cluster (`kind-cryptochaoslab`) + namespace (alias for `k8s-up`) |
| `make test-all` | Full pytest suite (unit/functional/bdd/ui) + Allure sync |
| `make test-fuzz` | Schemathesis stateful fuzzing (zero 5xx / SUM(amount)==0) |
| `make gameday` | Automated GameDay → Resilience Scorecard |
| `python3 scripts/check_policies.py` | Kyverno/OPA policy fixtures + Gatekeeper validation |

## Resilience Scorecard (live (`gameday-live.yml`, with `chaos_pod_kill`/`canary_probe` validated in dedicated workflows), from `chaos/out/gameday_scorecard.json`)

| Metric | Result |
|---|---|
| SUM(amount) == 0 | ✅ true |
| onchain_drift == 0 | ✅ true |
| Policy checks | ✅ pass |
| RTO observed | ⚠️ live (`gameday-live.yml`, with `chaos_pod_kill`/`canary_probe` validated in dedicated workflows) (null) |
| RPO observed | ⚠️ live (`gameday-live.yml`, with `chaos_pod_kill`/`canary_probe` validated in dedicated workflows) (null) |
| Error rate | 0.0 |
| All passed | ✅ true |

## Key engineering highlights (v1 → v8.0)

- **v1–v3:** Docker Compose → kind/OpenTofu → ArgoCD GitOps + Sealed Secrets + Headlamp + Supply Chain CI (GHCR, SBOM, Cosign, Trivy).
- **v3.1:** Legacy layer pruned; live GitOps drill (self-heal, prune, sync waves).
- **v4.0:** Transactional Outbox + OTel/Tempo + Schemathesis fuzzing + outbox chaos.
- **v5.0:** Argo Rollouts canary/bluegreen + multi-tenancy + Redis Lua rate limiting.
- **v6.0:** On-chain settlement (Foundry Anvil, `LedgerVault.sol`) + reorg drill (`evm_snapshot`/`evm_revert`).
- **v7.0:** Offensive SecOps blackhat QA (JWT confusion, replay, IDOR/BOLA, fuzz), Kyverno/OPA policy-as-code, OWASP ZAP, automated GameDay orchestrator.
- **v7.3:** Final packaging — polished README, architecture guide, CI gating, `make up` alias.
- **v9.0:** Forensic audit remediation — NetworkPolicy default-deny hardening, CI/CD hygiene (pinned actions, concurrency/paths), App hardening (CORS, JWT iss/aud, explicit logging), securityContext + probes, Prometheus alerts + Tempo panel, pyproject ruff config, dead-weight cleanup.
- **v8.0:** Zero-mock live proof — NetworkPolicy default-deny, real Kyverno admission test, Argo Rollouts canary/rollback drill, parameterized infra drills (evm-reorg / sealed-secrets / chaos), and live GameDay workflow (no `--live (`gameday-live.yml`, with `chaos_pod_kill`/`canary_probe` validated in dedicated workflows)`). See `V8_AUDIT_REPORT.md`.

## GitHub Actions workflows (all 6 real workflows)

`.github/workflows/`: `ci.yml`, `gameday-live.yml`, `gameday.yml`, `infra-drills.yml`, `kyverno-admission.yml`, `rollout-drill.yml`.

- 🔗 `V8_AUDIT_REPORT.md` — v8.0.0 run IDs and green conclusions
- 🔗 `TEST_EXECUTION_REPORT.md` — full test execution evidence

## v8.0.0 live proof

All v8 workflows were triggered via `workflow_dispatch` and watched to green on `feat/v8-zero-mock`: Kyverno Admission, Rollout Drill, Infra Drills (evm-reorg / sealed-secrets / chaos), and GameDay Live. See `V8_AUDIT_REPORT.md` for run IDs and conclusions. Earlier attempts were failures/cancels; only the final green runs are listed there.

## Endpoints

| Service | URL / Port |
|---|---|
| UI / API | http://localhost:8088 |
| Anvil EVM | http://crypto-ledger-evm:8545 |
| Grafana | http://localhost:3000 |
| Tempo OTLP | http://localhost:4318 |
| Allure UI | http://localhost:5252 |
| ArgoCD | http://localhost:8090 |
| Azurite | http://localhost:10000/devstoreaccount1 |

## Repo layout

```
infra/      OpenTofu kind cluster + namespace
charts/     crypto-ledger Helm chart (values.yaml, templates)
app/        FastAPI ledger (main.py, ledger.py, relay.py, worker.py, onchain.py, tracing.py, ratelimit.py, ui.py)
contracts/  LedgerVault.sol
chaos/      k6, chaos suites, evm_reorg_drill.py, zap_scan.sh, out/
gitops/     ArgoCD apps, Kyverno/OPA policies
scripts/    gameday.py, check_policies.py, ci pipeline helpers
tests/      unit/, functional/, bdd/ (Gherkin + POM), fuzz/, secops/, ui/
.github/    ci.yml, gameday.yml, gameday-live.yml, infra-drills.yml, kyverno-admission.yml, rollout-drill.yml
```
