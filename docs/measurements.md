# Measurements — real runs only

Rule: a number enters this file only after a command printed it. Include the date
and the command.

## 2026-11-19 — Day 1: `apps/api`

| Measurement | Value | Command |
| --- | --- | --- |
| image size, `dockyard-api:dev` | 259 MB | `docker images dockyard-api:dev --format '{{.Size}}'` |
| unit tests | 4 passed | `cd apps/api && .venv/bin/pytest -q` |
| container status | `(healthy)` after ~15 s | `docker ps --format 'table {{.Names}}\t{{.Status}}'` |
| user inside image | `appuser` | `docker run --rm dockyard-api:dev whoami` |
| `/work?n=0` status | 400 | `curl -s -o /dev/null -w '%{http_code}\n' 'localhost:8000/work?n=0'` |

### Notes from the actual run

- Host Python is 3.14.6; the image pins `python:3.12-slim`. Pytest printed
  deprecation warnings from Starlette on the host only. They are warnings, not
  failures.
- `pytest -q` first failed with `ModuleNotFoundError: No module named 'app'`
  even from `apps/api`. Fixed by adding `apps/api/pytest.ini` with
  `pythonpath = .`, so the import path is recorded in the repo instead of
  depending on how pytest is invoked.
- Break test: starting the same image with `sleep 3600` instead of uvicorn
  produced `(unhealthy)`; `docker inspect` showed
  `ConnectionRefusedError: [Errno 111]` on `127.0.0.1:8000`. The healthy
  container was unaffected.

## 2026-11-19 — Day 2: worker + Docker Compose

| Measurement | Value | Command |
| --- | --- | --- |
| services up | api (healthy) + worker (running) | `docker compose ps` |
| worker HTTP status | 200 | `docker compose logs worker` |
| startup order | api Waiting → Healthy → worker Starting | `docker compose up --build -d` output |
| failure while api stopped | `URLError [Errno -3] Temporary failure in name resolution` | `docker compose stop api` + logs |
| recovery | worker logged 200 again after `docker compose start api` | `docker compose logs worker` |

Note: with the api container stopped, Docker's internal DNS no longer resolves the
name `api`, hence Errno -3 instead of "connection refused". The worker did not
crash and recovered on its own.

## 2026-11-21 — Week 1 complete: CI ran on GitHub

| Measurement | Value | Source |
| --- | --- | --- |
| repo | `github.com/mohamedait-abbou/zero-downtime-delivery` (public) | `git remote -v`, repo page |
| remote | `git@github.com:mohamedait-abbou/zero-downtime-delivery.git` (SSH) | SSH auth test: "successfully authenticated" |
| pushed commits | 7, branch `main`, head `0d86f01` | `git push -u origin main` |
| Actions run | #1, `ci`, event `push`, conclusion **success** | `https://github.com/mohamedait-abbou/zero-downtime-delivery/actions/runs/44900453338` |
| `test` job | completed **success** | GitHub Actions API `/jobs` |
| `image` job | completed **success** | GitHub Actions API `/jobs` |
| GHCR package | `ghcr.io/mohamedait-abbou/zero-downtime-delivery/api`, public | package page |
| tags published | `latest` and `0d86f01b65990f9eb9dae7620604c853d741be06` | package page |
| digest | `sha256:973bf5223c092c7b33eea1e865ee2dbe905c9faab3e7171bacfd1ae814b5a9c0` | package page |

Commands used to verify (public API, no token needed):

```bash
curl -s https://api.github.com/repos/mohamedait-abbou/zero-downtime-delivery/actions/runs | jq '.workflow_runs[0] | {run_number,status,conclusion,head_sha}'
curl -s https://api.github.com/repos/mohamedait-abbou/zero-downtime-delivery/actions/runs/44900453338/jobs | jq -r '.jobs[] | "\(.name): \(.status) \(.conclusion)"'
```

Note: the Actions HTML page briefly showed "0 workflow runs" while the API already
reported the run as `in_progress`. The API is the reliable check here.

## 2026-11-21 — Week 2, Day 06: empty kind cluster

| Measurement | Value | Command / source |
| --- | --- | --- |
| kubectl | `v1.37.2` | `kubectl version --client` |
| kind | `v0.33.0` (stable, pinned) | `kind version` |
| helm | `v3.22.1+g6c1a0e` | `helm version --short` |
| node image | `kindest/node:v1.37.0` | `kind create cluster` output |
| node | `dockyard-control-plane`, `Ready`, version `v1.37.0` | `kubectl get nodes -o wide` |
| time to Ready | ~59 s (`NotReady` at 16 s, `Ready` at 59 s) | same command, two runs 35 s apart |
| context | `kind-dockyard` | `kubectl cluster-info --context kind-dockyard` |
| host → node ports | `8080 → 30080`, `8443 → 30443` | `docker ps --filter name=dockyard-control-plane` |
| system pods | all `Running`: coredns ×2, etcd, kube-apiserver, kube-controller-manager, kube-scheduler, kindnet, kube-proxy, local-path-provisioner | `kubectl get pods -A` |

Note: `ROADMAP.md` planned host 80/443. Host 80 was occupied by system nginx,
so we used 8080/8443. The failure and decision are in `docs/debug-log.md`.

## 2026-11-21 — Week 2, Day 07: Helm chart deployed to kind

| Measurement | Value | Command / source |
| --- | --- | --- |
| chart | `dockyard-0.1.0` | `helm list -n default` |
| release | `api`, namespace `default`, revision `1`, status `deployed` | same |
| image | `ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:0d86f01b65990f9eb9dae7620604c853d741be06` | `kubectl get deployment api -o yaml` |
| replicas | `2/2` ready | `kubectl get deployment api` |
| pods | `api-8974d4586-rfct9`, `api-8974d4586-6dvsh`, both `1/1 Running` | `kubectl get pods -l app=api -o wide` |
| service | `api`, `ClusterIP`, `10.96.61.121:8000` | `kubectl get service api` |
| endpoints | `10.244.0.5:8000`, `10.244.0.6:8000` | `kubectl get endpoints api` |
| probes | startup `/health` every 2 s (30 failures), liveness `/health` every 10 s, readiness `/ready` every 5 s | `kubectl describe pod ...` |
| resources | requests `100m` CPU / `128Mi`, limits `500m` CPU / `256Mi` | `helm template ./charts/dockyard` |
| config | `APP_VERSION` from ConfigMap `api-config`, value = image SHA | `kubectl describe pod ...` |
| lint | `0 chart(s) failed` | `helm lint ./charts/dockyard` |
| traffic through Service | 4 calls to `http://api:8000/work?n=3`: 3 answered by `...rfct9`, 1 by `...6dvsh`, all `version=0d86f01…` | `kubectl exec deploy/api -- python -c ...` |
| self-heal | deleted `api-8974d4586-6dvsh`; replacement `api-8974d4586-c6p52` was `0/1` at age 9 s, `1/1` and in Endpoints at age 53 s | `kubectl delete pod`, then `kubectl get pods/endpoints` |

Note: with only 4 calls the split was 3/1, not exactly 50/50. A Service balances
per connection, not by a fixed percentage; the Week 3 canary will set explicit
traffic weights.

## 2026-11-23 — Week 2, Day 09: ingress + local TLS

| Measurement | Value | Command / source |
| --- | --- | --- |
| kind container | stopped (`Exited (137)`) after PC restart; restarted with `docker start dockyard-control-plane` | `docker ps -a`, then `kubectl get nodes` |
| node after restart | `Ready` in ~20 s; api pods `0/1` briefly then `1/1` | `kubectl get nodes`, `kubectl get pods -l app=api` |
| ingress controller | `ingress-nginx-controller`, `1/1 Running` | `kubectl get pods -n ingress-nginx` |
| controller node ports | patched from `31500/32105` to `30080/30443` | `kubectl get svc -n ingress-nginx ingress-nginx-controller` |
| ingress | `api`, class `nginx`, host `api.127.0.0.1.sslip.io`, ports `80,443` | `kubectl get ingress api` |
| TLS secret | `api-tls`, type `kubernetes.io/tls`, created from local mkcert files | `kubectl get secret api-tls` |
| cert files | `infra/tls/api.pem`, `infra/tls/api.key`, both gitignored | `git check-ignore -v` |
| HTTPS result | `HTTP 200`, body `{"processed":3,"host":"api-8974d4586-c6p52","version":"0d86f01…"}` | `curl --cacert "$(mkcert -CAROOT)/rootCA.pem" https://api.127.0.0.1.sslip.io:8443/work?n=3` |
| HTTP result | `HTTP 308 Permanent Redirect` to HTTPS | `curl -I http://api.127.0.0.1.sslip.io:8080/health` |

Note: the automatic HTTP redirect targets port 443, which is occupied by system
nginx on this machine. Use the HTTPS URL with `:8443` directly. This is another
honest local limit, not a production setup.

## 2026-12-09 — cold restart verified, Day 09 checkpoint committed

| Measurement | Value | Command |
| --- | --- | --- |
| kind container | `Exited (137)` again after PC off; `docker start dockyard-control-plane` | `docker ps -a` |
| node | `Ready`, `v1.37.0` | `kubectl get nodes` |
| api pods | `1/1 Running` ×2 after restart | `kubectl get pods -n default` |
| ingress readiness lag | `connection refused` on `/healthz` for ~25 s after start, then ready | `kubectl describe pod` events, repeated `curl` |
| HTTPS result | `HTTP 200`, `{"processed":3,"host":"api-8974d4586-rfct9",...}` | `curl --cacert "$(mkcert -CAROOT)/rootCA.pem" https://api.127.0.0.1.sslip.io:8443/work?n=3` |
| helm | release `api` revision 2 `deployed`, `helm lint` 0 failed | `helm list -A`, `helm lint ./charts/dockyard` |

Lesson repeated: wait for readiness, then diagnose. The first `curl` failing
right after `docker start` is the ingress controller still starting, not a
broken config.

## 2026-12-09 — Week 2: ArgoCD GitOps deployed, self-heal + git-push demos

| Measurement | Value | Command |
| --- | --- | --- |
| ArgoCD image | `quay.io/argoproj/argocd:v3.6.4` (stable manifest) | `kubectl get deploy argocd-server -o jsonpath=...image` |
| ArgoCD pods | 7/7 `Running` in `argocd` (controller, repo-server, server, redis, dex, applicationset, notifications) | `kubectl get pods -n argocd` |
| Application | `dockyard`, source `charts/dockyard` + `values-dev.yaml`, dest namespace `dockyard`, automated `prune+selfHeal` | `infra/argocd/application.yaml`, `kubectl describe application` |
| First sync | `OutOfSync → Synced`, health `Progressing → Healthy`; operation completed ~63 s after apply, revision `f1b622b…` | application events |
| Pods after sync | `api-c9c79bb5c-*` ×2 `1/1 Running`, image version `b89e2d60…` | `kubectl get pods -n dockyard`, `curl .../work?n=3` → HTTP 200 |
| Self-heal demo | `kubectl scale deploy/api --replicas=0` → ArgoCD restored `replicas=2` in ~11 s; new pods `1/1` shortly after, Synced/Healthy | scale + poll `{.spec.replicas}` |
| Git-push demo | commit `025b022` (`values-dev.yaml` replicas 2→3) pushed → ArgoCD detected within one refresh cycle (~3 min, no webhook), synced, `replicas=3`, Synced/Healthy. Events show `Synced -> OutOfSync -> Synced` at rev `025b022…` | `git push`, poll application + deployment |
| Revert demo | commit `bd9dcfb` (replicas back to 2) → Synced/Healthy, `replicas=2`, HTTPS 200 | same polling |
| Old manual release | `helm uninstall api -n default` before first sync (secret `api-tls` in `default` left behind, harmless; new secret created in `dockyard`) | `helm list -A` |
| CI after ingress push | run `48306454833` (head `b89e2d6…`) **success** | GitHub Actions API |

Honest notes:
- Detection after `git push` took minutes, not seconds: ArgoCD here has no
  GitHub webhook, it polls on its refresh cycle. Adding a webhook is a later
  improvement, not needed for the demo.
- The image tag in git is still updated by hand (`b89e2d6…`). CI does not yet
  commit the new SHA back — the known image-update problem (course lesson 09).
- `api-tls` secret per namespace is created manually from gitignored local
  mkcert files. No secret is in git; automating this belongs to the Week 4
  bootstrap script.
