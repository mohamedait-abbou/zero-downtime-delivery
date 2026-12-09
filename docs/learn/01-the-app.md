# Lesson 01 — The app: API + worker (read the Python)

## 1. Concept
An **endpoint** = URL path with a promise. Three promises here:
`/health` "I am alive", `/ready` "I can take work", `/work` "do N units".
Plus a **worker**: a second program whose only job is call the API, log
the result, repeat forever, and never crash.

## 2. Words
Route/endpoint, JSON (text answer like `{"ready": true}`), status code,
environment variable (setting from outside, e.g. `APP_VERSION`), loop.

## 3. Our project — `apps/api/app/main.py` line by line
- `os.getenv("APP_VERSION", "dev")` — version comes from outside; default `dev`
- `STARTED_AT = time.time()` — so `/health` can report uptime seconds
- `/health` → `{"status":"ok","uptime_s":...}` (lines 12–17)
- `/ready` → `{"ready": True}` (lines 20–23; comment says: later also check db/queue)
- `/work?n=...` → if `n<1 or n>100` raise `400`; else return `processed=n`,
  `host=socket.gethostname()` (which pod answered!), `version` (lines 26–34)
- `apps/worker/main.py`: read `API_URL`/`INTERVAL_S` env, `urlopen(.../work?n=1)`,
  print result, `except` → print error and **continue**, `sleep`, loop forever

Key idea: `host` + `version` in the answer are debugging gold — they prove
*which copy* ran *which code*. You will use them in Lessons 05–08.

## 4. Commands
```bash
cd apps/api && python3 -m pytest -q     # 4 passed (proof the promises hold)
# run the app on your machine (needs deps from requirements.txt installed):
uvicorn app.main:app --port 8000 &
curl localhost:8000/health
curl localhost:8000/ready
curl 'localhost:8000/work?n=5'
curl -w '%{http_code}\n' 'localhost:8000/work?n=0'   # expect 400
kill %1
```

## 5. Break it
Ask for `n=0` and `n=101`: both `400`. Ask for `/health` before starting:
connection refused — proof nothing is listening yet.

## 6. Explain back
Q: Difference `/health` vs `/ready`? A: alive vs can-take-traffic.
Kubernetes uses exactly this difference (Lesson 05).
Q: Why does the worker catch *all* exceptions? A: a dead dependency must
not kill the worker; it logs and retries next loop.

## 7. Checklist
- [ ] I can say each endpoint's promise without looking
- [ ] I found where `400` is produced in the code
- [ ] I ran pytest and saw `4 passed`
- [ ] I can explain why `APP_VERSION` is an env var, not hardcoded
