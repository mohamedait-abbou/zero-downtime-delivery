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

## 2026-11-23 — kind container stopped when the PC stopped

After a PC restart, `kubectl` returned `connection refused` and
`docker ps -a` showed `dockyard-control-plane` as `Exited (137)`.

Fix: `docker start dockyard-control-plane`. Node became `Ready` in ~20 s;
api pods restarted, failed startup probes briefly, then became `1/1`.

Lesson: this is a stated limit of a local cluster. Git survives; the container
does not run when the PC is off.

## 2026-11-23 — ingress controller node ports did not match the tunnel

After applying the official kind manifest, the controller Service used node
ports `31500/32105`, but `infra/kind/cluster.yaml` maps host `8080/8443` to
node ports `30080/30443`. Requests were reset.

Fix: patch the Service to use `nodePort: 30080` and `nodePort: 30443`.

Lesson: a port map is a tunnel between two doors. Both ends must use the same
number.

## 2026-11-23 — `.key` was not gitignored

`infra/tls/api.pem` was ignored by `*.pem`, but the private key
`infra/tls/api.key` was not. Added `*.key` to `.gitignore` before any commit.

Lesson: verify the private key file specifically, not just the certificate.

## 2026-12-09 — ArgoCD install: `applicationsets` CRD rejected, annotation too long

Command (course lesson 09):

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Error:

```
The CustomResourceDefinition "applicationsets.argoproj.io" is invalid:
metadata.annotations: Too long: may not be more than 262144 bytes
```

Diagnosis: the `applications` and `appprojects` CRDs applied fine; only the
huge `applicationsets` CRD failed. Client-side `kubectl apply` stores the
whole manifest in the `kubectl.kubernetes.io/last-applied-configuration`
annotation, which exceeds the annotation size limit for this CRD.

Fix: extract only the CRD documents from the same manifest and apply them
server-side (server-side apply does not store that annotation):

```bash
curl -sL .../install.yaml -o /tmp/opencode/argocd-install.yaml
# split docs, keep kind: CustomResourceDefinition -> argocd-crds.yaml (3 docs)
kubectl apply --server-side -f /tmp/opencode/argocd-crds.yaml
kubectl get crd | grep argo   # applications, applicationsets, appprojects
```

Result: all 3 CRDs present; the already-created ArgoCD deployments started
normally (7/7 Running, image `argocd:v3.6.4`).

Lesson: when a manifest is too big for client-side apply annotations, apply
CRDs server-side. Read which object failed — most of the install had actually
succeeded.
