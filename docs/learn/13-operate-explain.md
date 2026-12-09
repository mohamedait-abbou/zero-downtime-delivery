# Lesson 13 — Operate, debug, rebuild, explain: the final exam

## Why this lesson exists
You can build a thing and still fail the interview/on-call test: it breaks at
2 a.m. and you have no method; or it works only in your shell history. This
lesson turns the project into **operable knowledge**: a repeatable debug
method, a rebuild-from-git sequence, honest limits, and a 3-minute story.

## 1. The debug method — use it verbatim, every incident
**Definition — incident:** any difference between expected and actual
behavior worth investigating.

1. **Read the exact error.** Copy the literal text; do not paraphrase from
   memory. The error usually names the layer (port, DNS, probe, API, CRD).
2. **Find who owns the failing thing.** Listener (`ss -ltnp`), pod event
   (`kubectl describe`), controller event (`kubectl describe application`),
   CI log line, ArgoCD status. Ownership tells you which file to edit.
3. **Change the smallest thing** that could fix it. One variable at a time,
   or you learn nothing from the result.
4. **Wait for readiness, then verify** with the real command
   (HTTPS curl, `kubectl rollout status`, `Synced/Healthy`) — not with hope.
5. **Record it**: error + diagnosis + fix + lesson in `docs/debug-log.md`;
   numbers + command + date in `docs/measurements.md`. No invented incidents.

**Why step 4 is separate:** "I changed it and it should work" is not
verification. The recorded cold-start incident (2026-12-09) looked like a
broken config for ~25 s — it was only an unready controller. The method says
*wait, then judge*, not *panic, then change five things*.

## 2. The real incidents in this repo — re-read as case studies
| Incident (debug-log) | Root cause | Fix | Transferable lesson |
|---|---|---|---|
| `kind create` failed: port 80 in use | system nginx owned host 80 | map 8080/8443 instead; don't kill others' services | read the listener, change the smallest thing |
| node `NotReady` at 16 s | control plane still booting | wait ~35 s, re-check | fresh systems need time; wait then diagnose |
| `kind latest` was alpha | "latest" ≠ stable | pin `v0.33.0` explicitly | pin versions for explainability |
| kind container stopped with PC | local cluster limit | `docker start dockyard-control-plane` | state it as an honest limit |
| controller nodePorts 31500/32105 ≠ tunnel 30080/30443 | tunnel ends mismatched | patch Service nodePorts | a tunnel needs the same number at both ends |
| `*.key` not gitignored | rule covered `.pem` only | add `*.key`, verify by name | check the dangerous file specifically |
| ArgoCD `applicationsets` CRD rejected | annotation > 262144 bytes with client-side apply | apply CRDs `--server-side` | read which object failed; big CRDs need SSA |
| first curl after cold start `000` ~25 s | ingress controller not ready | wait; readiness lag not config bug | started ≠ ready; verify after wait |
Each row is a 30-second story you can tell in an interview — *with the real
error text and the real fix*. That is worth more than any certificate.

## 3. Rebuild from zero — the Week 4 bootstrap (script not written yet; sequence is real)
This is the definition of done for the whole project: git + this doc +
`kind delete cluster` should produce the same platform.

```bash
# 0. tools installed per dockyard-course/02-INSTALL-FREE.md (docker, kubectl, kind, helm, mkcert)
# 1. cluster (config committed)
kind create cluster --config infra/kind/cluster.yaml
# 2. ingress controller + the two nodePorts fix (Lesson 06)
#    kubectl apply -f <official kind ingress manifest>
#    patch Service to nodePort 30080/30443
# 3. TLS: mkcert files regenerated locally, then secret created per namespace
mkcert -install
#    mkcert -cert-file infra/tls/api.pem -key-file infra/tls/api.key api.127.0.0.1.sslip.io
kubectl create namespace dockyard
kubectl -n dockyard create secret tls api-tls --cert=infra/tls/api.pem --key=infra/tls/api.key
# 4. ArgoCD install (CRDs server-side! Lesson 08), then the Application
kubectl apply -f infra/argocd/application.yaml
# 5. proof
kubectl get application -n argocd            # Synced / Healthy
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" \
     -w '\nHTTP %{http_code}\n' 'https://api.127.0.0.1.sslip.io:8443/work?n=3'
# 6. destroy the whole thing and redo: the real demo
kind delete cluster --name dockyard
```
**Definition — runbook:** the step-by-step text above + per-incident actions.
Week 4 must commit it as `docs/RUNBOOK.md` with: deploy, rollback, rotate
TLS secret, restore. The sequence without the ingress controller and secret
steps is exactly the kind of undocumented knowledge this project exists to
eliminate.

## 4. Honest limits — say them before the interviewer finds them
1. **Single-node local kind cluster** — not a real HA production topology.
2. **The cluster dies when the PC stops** — git survives; the runtime doesn't.
3. **No permanent public URL** — `sslip.io` + `cloudflared` are temporary demos.
4. **Host 80/443 are busy** (system nginx) — we use 8080/8443, and the
   automatic HTTP→HTTPS redirect points at 443, so call `:8443` directly.
5. **Image tag in git is updated by hand** today — no CI commit-back/Image
   Updater yet (Lesson 08 problem).
6. **ArgoCD detection takes ~3 min** — no webhook.
7. **TLS secret is manual per namespace** — no SOPS/age yet (Week 2 item open).
8. **Week 3/4 are not built**: no canary, no Prometheus/Grafana/Loki, no
   Trivy/Syft/cosign, no Terraform, no bootstrap script.
Saying these plainly is not weakness; it is engineering credibility — and it
is literally a project rule (AGENTS.md).

## 5. The 3-minute story (practice aloud, then in French)
1. **Problem (15 s):** deploys break users and manual process does not scale
   → a €0 local zero-downtime delivery platform.
2. **Layers, in order (60 s):** app (health/ready/work) → Docker image
   (non-root, multi-stage) → CI tests + SHA image in GHCR → Helm chart →
   kind + ingress/TLS → ArgoCD (git is truth, self-heal). Use the warehouse map.
3. **Live proof (45 s):** commit a values change → OutOfSync → Synced;
   delete pods → self-heal; curl shows `host` + `version` (which pod, which
   commit). Numbers with dates from `docs/measurements.md`.
4. **Incidents (30 s):** one story from the debug-log table — exact error,
   diagnosis, fix, lesson.
5. **Limits + next (30 s):** the 8 limits above; next = Week 3 canary +
   observability, Week 4 security + bootstrap.
**Danger:** reciting tools. Always connect layer → *why it exists* → *proof
it works here*.

## 6. Weekly practice loop (30 min, keeps everything real)
```bash
# 1. wake the world and read its mood
docker start dockyard-control-plane && kubectl get nodes
kubectl get application -n argocd
kubectl get pods -n dockyard,ingress-nginx
# 2. prove the user path
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" -w ' %{http_code}\n' \
     'https://api.127.0.0.1.sslip.io:8443/work?n=3'
# 3. one drill: delete a pod OR change git replicas 2->3->2
# 4. read one debug-log entry aloud and explain it
# 5. git status --short (secrets? .env? tls? uncourse'd docs?)
```
Rotation idea: one week self-heal, next git-push demo, next cold-start
recovery, next CRD reinstall. You should be able to do each without notes.

## 7. Explain back — final questions (answers in your own words, aloud)
1. Walk a request from `:8443` to the JSON response, naming every hop.
2. Why is git, not the cluster, the source of truth?
3. Which parts are genuinely zero-downtime today, and which are only planned?
4. Tell one incident fully: symptom → exact error → diagnosis → fix → lesson.
5. Rebuild the platform on a whiteboard from `kind delete cluster` onward.
6. Which of the 8 limits would you fix first with one week, and why?

## 8. Final checklist (project-understood level)
- [ ] I can rebuild from nothing using only repo files + course 02 instructions
- [ ] Every failure I hit is recorded with its real fix in `docs/debug-log.md`
- [ ] I told the 3-minute story aloud, EN and FR, without reading
- [ ] I can name what is NOT built (Week 3/4) and the order I will build it
- [ ] `docs/COURSE.md` boxes are ticked only where I proved the skill
- [ ] I never claim a measurement that is not in `docs/measurements.md`
