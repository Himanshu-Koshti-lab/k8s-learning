# Learning progress

Log of what was covered and when, so any session (me or Claude) can pick up where we left off.

## ▶ Resume here
- **Next lesson:** 01 — Pods & Deployments
- **Plan:** write first YAML → nginx Deployment with 3 replicas → delete a pod and watch self-healing →
  scale → rolling update → rollback
- **Open items:** answer the 3 "Check yourself" questions from lesson 00 (not yet answered)
- **Revisit:** [case study 01](case-studies/01-my-four-apps-on-kind.md) after lessons 01–05; its "Check yourself" is open too
- **Lab state:** kind cluster `learn` (1 control-plane + 2 workers). If it's gone:
  `kind create cluster --config manifests/00-setup/kind-cluster.yaml`

## Log

| Date | Lesson | Topic | Status | Notes |
|------|--------|-------|--------|-------|
| 2026-12-01 | 00 | [Setup & architecture](lessons/00-setup-and-architecture.md) | ✅ done | Installed kubectl v1.37.3 + kind v0.33.0; 3-node cluster; saw nodes `NotReady` → `Ready` once CNI started (first reconcile loop). Check-yourself questions pending. |
| 2026-12-05 | CS 01 | [My four apps on kind](case-studies/01-my-four-apps-on-kind.md) | ✅ done | Case study, not a lesson: RPaaS, PGaas, Vault Manager and TaskManager running in `learn`. Manifests live in each app's repo (`deploy/`). Revisit after lessons 01–05. |

## Roadmap

| # | Topic | Status |
|---|-------|--------|
| 00 | Setup & architecture | ✅ |
| 01 | Pods & Deployments (self-healing, scaling, rollout/rollback) | ⏭ next |
| 02 | Services & networking (ClusterIP, NodePort, DNS) | ⬜ |
| 03 | ConfigMaps & Secrets | ⬜ |
| 04 | Probes, resource requests & limits | ⬜ |
| 05 | Storage: PV, PVC, StatefulSet | ⬜ |
| 06 | Ingress | ⬜ |
| 07 | Jobs, CronJobs, DaemonSets | ⬜ |
| 08 | Debugging broken pods | ⬜ |
| 09 | Helm | ⬜ |
| 10 | RBAC & NetworkPolicies | ⬜ |
