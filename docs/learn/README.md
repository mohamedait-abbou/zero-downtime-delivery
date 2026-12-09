# Learn Dockyard from zero — professor guide (in order)

Start at Lesson 00. Do not skip. Each lesson is ~30 minutes:

1. Read **Concept** → 2. Learn the **Words** → 3. Open the **real files** in
   this repo → 4. Run the **Commands** yourself → 5. **Break it safely** →
   6. **Explain back** out loud → 7. Tick the **Checklist**.

Rule: a lesson is "done" only when you can explain it without looking.
Copy-paste is not learning. Run every command and read every output.

All commands here are for this local machine / local kind cluster only.
Never practice breaking things on a real production system.

| # | Lesson | File | Real project files | Status in project |
|---|---|---|---|---|
| 00 | The big picture | `00-big-picture.md` | whole repo map | concept |
| 01 | The app (API + worker) | `01-the-app.md` | `apps/api/app/main.py`, `apps/worker/main.py` | built |
| 02 | Docker images | `02-docker.md` | `apps/api/Dockerfile`, `apps/worker/Dockerfile` | built |
| 03 | Docker Compose | `03-compose.md` | `compose.yaml` | built |
| 04 | Tests + CI/CD | `04-tests-ci.md` | `apps/api/tests/`, `.github/workflows/ci.yaml` | built, green |
| 05 | Kubernetes core | `05-kubernetes.md` | `charts/dockyard/templates/` | built |
| 06 | Ingress + TLS | `06-ingress-tls.md` | `infra/kind/cluster.yaml`, `infra/tls/` (gitignored) | built |
| 07 | Helm | `07-helm.md` | `charts/dockyard/values*.yaml` | built |
| 08 | GitOps + ArgoCD | `08-gitops-argocd.md` | `infra/argocd/application.yaml` | built 2026-12-09 |
| 09 | Safe deploys (canary) | `09-safe-deploys.md` | — | **not built yet (Week 3)** |
| 10 | Observability | `10-observability.md` | — (`kubectl logs` today) | **not built yet (Week 3)** |
| 11 | Terraform | `11-terraform.md` | future `infra/terraform/` | **not built yet** |
| 12 | Security supply chain | `12-security.md` | partial (non-root, pinned, no secrets in git) | **not built yet (Week 4)** |
| 13 | Operate + explain | `13-operate-explain.md` | `docs/debug-log.md`, `ROADMAP.md` | ongoing |

Companion docs in this repo: `docs/WALKTHROUGH.md` (plain recap),
`docs/CI-EXPLAINED.md` (CI line by line), `docs/measurements.md` (real
numbers), `docs/debug-log.md` (real failures), `docs/COURSE.md` (your
checkbox progress). Course lessons this follows: `/home/mhd/dockyard-course/`.
