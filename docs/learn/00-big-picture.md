# Lesson 00 — The big picture: what a computer program really does

## Why this lesson exists
Every tool in this project (Docker, Kubernetes, ArgoCD...) exists to solve
one human problem: **a program must answer users, and we must update it
without breaking their experience.** If you do not understand the simple
client→server exchange first, every later tool looks like magic. So we
start from zero: what is a program, what is a request, what is a response.

## 1. A program is a waiter that never sleeps

A **program** is a text file with instructions that the computer executes.
Some programs finish (a calculator), some keep running and wait for
questions (a *server*). Our API is the second kind: it starts, then waits
forever for questions coming over the network.

**Analogy:** a restaurant. The kitchen is the program. A customer (the
*client*) sends an order (the *request*). The kitchen answers with a plate
(the *response*). The kitchen does not know or care who the customer is —
it just answers whatever arrives at its door.

**Definition — server:** a program that listens on a network address and
answers requests.
**Definition — client:** any program that sends a request to a server.
Your browser and `curl` are clients. Our API is a server. Our worker is
also a client (it calls the API).

## 2. HTTP: the language of the conversation

**Definition — HTTP:** a fixed text format for requests and responses on
the web. Every message has three parts:
1. a **method + path** — what you want: `GET /health`
2. **headers** — metadata: who you are, what format you accept
3. an optional **body** — data you send (for `POST` requests usually)

The answer has:
1. a **status code** — a 3-digit number summarising the result
2. headers
3. a **body** — the actual content, often **JSON** (JavaScript Object
   Notation: text that looks like `{"status": "ok"}`)

Status codes you must recognise now (they are a language, not decoration):

| Code | Meaning | When you will see it here |
|---|---|---|
| **200** | OK, everything worked | `/health`, `/work` success |
| **308** | Permanent redirect (go to another URL) | HTTP → HTTPS on ingress |
| **400** | Bad request: *you* sent something wrong | `/work?n=0` |
| **404** | Not found: no such path | typo in URL |
| **500** | Server error: *we* are broken | a crash in code |
| **503** | Service unavailable: nothing can answer | no healthy pods |

**Why this matters:** later, Prometheus will count 5xx responses to decide
whether a deploy is healthy (Lesson 10). A canary release is aborted when
the error rate rises (Lesson 09). All of that is built on this table.

## 3. Network addresses: IP, port, localhost, DNS

**Definition — IP address:** a number identifying a machine on a network,
e.g. `127.0.0.1` (your own machine — also called *localhost*) or
`10.244.0.5` (a container inside the cluster).

**Definition — port:** a number identifying *which program* on that
machine. One machine runs many programs; the port separates them.
Our API listens on port **8000**. `localhost:8000` = "on my own machine,
the program at port 8000". `api:8000` (inside Compose/Kubernetes) = "the
machine named `api`, port 8000".

**Analogy:** IP = street address of a building, port = apartment number.
The postman needs both.

**Definition — DNS:** a system that turns a *name* into an IP address.
You type a name (`api.127.0.0.1.sslip.io`), DNS gives an IP, the network
connects. Compose and Kubernetes run their own tiny DNS so that a service
name like `api` resolves to the right container (Lesson 03/05).

**Why this matters:** at least three bugs in this project were port or DNS
problems (`docs/debug-log.md`: host port 80 busy, node ports mismatched,
`Errno -3` name resolution). You cannot debug what you cannot name.

## 4. The layers of this project, one sentence each

Think of a delivery warehouse. Every row below is one layer; you will study
them in order 01→13.

1. **Application code** — the Python file that answers `/health`, `/ready`,
   `/work` (`apps/api/app/main.py`). The *goods*.
2. **Docker image** — the code frozen together with its exact Python
   version and libraries, so it runs identically everywhere. The *sealed box*.
3. **Docker Compose** — runs api + worker together on one machine with a
   private network. The *small local delivery depot*.
4. **Tests + CI** — a robot (GitHub Actions) runs tests on a clean machine
   and publishes the image to GHCR (GitHub's image shelf). The *quality
   inspector + labeled shelf*.
5. **Kubernetes (kind)** — the manager keeping 2 copies running, restarting
   broken ones. The *warehouse floor manager*.
6. **Ingress + TLS** — one public door by hostname, encrypted. The *front desk
   with a lock*.
7. **Helm** — a form with blanks so the same app can be customised
   (2 copies in dev, 5 in prod) without copying YAML.
8. **git + ArgoCD** — the paper with the desired state; ArgoCD re-reads it
   and repairs any drift. The *instructions board that rules the floor*.
9. **Canary releases** (future) — send 10% of users to a new version, watch
   numbers, abort if they go bad. The *tasting spoon before the whole plate*.
10. **Observability** (future) — metrics, logs, alerts, SLO. The
    *cameras and alarms*.
11. **Terraform** (future) — the same declarative idea applied to GitHub
    settings: repo, branch protection, secret. The *paper for the building
    itself*.
12. **Security supply chain** (future) — scan the image (Trivy), list its
    ingredients (Syft), sign it (cosign). The *ingredient label + seal*.
13. **Operate + explain** — rebuild from zero, debug calmly, state honest
    limits. The *final exam*.

**One sentence to memorise:** *git is the paper; everything else is
machines that follow the paper.*

## 5. The journey of one change (the heart of the project)

You edit `apps/api/app/main.py`, then:

1. `git push` sends the commit to GitHub.
2. GitHub Actions starts on a clean machine: installs dependencies, runs
   `pytest`. If a test fails, **stop here** — nothing is published.
3. If tests pass, it builds the Docker image and pushes it to GHCR with two
   tags: `latest` and the commit SHA (e.g. `b89e2d60...`).
4. Someone (or a robot) updates the image tag in `charts/dockyard/values.yaml`
   and commits that. **GitOps needs the tag in git.**
5. ArgoCD, inside the cluster, pulls the repo every few minutes, sees the
   new tag, and syncs: Kubernetes starts new pods, removes old ones
   gradually (`maxUnavailable: 0`).
6. A user's request arrives at the laptop port 8443 → node port 30443 →
   nginx ingress → Service `api` → one healthy pod → `/work` answer.

You will prove each arrow in a later lesson. That is the project.

## 6. The repo map (open a terminal and look)

```
apps/        -> application code (api, worker)
charts/      -> Helm chart (Kubernetes forms + values)
infra/       -> kind cluster config, ArgoCD Application, TLS files (gitignored)
.github/     -> CI workflow
docs/        -> proof: measurements, debug log, ADRs, this course
compose.yaml -> local two-container setup
ROADMAP.md   -> plan and honest status
```

```bash
ls
git log --oneline -12   # history = one idea per commit (small, explainable)
cat ROADMAP.md          # what is built vs not built, honestly
git remote -v           # where the paper is published
```

## 7. Break nothing — but find your gaps
Write down three words from this page you could not explain to a friend.
Those are your targets; later lessons close them. Example: "I cannot
explain what a digest is" → Lesson 04/12.

## 8. Explain back (answers below)
1. What is the difference between a client and a server?
2. What does status code 400 say, and does it blame you or the server?
3. Why is `localhost:8000` different from `api:8000`?
4. In what order does a change travel from your editor to a user?

**Model answers:**
1. Client sends requests; server listens and answers. The same program can
   be both (our worker is a client of the api).
2. 400 = bad request; the *caller* sent something invalid (e.g. `n=0`).
   500 would blame the server.
3. `localhost` is your own machine; `api` is a DNS name that only exists
   inside Compose/Kubernetes networks.
4. edit → push → CI tests → image to GHCR → tag committed to git → ArgoCD
   syncs → Kubernetes rolls pods → user request served.

## 9. Checklist
- [ ] I can explain client/server/request/response without jargon
- [ ] I know the 5 status codes in the table and who is at fault for each
- [ ] I can explain IP vs port vs DNS with the building/apartment analogy
- [ ] I can say the 13 layers in order, at least roughly
- [ ] I can draw the 6-step journey of a change on paper
