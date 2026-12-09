# Lesson 09 — Safe deploys: canary, analysis, abort, rollback (Week 3 — designed, not built)

> **Honest status (say it exactly like this in an interview):** this lesson
> is the design for ROADMAP Week 3. There is **no canary in the repo yet**.
> What exists today: Deployment rolling update with `maxSurge: 1,
> maxUnavailable: 0` (Lesson 05) and `kubectl rollout undo` (this lesson).
> Do not claim the demo in §5 until it really ran and was recorded.

## Why canary exists (the problem)
A rolling update (Lesson 05) replaces *all* pods quickly. It protects
availability (new pod must be Ready before an old one leaves) but **not
quality**: if the new version answers 200 on `/ready` yet returns garbage,
or is slow, every user gets the bad version before anyone notices. Rollback
is reactive; users were already hurt.

**Definition — canary release:** send a small slice of real traffic (e.g.
10%) to the new version, judge it with numbers, then promote or abort.
Named after the canary in a coal mine: the small bird feels danger before
the miners do.

**Definition — stable version:** the current known-good version, kept
running during analysis. **Definition — promote:** increase the new
version's weight (10% → 50% → 100%). **Definition — abort:** send 100%
back to stable immediately. The stable version is never scaled down before
analysis passes — because rollback must be instant.

**Analogy:** tasting one spoonful of a new sauce before serving it to every
customer. If it is bad, you throw out the spoon, not the restaurant.

## 1. The loop, step by step (memorize this diagram)
```
all traffic ──► stable (v1)
                 ▲
new image v2 ──► canary 10% ──► analysis runs (error rate, latency)
                                   │
                    ┌──────────────┴──────────────┐
                 numbers OK                  numbers bad
                    │                              │
             promote 10→50→100            abort: 100% back to stable
             v2 becomes stable            v1 kept serving the whole time
```
**Definition — analysis:** an automated check (job/query) that watches the
canary's **error rate** and **latency** (p95) for a fixed window, then
returns pass/fail. Metrics are mandatory — analysis without metrics is
guessing (hence Lesson 10 first).

**Definition — rollback:** returning to the previous *known* version.
Manual form: `kubectl rollout undo`. Automated form: abort/promote logic
above.

## 2. Two implementation options (choose and justify in Week 3)
**Option A — Argo Rollouts (recommended for the story):**
replace `Deployment` with a `Rollout` object, two Services (`stable`,
`canary`), and a `steps:` list (`setWeight: 10`, `pause`, `analysis`).
Argo Rollouts owns traffic weighting and analysis. More moving parts, but
it is *the* tool for this job and demonstrates the full loop natively.

**Option B — nginx ingress canary annotations:**
run the canary as a second Deployment + Service + Ingress with
`nginx.ingress.kubernetes.io/canary: "true"` and
`canary-weight: "10"`. Simpler (already have nginx), but analysis is manual
and abort/promote means editing/removing annotations. Good for a first
taste, weaker narrative for "auto-rollback".

Either way, two hard dependencies remain: the image tag must be in git
(Lesson 08 image-tag problem) and metrics must exist (Lesson 10).

## 3. What exists TODAY — the manual brake, and its GitOps trap

Commands (real, runnable now):
```bash
kubectl rollout status deploy/api -n dockyard
kubectl rollout history deploy/api -n dockyard
# revision 2 ... image=.../api:<sha>   <- each revision remembers its image
kubectl rollout undo deploy/api -n dockyard      # emergency brake RIGHT NOW
```
The trap: ArgoCD selfHeal (`prune+selfHeal`, Lesson 08) compares the cluster
with git and **rolls you forward again**, because git still names the new
tag. So the manual `undo` is only a temporary brake. The durable rollback is
a **git revert of the tag** — ArgoCD then rolls the cluster back
permanently. Correct sequence for a real incident:

1. Decide: user impact now? → `kubectl rollout undo` to stop bleeding.
2. Immediately revert the tag **in git** and push (durable truth).
3. Confirm `Synced/Healthy` and that `/work` reports the old version.
4. Write the incident in `docs/debug-log.md`.

If you only do step 1, GitOps will fight you. That is not a bug; that is
the model working.

## 4. Preparations that exist or are missing
| Needed for canary | Status 2026-12-09 |
|---|---|
| healthy Deployment, 2 replicas | **exists** |
| readiness endpoint to fail on purpose | **exists** (`/ready` always true today; a bad image can change that) |
| image tag in git | **exists, but updated by hand** |
| error-rate/latency metrics | **missing → Lesson 10 first** |
| Argo Rollouts or canary annotation | **missing → Week 3** |
| automated analysis + abort | **missing → Week 3** |

## 5. The Week 3 demo (definition of done — NOT run yet)
1. Build/publish an image whose `/ready` starts failing after 10 s (or whose
   `/work` returns 500s).
2. Start a canary at 10%; analysis watches error rate/latency.
3. Analysis fails → rollout aborts → **100% old version keeps serving**.
4. Screenshot the graph and record numbers + commands in
   `docs/measurements.md`; write lessons in `docs/debug-log.md`.
Until steps 1–4 happened: say "designed, not built". No fake screenshots.

## 6. Explain back — model answers
1. **Canary vs rolling update?** Rolling replaces pods with readiness
   gating and no traffic weighting or quality analysis; canary weights real
   traffic and judges it with metrics before promotion.
2. **Why keep stable running during analysis?** Abort must be instant; the
   fallback must already be healthy and serving.
3. **What does analysis measure, and why those two?** Error rate (correctness)
   and latency (performance) — the two ways users feel a bad release.
4. **Why is `rollout undo` alone wrong in GitOps?** SelfHeal restores git's
   version on the next reconcile; revert the tag in git for a durable rollback.
5. **Which must come first, metrics or canary?** Metrics. Analysis is a
   function of metrics; without them you are guessing.

## 7. Checklist
- [ ] I can draw the loop: stable ← canary 10% → analysis → promote/abort
- [ ] I can explain why stable is never scaled down early
- [ ] I ran `rollout history` and can read revision → image
- [ ] I can explain the GitOps trap and the 4-step incident sequence
- [ ] I know this is **not built yet**, and I will say so honestly
