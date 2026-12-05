# Case study 01 — My four apps on kind

*2026-12-05 · RPaaS, PGaas, Vault Manager and TaskManager running in the `learn` cluster*

This isn't a numbered lesson. It's a real deployment to look back at as the lessons go on. Each object used
here is mapped to the lesson that covers it properly (see [the map](#where-each-idea-is-taught)), so you can come back and
read the manifests again with fresh eyes after lessons 01–05.

## The one idea
An app on Kubernetes is **a few small objects, each with one job**. A Deployment keeps pods running. A Service
gives them a stable name. A ConfigMap and a Secret feed them settings. A PVC gives them a disk. You describe all
of them in YAML, and the controllers make it so.

## Where the files live

The manifests are not in this repo. Each app keeps its own, next to its Dockerfile, so the app and the way it
runs change together in one PR:

| App | Manifests | Open it | PR |
|---|---|---|---|
| RPaaS | `~/Work/RPaaS/deploy/` | `make port-forward` → http://localhost:8101 | RPaaS #18 |
| PGaas | `~/Work/PGaas/deploy/` | `make port-forward` → http://localhost:8102 | PGaas #9 |
| Vault Manager | `~/Work/vault-manager/deploy/` | `make port-forward` → http://localhost:8103 (`make admin-password`) | vault-manager #11 |
| TaskManager | `~/Work/TaskManager/deploy/` | `make port-forward` → http://localhost:8104 | TaskManager #5 |

Every repo has the same `Makefile` targets: `make deploy`, `make status`, `make port-forward` and `make undeploy`.
`make deploy` does four things in order:

```mermaid
flowchart LR
    A["docker build<br/>(image on your laptop)"] --> B["kind load docker-image<br/>(copy into every node)"]
    B --> C["make secrets<br/>(random passwords, once)"]
    C --> D["kubectl apply -f deploy/<br/>(desired state)"]
    D --> E["kubectl rollout status<br/>(wait until actual = desired)"]
```

There's no registry. `kind load` copies the image straight into each node's containerd. That's why every
Deployment says `imagePullPolicy: IfNotPresent`: "use the copy that's already there, don't try to pull".

## What got created

One namespace per app. Everything an app needs is inside it, so `kubectl delete namespace rpaas` removes all of it.

```mermaid
flowchart TB
    subgraph rpaas["namespace rpaas"]
        r_app["Deployment rpaas<br/>1 pod"] --> r_svc_pg["Service postgres<br/>(headless)"] --> r_pg["StatefulSet postgres<br/>postgres-0 + PVC"]
        r_app --> r_svc_sn["Service servicenow"] --> r_sn["Deployment servicenow-mock<br/>+ PVC"]
        r_sn -. "webhook" .-> r_svc["Service rpaas"] --> r_app
        r_app --- r_pvc[("PVC rpaas-evidence")]
    end
    subgraph pgaas["namespace pgaas"]
        p_svc["Service pgaas"] --> p_app["Deployment pgaas<br/>2 pods, 2 nodes"] --> p_svc_pg["Service postgres"] --> p_pg["StatefulSet postgres<br/>+ init scripts ConfigMap"]
    end
    subgraph vault["namespace vault-manager"]
        v_svc["Service vault-manager"] --> v_app["Deployment vault-manager<br/>2 pods, 2 nodes"] --> v_svc_pg["Service postgres"] --> v_pg["StatefulSet postgres"]
    end
    subgraph tm["namespace taskmanager"]
        t_svc["Service taskmanager"] --> t_app["Deployment taskmanager<br/>1 pod, Recreate"] --- t_pvc[("PVC taskmanager-data<br/>H2 file")]
    end
    you(["you: kubectl port-forward"]) --> r_svc & p_svc & v_svc & t_svc
```

Three apps get their own Postgres in their own namespace. In every namespace it's reachable at the same
name, `postgres`, because a Service name only has to be unique within its namespace. From another namespace
it would be `postgres.rpaas.svc.cluster.local`.

## Each object and its job

| Object | Its job here | Example |
|---|---|---|
| **Namespace** | a fence: one app and everything it needs | `rpaas`, `pgaas`, `vault-manager`, `taskmanager` |
| **Deployment** | keeps N identical, interchangeable pods running; replaces dead ones; rolls out new versions | `pgaas` with `replicas: 2` |
| **StatefulSet** | like a Deployment, for pods that are *not* interchangeable: a stable name (`postgres-0`) and its **own** disk that follows it | every `postgres` |
| **Service** | a stable DNS name and IP in front of pods that come and go; load-balances across them | `vault-manager:8080` |
| **Headless Service** (`clusterIP: None`) | the DNS name points straight at the pod IP, with no virtual IP in between; what StatefulSets use | `postgres` |
| **ConfigMap** | settings that aren't secret, turned into env vars (`envFrom`) or files (volume) | `pgaas-config`; `pgaas-db-init` mounted as files into `/docker-entrypoint-initdb.d` |
| **Secret** | the same, for passwords and keys. Created by `make secrets` with random values, **never in git** | `vault-manager-secrets` |
| **PersistentVolumeClaim** | "I need 1 Gi of disk". kind's `local-path` provisioner creates a folder on the node for it | `taskmanager-data` |
| **init container** | runs to completion *before* the app container starts | `wait-for-postgres` |
| **probes** | how the kubelet knows a container is started (startup), alive (liveness) or ready for traffic (readiness) | `/actuator/health/readiness` |

### Pod settings worth reading slowly

Open `~/Work/vault-manager/deploy/20-app.yaml` next to this table:

| Setting | Why |
|---|---|
| `replicas: 2` + `podAntiAffinity` (preferred, by `kubernetes.io/hostname`) | asks the scheduler for one pod per node, so losing a node doesn't take the app down. `kubectl get pods -o wide` shows them on `learn-worker` and `learn-worker2` |
| `strategy: RollingUpdate` with `maxUnavailable: 0, maxSurge: 1` | during an update, start a new pod first and remove an old one only once the new one is Ready |
| `strategy: Recreate` (TaskManager, RPaaS) | stop the old pod **before** starting the new one. Needed when two pods must not share the disk at the same time (H2 file lock, `ReadWriteOnce` volume) |
| `startupProbe` → then `livenessProbe` / `readinessProbe` | the JVM needs ~10 s to start. The startup probe allows up to 2 min; only after it succeeds does liveness ("restart me if this fails") take over. Readiness decides whether the Service sends traffic |
| liveness checks the app only, not the database | if the probe included the DB, a database outage would make Kubernetes restart every app pod, which wouldn't help |
| `resources.requests` / `limits` | requests: what the scheduler reserves on a node. limit: over it, the container is OOM-killed. The JVM sizes its heap to 75% of the limit |
| `securityContext`: `runAsNonRoot`, `readOnlyRootFilesystem`, `capabilities: drop [ALL]`, `seccompProfile` | the container can't run as root, can't write to its image, and has no special kernel powers. `/tmp` is an `emptyDir` because Tomcat needs somewhere to write |
| `fsGroup: 10001` | the PVC is created owned by root. `fsGroup` makes the kubelet give the pod's group write access to it |
| `enableServiceLinks: false` | see the PGaas problem below |

## Observed in the lab

Four things went wrong while deploying. Each one teaches something.

**1. RPaaS crash-looped 3 times on its very first start.**
`kubectl logs deploy/rpaas --previous` showed `getaddrinfo EAI_AGAIN postgres`. Postgres and the app were created
at the same moment. The app started first, couldn't resolve `postgres` yet, and exited. Kubernetes restarted it
(with a growing back-off) until Postgres was up. It self-heals, but it's noisy. The fix was an **init container**
that loops on `pg_isready` until Postgres answers. Use `--previous` to read the logs of the container that died.

**2. PGaas's init container waited forever: `postgres:5432 - no attempt`.**
The init container runs as UID 10001, which has no user name in the `postgres` image. Without `-U`, `pg_isready`
can't work out which user to check as, and gives up without even trying. The RPaaS version passed `-U rpaas` and
worked. The fix was `pg_isready -U pgaas_reader`. Lesson: running as non-root can change the behaviour of tools
inside the container.

**3. PGaas crash-looped with `Invalid value '${PGAAS_PORT:8090}' for server.port`.**
For every Service in a namespace, Kubernetes injects old Docker-link-style env vars into each pod. The Service `pgaas` becomes
`PGAAS_SERVICE_HOST`, `PGAAS_PORT=tcp://10.96.x.x:8090` and so on. PGaas has its **own** setting called `PGAAS_PORT`, which
now held `tcp://…` instead of a number. The fix was `enableServiceLinks: false`, now on every app. Nothing needs
those variables, because DNS does the job. See them in a throwaway pod, which still gets them:
`kubectl -n pgaas run envtest --rm -i --restart=Never --image=curlimages/curl:8.17.0 --command -- env | grep PGAAS_PORT`
prints `PGAAS_PORT=tcp://10.96.247.190:8090`.

**4. Vault Manager: one of two replicas restarted once on a fresh database.**
The logs said `duplicate key value violates unique constraint "admin_users_username_key"`. Both replicas started
together on an empty database, both saw "no admin user yet", and both inserted one. This was a **real bug in the
app** that only appears with more than one replica. The app was fixed: seeding now takes a Postgres advisory lock,
so the second replica waits and then finds the admin. Then three fresh deploys gave 0 restarts. Scaling out tests
your code's assumptions.

**Also noticed:** `kubectl port-forward svc/vault-manager` does **not** load-balance. It picks one pod and
sticks to it. To hit both replicas, call the Service from inside the cluster:

```bash
kubectl -n vault-manager run curl-test --rm -it --restart=Never --image=curlimages/curl:8.17.0 -- \
  sh -c 'for i in $(seq 1 10); do curl -s -o /dev/null -w "%{http_code}\n" http://vault-manager:8080/actuator/health; done'
```

## Try it yourself

```bash
kubectl get pods -A -l 'app.kubernetes.io/part-of in (rpaas,pgaas,vault-manager,taskmanager)' -o wide
kubectl -n taskmanager delete pod -l app.kubernetes.io/name=taskmanager      # self-healing; tasks survive (PVC)
kubectl -n pgaas scale deploy/pgaas --replicas=3 && kubectl -n pgaas get pods -o wide -w
kubectl -n pgaas rollout restart deploy/pgaas && kubectl -n pgaas rollout status deploy/pgaas   # rolling update
kubectl -n vault-manager describe pod -l app.kubernetes.io/name=vault-manager   # probes, init container, events
kubectl -n rpaas get secret rpaas-secrets -o jsonpath='{.data}'                  # base64, not encryption!
kubectl -n rpaas get pvc && kubectl get pv                                       # claim → volume
```

## Where each idea is taught

| Roadmap lesson | What to look at again here |
|---|---|
| 01 Pods & Deployments | `replicas`, `strategy` (RollingUpdate vs Recreate), self-healing after `delete pod` |
| 02 Services & networking | ClusterIP vs headless `postgres`, DNS names, why port-forward picks one pod, `enableServiceLinks` |
| 03 ConfigMaps & Secrets | `envFrom`, `secretKeyRef`, `$(VAR)` in RPaaS's `DATABASE_URL`, the init-scripts ConfigMap mounted as files |
| 04 Probes, requests & limits | startup vs liveness vs readiness, why liveness doesn't check the DB, JVM heap vs memory limit |
| 05 Storage: PV, PVC, StatefulSet | `volumeClaimTemplates`, `local-path`, `ReadWriteOnce` → 1 replica + Recreate, `fsGroup` |
| 06 Ingress | not used yet: everything is port-forward. An Ingress + TLS would let RPaaS turn `COOKIE_SECURE` back on and Vault Manager turn on `VAULT_REQUIRE_HTTPS` |
| 09 Helm | four repos with near-identical Postgres YAML: the problem Helm charts solve |
| 10 RBAC & NetworkPolicies | `automountServiceAccountToken: false`; next step: a NetworkPolicy so only the app can reach its `postgres` |

## Check yourself
1. TaskManager uses `strategy: Recreate`, but PGaas uses `RollingUpdate`. What would go wrong if TaskManager used RollingUpdate?
2. Why is Postgres a StatefulSet and not a Deployment with a PVC?
3. Vault Manager's Postgres dies. What do liveness and readiness of the vault-manager pods do, and why is that the behaviour we want?
4. You run `make secrets` again after deleting `rpaas-secrets`, but not the Postgres PVC. What breaks, and why?
5. Where is the password for `pgaas_reader` set, and why isn't it the `reader` from `db/init.sql`?
