# Lesson 01 — The app: read the Python like a story

## Why this lesson exists
Every layer above (Docker, Kubernetes, ArgoCD) exists to run *this* code
safely. If you cannot read what the app promises, you can never debug it in
a cluster. This lesson teaches just enough Python and HTTP to read two
short files completely, then you run them.

## 1. Python in ten minutes (only what appears in our code)

**Definition — Python:** a programming language read top-to-bottom. Code
blocks are grouped by **indentation** (4 spaces), not by `{}` like C/Java.
Wrong indentation = error. That is why the files look airy.

**Definition — variable:** a name holding a value. `STARTED_AT = time.time()`
stores the moment the program started. Names are `lower_snake_case`.

**Definition — function:** a named block you can call later.
```python
def health():          # def = define a function named health
    return {...}       # return = the value it answers with
```
Calling `health()` runs the block and gives back the value.

**Definition — import:** borrow code from a library instead of writing it.
`import time` gives access to `time.time()`. `from fastapi import FastAPI`
takes one class out of the `fastapi` package.

**Definition — decorator:** a line starting with `@` that *attaches extra
behaviour* to the function below it. `@app.get("/health")` means: "when an
HTTP GET request arrives for path `/health`, run `health()`". The decorator
is the bridge between a URL and a Python function.

**Definition — environment variable:** a setting living outside the code,
read with `os.getenv("NAME", "default")`. Why outside? The same image must
run in dev and production with different values, without rebuilding.
Example in our code: `APP_VERSION` — in Compose it is `dev`; in Kubernetes
it is the image's git SHA.

## 2. FastAPI and Uvicorn: framework vs engine

**Definition — FastAPI:** a Python *framework*: it gives us the decorators
and turns returned dictionaries into JSON automatically. It defines *what
paths exist and what they answer*.

**Definition — Uvicorn:** the *engine* (server) that actually opens port
8000 and translates raw network bytes into calls to FastAPI. FastAPI alone
cannot listen on a network; Uvicorn alone knows no routes. Together they
are the API.

**Analogy:** FastAPI is the menu and recipes; Uvicorn is the waiter who
stands at the door and carries plates.

Why care? Because in Docker the start command is
`uvicorn app.main:app --host 0.0.0.0 --port 8000` — *module path
`app/main.py`, object named `app`, bind all interfaces, port 8000*.
`0.0.0.0` means "listen on every network interface"; `127.0.0.1` would
refuse connections from outside the container (a classic real bug).

## 3. The API contract — `apps/api/app/main.py`

Read the file with the line numbers. Here is the full story:

**Lines 1–3 imports.** `os` for environment variables, `socket` for the
hostname (which pod am I?), `time` for uptime.

**Line 5** `from fastapi import FastAPI, HTTPException` — `HTTPException`
is how we deliberately answer an error status code.

**Line 7** `app = FastAPI(title="dockyard api", version=os.getenv("APP_VERSION", "dev"))`
Creates the app object; the version comes from outside, default `dev`.
This value later appears in every `/work` answer — your proof of *which
code* answered.

**Line 9** `STARTED_AT = time.time()` — seconds since 1970, captured once.

**Lines 12–17 `/health` — the "I am alive" promise.**
```python
@app.get("/health")
def health():
    return {"status": "ok", "uptime_s": round(time.time() - STARTED_AT, 1)}
```
Returns 200 and JSON `{"status":"ok","uptime_s":3.2}`. Uptime = now minus
start = how long this *process* has lived. If the process restarts, uptime
resets to ~0 — that is how you detect restarts.

Why separate from `/ready`? Because *alive* and *able to take traffic* are
different questions. A process can be alive but not ready (still loading,
database down). Kubernetes uses both differently (Lesson 05).

**Lines 20–23 `/ready` — the "I can take work" promise.**
Currently always `{"ready": True}`. The comment says the truth: later it
should also check the database and queue. This is where a canary will fail
on purpose in Week 3 (Lesson 09).

**Lines 26–34 `/work` — the real work promise.**
```python
@app.get("/work")
def work(n: int = 1):
    if n < 1 or n > 100:
        raise HTTPException(status_code=400, detail="n must be between 1 and 100")
    return {"processed": n, "host": socket.gethostname(),
            "version": os.getenv("APP_VERSION", "dev")}
```
- `n: int = 1` — the query parameter `?n=5` is converted to an integer;
  default 1. Send `?n=abc` → FastAPI automatically answers **422** (the
  framework's own validation, not our code).
- Validation: outside 1..100 → our explicit **400**. We *choose* this
  contract; tests freeze it (Lesson 04).
- Success returns three fields:
  - `processed` — proves the computation happened,
  - `host` — the container hostname, i.e. **which pod answered**. In
    Kubernetes this is how you see load balancing with your own eyes,
  - `version` — the image tag, i.e. which build.
**These two fields are not decoration: they are the debugging tools you
will use in Lessons 05–08.**

## 4. The worker — `apps/worker/main.py`, a client with a heartbeat

Read it in four blocks:

**Lines 1–6 settings.** `os.getenv("API_URL", "http://api:8000")` and
`INTERVAL_S` (5 s). In Compose, `api` is a DNS name (Lesson 03).

**Lines 9–11 one request.** `urllib.request.urlopen(f"{API_URL}/work?n=1",
timeout=3)` sends GET and returns status + body. `timeout=3` is vital: a
frozen network must not freeze the worker forever.

**Lines 14–19 the loop and the safety net.**
```python
while True:
    try:
        status, body = call_api()
        print(f"ok status={status} body={body}", flush=True)
    except Exception as error:
        print(f"error {type(error).__name__}: {error}", flush=True)
    time.sleep(INTERVAL_S)
```
- `while True` = forever.
- `try/except` catches **every** exception. Why so broad? Because a worker
  must survive a dead dependency. Logging the error type and message is how
  you diagnose later.
- `time.sleep` prevents a hot loop burning CPU.
- `flush=True` prints immediately (important inside containers, where
  stdout is captured; buffering would delay logs).

**The contract in one line:** *the worker never dies from a dependency
problem; it reports and retries.*

## 5. Run it yourself — commands and expected output

```bash
cd apps/api
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
# expected: 4 passed  (the four promises, Lesson 04)
uvicorn app.main:app --host 127.0.0.1 --port 8000 &
```
Now in another terminal (or same, after `&`):

```bash
curl -s localhost:8000/health
# {"status":"ok","uptime_s":2.4}

curl -s localhost:8000/ready
# {"ready":true}

curl -s 'localhost:8000/work?n=5'
# {"processed":5,"host":"<your-machine-name>","version":"dev"}

curl -s -o /dev/null -w '%{http_code}\n' 'localhost:8000/work?n=0'
# 400  (we asked for something outside the contract)

curl -s -o /dev/null -w '%{http_code}\n' 'localhost:8000/work?n=abc'
# 422  (FastAPI could not even convert it to int)
```
Then stop the server:
```bash
kill %1        # or: pkill -f "uvicorn app.main:app"
curl -s localhost:8000/health
# curl: (7) Failed to connect ... -> nothing listening = no server running
```
That last error is a lesson itself: **connection refused = no process at
that address**, not "application bug".

## 6. Break it (safe, local)
1. `n=0` and `n=101` → 400 both. `n=1` and `n=100` → 200.
2. `n=abc` → 422. Read the JSON body: it tells you which field and why.
3. Start the api twice on the same port → `address already in use`. One
   port = one listener (this exact class of problem bit us with host port 80
   in `docs/debug-log.md`).

## 7. Explain back — model answers
1. **Why are `/health` and `/ready` separate?** Alive ≠ ready. Liveness
   restarts; readiness removes traffic (Lesson 05).
2. **Who decides the status code for `n=0`?** Our code, explicitly
   (`HTTPException(400,...)`). For `n=abc` the framework decides (422).
3. **Why does `/work` return `host` and `version`?** To prove which pod and
   which build answered — essential for testing load balancing and rollouts.
4. **Why is the worker's except so broad?** The worker must never die on a
   dependency failure; it logs and retries after sleeping.

## 8. Checklist
- [ ] I can define variable, function, import, decorator, env var
- [ ] I can explain FastAPI (routes) vs Uvicorn (server/port)
- [ ] I ran the api and got 200/200/200/400/422 on the five checks
- [ ] I can explain the three `/work` fields and why host/version exist
- [ ] I can explain the worker loop, timeout and broad except, in my words
