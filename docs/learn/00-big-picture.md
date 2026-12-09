# Lesson 00 — The big picture (before any tool)

## 1. Concept
A **program** waits and answers **requests**. You (client) send a question
by HTTP, the program (server) sends back a response + a status code
(`200` = ok, `400` = your question is bad, `500` = server broken).
Everything in this project exists to deliver that answer safely, updated
by git, even when things break.

Warehouse analogy — memorize this map:

| Warehouse | Real thing | Lesson |
|---|---|---|
| Goods | app code (`apps/api`) | 01 |
| Sealed box, same everywhere | Docker container | 02–03 |
| Quality check + labeled shelf | CI tests → image in GHCR | 04 |
| Warehouse manager (keeps boxes running) | Kubernetes | 05–07 |
| Instruction paper, re-read every minute | git + ArgoCD | 08 |
| Cameras + alarm | Prometheus/Grafana/Loki | 10 (future) |

One sentence: **git is the paper; everything else follows the paper.**

## 2. Words
Client, server, request, response, HTTP, status code, localhost, port.

## 3. Our project
Top level of this repo: `apps/` (code), `charts/` (Kubernetes form),
`infra/` (cluster + ArgoCD + TLS), `.github/` (CI robot), `docs/` (proof).
Open `README.md` and `ROADMAP.md`: what is promised, what is honest limits.

## 4. Commands (look only, break nothing)
```bash
ls              # see the top-level map with your own eyes
git log --oneline -12   # project history = one idea per commit
```

## 5. Break it
Nothing to break. Instead find one thing you cannot explain yet. That is
your personal to-learn list — lessons below will remove items from it.

## 6. Explain back
Q: Correct order when code changes?
A: edit code → `git push` → CI tests + builds image → image to GHCR →
ArgoCD reads git → Kubernetes runs new version → user sees it.
Q: Why is there a manager (Kubernetes) at all?
A: one computer process dies easily; the manager keeps N copies running
and replaces broken ones automatically (Lesson 05 proves it).

## 7. Checklist
- [ ] I can draw client → ingress → Kubernetes → pod → app on paper
- [ ] I can name the repo folders without looking
- [ ] I can say the 14 layers (00–13) in order, roughly
