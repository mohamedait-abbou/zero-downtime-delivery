# Lesson 03 — Docker Compose: two containers talking

## 1. Concept
One container is easy. Real apps are several programs that must find each
other. Compose = one file describing all services + one private network.
Inside that network, **service name is DNS hostname**: worker calls
`http://api:8000`. From your laptop it is `localhost:8000` instead —
same program, two different doors.

Also: **started ≠ healthy**. `depends_on: service_healthy` means "start
worker only when api's healthcheck passes", in that order.

## 2. Words
Service, network, DNS name, port mapping `"8000:8000"` (host:container),
depends_on condition, environment variable injection.

## 3. Our project — `compose.yaml`
- `api`: build from `apps/api`, image `dockyard-api:dev`, `APP_VERSION=dev`,
  port `8000:8000`, healthcheck every 10s on `/health`
- `worker`: build `apps/worker`, env `API_URL=http://api:8000`,
  `INTERVAL_S=5`, `depends_on.api.condition: service_healthy` — this is
  why the worker never starts against a half-dead api

## 4. Commands
```bash
docker compose up --build -d     # watch order: api healthy BEFORE worker starts
docker compose ps                # api (healthy), worker (running)
docker compose logs worker       # ok status=200 ... every 5s
curl localhost:8000/work?n=3     # from laptop door
```

## 5. Break it (the Month-1 demo, do it once yourself)
```bash
docker compose stop api
docker compose logs worker       # URLError [Errno -3] name resolution:
                                 # no api container = DNS name 'api' gone
docker compose start api
docker compose logs worker       # 200 again, worker never restarted
docker compose down
```
Lesson: the worker survived because its loop catches errors (Lesson 01).
Failure isolated, recovery automatic.

## 6. Explain back
Q: Why can worker use `api:8000` but your browser cannot?
A: `api` only exists inside Compose's private network DNS.
Q: Why not just start both at once?
A: started program may not be ready; healthcheck = ready proof.

## 7. Checklist
- [ ] `docker compose up` from clean state, both healthy
- [ ] I did the stop-api break test and saw Errno -3, then recovery
- [ ] I can explain `service_healthy` in one sentence
- [ ] I know host door vs container door for the same api
