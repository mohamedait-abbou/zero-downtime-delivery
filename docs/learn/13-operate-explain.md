# Lesson 13 — Operate it, debug it, explain it (the exam lesson)

## 1. Concept
Building once is not operating. Operating = repeatable rebuild from git
alone + a calm debug method + honest limits. This is what interviewers probe.

## 2. The debug method (use verbatim, every incident)
1. **Read the exact error** — copy it, do not paraphrase from memory.
2. **Find who owns it** — listener (`ss -ltnp`), probe event (`describe`),
   ArgoCD event (`describe application`), CI log line.
3. **Smallest change** that could fix it. One variable at a time.
4. **Wait for readiness**, then verify with the real command (curl/rollout).
5. **Record it**: `docs/debug-log.md` (error, diagnosis, fix, lesson) and
   `docs/measurements.md` (number + command + date). No invented incidents.

Real worked examples in this repo — re-read them as stories:
host port 80 busy by system nginx → moved kind ports to 8080/8443 ·
controller nodePorts 31500/32105 ≠ tunnel 30080/30443 → patched both ends ·
`.key` missing from `.gitignore` → added before any commit ·
ArgoCD CRD annotation too long → server-side apply · cold-start curl
refused ~25s → readiness lag, wait then judge.

## 3. Rebuild from zero (Week 4 bootstrap — script not written yet, sequence is)
```bash
# tools (course 02) -> kind create cluster --config infra/kind/cluster.yaml
# -> ingress controller manifest + patch svc nodePorts 30080/30443
# -> mkcert cert + create secret api-tls (each target namespace)
# -> ArgoCD install (CRDs server-side!) -> kubectl apply -f infra/argocd/application.yaml
# -> proof: Synced/Healthy + curl HTTPS 200        (kind delete cluster, then this, = Week 4 demo)
```
Runbook entries to write in Week 4: deploy (push git), rollback (revert tag in git; Lesson 09 trap), rotate TLS secret (new mkcert files → recreate secret → Argo sync), restore (this §3).

## 4. Honest limits (say them before the interviewer finds them)
Single-node local kind; cluster dies when PC dies; no permanent public URL;
host 80/443 busy on this laptop (8080/8443 used, redirect targets 443);
image tag updated by hand in git; ArgoCD detection ~3 min (no webhook);
TLS secret manual per namespace; Week 3/4 items are **not built** (Lessons 09–12).

## 5. The 3-minute explanation structure (practice out loud, EN then FR)
1. Problem: deploys break users → need zero-downtime delivery, €0 local.
2. Layers in order (Lesson 00 map): code → Docker → CI/GHCR → Helm → kind → ingress/TLS → ArgoCD.
3. Live proof: change git → OutOfSync → Synced; kill pod → self-heal; curl shows host+version.
4. Numbers only from `docs/measurements.md` (dates + commands).
5. Limits (§4) + next steps (Week 3 canary/observability, Week 4 security/bootstrap).

## 6. Commands for your practice loop
```bash
docker start dockyard-control-plane; kubectl get nodes,pods,app -n argocd,dockyard 2>/dev/null
kubectl get application -n argocd
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" https://api.127.0.0.1.sslip.io:8443/health
git status --short    # before EVERY commit: secrets? tls? .env? COURSE ticks?
```

## 7. Final checklist (project-understood level)
- [ ] I rebuilt from `kind delete cluster` using only repo files + course 02
- [ ] Every failure I hit is in `debug-log.md` with its real fix
- [ ] I explained the whole project in 3 minutes, EN and FR, without notes
- [ ] I can name what is NOT built (09–12) and why it comes next
- [ ] My `docs/COURSE.md` boxes are ticked only where I proved them above
