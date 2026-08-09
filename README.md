# Private 5G Network — Open5GS + UERANSIM + Kubernetes + GitOps

A complete private 5G mobile network built entirely in software: 11 Open5GS core
network functions and a UERANSIM RAN simulator, containerized and deployed on
Kubernetes, operated with GitOps (ArgoCD), built and published via CI (GitHub
Actions), and monitored with a full Prometheus/Grafana/Loki observability stack.

**Verified outcome:** a simulated UE registers with the core, establishes a PDU
session, and sends/receives real internet traffic through the deployed data path.

![Architecture](docs/architecture.svg)

## Tech Stack

| Layer | Technology |
|---|---|
| 5G Core | Open5GS v2.8.0 (built from source) |
| RAN Simulation | UERANSIM v3.2.7 |
| Orchestration | Kubernetes (Minikube) |
| Subscriber DB | MongoDB 7.0 |
| CI | GitHub Actions (builds & publishes images to Docker Hub) |
| GitOps / CD | ArgoCD (automated sync, self-heal, rollback) |
| Monitoring | Prometheus + Grafana (v11.5.2 — see note below) |
| Logging | Loki + Promtail |
| Secrets | Kubernetes Secrets (DB credentials, Grafana admin — excluded from Git via `.gitignore`) |

## Architecture

5G Core uses a Service-Based Architecture (SBA) — every network function exposes
an HTTP/2 API and discovers peers via the NRF. Deployed network functions:

`NRF · SCP · AMF · SMF · UPF · AUSF · UDM · UDR · PCF · NSSF · BSF`

Each NF is a separate Kubernetes Deployment + Service + ConfigMap, all managed
declaratively and reconciled automatically by ArgoCD from this repository. Docker
images are built and published automatically by GitHub Actions on every push.

## Repository Structure

```
private5g/
├── mongodb/ nrf/ scp/ ausf/ udm/ udr/ pcf/ nssf/ bsf/ amf/ smf/ upf/
│   └── each: configmap.yaml, deployment.yaml, service.yaml
├── webui/
├── ueransim/                # gNB + UE simulator
├── monitoring/               # Grafana dashboard ConfigMap + Loki config
├── argocd/                   # ArgoCD Application manifest
├── .github/workflows/        # CI: builds & pushes Docker images
├── deploy.sh / cleanup.sh
├── .gitignore                 # excludes *-secret.yaml, *.env
└── docs/architecture.svg
```

## Running It Yourself

```bash
minikube start --driver=docker --kubernetes-version=v1.35.1 --cpus=4 --memory=6144
eval $(minikube docker-env)
docker build -t open5gs:v2.8.0 -f Dockerfile.open5gs .
docker build -t ueransim:v3.2.7 -f Dockerfile.ueransim .
bash deploy.sh
```

Or, once CI has published images, deploy straight from Docker Hub — no local build
needed. Images are public at `hub.docker.com/u/bharathmca`.

Verify end-to-end:
```bash
kubectl logs deploy/ueransim-ue -n open5gs
# "Initial Registration is successful"
# "PDU Session establishment is successful"
kubectl exec -it deploy/ueransim-ue -n open5gs -- ping -I uesimtun0 -c 4 8.8.8.8
```

## Challenges Solved

Real debugging encountered building this — documented because diagnosing *why*
something failed was most of the actual engineering work.

### Core 5G Network

| Issue | Root Cause | Fix |
|---|---|---|
| SMF/UPF PFCP association kept flapping | NFs advertised `0.0.0.0` as their own Node-ID to peers | Substitute real pod IP via Kubernetes Downward API at container startup |
| Registration reject `[95]`, traced across AUSF/UDM/UDR/PCF/NSSF/BSF | Same Node-ID bug, on the plain HTTP/SBI layer — one NF at a time | Applied the same pod-IP substitution to every NF's SBI config |
| SMF crashed on startup (`FATAL: smf_fd_init`) | `freeDiameter` config pointed at a nonexistent Gx/PCRF certificate | Removed the unused `freeDiameter` reference (not needed for a standalone SA core) |
| gNB `RLS failure`, UE found no cell | `linkIp` set to a Kubernetes Service hostname instead of a literal IP | Radio Link Simulation needs a real bindable address |
| UPF PFCP source port silently rewritten | Standard `ClusterIP` Service NAT rewriting UDP source port | Headless Service (`clusterIP: None`) for UPF and AMF |
| Cluster-wide instability, pods frozen 22+ hours | Minikube silently running an unsupported Kubernetes version | Pinned explicitly: `--kubernetes-version=v1.35.1` |
| UE crashed with `Bad Inet address` intermittently | Missing `initContainer` — UE could start before gNB's Service DNS was resolvable | Added a `wait-gnb` initContainer; iterated through 3 check strategies before landing on a reliable one (see below) |

### The `wait-gnb` Debugging Iteration (worth detailing — three real attempts)

1. **`nc -z ueransim-gnb 38412`** — busybox's `nc` only tests TCP; the gNB's NGAP
   port is SCTP, so this check could never succeed.
2. **`nslookup ueransim-gnb`** — DNS actually resolved correctly every time, but
   `nslookup`'s automatic search-domain fallback attempts (`*.svc.cluster.local`,
   `*.cluster.local`) returned `NXDOMAIN` and corrupted the command's exit code,
   even though the real answer came back fine.
3. **`getent hosts ueransim-gnb`** — cleaner approach, but `getent` isn't part of
   busybox's applet set at all; `command not found` on every attempt.
4. **Final fix:** `until nslookup ueransim-gnb 2>/dev/null | grep -q '^Name:'; do
   sleep 2; done` — runs `nslookup`, discards its unreliable exit code entirely,
   and checks the actual output content for a successful resolution line instead.

### CI/CD & Registry

| Issue | Root Cause | Fix |
|---|---|---|
| WebUI `ErrImagePull` | `open5gs/open5gs-webui:latest` doesn't exist — no official image published | Used community image `gradiant/open5gs-webui:2.7.0` |
| New NF image `InvalidImageName` after CI migration | `ImagePullBackOff` → `pull access denied` → traced to `DOCKERHUB_USERNAME` GitHub secret not matching the actual Docker Hub account | Corrected the secret value, re-ran CI, verified images landed under the right account |
| Same image reference still failed after fixing the username | A literal placeholder (`<bharathmca>`) was left in the Deployment YAML from an earlier find-and-replace | Manually corrected the image string; confirmed via `kubectl get deployment -o jsonpath` before pushing |
| Manual `kubectl set image` got silently reverted | ArgoCD's `selfHeal: true` reverted the live change back to match Git within seconds | Learned the core GitOps rule the hard way: all changes go through Git, never `kubectl` directly, when self-heal is enabled |

### Observability

| Issue | Root Cause | Fix |
|---|---|---|
| Grafana CPU/Memory panels showed "No data" | A `container!=""` filter excluded every series — this cluster's cAdvisor metrics have no `container` label at all | Removed the filter |
| Promtail crash-looped (`too many open files`) | OS-level file-descriptor limit inside the Minikube VM, hit once Promtail tried to tail logs across 15+ pods | Raised `fs.inotify.max_user_instances`/`max_user_watches` and `ulimit -n` inside the Minikube VM, restarted the node |
| Grafana wouldn't start: `Only one datasource per organization can be marked as default` | Loki's Helm chart provisioned its own datasource with `isDefault: true`, conflicting with Prometheus's | Patched Loki's datasource ConfigMap to `isDefault: false` |
| Every custom dashboard vanished on every Grafana restart | Grafana runs with no persistent storage — anything built through the UI is lost on any pod replacement | Defined the dashboard as JSON in a ConfigMap (`grafana_dashboard: "1"` label), auto-loaded by Grafana's provisioning sidecar |
| ConfigMap-provisioned dashboard still failed to load (`dashboard appears to be in v2 format`) | Grafana 12/13 switched to a new internal v2 dashboard schema (`elements`/`layout`), incompatible with the community `k8s-sidecar` provisioning tool, which only understands the classic v1 `panels` format | Pinned Grafana to `11.5.2` via Helm — the last version fully built on the v1 schema |

## Screenshots

### Kubernetes Pods

![Kubernetes Pods](docs/screenshots/pods.png)

### Grafana Monitoring

![Grafana Dashboard](docs/screenshots/grafana.png)

### ArgoCD

![ArgoCD](docs/screenshots/argocd.png)

### Ping Test

![Ping Test](docs/screenshots/ping-test.png)
## License

MIT
