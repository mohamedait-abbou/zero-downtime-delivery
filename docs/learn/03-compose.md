# Lesson 03 — Docker Compose: two programs, one private network, one command

## Why Compose exists (the problem)
Running containers by hand gets old fast: `docker run` flags, remembering
ports, creating a network, starting api *before* worker, restarting things
in the right order. And on restart, the private network disappears.
**Definition — Docker Compose:** a tool that reads one YAML file describing
several services, then builds, networks, starts and stops them together.

**Analogy:** instead of wiring every appliance by hand, you draw one
diagram of the kitchen; `docker compose up` plugs everything in the right
order; `docker compose down` unplugs it all and removes the wiring.

**Definition — YAML:** a human-friendly config format. Indentation =
structure (spaces only, never tabs). `key: value` pairs; lists start with
`- `. A wrong indent changes meaning silently — read YAML slowly.

## 1. The concepts you must own

**Definition — service (in Compose):** a named container recipe inside
`compose.yaml` (`api`, `worker`). Compose builds/runs one container per
service (unless scaled).

**Definition — network (Compose):** a private virtual network Compose
creates for your project. Containers on it can reach each other by
**service name**, not by IP (IPs change; names are stable).

**Definition — DNS in Compose:** Docker runs a tiny DNS server for that
network. `api` resolves to the api container's IP. This is why the worker's
default `API_URL=http://api:8000` works. From **your laptop**, `api` does
not exist — only the published host port (`localhost:8000`) does.
Two doors, one program: that is the whole trick.

**Definition — port mapping `"8000:8000"`:** `hostPort:containerPort`.
Left = your machine, right = inside the container. Many containers may
each use container port 8000; host ports must be unique.

**Definition — environment injection:** values passed into the container
at start (Compose `environment:`) instead of being written in code. Same
image, different behaviour per environment — exactly why `APP_VERSION` and
`API_URL` are env vars (Lesson 01).

**Definition — `depends_on`:** start-order control.
- Plain list form waits only for the container **to start** (useless for
  readiness — a program can start and crash).
- `condition: service_healthy` waits until the **healthcheck** passes
  (Lesson 02). This is the correct form for a dependency.

## 2. Read `compose.yaml` line by line

```yaml
services:
```
Top-level list of services. (Modern Compose needs no `version: "3"` line.)

```yaml
  api:
    build: ./apps/api
    image: dockyard-api:dev
```
`build:` points at the folder containing the Dockerfile; Compose builds it
(with the same cache rules, Lesson 02). `image:` names the result locally.

```yaml
    environment:
      APP_VERSION: dev
```
Passed into the container; FastAPI reads it via `os.getenv` (Lesson 01).
Change this line → restart → `/work` answers a different version. Proof
that configuration is external.

```yaml
    ports:
      - "8000:8000"
```
Publishes container 8000 to host 8000 — your laptop's door.

```yaml
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
```
Asks `/health` every 10 s from inside the container; 3 timeouts = unhealthy;
5 s grace at start. Note this **duplicates** the Dockerfile HEALTHCHECK —
and duplication is a real thing to notice: Compose settings here override
the image's healthcheck for this stack. The image stays reusable; Compose
tunes behaviour.

```yaml
  worker:
    build: ./apps/worker
    image: dockyard-worker:dev
    environment:
      API_URL: http://api:8000
      INTERVAL_S: "5"
```
`API_URL` uses the **service name** `api` — internal DNS. Values are
strings: `"5"` (worker converts with `float(...)`). YAML would read bare
`5` as a number, also fine, but quoting avoids surprises.

```yaml
    depends_on:
      api:
        condition: service_healthy
```
Worker starts only after api's healthcheck passes. Observed order in the
real run: `api Waiting → Healthy → worker Starting`. Without this,
the worker would spam DNS errors for the first seconds — noisy but
survivable, thanks to its try/except (Lesson 01).

## 3. Commands — the full lifecycle, and how to read the output

```bash
docker compose up --build -d
```
`up` = create network + build images + start services; `--build` forces a
fresh build (otherwise stale images hide code changes — a classic trap);
`-d` = background (detached).

Expected log messages, in this order:
```
 ✔ Network delivery-platform_default   Created
 ✔ Container delivery-platform-api-1   Healthy
 ✔ Container delivery-platform-worker-1 Started
```
Notice the container names get a project prefix (`delivery-platform-`) from
the folder name. `docker ps` shows them.

```bash
docker compose ps
```
Table: api `(healthy)`, worker `Up`. Service state vs container state:
Compose aggregates but the truth is the container's health.

```bash
docker compose logs worker
# ok status=200 body={"processed":1,"host":"...","version":"dev"}   every ~5s
```
`host` here is the **api container's** hostname (the worker calls the api;
the api reports *its* host). This is how you know which side answered.

```bash
curl -s localhost:8000/work?n=3      # from the laptop door
docker compose exec api python -c "import socket;print(socket.gethostname())"
docker compose exec worker python -c "import urllib.request;print(urllib.request.urlopen('http://api:8000/work?n=1').read().decode())"
```
**Definition — `exec`:** run a one-off command *inside* a running service's
container. Useful to prove DNS: from inside the worker, `api:8000` works;
from your laptop it would not.

## 4. Break it — the Month-1 demo (recorded in measurements 2026-11-19)

```bash
docker compose stop api
docker compose logs --tail=10 worker
```
Expected worker line:
```
error URLError: <urlopen error [Errno -3] Temporary failure in name resolution>
```
**Why Errno -3, not "connection refused"?** Because the api *container* is
stopped, so the Compose network removes the DNS record for the name `api`.
DNS fails before any connection is attempted. This distinction is a real
interview-quality detail: refused = address exists but nobody listens;
name resolution failure = address itself disappeared.

```bash
docker compose start api
docker compose logs --tail=5 worker
# ok status=200 ...  -> recovered. Did the worker restart? No: docker compose ps shows same start time.
```
**Lesson:** failure of one service did not spread. The worker loop caught
the error (Lesson 01), Compose DNS came back, traffic resumed alone. This
is *fault isolation* — the first rung of the "zero-downtime" ladder.

```bash
docker compose down          # stop + remove containers + network
docker compose down -v       # also remove named volumes (we have none here)
```

## 5. Explain back — model answers
1. **Why `api:8000` inside and `localhost:8000` outside?** Service-name DNS
   exists only on the Compose network; the published host port is the only
   door from your laptop.
2. **Why `condition: service_healthy` instead of plain `depends_on`?**
   Plain form waits for *start*, which proves nothing; healthy waits for
   the actual readiness promise.
3. **Why did stopping api produce a DNS error instead of a refused
   connection?** Stopping the container removes its DNS record; the name
   vanishes before a connection can be attempted.
4. **Did the worker crash when the api died? Explain.**
   No: `try/except` caught it, logged it, slept, retried; recovery was automatic.
5. **What does `--build` prevent?** Silently running a stale image after
   editing code.

## 6. Checklist
- [ ] I can define service, network, DNS name, port mapping, env injection
- [ ] I can explain healthcheck + `condition: service_healthy` precisely
- [ ] `docker compose up --build -d` starts api healthy before worker
- [ ] I saw `ok status=200` in worker logs and the correct `host`/`version`
- [ ] I did the stop/start drill and can explain Errno -3 vs refused
- [ ] I can run `docker compose exec` and explain what "inside" means
