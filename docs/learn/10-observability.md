# Lesson 10 — Observability: see before you fix (Week 3 — mostly not built)

> **Honest status:** no Prometheus/Grafana/Loki in the cluster yet, and
> `apps/api` does not expose `/metrics`. Today's tools are `kubectl logs`,
> `describe`, `top`. This lesson teaches the full model + the manual skills
> you must have *before* automating them.

## Why observability exists (the problem)
When users say "it is slow/broken", you need three answers fast:
**Is it broken?** (numbers) · **What exactly happened?** (events) · **Where
in the journey?** (trace). Without them you are guessing under pressure.

**Definition — observability:** the ability to answer questions about a
running system *from its outside signals*, without modifying it.

**The three signals (definitions + examples):**
- **Metrics** — numbers over time: request count, error count, latency
  percentiles, CPU. Cheap to store, perfect for graphs and alerts.
  *Example:* 5xx responses per second over 5 minutes.
- **Logs** — timestamped text events: one line per decision/error.
  Rich detail, expensive to search at scale.
  *Example:* `error URLError: name resolution` from the worker (Lesson 03).
- **Traces** — one request's path across services with timings. Not needed
  for our two-service demo; mention it exists and say why we skip it.

**Rule to memorize:** metrics tell you **that** it broke; logs tell you
**why**; traces tell you **where**.

## 1. The metric vocabulary (learn these precisely)

**Definition — counter:** a number that only increases (total requests,
total errors). The raw value is meaningless alone; you need its *rate*.
**Definition — gauge:** a number that goes up and down (current memory,
in-flight requests).
**Definition — histogram:** buckets of observed values (request durations);
used to compute percentiles.

**Definition — percentile (p95):** the value below which 95% of requests
fall. p95 latency 300 ms = 95% of requests faster than 300 ms. Why p95 and
not average? Averages hide pain: 99 fast requests + 1 ten-second request
average fine, but one user suffered.

**Definition — Prometheus:** the metrics database + scraper. It **pulls**
(`scrape`) an HTTP endpoint (`/metrics`) on each target every N seconds and
stores time series. Our api does not expose `/metrics` yet — Week 3 work.

**Definition — PromQL:** Prometheus query language.
**Definition — `rate(counter[5m])`:** per-second increase of a counter,
averaged over the last 5 minutes. Why the window? A counter spike from one
single request is noise; a window smooths it into a meaningful rate.
Example: `rate(http_requests_total{status=~"5.."}[5m])` = 5xx errors per
second over 5 minutes. `{status=~"5.."}` filters label values by regex.

**Definition — Grafana:** the dashboard/graph front-end over Prometheus
(and Loki). Dashboards are JSON files — commit them to git so they are
reproducible (Week 3 ROADMAP explicitly requires this).

**Definition — Loki:** log storage + query engine, cheap because it indexes
labels, not full text. Queried with LogQL. One documented query is the
Week 3 deliverable (example idea:
`{namespace="dockyard", app="api"} |= "error"`).

**Definition — alert:** a rule evaluated on metrics that fires a
notification (or action). Week 3 alerts: pod CrashLooping, high 5xx rate,
readiness failing. An alert without a runbook line is incomplete.

**Definition — SLI / SLO / error budget:**
- **SLI** = measured indicator: "99.4% of requests succeeded this week".
- **SLO** = the promise: "99.9% availability, p95 latency < 300 ms".
- **error budget** = allowed failure: 0.1% of a month ≈ 43 minutes down.
When the budget burns fast, alerts fire *before* the promise is broken —
that is why SLOs beat naive thresholds.

## 2. What our project has today (manual observability, learn it for real)

```bash
kubectl get pods -n dockyard -w
# Pending -> ContainerCreating -> Running; RESTARTS column counts restarts
```
Reading rule: high/rising `RESTARTS` = instability; `CrashLoopBackOff` with
backoff times growing = repeated death — go to logs.

```bash
kubectl logs -n dockyard -l app=api --tail=20
kubectl logs -n dockyard -l app=api --previous
```
**Definition — `--previous`:** logs of the *previous* container instance in
the same pod. Use it when the current container just restarted: the crash
message is in the dead instance's logs. Missing this flag is why people say
"the logs are empty" about a crashlooping pod.

```bash
kubectl describe pod -n dockyard -l app=api
```
This is where probe failures and scheduling problems live (Lesson 05):
events like `Readiness probe failed: HTTP probe failed with statuscode 500`
or `Liveness probe failed: ... connection refused`, with counts and times.

```bash
kubectl top pod -n dockyard
```
CPU/memory usage vs requests/limits. No values? metrics-server not
installed — an honest "not available" rather than invented numbers.

Our app's own signals: `/health` `uptime_s` (restart detector) and `/work`
`host`+`version` (which pod/build answered) — API-level observability
already built in Lesson 01.

## 3. The Week 3 plan (future commands; not runnable today)
1. Add `/metrics` to the api (prometheus-client) — a few counters/histograms.
2. Install kube-prometheus-stack (Prometheus + Grafana + Alertmanager) via Helm.
3. Scrape the api; commit one Grafana dashboard JSON to git.
4. Install Loki + promtail; document one LogQL query in `docs/`.
5. Add three alerts and one SLO in numbers, with runbook lines.
6. Status page: live version (from `/work`/ConfigMap), health, uptime,
   error rate, last deploy. Screenshots only from real runs.

Until each item ran: "not built". No invented graphs (project rule).

## 4. Break it / watch it (safe drill available NOW)
```bash
kubectl delete pod -n dockyard -l app=api      # with `kubectl get pods -w` open
```
Observe the states, restart counts, and probe events in `describe`. Then
look at `--previous` logs of a restarted pod. This is exactly the workflow
alerts will automate later — learn the manual one first, or the automated
one will hide the truth from you.

## 5. Explain back — model answers
1. **Metrics vs logs?** "That it broke" vs "why it broke" (counts/graphs vs
   detailed events).
2. **Why does `rate()` need a window?** Counters only increase; dividing by
   a time window turns them into meaningful per-second rates and smooths noise.
3. **SLO vs alert?** SLO = the promise with numbers; an alert is the scream
   when the SLO (or its error budget burn rate) is at risk.
4. **What does `--previous` give you that `logs` does not?** The logs of the
   dead container instance — where crash messages usually are.
5. **What is missing in our project today?** `/metrics`, Prometheus, Grafana,
   Loki, alerts, SLO, status page — all Week 3, all honestly not built.

## 6. Checklist
- [ ] I can define metrics/logs/traces and counter/gauge/histogram
- [ ] I can write `rate(...[5m])` and explain the window
- [ ] I can define SLI, SLO, error budget with our numbers
- [ ] I used `logs --previous` and found a probe failure via `describe`
- [ ] I know exactly what Week 3 must add, and that none of it exists yet
