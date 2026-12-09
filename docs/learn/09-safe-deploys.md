# Lesson 09 — Safe deploys: canary, analysis, rollback (Week 3, NOT built yet)

> Honest status: this lesson teaches the design. Almost none of it exists in
> the repo yet — it is ROADMAP Week 3. Do not claim it in interviews until
> the demo in §5 really ran. What *does* exist: Deployment rolling update
> with `maxSurge: 1, maxUnavailable: 0` (Lesson 05).

## 1. Concept
A normal rollout replaces all copies quickly. A **canary** release sends a
small slice of traffic (e.g. 10%) to the new version first. An **analysis**
job watches error rate + latency on that slice. Good → promote (more
traffic → 100% new). Bad → **abort**: traffic back to 100% old, old version
never stopped serving. Users never meet the bad version.

## 2. Words
Canary, stable version, analysis, abort/promote, rollback, weight (traffic %).

## 3. Where it will live (future, per ROADMAP + course lesson 10)
Two options to choose and justify in Week 3:
- **Argo Rollouts**: Rollout object instead of Deployment, two Services
  (stable/canary), built-in analysis steps. Richest, more moving parts.
- **nginx ingress canary annotations**: `canary: "true"`, `canary-weight: "10"`
  on a second Ingress — simpler, manual analysis logic.
Either way the image tag still comes from git (Lesson 08 problem), and the
analysis needs metrics (Lesson 10) — that dependency order is the design.

## 4. Commands that exist TODAY (native rollback path)
```bash
kubectl rollout status deploy/api -n dockyard
kubectl rollout history deploy/api -n dockyard
kubectl rollout undo deploy/api -n dockyard        # manual emergency brake
kubectl get application -n argocd                  # then git must agree (Lesson 08)
```
Note the trap: `rollout undo` changes the cluster but git still says the
old tag → ArgoCD self-heal will fight you back. Real fix = revert the tag
**in git**, let GitOps roll it (or pause sync deliberately, then fix git).

## 5. The future demo (ROADMAP definition of done, Week 3)
Push an image whose `/ready` fails after 10 seconds → canary analysis fails
→ rollout aborts → old version keeps serving. Screenshot the graph =
evidence. Until that ran: **not built**.

## 6. Explain back
Q: Why is stable never scaled down before analysis? A: if analysis fails we
must return traffic instantly; the old version IS the fallback.
Q: Canary vs rolling update? A: rolling replaces copies (no traffic
weight, no analysis); canary weights real traffic + judges with metrics.

## 7. Checklist
- [ ] I can draw 100% old → 90/10 → promote or abort, from memory
- [ ] I ran `rollout history` and can find revision + image per entry
- [ ] I can explain why metrics (Lesson 10) must exist before canary analysis
- [ ] I know `rollout undo` alone fights GitOps — git revert is the real rollback
