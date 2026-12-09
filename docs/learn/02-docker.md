# Lesson 02 — Docker: why nothing works "on my machine" and how images fix it

## Why Docker exists (the problem, stated honestly)
Our Python app needs: Python 3.12, FastAPI 0.115.6, Uvicorn, the right
system libraries, the right environment variables. On your laptop that
combination exists *by accident of history*. On a colleague's laptop, or a
CI server, or a Kubernetes node, it does not. Result: "works on my machine".

**Definition — Docker:** a tool that packs a program **plus its entire
environment** into one artifact that runs identically anywhere Docker runs.

**Definition — container:** a running instance of that artifact, isolated
from the rest of the machine (its own filesystem view, network namespace,
processes), sharing the host kernel (unlike a virtual machine, so it is
light and starts in milliseconds).

**Analogy:** a shipping container. Goods inside are packed once; cranes,
ships and trucks do not care what is inside; the box fits every port.

## 1. Image, container, layer — three words to never confuse

| Word | Definition | Example here |
|---|---|---|
| **Image** | frozen, read-only blueprint: files + start command | `dockyard-api:dev` |
| **Container** | one running (or stopped) copy of an image | the process answering `:8000` |
| **Layer** | one saved filesystem step of an image, cached and reused | "copy requirements + pip install" |

**Definition — registry:** a server that stores images so other machines
can download them by name. Ours is **GHCR** (GitHub Container Registry).

**Definition — tag:** the part after `:` in an image name, a human label
for a specific build: `dockyard-api:dev`. Tags can be moved (bad);
**digests** (`@sha256:...`) cannot (good). We use commit SHAs as tags, not
just `latest`, because `latest` lies — it points to different bits over
time (Lesson 04/12).

**Layers — why you should care (this affects build speed daily):**
Docker builds the Dockerfile top to bottom. Each instruction creates a
layer. If the input of a layer did not change, Docker reuses the cached
layer. So the order of instructions is a performance decision, not style.

**Example:** if you copied *all* code first and then ran `pip install`,
every tiny code edit would invalidate the pip layer and reinstall
everything (minutes). Our Dockerfile copies `requirements.txt` **first**,
installs, *then* copies code — so dependency installation stays cached.
That single decision is the "why" behind line 8.

## 2. Dockerfile = recipe; image = cooked result

**Definition — Dockerfile:** a text file of instructions used to build an
image. Instructions you will meet here:

| Instruction | Meaning | Our lines |
|---|---|---|
| `FROM` | start from a base image | `python:3.12-slim` (small official Python) |
| `ENV` | set an environment variable inside the image | `PYTHONUNBUFFERED=1` etc. |
| `WORKDIR` | working directory for following instructions | `/app` |
| `COPY` | copy files from your machine into the image | `requirements.txt`, `app/` |
| `RUN` | execute a shell command *during build* | create venv, pip install |
| `USER` | which Linux user the container runs as | `appuser` (non-root) |
| `EXPOSE` | documentation of the intended port (**opens nothing**) | `8000` |
| `HEALTHCHECK` | command Docker runs periodically to judge health | urllib request to `/health` |
| `CMD` | the command that runs when the container starts | `uvicorn ...` |

**Definition — multi-stage build:** two (or more) `FROM` blocks in one
Dockerfile. Build stage installs dependencies with all build tools; final
stage copies *only the results*. Why:

1. **smaller** image (no pip cache, no compilers),
2. **safer** (fewer tools for an attacker to abuse).

Our measurement: 259 MB for the api image. Without multi-stage it would be
noticeably larger — you can note the difference yourself if curious.

**Definition — non-root user:** a Linux user without administrator power.
Containers run as `root` by default; if the process is exploited, root
makes the blast radius bigger (ability to change system files, sometimes
escape isolation). So we create `appuser` and switch to it. Proof command:
`docker run --rm dockyard-api:dev whoami` → `appuser`.

**Definition — `HEALTHCHECK`:** an instruction telling Docker how to ask
"are you healthy?" periodically. In Compose, `depends_on: service_healthy`
waits on exactly this (Lesson 03). It is **not** a Kubernetes probe
(Lesson 05) — same idea, different system.

## 3. Read our Dockerfile line by line — `apps/api/Dockerfile`

```dockerfile
FROM python:3.12-slim AS builder
```
`python:3.12-slim` = official Python, Debian slim, no build extras.
`AS builder` names this stage so we can copy from it later. Version pinned
in the image name (3.12) = reproducibility; `slim` = fewer surprises.

```dockerfile
ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /app
COPY requirements.txt .
```
`\` continues the same instruction on the next line. `COPY requirements.txt .`
copies only that file into `/app` — deliberately *before* the app code, to
keep the pip layer cached.

```dockerfile
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install -r requirements.txt
```
**Definition — venv:** a private folder containing exactly this project's
Python packages. `pip install -r requirements.txt` reads pinned versions
(`fastapi==0.115.6`, `uvicorn[...]==0.34.0`). Pinning means tomorrow's
build uses the same versions — deliberate, boring, reproducible. The venv
is created at `/opt/venv` (outside `/app`) so the next stage can copy it
cleanly.

Stage 2 — the image that actually ships:
```dockerfile
FROM python:3.12-slim
```
A **fresh** base: nothing from the builder leaks except what we copy.

```dockerfile
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"
```
- `PYTHONDONTWRITEBYTECODE=1` — do not create `__pycache__` clutter.
- `PYTHONUNBUFFERED=1` — print logs immediately, no buffering. Crucial:
  if logs are buffered, `kubectl logs` can show nothing while the app is
  actually talking (Lesson 10).
- `PATH` — put the venv's programs first, so `uvicorn` resolves.

```dockerfile
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY app ./app
```
Only two things cross stages: the venv and our code. Build junk never ships.

```dockerfile
RUN useradd --create-home --shell /usr/sbin/nologin appuser
USER appuser
```
Creates a user with no login shell (cannot SSH in), then switches to it.
Every later instruction and the running process are non-root.

```dockerfile
EXPOSE 8000
```
Documentation only. Ports are *published* at run time with `-p`, or mapped
by Kubernetes/Compose. Confusing these two is a classic beginner bug:
`EXPOSE` does not make anything reachable.

```dockerfile
HEALTHCHECK --interval=15s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"
```
Every 15 s Docker asks `/health` from *inside* the container; 3 timeouts in
a row mark it unhealthy. `start-period=5s` gives the app time to boot
before counting failures. Note `127.0.0.1` is correct here: we ask from
inside the same container. (Compare with `--host 0.0.0.0` below: the app
must listen broadly, but the check can be local.)

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
**Definition — exec form:** the JSON-array form; it runs the program
directly, no shell. Signal handling is correct (Ctrl-C / `docker stop`
reaches the process). `app.main:app` = file `app/main.py`, object `app`.

`apps/worker/Dockerfile` is deliberately simpler: one stage, copy
`main.py`, non-root user, `CMD ["python", "main.py"]`. Why no venv?
`urllib` and `time` are in Python's standard library — the worker has zero
external dependencies. Notice this and you are already reading Dockerfiles
like an engineer.

## 4. Commands — build, run, inspect (with expected output explained)

Build:
```bash
docker build -t dockyard-api:dev apps/api
# -t = name:tag for the result; apps/api = build context (folder sent to Docker)
```
First build takes a while (download base image). Rebuild after editing
`app/main.py`: the pip layer is **cached**, so it is fast. Rebuild after
editing `requirements.txt`: pip runs again. That difference *is* layers.

Look at it:
```bash
docker images dockyard-api:dev --format '{{.Size}}'
# e.g. 259MB — compare if you change the Dockerfile
docker history dockyard-api:dev      # every layer, its size and instruction
```

Run and prove non-root:
```bash
docker run --rm dockyard-api:dev whoami
# appuser   (CMD replaced by 'whoami'; the image still runs as appuser)
```
**Definition — `--rm`:** delete the container when it exits. Without it,
dead containers pile up (`docker ps -a`).

Run the real thing in the background:
```bash
docker run -d --name api1 -p 8000:8000 dockyard-api:dev
# -d = detach (background); -p hostPort:containerPort
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
# api1  Up ... (healthy)  0.0.0.0:8000->8000/tcp
#               ^ HEALTHCHECK passed         ^ published port
curl -s localhost:8000/health
curl -s 'localhost:8000/work?n=3'
# version is "dev" because we did not pass APP_VERSION: the default applies
docker stop api1 && docker rm api1
```

Pass a setting from outside (this is the env-var concept in action):
```bash
docker run -d --name api2 -p 8001:8000 -e APP_VERSION=test42 dockyard-api:dev
curl -s 'localhost:8001/work?n=1'
# {"processed":1,"host":"<container-id-ish>","version":"test42"}
docker rm -f api2
```
Note the port change: host 8001 → container 8000. Two containers can each
claim container port 8000; only host ports must be unique.

## 5. Break it (safe, recorded precedent in docs/measurements.md)
```bash
# replace the app command with a sleeper: the app never starts listening
docker run -d --name apibad dockyard-api:dev sleep 3600
docker ps --format 'table {{.Names}}\t{{.Status}}'
# apibad ... (unhealthy)   <- HEALTHCHECK cannot reach :8000
docker inspect --format '{{json .State.Health}}' apibad | python3 -m json.tool
# the log shows: ConnectionRefusedError: [Errno 111] ... 127.0.0.1:8000
docker rm -f apibad
```
**Lessons from this drill:** unhealthy ≠ crashed (the process is fine,
the promise is broken); health is measured *inside* the container;
`docker inspect` is the hospital chart of a container.

## 6. Explain back — model answers
1. **Image vs container?** Blueprint vs running instance. Same image can
   run 10 containers (Kubernetes does exactly that in Lesson 05).
2. **Why copy `requirements.txt` before the code?** Layer cache: code edits
   must not re-trigger dependency installation.
3. **Why multi-stage?** Final image contains only what runs — smaller,
   fewer attack tools, faster pull.
4. **Why non-root, and how do you prove it?** Smaller blast radius; prove
   with `docker run --rm IMAGE whoami` → `appuser`.
5. **Does `EXPOSE` open the port?** No. It documents intent; publish with
   `-p`, Service/Ingress in Kubernetes.
6. **Why `0.0.0.0` in CMD but `127.0.0.1` in HEALTHCHECK?** Listen on all
   interfaces so traffic can enter; check locally from inside the same box.

## 7. Checklist
- [ ] I can define image, container, layer, registry, tag, digest
- [ ] I built `dockyard-api:dev` and saw it healthy on `:8000`
- [ ] `whoami` inside is `appuser`; I know why that matters
- [ ] I changed `APP_VERSION` with `-e` and saw it in `/work` output
- [ ] I explained the cache trick and multi-stage in my own words
- [ ] I ran the unhealthy `sleep 3600` drill and read `docker inspect`
