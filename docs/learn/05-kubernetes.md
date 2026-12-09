# Lesson 05 — Kubernetes: the manager that never stops matching reality to the plan

## Why Kubernetes exists (the problem)
With Docker alone (Lesson 02/03), *you* are the manager: you start
containers, notice they died, restart them, decide where they run, wire
networking per machine. Fine on one laptop, impossible with 3 copies on 3
servers and a deploy at 2 a.m. Kubernetes automates the manager's job.

**Definition — Kubernetes (K8s):** a system that runs containers and
continuously makes the cluster match a **declared desired state**. You
declare; it reconciles. This "declare, then reconcile forever" pattern is
the same one ArgoCD uses at the git level (Lesson 08) — learn it once.

**Definition — cluster:** the set of machines Kubernetes controls.
**Definition — node:** one machine in the cluster (here: one container
named `dockyard-control-plane`).
**Definition — kind:** "Kubernetes in Docker" — a whole one-node cluster
running inside one Docker container, for local practice at €0.

**Analogy:** a hotel manager. You say "I booked 2 rooms of type api".
Every minute the manager walks the corridor: is anyone missing? Unwell?
Not answering the door? He fixes it. You never tell him *how* to walk; you
state *what* should be true.

## 1. The objects you must know (definitions + examples)

**Definition — Pod:** the smallest deployable unit: one or more containers
sharing a network address and lifecycle. A pod gets an IP and a hostname.
If it dies, it is replaced by a *new* pod with a *new* IP. That last fact is
the reason Services exist.
*Example here:* `api-c9c79bb5c-rnb7l` — two containers? No: one container.

**Definition — Deployment:** the desired state for pods: which image, how
many copies, and how to update them. It owns a ReplicaSet (the counter
keeping N pods) — you will see both names in `kubectl get all`.
*Example here:* "2 pods of image `...api:<sha>`, rolling update, never drop
below 2 available (`maxUnavailable: 0`)".

**Definition — Service:** a stable virtual address + DNS name in front of a
changing set of pods, selected by labels. It load-balances per connection.
*Example here:* Service `api`, ClusterIP `10.96.49.196:8000`, selector
`app: api`.

**Definition — Endpoints:** the live list of pod IPs behind a Service. If
a pod fails readiness, its IP is removed from Endpoints → it receives no
traffic, but is not restarted. This single mechanism is the heart of
zero-downtime.

**Definition — ConfigMap:** non-secret settings stored as a Kubernetes
object, injected into pods as env vars or files. We inject `APP_VERSION`.
*(Secrets would be a `Secret` object — same idea, sensitive content.)*

**Definition — probe:** an HTTP request Kubernetes makes to your container
on a schedule, to learn its state. Three kinds, three *different* reactions:

| Probe | Question | If it fails |
|---|---|---|
| **startup** | "have you finished booting?" | pod killed and restarted |
| **liveness** | "are you alive?" | pod restarted |
| **readiness** | "can you take traffic?" | removed from Endpoints (no restart) |

The last column is the exam point: readiness failure = *traffic surgery*;
liveness failure = *resurrection*.

**Definition — resources (requests/limits):**
- **request** = guaranteed reservation; the scheduler places the pod only
  on a node with that much free capacity. Our request: `100m` CPU (0.1
  core) / `128Mi` RAM.
- **limit** = hard ceiling. CPU over limit → throttled; memory over limit →
  process killed (`OOMKilled`). Our limit: `500m` / `256Mi`.

**Definition — namespace:** a folder inside the cluster to group objects
and isolate names. Here: `dockyard` for our app, `argocd` for ArgoCD,
`ingress-nginx` for the front door, `kube-system` for the cluster itself.

**Definition — label / selector:** a key=value tag on objects (`app: api`)
and the query that matches it. This is *the* glue: Deployment finds its
pods, Service finds its pods, all via labels. Change a label and things
silently stop matching — a classic bug.

## 2. Read the chart templates (they are plain Kubernetes YAML)

`charts/dockyard/templates/deployment.yaml`, in order:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```
Desired pod count; comes from values (Lesson 07) — 2 in dev.

```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```
**Definition — rolling update:** replace pods gradually. `maxUnavailable: 0`
means availability may never dip: start a new pod, wait until it is Ready,
only then remove an old one. If the new pod never becomes Ready, the
rollout stalls — and the old version keeps serving. This is our first,
simplest zero-downtime mechanism, and it is already real in this repo.

```yaml
  selector:
    matchLabels:
      app: api
```
Which pods this Deployment owns. Must match the pod template labels — if
not, `kubectl apply` errors ("selector does not match template labels").

```yaml
      serviceAccountName: {{ .Values.name }}
```
**Definition — ServiceAccount:** the identity pods use to talk to the
Kubernetes API. Ours has no extra permissions (least privilege).

```yaml
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```
The pinned image and SHA tag (Lessons 02/04). This line is *the* place git
controls what version runs (Lesson 08).

```yaml
          envFrom:
            - configMapRef:
                name: {{ .Values.name }}-config
```
Inject all keys from ConfigMap `api-config` as env vars (`APP_VERSION`).
Rotating a value needs no image rebuild — a pod restart picks it up.

```yaml
          startupProbe:
            httpGet: { path: /health, port: http }
            periodSeconds: 2
            failureThreshold: 30
```
Up to 60 s (2 s × 30) of grace while booting: liveness checks do not count
until startup succeeds. Prevents "killed while still booting" loops on
slow machines (`kubelet` did exactly that in our restart test).

```yaml
          livenessProbe:  { httpGet: /health, periodSeconds: 10 }
          readinessProbe: { httpGet: /ready,  periodSeconds: 5 }
```
Different endpoints, by design (Lesson 01): alive vs ready.

```yaml
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 500m, memory: 256Mi }
```
From values; measured/observed, not magic. `kubectl top pod` shows usage
against them (Lesson 10).

`service.yaml`:
```yaml
  selector:
    app: api
  ports:
    - port: 8000
      targetPort: http
```
`port` = the Service's own port (what clients call); `targetPort` = the
container port (name `http` from the Deployment). The selector is how live
pods become Endpoints.

`configmap.yaml`: `APP_VERSION: "<image tag>"` — the version string that
`/work` returns (Lesson 01) is derived from the tag, so `curl` output can
prove *which git commit* is serving.

## 3. Commands — see the manager work (cluster up: `docker start dockyard-control-plane`)

Read state like a doctor:
```bash
kubectl get nodes
# dockyard-control-plane  Ready  control-plane  ... v1.37.0
kubectl get pods,svc,endpoints,configmap -n dockyard
# api-... 1/1 Running  <- 1/1 = containers ready / total
# api  ClusterIP 10.96.x.x  8000/TCP
# api  10.244.0.4:8000,10.244.0.7:8000   <- Endpoints: two live pod IPs
```
**Reading rule:** `READY 0/1` + `Running` = process runs but fails
readiness → no traffic (check `/ready`). `0/1 CrashLoopBackOff` = process
dies repeatedly → logs. `Pending` = cannot be scheduled → resources or
node capacity.

Describe (the full medical chart: probes, events, resources, image):
```bash
kubectl describe pod -n dockyard -l app=api
kubectl describe deployment api -n dockyard | tail -40   # conditions, rollout status
```

Logs and exec (Lesson 01 fields become cluster debugging here):
```bash
kubectl logs -n dockyard -l app=api --tail=20
kubectl exec -n dockyard deploy/api -- python -c \
  "import urllib.request;print(urllib.request.urlopen('http://localhost:8000/work?n=3').read().decode())"
```
Two different addresses visible in that output: `host` = pod hostname,
`version` = image tag from ConfigMap.

Watch the manager replace a pod (the definition of done for this week):
```bash
kubectl delete pod -n dockyard -l app=api
kubectl get pods -n dockyard -w
```
Expected: deleted pods Terminating; new names created; briefly `0/1`
(not ready yet); then `1/1 Running`. Recorded timing in measurements:
replacement healthy in ~53 s. You deleted one pod; the Deployment's
replica count (2) is the *declaration*, so Kubernetes created a replacement.
**You declared a count, you did not type a create command.**

Inspect Endpoints during a readiness failure (concept drill, no chaos):
```bash
kubectl get endpoints api -n dockyard -o wide
kubectl describe endpoints api -n dockyard
```
Note IPs match `kubectl get pods -o wide`. When a pod fails readiness, its
IP disappears from this list — that is traffic surgery in action.

## 4. Break it — three safe drills (and what each proves)

1. **Pod replaced automatically** — delete drill above. Proves: replica
   count is a deployment property, not an incident response.

2. **Drift by scaling (Kubernetes alone would accept it)**:
   ```bash
   kubectl scale deployment/api -n dockyard --replicas=0
   kubectl get pods -n dockyard
   ```
   Kubernetes is happy: you (a human) declared 0. Nothing repairs it —
   *because Kubernetes trusts you*. Lesson 08 adds ArgoCD, which compares
   the cluster to git, sees 0≠2, and repairs it in ~11 s. This contrast —
   "the manager follows the last declaration" — is exactly why GitOps adds
   a higher authority (git).

3. **Failing readiness on purpose** (only if you want to see Endpoints
   empty; do this on a scratch copy, not the live app):
   ```bash
   kubectl delete pod -n dockyard -l app=api        # then immediately watch
   kubectl get endpoints api -n dockyard -w
   ```
   New pods appear in Endpoints only after readiness passes. Traffic is
   never sent to a pod that has not answered `/ready`.

## 5. Explain back — model answers
1. **Deployment vs Service?** Deployment = desired pods (count/image/
   update rule). Service = stable address + Endpoints in front of them.
2. **Readiness vs liveness?** Readiness removes traffic without killing;
   liveness kills and restarts. Startup gates liveness while booting.
3. **Why does deleting a pod heal itself?** The Deployment's replica count
   is the desired state; the controller creates a replacement to match it.
4. **Why did scaling to 0 *not* self-heal before ArgoCD?** Kubernetes
   trusted the human's new declaration. GitOps adds git as the authority.
5. **Why might a pod be Running but receive no traffic?** `0/1` readiness
   failure keeps it out of Endpoints.
6. **Requests vs limits?** Reservation for scheduling vs hard ceiling
   (CPU throttle / OOM kill).

## 6. Checklist
- [ ] I can define pod, deployment, service, endpoints, configmap, probes,
      resources, namespace, labels — from memory
- [ ] I read a pod's probes/resources from `kubectl describe`
- [ ] I deleted pods and watched replacements become Ready
- [ ] I used `host` + `version` from `/work` to identify pods
- [ ] I understand why scale-to-0 is undone by ArgoCD but not by K8s
- [ ] I know `0/1 Running` vs `CrashLoopBackOff` vs `Pending` meanings
