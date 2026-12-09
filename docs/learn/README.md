# Learn Dockyard from zero — full professor guide

Every lesson is written for someone who knows **nothing** yet. Nothing is
summarised into jargon: each file explains **why the thing exists**, then
**defines every word**, then **shows the concept with an example**, then
**reads your real project files line by line**, then gives **commands with
expected output explained**, then a **safe break-it drill**, then
**questions with model answers**, then a **checklist**.

Read in numeric order. One lesson ≈ 30–45 minutes. Do not skip 00–08 even if
they look familiar: they are the foundation of everything after.

**Rule:** a lesson is done only when you can explain it aloud without
looking. Copy-pasting is not learning. Run every command, read every output,
break things only in this local environment.

## The lessons, in order

| # | Lesson | One-line promise | Build status |
|---|---|---|---|
| 00 | `00-big-picture.md` | client/server, HTTP, ports/DNS, the 13 layers, journey of a change | concept |
| 01 | `01-the-app.md` | Python + FastAPI from zero; `/health` `/ready` `/work`; the worker loop | built |
| 02 | `02-docker.md` | why containers; image/container/layer; every Dockerfile line | built |
| 03 | `03-compose.md` | two services, private DNS, health-gated startup, failure isolation | built |
| 04 | `04-tests-ci.md` | assertions/exit codes; every CI line; SHA tags; GHCR; token safety | built, green |
| 05 | `05-kubernetes.md` | pod/deployment/service/endpoints; the three probes; resources; self-healing | built |
| 06 | `06-ingress-tls.md` | front door by hostname; kind port tunnel; mkcert; TLS secret; secrets hygiene | built |
| 07 | `07-helm.md` | form vs filled answers; render/diff; chart vs app version; silent defaults | built |
| 08 | `08-gitops-argocd.md` | drift, sync, prune, selfHeal; every Application field; the CRD bug; both demos | built 2026-12-09 |
| 09 | `09-safe-deploys.md` | canary → analysis → promote/abort; the GitOps rollback trap | **Week 3, not built** |
| 10 | `10-observability.md` | metrics vs logs; PromQL; SLO; today's manual kubectl skills | **Week 3, not built** |
| 11 | `11-terraform.md` | declarative infra; provider/state/plan; GitHub settings as code | **not built** |
| 12 | `12-security.md` | supply chain; Trivy/Syft/cosign; what already protects this repo | **Week 4, mostly** |
| 13 | `13-operate-explain.md` | debug method; rebuild-from-zero; honest limits; 3-min story | ongoing |

## How the lessons connect (the dependency chain)
00 → 01 (the program) → 02 (pack it) → 03 (run two together) → 04 (gate and
publish) → 05 (let a manager run copies) → 06 (one locked front door) →
07 (templatise the forms) → 08 (git becomes the boss) → 09 (deploy safely)
→ 10 (see it) → 11 (manage the world outside) → 12 (prove what ships) →
13 (operate and explain it).

Note the forced order in Week 3: **10 before 09**. Canary analysis needs
metrics; building the canary first would be guessing.

## Companion documents (read after the matching lesson)
- `docs/WALKTHROUGH.md` — plain-language recap of the real build sessions
- `docs/CI-EXPLAINED.md` — extra CI line-by-line commentary
- `docs/measurements.md` — every number, with date + command (the only
  source of truth for "how fast/how big/how many")
- `docs/debug-log.md` — every real failure, diagnosis, fix, lesson
- `docs/COURSE.md` — your tick-box progress map, linked to these lessons
- `ROADMAP.md` — built vs not built, week by week
- `/home/mhd/dockyard-course/` — the original course this follows (00–17)

## Weekly practice, once all foundation lessons are done
`13-operate-explain.md` §6 has the 30-minute loop (wake cluster, prove user
path, one drill, one incident aloud, git status). Rotate the drill weekly so
none of it becomes theoretical.
