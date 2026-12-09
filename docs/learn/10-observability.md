# Lesson 10 — Observability: metrics, logs, alerts (Week 3, NOT built yet)

> Honest status: no Prometheus/Grafana/Loki in the cluster yet (Week 3 todo).
> Today you observe with `kubectl logs/describe` by hand — this lesson
> teaches what the automated stack will replace, and why.

## 1. Concept
You cannot fix what you cannot see. Three signals:
- **Metrics**: numbers over time (request count, error %, latency) — for graphs/alerts.
- **Logs**: timestamped text events — for "what exactly happened".
- **Traces** (later/optional): one request's journey across services.
Rule: metrics tell you *that* it broke; logs tell you *why*.

## 2. Words
Scrape (Prometheus pulls `/metrics`), PromQL (query language), `rate()`
(per-second average over a window — a counter only means something *over time*),
dashboard (saved graphs, committed as JSON), alert, **SLO** (promised
quality in numbers, e.g. 99.9% of requests succeed, p95 latency < 300ms).

## 3. Our project today vs Week 3 plan
Today: `kubectl logs -n dockyard -l app=api`, `kubectl describe` events,
`/health` uptime, `/work` host+version fields. Manual, works, does not scale.
Week 3 plan (ROADMAP): api exposes `/metrics` (does **not** exist yet —
check `main.py`, Lesson 01) → Prometheus scrapes it → Grafana dashboard
JSON committed to git → Loki collects pod logs (one documented LogQL query)
→ alerts: pod CrashLoop, high 5xx rate, readiness failing → status page
shows live version/health/uptime/error rate/last deploy.

Example future query to understand (not run yet):
`rate(http_requests_total{status=~"5.."}[5m])` = 5xx errors per second,
averaged over 5 minutes. The `[5m]` window is not decoration: instant
rates on counters are meaningless spikes.

## 4. Commands (today's manual observability — learn these for real)
```bash
kubectl get pods -n dockyard -w                 # states, restarts, age
kubectl logs -n dockyard -l app=api --tail=20   # what pods said
kubectl logs -n dockyard -l app=api --previous  # what it said BEFORE dying
kubectl describe pod -n dockyard -l app=api     # probe failures live here
kubectl top pod -n dockyard                     # CPU/mem vs requests/limits (Lesson 05)
```

## 5. Break it / watch it
Delete a pod (Lesson 05) while watching `-w`: see Pending→ContainerCreating
→Running, restarts count, probe events in describe. That sequence is
exactly what metrics/alerts will formalize later.

## 6. Explain back
Q: Metrics or logs for "error rate spiked at 14:03"? A: metrics (graph),
then logs at 14:03 for the why. Q: Why `rate()` needs a window?
A: counters only ever increase; rate = increase ÷ time window.
Q: SLO vs alert? A: SLO = the promise; alert = the scream when promise breaks (or is about to burn budget).

## 7. Checklist
- [ ] I can find probe failures with `describe` and old logs with `--previous`
- [ ] I can explain rate()+window and write one SLO for this api in numbers
- [ ] I know `/metrics`, Prometheus, Grafana, Loki are Week 3 — not installed
- [ ] I can name the 3 roadmap alerts and what each watches
