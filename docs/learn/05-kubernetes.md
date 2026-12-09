# Lesson 05 — Kubernetes core: pods, deployment, service, probes

## 1. Concept
Kubernetes (K8s) = the warehouse manager. You declare **desired state**
("2 copies of api, this image") and it makes reality match, forever:
delete a copy → replaced; machine hiccup → rescheduled. You never pet
individual containers; you fix the declaration.

## 2. Words (one line each — exam style)
- **Pod**: smallest running unit; 1+ containers sharing a network + IP.
- **Deployment**: desired pods (count + image) with rolling updates.
- **Service**: one stable address (ClusterIP) in front of all pods.
- **Probe**: HTTP question K8s asks: startup/liveness/readiness.
- **ConfigMap**: settings file injected as env vars.
- **Resources**: requests (guaranteed minimum) vs limits (hard cap).

## 3. Our project — `charts/dockyard/templates/`
- `deployment.yaml`: `replicas` from values; rolling update
  `maxSurge: 1, maxUnavailable: 0` = start new copy **before** removing
  old → users see no gap (zero-downtime seed, Lesson 09 grows this).
- Probes on port `http`: startup `/health` every 2s ×30 (grace while
  starting), liveness `/health` every 10s (dead → restart pod),
  readiness `/ready` every 5s (not ready → remove from Service, **no restart**).
- `resources`: requests `100m CPU/128Mi`, limits `500m/256Mi`.
- `configmap.yaml`: `APP_VERSION = image tag`; pod reads it via `envFrom`.
- `service.yaml`: ClusterIP `:8000`, selector `app: api` → live pod IPs are
  its **Endpoints**. Load balances per connection (recorded 3/1 split in 4 calls).

## 4. Commands (cluster must be up: `docker start dockyard-control-plane`)
```bash
kubectl get nodes,pods,svc,endpoints -n dockyard
kubectl describe pod -n dockyard -l app=api   # probes, events, resources
kubectl logs -n dockyard -l app=api
kubectl exec -n dockyard deploy/api -- python -c \
  "import urllib.request;print(urllib.request.urlopen('http://localhost:8000/work?n=3').read().decode())"
kubectl delete pod -n dockyard -l app=api    # ONE copy dies...
kubectl get pods -n dockyard -w              # ...Deployment replaces it (self-heal)
```

## 5. Break it
The delete above is the break. Recorded timing: replacement healthy in
~53s. Also try `kubectl scale` here just to *see* drift — Lesson 08 makes
ArgoCD undo it. After drills, restore: `kubectl apply` via ArgoCD (Lesson 08)
or `helm upgrade` (Lesson 07).

## 6. Explain back
Q: Liveness vs readiness? A: liveness fail → restart; readiness fail →
take traffic away, keep pod. Q: Why never call a pod IP directly?
A: pods die and change; the Service IP is forever stable.
Q: Why `maxUnavailable: 0`? A: old copy stays until new one is proven ready.

## 7. Checklist
- [ ] Pod/Deployment/Service defined in one line each, from memory
- [ ] I read probes + resources in `kubectl describe pod` output
- [ ] I deleted a pod and watched the replacement become ready
- [ ] I proved which pod answered using the `host` field of `/work`
