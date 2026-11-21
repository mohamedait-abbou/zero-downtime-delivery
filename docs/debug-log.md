# Debug log

Failures are recorded here with the real error and the real fix. No invented
incidents.

## 2026-11-21 — `kind create cluster` failed: host port 80 busy

Command:

```bash
kind create cluster --name dockyard --config infra/kind/cluster.yaml
```

Error:

```
failed to bind host port 0.0.0.0:80/tcp: address already in use
```

Diagnosis:

```bash
sudo ss -ltnp | grep ':80'
# LISTEN 0 511 0.0.0.0:80 users:(("nginx",pid=279899,fd=5),...)
```

Docker had no container on port 80; a system **nginx** owned it.

Decision: **do not stop nginx** — it may belong to another project. Change only
the host ports in `infra/kind/cluster.yaml`: `8080 → 30080` and `8443 → 30443`.
The ports inside the cluster stay 30080/30443 as planned.

Result: `kind create cluster` succeeded on the second attempt.

Lesson: read the exact error, find the listener, then change the smallest thing.

## 2026-11-21 — node showed `NotReady` at 16 seconds

Right after creation, `kubectl get nodes` reported `NotReady`. Waiting 35 seconds
and asking again gave `Ready`, with all `kube-system` pods `Running`.

Lesson: a fresh control plane needs time to start. Wait, then diagnose.

## 2026-11-21 — `kind latest` was an alpha build

The official `.../dl/latest/kind-linux-amd64` URL returned
`v0.34.0-alpha+4530a2a5af91cd`. Replaced it with the latest **stable** release
`v0.33.0` from the GitHub releases page, then verified with `kind version`.

Lesson: "latest" can mean alpha. Pin an explicit version for an explainable setup.
