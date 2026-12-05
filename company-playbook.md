# Company playbook: running all my apps as one company

*2026-12-05 · a review of every project in `~/Work`, `~/local-delivery-lab` and the GitHub account, and how to run them together*

This page answers one question: **if all these projects were the tools of one small software company, who would use
which one, in what order, and what is still missing?**

Read it as a map. Each app's own README is still the reference for that app. This page is the glue between them, the
way [platform-docs](https://github.com/Himanshu-Koshti-lab/platform-docs) is the glue for onboarding one service.

> **Honest scope.** Everything runs on one laptop: a kind cluster plus a few Docker Compose stacks. The ServiceNow is
> a mock, sign-in in several apps is a development sign-in, and the secrets are lab values. That's fine for learning
> and demos. [Section 12](#12-gaps-what-a-real-company-would-still-need) lists what would have to change before real
> people and real data could depend on it.

---

## Contents

1. [The one idea](#1-the-one-idea)
2. [Inventory: every project](#2-inventory-every-project)
3. [The company: teams, people and their tools](#3-the-company-teams-people-and-their-tools)
4. [Architecture](#4-architecture)
5. [Where everything runs: the port map](#5-where-everything-runs-the-port-map)
6. [Boot the company](#6-boot-the-company)
7. [The life of a change: shipping `orders-service`](#7-the-life-of-a-change-shipping-orders-service)
8. [Environments: dev, qa, prod](#8-environments-dev-qa-prod)
9. [Runbooks: rollback and incidents](#9-runbooks-rollback-and-incidents)
10. [Operating rhythm](#10-operating-rhythm)
11. [Data, backups and access](#11-data-backups-and-access)
12. [Gaps: what a real company would still need](#12-gaps-what-a-real-company-would-still-need)
13. [Loose ends found in this review](#13-loose-ends-found-in-this-review)
14. [Check yourself](#14-check-yourself)

---

## 1. The one idea

A software company needs the same handful of things over and over, whatever it sells:

| Need | Question it answers | My app |
|---|---|---|
| **Plan** | What are we working on? | TaskManager |
| **Code** | Where does the source live? | GitHub (+ gitea-local as an internal mirror) |
| **Build** | How does source become something we can run? | ultron (Jenkins → Nexus) |
| **Check** | Is what we built safe to ship? | docker-image-cert-scanner, each repo's tests |
| **Configure** | Where do passwords and keys come from? | vault-manager |
| **Run** | Where does it run, and who keeps it running? | Kubernetes (`learn` cluster) + each repo's `deploy/` |
| **See** | Is it healthy? What is it doing? | Red Skull, monitoring-infrastructure, PGaas |
| **Release** | Who approved this, and how do we undo it? | RPaaS (+ its ServiceNow mock) |
| **Teach** | How does a new team join? | platform-docs, this repo |

Almost every box already has an app. That's the surprise of this review: **the company already exists, it's just
never been switched on all at once.** The rest of this page shows how.

```mermaid
flowchart LR
    P["Plan<br/>TaskManager"] --> C["Code<br/>GitHub · gitea-local"]
    C --> B["Build<br/>ultron: Jenkins → Nexus"]
    B --> K["Check<br/>tests · cert scanner"]
    K --> R["Run<br/>kind cluster · deploy/"]
    V["Configure<br/>vault-manager"] --> R
    R --> S["See<br/>Red Skull · Grafana · PGaas"]
    S --> L["Release<br/>RPaaS → ServiceNow RFC"]
    L -->|"next version"| P
```

---

## 2. Inventory: every project

### 2.1 The platform (the company's shared tools)

| Project | Version | What it is | Stack | Where it runs today | Repo |
|---|---|---|---|---|---|
| **RPaaS** | 1.6.0 | A release page per version, DEV/QA evidence, ServiceNow RFC with two approvers | Express + React (TS), Postgres 17 | kind ns `rpaas` (+ a stray Docker container on :4000, see [§13](#13-loose-ends-found-in-this-review)) | public |
| **PGaas** | 0.8.0 | Read-only console for many Postgres servers; optional managed-database provisioning | Spring Boot 4.2 / Java 25 + React 19 | kind ns `pgaas`, 2 replicas | public |
| **vault-manager** | 1.5.0 | Secrets per app × environment, write-only UI, consumer API with client id + secret | Spring Boot 3.5 / Java 21 + React 19, Flyway | kind ns `vault-manager`, 2 replicas | private |
| **Red Skull** | 1.0.1 | Kubernetes console: namespaces, apps, pods, live logs, env, events; ADMIN/VIEWER | Spring Boot 4.2 + React (TS) | kind ns `red-skull` | private |
| **TaskManager** | 1.1.0 | Task list: create, filter, search, done/pending | Spring Boot 4.2 + React 19, H2 file | kind ns `taskmanager`, 1 replica | private |
| **monitoring-infrastructure** | 1.2.0 | Prometheus, Grafana, Loki, Alloy, Node Exporter | Docker Compose | not running | public |
| **ultron** (local-delivery-lab) | — | Build a Spring Boot service, publish JAR + image to Nexus, verify both; terminal or Jenkins | Bash, Jenkins, Nexus | Docker, in `~/local-delivery-lab` (Jenkins :8080, Nexus :8081/:5000) | private |
| **platform-docs** | — | How to plug a Spring Boot or Node app into vault, PGaas, RPaaS and monitoring | Markdown + sample code | docs | public |
| **docker-image-cert-scanner** | — | GitHub Actions workflow: find X.509 certs in an image whose subject/issuer matches a name | GitHub Actions | GitHub | public |
| **gitea-local** | — | Self-hosted Git server with Postgres | Docker Compose | not running (volumes exist) | local only |
| **k8s-learning** | — | This repo: lessons, case studies, the lab | Markdown | — | private |

### 2.2 Business and data tools (the "back office")

| Project | What it is | Who in the company would use it |
|---|---|---|
| **c-d-series-tracker** | Excel workbook (built by `build_tracker.py`) that tracks C-Series and D-Series records month by month: pending, completed, paid, dashboard | Finance / operations |
| **excel-editor** | A single-page `excel-editor.html` for editing spreadsheets in the browser | Anyone who gets an `.xlsx` |
| **data-ui** | React + Express: weather for four cities, and an `.xlsx` upload dashboard (upload is mock for now) | Operations: the upload dashboard is a start on "send us your monthly file" |
| **parallel-batch-monitor** | Spring Boot batch job: splits records into sub-batches, runs them on a thread pool, resumes failed runs, live monitor UI | Data team: nightly jobs |

### 2.3 Personal tools and older work

| Project | Note |
|---|---|
| **c-sysinfo-fetch** | neofetch-style system info in C. A developer-laptop nicety, not part of the company |
| **AnyPS5Awesome**, **DoomLauncher**, **ReactLearning**, **AngularKanBan** / **KanBanApplication**, **HealthCheck**, **AutomateGitHub**, **remote-job-sites** | Older or side projects on GitHub, not cloned locally |
| **BankManagement**, **bankmanagementui**, **UserApplication**, **AccountApplication**, **API-Gateway**, **ApplicationRegister**, **CSVProcessor**, **my-app** | 2025 microservice practice (private). A good source of a realistic "product" to onboard later: a bank with users, accounts and a gateway is exactly the kind of system this platform is for |
| **tries/** | empty folder |
| **data-ui-backup-2026-11-29.git** | bare backup of data-ui's history; safe to delete once you're sure the rewrite on GitHub is what you want |

### 2.4 What's already consistent (and worth keeping)

Reading all the repos side by side, these patterns repeat. They're the company's engineering standards, even
though nobody wrote them down as such:

- **One image per app** that serves UI + API on one port, non-root UID, readiness/liveness split so a database outage
  doesn't restart pods (RPaaS, PGaas, vault-manager, TaskManager, Red Skull).
- **Same `deploy/` layout and Makefile** in each repo: `00-namespace`, `10-postgres`, `20-app`; `make deploy | status | port-forward | undeploy`.
- **Secrets never in git**: `make secrets` creates them once with random values.
- **Migrations at start-up under a lock** (RPaaS migrations, vault-manager Flyway + seeding lock), so replicas can start together.
- **Branch → PR → release PR** with a version bump and a CHANGELOG (RPaaS #19, PGaas #10, vault-manager #12, TaskManager #6).
- **Read-only by default** where it can be: PGaas never writes; Red Skull 1.0 never writes; vault UI never reads a value.
- **One name everywhere** (platform-docs convention): `orders-service` is the Spring app name, the container, the
  Prometheus job, the log folder, the PGaas server id, the vault application and the RPaaS application id.

---

## 3. The company: teams, people and their tools

A small company, five teams. The people are the sample users RPaaS and its ServiceNow mock already know, so every
step below can actually be clicked through.

| Person | Role | Team |
|---|---|---|
| **Abel Tuter** (`abel.tuter@example.com`) | Developer, release owner for `orders-service` | Product engineering |
| **Beth Anglin** (`beth.anglin@example.com`) | Engineering manager, approver #1 | Product engineering |
| **David Loo** (`david.loo@example.com`) | Platform/SRE lead, approver #2 | Platform |
| **System Administrator** (`admin@example.com`) | Owns the tools themselves | Platform |
| **You** | Founder: everything above, until the company hires | — |

```mermaid
flowchart TB
    subgraph prod["Product engineering · builds what customers use"]
        pe1["TaskManager · plan work"]
        pe2["GitHub · code + PRs"]
        pe3["ultron · build + publish"]
        pe4["RPaaS · release pages, evidence"]
    end
    subgraph plat["Platform · runs the shared tools"]
        pl1["kind cluster + deploy/"]
        pl2["vault-manager · secrets"]
        pl3["Red Skull · cluster console"]
        pl4["monitoring · metrics + logs"]
        pl5["PGaas · databases"]
        pl6["platform-docs · onboarding"]
    end
    subgraph chg["Change board (CAB) · approves prod changes"]
        cab["RPaaS approvals → ServiceNow RFC"]
    end
    subgraph sec["Security"]
        s1["vault audit log"]
        s2["cert scanner"]
        s3["Red Skull roles"]
    end
    subgraph ops["Back office · finance and data"]
        o1["c-d-series-tracker · excel-editor"]
        o2["data-ui upload dashboard"]
        o3["parallel-batch-monitor · batch jobs"]
    end
    prod -->|"asks for secrets, a DB, a namespace"| plat
    prod -->|"raises RFC"| chg
    sec -.->|"reviews"| plat
```

### Who uses which app, and with what right

| App | Product engineering | Platform | CAB (approvers) | Security | Back office |
|---|---|---|---|---|---|
| TaskManager | ✏️ daily | ✏️ | 👁 | 👁 | ✏️ |
| ultron / Jenkins | ▶️ run builds | ✏️ owns the pipeline | — | 👁 | — |
| Nexus | 👁 pull | ✏️ admin | — | 👁 | — |
| vault-manager | ✏️ only via a ticket to Platform today (one admin user) | ✏️ admin | — | 👁 audit log | — |
| Red Skull | 👁 VIEWER: logs, env (masked) | ADMIN: reveal secrets, runtime env | — | 👁 | — |
| PGaas | 👁 own DB | ✏️ adds servers, provisions DBs | — | 👁 | — |
| Grafana | 👁 dashboards | ✏️ | 👁 | 👁 | — |
| RPaaS | ✏️ register app, create release, upload evidence, raise RFC | ✏️ | ✅ approve / reject | 👁 audit log | — |
| platform-docs | 👁 read | ✏️ write | — | — | — |

✏️ write · 👁 read · ▶️ run · ✅ approve

---

## 4. Architecture

How the pieces talk to each other when everything is on, in "company mode" ([§5](#5-where-everything-runs-the-port-map)).

```mermaid
flowchart TB
    dev(["Abel: laptop + browser"])

    subgraph gh["GitHub (cloud)"]
        repo["repos + PRs"]
        actions["Actions: cert-scan.yml"]
    end

    subgraph docker["Docker on the laptop"]
        subgraph ultron["~/local-delivery-lab (ultron)"]
            jenkins["Jenkins :8080"]
            nexus["Nexus :8081<br/>Maven repos"]
            registry["Nexus registry :5000"]
        end
        subgraph mon["monitoring-infrastructure"]
            prom["Prometheus :9090"]
            loki["Loki :3100"]
            alloy["Alloy :12345"]
            graf["Grafana :3000"]
        end
    end

    subgraph kind["kind cluster 'learn' (3 nodes)"]
        subgraph ns_r["ns rpaas"]
            rp["RPaaS"] --> rpg[("postgres")]
            rp <--> sn["ServiceNow mock"]
        end
        subgraph ns_v["ns vault-manager"]
            vm["vault-manager ×2"] --> vpg[("postgres")]
        end
        subgraph ns_p["ns pgaas"]
            pg["PGaas ×2"] --> ppg[("postgres")]
        end
        subgraph ns_t["ns taskmanager"]
            tm["TaskManager"] --- th[("H2 PVC")]
        end
        subgraph ns_rs["ns red-skull"]
            rs["Red Skull"]
        end
        subgraph ns_o["ns orders-dev / orders-prod (new)"]
            os["orders-service"] --> opg[("postgres")]
        end
    end

    dev -->|"git push"| repo
    repo -->|"source"| jenkins
    jenkins -->|"JAR + image"| nexus & registry
    registry -.->|"docker pull + kind load<br/>(today: manual bridge)"| kind
    os -->|"secrets at start-up"| vm
    pg -.->|"read-only"| opg
    rs -.->|"K8s API: pods, logs, env"| kind
    prom -.->|"scrape (gap: not wired to the cluster yet)"| os
    dev -->|"release + evidence"| rp
```

Dashed lines are either read-only or not wired yet. [Section 12](#12-gaps-what-a-real-company-would-still-need) is
the list of what it takes to make every dashed line solid.

---

## 5. Where everything runs: the port map

### 5.1 The problem: today's ports clash

Each project picked its own default ports, so not everything can run on its own defaults at once. These are the clashes:

| Port | Wanted by |
|---|---|
| **8080** | Jenkins (ultron) · RPaaS's ServiceNow mock (Docker mode; moved to 8088 locally, see below) · vault-manager backend · TaskManager · parallel-batch-monitor · data-ui |
| **8081** | Nexus (ultron) · platform-docs' recommended Spring Boot app port |
| **3000** | Grafana · gitea-local |
| **4000** | RPaaS in dev mode · RPaaS's Docker `app` profile |
| **5432** | RPaaS Docker Postgres · parallel-batch-monitor's suggested Postgres |

### 5.2 The fix: "company mode"

Put each kind of thing in one place, and every clash goes away:

- **Business apps run in Kubernetes.** Inside the cluster, every app has its own namespace and Service, so they can
  all use 8080 internally. You reach them on the laptop through `port-forward` on the **81xx** range.
- **Build and observe tools run in Docker Compose** on their own ports: ultron and monitoring-infrastructure.
- **Your new services** (the "product") follow platform-docs, but avoid 8081 because Nexus has it.

| Port | What | Runs in | How to start |
|---|---|---|---|
| 3000 | Grafana | Docker | `~/Work/monitoring-infrastructure/monitoring.sh start` |
| 3030 | Gitea (moved from 3000) | Docker | `GITEA_HTTP_PORT=3030` in `~/Work/gitea-local/.env` |
| 3100 · 9090 · 9100 · 12345 | Loki · Prometheus · Node Exporter · Alloy | Docker | with Grafana |
| 2222 | Gitea SSH | Docker | with Gitea |
| 5000 | Nexus Docker registry | Docker | `cd ~/local-delivery-lab && make up` |
| 8080 | Jenkins | Docker | with Nexus |
| 8081 | Nexus UI + Maven | Docker | with Jenkins |
| 8091 | Red Skull | kind | `kubectl -n red-skull port-forward svc/red-skull 8091:80` |
| 8101 | RPaaS | kind | `cd ~/Work/RPaaS && make port-forward` |
| 8102 | PGaas | kind | `cd ~/Work/PGaas && make port-forward` |
| 8103 | vault-manager | kind | `cd ~/Work/vault-manager && make port-forward` |
| 8104 | TaskManager | kind | `cd ~/Work/TaskManager && make port-forward` |
| 8105+ | new services (`orders-service` = 8105) | kind | its own `make port-forward` |
| 30080 | NodePort mapped by `manifests/00-setup/kind-cluster.yaml` | kind | spare: the first candidate for an Ingress controller |

**Not in company mode:** RPaaS `npm run dev` (4000/5173), vault `scripts/vault.sh` (8080/5173),
TaskManager `run-dev.sh` (8080/5173), PGaas `mvnw spring-boot:run` (8090). Those are each app's **developer
mode**: use one at a time while working on that app, then `make deploy` it back into the cluster.

---

## 6. Boot the company

### 6.1 Once: day-zero setup

Follow the [fresh Linux setup guide](docs/fresh-linux-setup.md) to install Docker, kubectl, and kind.
If you already created the lab cluster, continue with the application setup below.

```bash
# 1. The cluster (skip if `kubectl get nodes` shows 3 Ready nodes)
kind create cluster --config ~/Work/k8s-learning/manifests/00-setup/kind-cluster.yaml

# 2. Red Skull needs its login Secret before its first deploy
kubectl create namespace red-skull
kubectl -n red-skull create secret generic red-skull-auth \
  --from-literal=admin-password="$(openssl rand -base64 18)" \
  --from-literal=viewer-password="$(openssl rand -base64 18)"

# 3. Every business app: build → kind load → secrets → apply → wait
for app in vault-manager PGaas RPaaS TaskManager red-skull; do
  (cd ~/Work/$app && make deploy) || { echo "✗ $app"; break; }
done

# 4. Build and observe tools
~/Work/monitoring-infrastructure/monitoring.sh start
(cd ~/local-delivery-lab && make demo)      # first time: starts Jenkins + Nexus, bootstraps, runs one delivery

# 5. Optional internal Git: move it off Grafana's port first
cd ~/Work/gitea-local && cp -n .env.example .env && sed -i 's/^GITEA_HTTP_PORT=.*/GITEA_HTTP_PORT=3030/' .env && docker compose up -d
```

Write down, in a password manager (not in a repo):

| What | How to read it |
|---|---|
| vault admin password | `cd ~/Work/vault-manager && make admin-password` |
| vault master key (**losing it loses every secret**) | `kubectl -n vault-manager get secret vault-manager-secrets -o jsonpath='{.data.VAULT_MASTER_KEY}' \| base64 -d` |
| Red Skull admin/viewer passwords | the values you set in step 2 |
| Nexus admin password | `~/local-delivery-lab/.local/nexus-admin.password` |
| Jenkins admin | created by you in the setup wizard |
| Grafana | `admin` / `admin` until you set `GRAFANA_ADMIN_PASSWORD` |

### 6.2 Every morning: open for business

After a reboot, Docker restarts the kind nodes and the cluster comes back by itself (pods may restart once). Only
the port-forwards need starting again. One script does it all; save it as `~/bin/company-up` if you like:

```bash
#!/usr/bin/env bash
# Open every app of the company on localhost. Ctrl+C closes the tunnels.
set -u
kubectl config use-context kind-learn >/dev/null
kubectl wait --for=condition=Ready nodes --all --timeout=120s

~/Work/monitoring-infrastructure/monitoring.sh start
(cd ~/local-delivery-lab && make up)

forward() {   # namespace service local:remote
  kubectl -n "$1" port-forward "svc/$2" "$3" >/dev/null 2>&1 &
}
forward red-skull     red-skull     8091:80
forward rpaas         rpaas         8101:4000
forward pgaas         pgaas         8102:8090
forward vault-manager vault-manager 8103:8080
forward taskmanager   taskmanager   8104:8080

sleep 3
cat <<'EOF'
  Red Skull      http://localhost:8091   cluster console
  RPaaS          http://localhost:8101   releases + RFCs
  PGaas          http://localhost:8102   databases
  vault-manager  http://localhost:8103   secrets
  TaskManager    http://localhost:8104   work
  Grafana        http://localhost:3000   metrics + logs
  Jenkins        http://127.0.0.1:8080   builds
  Nexus          http://127.0.0.1:8081   artifacts
EOF
trap 'kill $(jobs -p) 2>/dev/null' EXIT
wait
```

### 6.3 Health check: is the company up?

```bash
kubectl get pods -A | grep -vE 'Running|Completed|NAME'        # empty output = every pod is fine
for u in 8101/api/health 8102/actuator/health 8103/actuator/health 8104/actuator/health; do
  printf '%-25s %s\n' "$u" "$(curl -s -o /dev/null -w '%{http_code}' http://localhost:$u)"
done
~/Work/monitoring-infrastructure/monitoring.sh status
curl -s -o /dev/null -w 'nexus %{http_code}\n' http://127.0.0.1:8081/service/rest/v1/status
```

Red Skull's landing page is the visual version of the first line: every namespace with healthy / pending / failing dots.

### 6.4 Close for the day

```bash
~/Work/monitoring-infrastructure/monitoring.sh stop
(cd ~/local-delivery-lab && make down)     # keeps the Nexus and Jenkins volumes
# kind: leave it running, or `docker stop learn-control-plane learn-worker learn-worker2` (data is kept)
```

**Never** run these unless you mean it: `make undeploy` (deletes a namespace **and its data**), `make reset`
in ultron (deletes Nexus and Jenkins), `kind delete cluster` (deletes every app's data at once).

---

## 7. The life of a change: shipping `orders-service`

The whole company in one story. Abel builds a new service, `orders-service`, and takes version **1.0.0** to prod.
Every step names the app, the person and the command.

```mermaid
sequenceDiagram
    autonumber
    actor Abel as Abel (dev)
    participant TM as TaskManager
    participant GH as GitHub
    participant V as vault-manager
    participant J as Jenkins / Nexus
    participant K as kind cluster
    participant RS as Red Skull / Grafana / PGaas
    participant RP as RPaaS
    actor CAB as Beth + David

    Abel->>TM: tasks for orders-service 1.0.0
    Abel->>GH: repo, code, PR, merge
    Abel->>V: (via Platform) app + secrets + client credential per env
    Abel->>J: Build Now → JAR + image by digest
    J-->>Abel: digest sha256:…
    Abel->>K: deploy to orders-dev
    Abel->>RS: logs, env, metrics, DB sessions look right
    Abel->>RP: release 1.0.0 + DEV evidence
    Abel->>K: deploy to orders-qa, run tests
    Abel->>RP: QA evidence, raise RFC (2 approvers)
    CAB->>RP: approve on the release page
    RP-->>Abel: RFC Scheduled
    Abel->>K: deploy to orders-prod in the window (10:00–14:00)
    Abel->>RP: Implement → Close RFC (Successful)
    Abel->>TM: mark tasks done
```

### Step 0 — Plan (TaskManager, http://localhost:8104)

Create one task per piece of work. TaskManager has no projects or assignees yet, so use a prefix convention:

```
[orders-service] Create repo and skeleton
[orders-service] Secrets + credentials in vault (dev/qa/prod)
[orders-service] deploy/ manifests + Makefile
[orders-service] Release 1.0.0
```

Search `orders-service` to see the whole project; the **Pending** filter is the to-do list.

### Step 1 — Code (GitHub)

Follow **platform-docs → [onboarding/springboot.md](https://github.com/Himanshu-Koshti-lab/platform-docs/blob/main/docs/onboarding/springboot.md)**
(or `node.md`) and copy its **[checklist](https://github.com/Himanshu-Koshti-lab/platform-docs/blob/main/docs/onboarding/checklist.md)**
into the first PR. Two differences in company mode:

- App port inside the container: anything (8080 is fine, the cluster isolates it). Port-forward port: **8105**.
- Add a `deploy/` folder and Makefile copied from TaskManager or vault-manager, with `NS ?= orders-dev` and
  `LOCAL_PORT ?= 8105`. Same conventions as [case study 01](case-studies/01-my-four-apps-on-kind.md), including
  `enableServiceLinks: false` and `pg_isready -U <user>` in the init container.

Work on a branch, open a PR, merge. Optionally mirror the repo into Gitea (**+ → New Migration**, tick *mirror*)
so the company has a copy that doesn't depend on GitHub.

### Step 2 — Secrets (vault-manager, http://localhost:8103)

Platform (admin) does this, because the vault has one admin account:

1. **Applications → New**: `orders-service`.
2. In each of **DEV / QA / PROD**, add only real secrets: `DB_PASSWORD`, API keys, signing keys. Plain config
   (URLs, ports) goes in a ConfigMap.
3. **Generate credential** in each environment. Copy the client secret **now**; it can't be shown again.
4. Put the three values in the namespace as a Secret, never in git:

```bash
kubectl create namespace orders-dev
kubectl -n orders-dev create secret generic orders-service-vault \
  --from-literal=VAULT_URL=http://vault-manager.vault-manager.svc.cluster.local:8080 \
  --from-literal=VAULT_CLIENT_ID=orders-service-dev \
  --from-literal=VAULT_CLIENT_SECRET='<paste once>'
```

Note the **cross-namespace DNS name**: inside the cluster, `orders-service` reaches the vault at
`vault-manager.vault-manager.svc.cluster.local:8080`, not at `localhost:8103`. The app loads its secrets with
platform-docs' `VaultEnvironmentPostProcessor` (Spring) or `vault.js` (Node). The vault's **Audit log** shows a
`SECRETS_READ` line for `orders-service-dev` when it works.

### Step 3 — Database (Postgres StatefulSet + PGaas)

`orders-service` gets its own `postgres` StatefulSet in its own namespace, exactly like RPaaS (`deploy/10-postgres.yaml`).
Its password: generate it once with `make secrets` **and** store the same value in the vault as `DB_PASSWORD`.

Then let PGaas watch it. Today PGaas in the cluster only watches its own demo Postgres, so this is a one-time
platform job (see [§12](#12-gaps-what-a-real-company-would-still-need), item 4):

1. Create the read-only role from `platform-docs/code/pgaas/db-readonly-role.sql` in the orders database.
2. Add a server to a `pgaas-servers.yml` stored as a Secret in `pgaas`, and mount it at `/config/pgaas-servers.yml`:

```yaml
pgaas:
  servers:
    - id: orders-service
      url: jdbc:postgresql://postgres.orders-dev.svc.cluster.local:5432/orders
      username: pgaas_reader
      password: <from the Secret>
```

3. `kubectl -n pgaas rollout restart deploy/pgaas`. The server shows **up** at http://localhost:8102.

The same three steps add RPaaS's and vault-manager's databases, so one console shows every database in the company.

### Step 4 — Build (ultron: Jenkins + Nexus)

ultron's pipeline is the company's CI: test → deploy the JAR to Nexus → build and push an image containing that
exact JAR → pull both back by digest and compare byte for byte → wait for the health check.

Today it builds `apps/sample-service`. To build `orders-service`, add it under `apps/` (or point a second Jenkins job
at it) and run **Build Now** at http://127.0.0.1:8080. The last line gives the image **digest**. A digest, not a tag,
is what gets released: a tag can move, a digest can't.

For a release build, set the version in `pom.xml` to `1.0.0` (no `-SNAPSHOT`). Release versions can be published once only.

### Step 5 — Check

- Each repo's own tests run in the pipeline.
- **Certificates**: run docker-image-cert-scanner on the image (`gh workflow run cert-scan.yml -f image_name=<image> -f cert_name=<your CA>`).
  The workflow runs on GitHub, so it can only pull images from a registry GitHub can reach (GHCR, Docker Hub), not
  `127.0.0.1:5000`. For local images, run the same steps by hand: `docker create` + `docker export`, then `openssl x509`.

### Step 6 — Deploy to dev (kind)

The bridge from Nexus to kind is manual for now (kind nodes can't reach the laptop's loopback registry; see
[§12](#12-gaps-what-a-real-company-would-still-need), item 2):

```bash
docker pull 127.0.0.1:5000/orders-service@sha256:<digest>
docker tag  127.0.0.1:5000/orders-service@sha256:<digest> orders-service:1.0.0
kind load docker-image orders-service:1.0.0 --name learn
cd ~/Work/orders-service && make deploy NS=orders-dev
make port-forward      # → http://localhost:8105
```

### Step 7 — Look at it (Red Skull, Grafana, PGaas)

| Question | Where |
|---|---|
| Are the pods Ready? Restarts? | Red Skull (http://localhost:8091) → `orders-dev` → `orders-service` |
| What did it log on start-up? Did it get its secrets? | Red Skull → pod → **Logs** (follow, search `vault`) |
| Which env vars does it really have, and where does each come from? | Red Skull → pod → **Env** (declared vs runtime; secrets masked) |
| Is the database being used? | PGaas → `orders-service` → **Info → Sessions**, **Tables** |
| CPU, memory, request rate | Grafana (once the app exposes metrics and Prometheus can reach it: [§12](#12-gaps-what-a-real-company-would-still-need), item 3) |

Take screenshots as you go. They become the evidence.

### Step 8 — Release page and DEV evidence (RPaaS, http://localhost:8101)

Sign in as **Abel**. Then:

1. **Applications → Register application**, or import `platform-docs/code/rpaas/rpaas-application.json` with the
   placeholders filled in. Environments: `dev`, `qa`, `prod`. The `prod` environment is what makes an RFC required.
2. **New release**: version `1.0.0`, rollback version (`0.0.0` for a first release, or the previous version), date,
   window (default **10:00–14:00**), notes. Put the **image digest** in the notes.
3. **DEV evidence**: the Jenkins run, Red Skull showing Ready pods, the start-up log line, PGaas sessions.

### Step 9 — QA

Deploy the **same digest** to `orders-qa` (`make deploy NS=orders-qa`), with the vault's **qa** credential in that
namespace. Run the tests. Upload **QA evidence**: test results and sign-off.

### Step 10 — Change approval (RPaaS → ServiceNow)

1. Abel: **Raise RFC**: justification, implementation plan (the exact commands from step 11), test plan, risk,
   impact, and **two approvers**: Beth Anglin and David Loo. The RFC is created in ServiceNow with the evidence attached
   and starts in **Authorize**.
2. Beth and David each sign in to RPaaS, open the release page and **Approve** with a comment. After both, the RFC is
   **Scheduled**. If either rejects, it goes back to **New**; fix, then **Request approval** again.

### Step 11 — Deploy to prod, in the window

On the release day, inside the window:

```bash
# move the RFC: Scheduled → Implement (RPaaS → RFCs → orders-service → Start implementation)
kubectl create namespace orders-prod                         # first release only
# the vault's prod credential → Secret orders-service-vault in orders-prod (as in step 2)
cd ~/Work/orders-service && make deploy NS=orders-prod
kubectl -n orders-prod rollout status deploy/orders-service
```

Smoke-check through Red Skull and the app's health endpoint, then in RPaaS **Close RFC** → *Successful*
with notes. The dashboard's next step becomes **None**. Mark the TaskManager tasks done.

### The whole release on one page

| # | Step | App | Who | Output |
|---|---|---|---|---|
| 0 | Plan | TaskManager | Abel | tasks |
| 1 | Code | GitHub | Abel | merged PR |
| 2 | Secrets | vault-manager | Platform | credentials per env |
| 3 | Database | kind + PGaas | Abel + Platform | Postgres, read-only watch |
| 4 | Build | Jenkins + Nexus | Abel | JAR + image **digest** |
| 5 | Check | tests + cert scanner | Abel | green build |
| 6 | Deploy dev | kind | Abel | `orders-dev` running |
| 7 | Observe | Red Skull + PGaas (+ Grafana) | Abel | screenshots |
| 8 | Release + DEV evidence | RPaaS | Abel | release page |
| 9 | QA + evidence | kind + RPaaS | Abel | QA evidence |
| 10 | Approve | RPaaS → ServiceNow | Beth + David | RFC Scheduled |
| 11 | Deploy prod + close | kind + RPaaS | Abel | RFC Closed, Successful |

---

## 8. Environments: dev, qa, prod

The vault, RPaaS and platform-docs all speak of three environments. In the cluster they become namespaces:

| Environment | Namespace | Vault credential | RPaaS | Who deploys |
|---|---|---|---|---|
| dev | `orders-dev` | `orders-service-dev` | DEV evidence | the developer, any time |
| qa | `orders-qa` | `orders-service-qa` | QA evidence | the developer, any time |
| prod | `orders-prod` | `orders-service-prod` | RFC required | only with a Scheduled RFC, in its window |

Rules that make this safe:

- **Same image, different credential.** The image (by digest) never changes between environments; only the vault
  credential and the ConfigMap do. That's the point of the vault's "the credential decides the environment" design.
- **Prod is a separate fence.** Namespaces don't stop traffic between them on their own. A NetworkPolicy
  (lesson 10) would make sure only `orders-prod` can reach the prod database.
- **One cluster is a lab shortcut.** A real company runs prod on a separate cluster. The namespace names stay the
  same, so moving later only changes the kube context.

The platform apps themselves (RPaaS, vault, PGaas, Red Skull, TaskManager) have **one** environment: they *are* the
company's production. They're upgraded the way they're already released: release PR, version bump, `make deploy`.

---

## 9. Runbooks: rollback and incidents

### 9.1 Roll back a release

RPaaS stores a **rollback version** on every release and puts it in the RFC's backout plan. To use it:

```bash
# fastest: undo the last rollout (the previous ReplicaSet still exists)
kubectl -n orders-prod rollout undo deploy/orders-service
kubectl -n orders-prod rollout status deploy/orders-service

# exact: redeploy the rollback version's image digest (from its RPaaS release notes)
#   (<container> is the container name in deploy/20-app.yaml; load the image into kind first if it isn't there)
kubectl -n orders-prod set image deploy/orders-service <container>=orders-service:<rollback-version>
```

Then in RPaaS, close the RFC as **Unsuccessful** (or *Successful with issues*) with notes, and create the next release
for the fix. A database migration can't be undone this way; a migration that the old version can't run with must be
released in two steps (add, then later remove).

### 9.2 Something is broken

```mermaid
flowchart TD
    A["Alert, or someone says it's broken"] --> B["Red Skull: which namespace / app is red?"]
    B --> C{"Pod state"}
    C -->|"CrashLoopBackOff"| D["Logs → previous<br/>(kubectl logs --previous)"]
    C -->|"ImagePullBackOff"| E["Image not loaded into kind:<br/>kind load docker-image …"]
    C -->|"Pending"| F["Events: no node fits?<br/>PVC not bound?"]
    C -->|"Running but not Ready"| G["Readiness probe: is a dependency down?<br/>Check its postgres pod"]
    C -->|"All green"| H["Grafana: errors / latency<br/>PGaas: sessions, locks, size"]
    D & E & F & G & H --> I{"Started with a release?"}
    I -->|"yes"| J["Roll back (9.1)"]
    I -->|"no"| K["Fix forward on a branch → normal release"]
    J & K --> L["TaskManager: follow-up task<br/>Case study in this repo if it taught something"]
```

The four failures already seen in the lab (case study 01, *Observed in the lab*) are the first page of this
runbook: DNS not ready, `pg_isready` without `-U`, service links overwriting `PGAAS_PORT`, a seeding race with two replicas.

### 9.3 A secret leaked

1. vault-manager: **revoke** the client credential, generate a new one, update the namespace Secret,
   `kubectl rollout restart`.
2. If a value leaked (e.g. `DB_PASSWORD`): change it in the database first, then **update** the secret in the vault
   (version goes up), then restart the app.
3. Read the vault **Audit log** for that client id: who read what, and when.

---

## 10. Operating rhythm

| When | What | App |
|---|---|---|
| **Every morning** | `company-up` ([§6.2](#62-every-morning-open-for-business)); health check | all |
| | Stand-up: Pending tasks | TaskManager |
| | Dashboard filter **Needs action**: releases waiting for evidence or an RFC | RPaaS |
| **Every day** | Approvers check **Approval: Pending** on the dashboard | RPaaS |
| | Glance at red dots | Red Skull |
| **Release days** (Tue/Thu, 10:00–14:00) | Only Scheduled RFCs go to prod, inside their window | RPaaS + kind |
| **Weekly** | Change board: review next week's RFCs and last week's closed ones | RPaaS → RFCs |
| | Backups ([§11](#11-data-backups-and-access)) | RPaaS, vault, PGaas, TaskManager |
| | `make prune` in ultron (keeps the 5 newest snapshot images) | Nexus |
| | Read the vault Audit log, filter `actorType=client`: any reader you don't expect? | vault-manager |
| **Monthly** | Rotate client credentials and database passwords | vault-manager |
| | Update base images and dependencies; release PR in each platform repo | GitHub + ultron |
| | Restore one backup into a scratch namespace to prove it works | kind |
| **Per new team / service** | platform-docs checklist + [§7](#7-the-life-of-a-change-shipping-orders-service) | all |

---

## 11. Data, backups and access

### 11.1 Where the company's data lives

| Data | Lives in | Lost if… |
|---|---|---|
| Applications, releases, audit log | RPaaS `postgres` PVC (ns `rpaas`) | the namespace or cluster is deleted |
| Evidence images | RPaaS PVC `rpaas-evidence` (and attached to the RFC in ServiceNow) | same |
| RFCs, approvals, users | ServiceNow mock volume (ns `rpaas`) | same; `npm run sn:reset` restores sample data only |
| Secrets (encrypted), credentials (hashed), audit | vault `postgres` PVC (ns `vault-manager`) | same |
| **Vault master key** | Secret `vault-manager-secrets` | same, **and then every secret is unreadable forever** |
| Tasks | TaskManager PVC `taskmanager-data` (H2 file) | same |
| JARs and images | Nexus volume (`~/local-delivery-lab`) | `make reset` |
| Metrics, logs, dashboards | monitoring-infrastructure Docker volumes | `docker compose down -v` |
| Git repos | GitHub (+ Gitea volumes if mirrored) | — |

kind's `local-path` volumes are folders **inside the node containers**. `kind delete cluster` deletes every PVC
above at once. That is the biggest single risk on this laptop.

### 11.2 Weekly backup

```bash
B=~/company-backups/$(date +%F); mkdir -p "$B"

# Postgres databases: dump from inside each postgres pod
kubectl -n rpaas         exec postgres-0 -- pg_dump -U rpaas -d rpaas               > "$B/rpaas.sql"
kubectl -n vault-manager exec postgres-0 -- pg_dump -U vault -d vault               > "$B/vault.sql"

# Files: RPaaS evidence and the TaskManager H2 file
# (/data/evidence only appears after the first upload, so copy all of /data)
kubectl -n rpaas cp -c rpaas "$(kubectl -n rpaas get pod -l app.kubernetes.io/name=rpaas -o name | head -1 | cut -d/ -f2)":/data "$B/rpaas-data"
kubectl -n taskmanager cp "$(kubectl -n taskmanager get pod -l app.kubernetes.io/name=taskmanager -o name | head -1 | cut -d/ -f2)":/data "$B/taskmanager-data"

# The keys that make the vault dump readable: store OUTSIDE the backup folder, e.g. a password manager
kubectl -n vault-manager get secret vault-manager-secrets -o yaml > "$B/vault-secret.yaml"   # move this file somewhere safer
```

Tested on 2026-12-05 against the running cluster: both dumps and the TaskManager copy (`tododb.mv.db`) worked. The user
names come from each repo's `deploy/10-postgres.yaml`. Keep the vault dump and its master key **apart**: together
they are every secret in plain text.

### 11.3 Sign-in to every app

| App | Sign-in | Notes |
|---|---|---|
| RPaaS | email only, no password (dev sign-in) | pick Abel, Beth, David or admin |
| vault-manager | `admin` + generated password | `make admin-password`; change it on the Account page |
| Red Skull | `admin` / `viewer` + the Secret's passwords | ADMIN can reveal secrets and exec `env` |
| PGaas | none (read-only console); provisioning needs an operator token | keep it on localhost |
| TaskManager | none | anyone who can reach it can edit |
| Grafana | `admin` / `admin` | change via `GRAFANA_ADMIN_PASSWORD` |
| Jenkins | your admin from the setup wizard | |
| Nexus | admin in `.local/nexus-admin.password`; Jenkins uses a scoped publisher account | anonymous access is off |

Six different sign-ins and two apps with none: that's the strongest argument for single sign-on ([§12](#12-gaps-what-a-real-company-would-still-need), item 6).

---

## 12. Gaps: what a real company would still need

Ordered by how much each one unblocks. The last column links each gap to the lesson that teaches what it needs,
so the company and the k8s course grow together.

| # | Gap | Why it matters | Fix | Lesson |
|---|---|---|---|---|
| 1 | **Ports clash across projects** | Can't switch everything on at once | Company mode ([§5.2](#52-the-fix-company-mode)); move Gitea to 3030; ServiceNow mock on 8088 in Docker mode | — |
| 2 | **No path from Nexus to kind** | Images reach the cluster by `kind load`, not from the registry Jenkins pushed to, so "what's running" isn't tied to "what was built" | Connect Nexus to the `kind` Docker network and add a containerd registry mirror in the kind config (kind's *local registry* recipe); then `image: …@sha256:` in manifests | 01, 09 |
| 3 | **No metrics from the apps; monitoring can't see the cluster** | Grafana shows only the laptop. None of the Spring apps exposes `/actuator/prometheus` (PGaas has `metrics` only), RPaaS has no `/metrics`; Prometheus in Docker can't reach ClusterIP Services; Alloy reads Docker container logs, not pod logs | Add `micrometer-registry-prometheus` / `prom-client` per platform-docs; then either run Prometheus + Loki **in** the cluster (kube-prometheus-stack via Helm) or expose a scrape endpoint through NodePort 30080 | 04, 09 |
| 4 | **PGaas only watches its own demo DB** | The DB console doesn't show the company's databases | `pgaas-servers.yml` as a Secret + read-only role in each app DB ([§7 step 3](#step-3--database-postgres-statefulset--pgaas)) | 03 |
| 5 | **No Ingress / TLS** | Everything is `port-forward`: one person, one laptop. RPaaS runs with `COOKIE_SECURE=false`, vault with `VAULT_REQUIRE_HTTPS=false`, browser crypto needs HTTPS off localhost | ingress-nginx on 30080 + cert-manager with a local CA; hosts like `rpaas.company.test` | 06 |
| 6 | **Six separate logins, two apps with none** | No real identity; RPaaS sign-in is email-only | Keycloak as OIDC provider; every app's roadmap already lists SSO (RPaaS, Red Skull, vault) | 10 |
| 7 | **No automatic backups**; all data in kind `local-path` | `kind delete cluster` = company gone | CronJob that runs the [§11.2](#112-weekly-backup) dumps to a hostPath or object storage | 05, 07 |
| 8 | **CI only for ultron's sample** | Platform apps are built by `make deploy` on the laptop | Jenkins job per repo (Jenkinsfile in each), or GitHub Actions; Red Skull's TODO already plans Actions → GHCR | 09 |
| 9 | **Copy-pasted Postgres YAML in 4 repos** | One fix = four PRs | A shared Helm chart (`company/postgres`, `company/spring-app`) | 09 |
| 10 | **No NetworkPolicies, broad Red Skull RBAC** | Any pod can reach any database; Red Skull can read every Secret in the cluster | Default-deny per namespace + allow app → its postgres; narrow Red Skull's ClusterRole | 10 |
| 11 | **TaskManager is a to-do list** | No projects, assignees, or link to releases | Add `project` + `assignee` + `releaseRef` (move H2 → Postgres first so it can scale) | — |
| 12 | **ServiceNow is a mock** | Approvals aren't real | A ServiceNow Personal Developer Instance (RPaaS README, *Using a real ServiceNow instance*) | — |
| 13 | **Back-office tools are files** | The tracker and uploads live on someone's disk | data-ui's upload dashboard → a real upload API that loads the C/D-series sheets into Postgres; batch processing in parallel-batch-monitor as a CronJob | 07 |

### A suggested order

```mermaid
flowchart LR
    s1["Week 1<br/>company mode ports<br/>PGaas watches all DBs<br/>backups by hand"] --> s2["Lessons 01–05<br/>(understand what's running)"]
    s2 --> s3["Ingress + TLS<br/>lesson 06"]
    s3 --> s4["Backups as CronJob<br/>batch as CronJob<br/>lesson 07"]
    s4 --> s5["Helm chart + registry path<br/>+ in-cluster monitoring<br/>lesson 09"]
    s5 --> s6["SSO + NetworkPolicies<br/>lesson 10"]
    s6 --> s7["First real service<br/>(e.g. BankManagement)<br/>through §7 end to end"]
```

---

## 13. Loose ends found in this review

Small things noticed while reading every repo. None is urgent; each is a five-minute fix.

| Where | What | Suggestion |
|---|---|---|
| ~~`rpaastest-app-1` container~~ | ✅ fixed 2026-12-05: a leftover test copy of RPaaS on :4000 whose Postgres and ServiceNow were gone, so sign-in failed. Removed it; the Docker stack was stopped as well, so RPaaS now runs only in kind (8101). Its old data stays in the volumes `rpaas_postgres-data` and `rpaas_servicenow-data` | — |
| RPaaS Docker mode | Its ServiceNow mock publishes host port 8080, which Jenkins uses | a local, git-excluded `~/Work/RPaaS/docker-compose.override.yml` publishes it on **8088** instead; the app still reaches it as `servicenow:8080` |
| platform-docs | Branch `docs/code-per-platform` has a commit (`f1be5c1 Split code into one folder per platform`) that is pushed but not on `main`, with no open PR | open a PR or delete the branch |
| platform-docs | Port map and onboarding still describe Docker mode (RPaaS on 4000, vault on 8085, app on **8081**, which Nexus now uses) | add a "company mode / Kubernetes" section pointing here |
| ultron | Lives in `~/local-delivery-lab`, not `~/Work`, and is checked out on `fix/review-issues` with no open PR | open the PR, or merge; consider moving it next to the others |
| k8s-learning | PR #1 (progress log) is still open; `feature/k8s-deploy` is merged and can be deleted | merge PR #1, then add this page to `PROGRESS.md` |
| Red Skull | `deploy/kind-cluster.yaml` has no NodePort mapping; `k8s-learning`'s has 30080. Recreating the cluster from Red Skull's file loses it | use one cluster config, this repo's |
| gitea-local | Wants port 3000, same as Grafana | `GITEA_HTTP_PORT=3030` |
| `data-ui-backup-2026-11-29.git` | Bare backup of data-ui's old history | delete once the GitHub history is confirmed |
| `tries/` | Empty | delete |

---

## 14. Check yourself

1. Abel's `orders-service` pod starts in `orders-dev` but logs `Connection refused` to `localhost:8103`. What URL
   should it use for the vault, and why is `localhost` wrong inside a pod?
2. Why does a release record an image **digest** instead of a tag like `orders-service:1.0.0`?
3. Beth approves the RFC, David rejects it. What state is the RFC in, and what does Abel do next?
4. The laptop reboots. Which parts of the company come back by themselves, and which need a command?
5. Someone runs `kind delete cluster`. Using [§11.1](#111-where-the-companys-data-lives), list what is lost and what
   survives. Which single item, if lost, makes even a perfect database backup useless?
6. Why can every app in the cluster listen on 8080, while on the laptop only one of them can?
