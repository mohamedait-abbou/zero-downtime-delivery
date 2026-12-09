# Lesson 02 — Docker: image, container, layers

## 1. Concept
**Image** = frozen blueprint (files + start command). **Container** = one
running copy of an image. **Layer** = each Dockerfile step saved as a
reusable slice; change late steps and early layers are reused from cache.
Same image runs anywhere identically — that is the whole point.

## 2. Words
Build, run, registry (image shelf), tag (`name:version`), non-root user,
healthcheck, `0.0.0.0` (bind all interfaces — required to be reachable
from outside the container; `127.0.0.1` would only listen inside).

## 3. Our project — `apps/api/Dockerfile`
- **Builder stage** (lines 1–10): `python:3.12-slim`, copy **only**
  `requirements.txt` first, create venv, pip install. Why first? Cache:
  editing app code later does not redo the slow install.
- **Final stage** (lines 12–31): fresh slim image, copy only the venv +
  `app/` from builder. Smaller, no build junk. Proves in measurements: 259 MB.
- Lines 14–16: log immediately (`PYTHONUNBUFFERED`), venv first in `PATH`.
- Lines 23–24: create `appuser`, `USER appuser` — never run as root.
- Line 26 `EXPOSE 8000`: documentation only, opens nothing by itself.
- Lines 28–29 `HEALTHCHECK`: every 15s ask `/health`, 3 failures = unhealthy.
- Line 31 `CMD uvicorn ... --host 0.0.0.0 --port 8000`: how the program starts.
- `apps/worker/Dockerfile`: same ideas, single stage (`python main.py`).
- `requirements.txt`: **pinned** (`fastapi==0.115.6`) — same build tomorrow.

## 4. Commands
```bash
docker build -t dockyard-api:dev apps/api
docker images dockyard-api:dev                 # note YOUR size now
docker run --rm dockyard-api:dev whoami        # expect: appuser  (overrides CMD)
docker run -d --name api1 -p 8000:8000 dockyard-api:dev
curl localhost:8000/health && curl 'localhost:8000/work?n=3'
docker ps        # api1 should become (healthy)
docker rm -f api1
```

## 5. Break it (safe, recorded in measurements 2026-11-19)
```bash
docker run -d --name apibad dockyard-api:dev sleep 3600   # app never starts
docker ps    # apibad = (unhealthy); inspect shows connection refused on :8000
docker rm -f apibad
```

## 6. Explain back
Q: Image vs container? A: blueprint vs running copy.
Q: Why two stages? A: install needs tools; running does not — final image
smaller/cleaner. Q: Why non-root + pinned versions? A: smaller blast
radius if broken into; reproducible builds.

## 7. Checklist
- [ ] I built the image myself and ran it on port 8000
- [ ] `whoami` inside shows `appuser`, not `root`
- [ ] I saw `(healthy)` and the unhealthy break test
- [ ] I can explain the cache trick (requirements first) in one sentence
