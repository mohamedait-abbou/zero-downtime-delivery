# My course — understand Dockyard from zero

Started: 2026-12-09. Lesson files: `docs/learn/` (00–13, professor guide in order).
Language: simple English. Style: tiny steps alternating
(explain → look at real file → try/run → break it → explain back).
One module ≈ one 30-min session. Tick only after I can explain it myself.

Rule: learn the layer we are on, no jumping ahead. The project code already
exists (Week 1 done, Week 2 mostly done) — we re-derive it, we do not add
new features until I understand the layers below them.

## Module 0 — The big picture (no code assumed)
- [ ] A program, a request, a response: client ↔ server
- [ ] The layers: app code → container → Kubernetes → git automation
- [ ] Journey of one push: edit → test → image → registry → cluster → user
- [ ] Warehouse analogy: code, box, shelf, manager, instructions paper

## Module 1 — Read the app (`apps/api/`, `apps/worker/`)
- [ ] What `/health`, `/ready`, `/work` each promise
- [ ] Python + FastAPI in one page: route, response, error code
- [ ] The worker loop: call api, log result, never crash

## Module 2 — Docker (`apps/api/Dockerfile`, `compose.yaml`)
- [ ] Image vs container vs layer
- [ ] Dockerfile step by step, multi-stage, non-root user, HEALTHCHECK
- [ ] Build/run/inspect myself; why pin Python version

## Module 3 — Docker Compose networking
- [ ] Service = DNS name (`api:8000` inside, `localhost:8000` outside)
- [ ] `depends_on: service_healthy` — start order is not readiness
- [ ] Break test: stop api → worker logs DNS failure → recovers alone

## Module 4 — Tests + CI/CD (`.github/workflows/ci.yaml`)
- [ ] pytest: a promise as code, exit code 0 / non-zero
- [ ] CI gate: test job → image job (`needs:`), push-only publishing
- [ ] GHCR shelf, tag by commit SHA (never only `latest`), `GITHUB_TOKEN`

## Module 5 — Kubernetes core (`charts/dockyard/templates/`)
- [ ] Pod, Deployment, Service in one line each
- [ ] Startup/liveness `/health`, readiness `/ready`, resources, ConfigMap
- [ ] `kubectl get/describe/logs`; delete a pod → it comes back

## Module 6 — Ingress + TLS (`infra/kind/`, `infra/tls/`, gitignored)
- [ ] kind port mapping: host 8080/8443 → node 30080/30443 (80/443 busy)
- [ ] Ingress = front door by hostname; `sslip.io` DNS trick
- [ ] mkcert local CA, TLS secret, HTTP→HTTPS redirect, honest local limits

## Module 7 — Helm (`charts/dockyard/`)
- [ ] Templates (the form) vs values (fill in the blanks)
- [ ] `helm lint`, `helm template`, install/upgrade; values per environment

## Module 8 — GitOps + ArgoCD (next build step, Week 2)
- [ ] Desired (git) vs actual (cluster); drift; Synced/OutOfSync
- [ ] Application object, automated sync, prune, selfHeal demo
- [ ] Image-tag-in-git problem; secrets stay out of git (`api-tls` exception)

## Module 9 — Safe deploys, Week 3 (not built yet)
- [ ] Canary 10%, analysis on error rate/latency, abort → old version serves
- [ ] `kubectl rollout undo` as the manual path

## Module 10 — Observability, Week 3 (not built yet)
- [ ] Metrics vs logs; Prometheus scrape, Grafana dashboard, Loki query
- [ ] Alerts (crashloop, 5xx, readiness), SLO in numbers, status page

## Module 11 — Terraform (Week 2/4, not built yet)
- [ ] IaC: declarative desired state vs clicking; provider + state
- [ ] Manage this GitHub repo: settings, branch protection, one secret

## Module 12 — Security supply chain, Week 4 (not built yet)
- [ ] Trivy (known holes), Syft SBOM (list of ingredients), cosign (signature)
- [ ] `terraform apply` recreates repo settings; no secrets in git, ever

## Module 13 — Operate + explain (Week 4)
- [ ] Bootstrap from zero: `kind delete` → rebuild from git alone
- [ ] Debug method: read exact error → smallest change → verify → record
- [ ] Explain the whole project in 3 minutes, EN then FR; honest limits

## Progress
- 2026-12-09: Module 0 started (big picture).
