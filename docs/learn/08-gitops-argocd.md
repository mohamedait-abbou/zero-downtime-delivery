# Lesson 08 — GitOps and ArgoCD: git becomes the boss

## Why this lesson exists (the problem)
Lesson 05 proved Kubernetes obeys the *last* declaration — including a bad
one typed at 2 a.m. Lesson 07 proved the deployment lives in Helm values,
but somebody still had to run `helm upgrade`. Result: the cluster drifts
from the repo a little every week, and only one human knows what is running.

**Definition — GitOps:** an operating model where **git is the single
source of desired truth**, and an automated controller continuously makes
the cluster match it. Humans change git; the controller changes the cluster.
No`kubectl apply` for deployments anymore (manual commands are for debugging
only, and must be followed by a git fix — project rule).

Four ideas, memorized: desired state in git · changes by commit · automatic
reconciliation · no manual drift.

**Definition — ArgoCD:** the controller implementing GitOps here. It lives
inside the cluster (`argocd` namespace), watches an **Application** object,
pulls the repo, renders Helm, compares with live objects, and syncs.

**Analogy:** a building manager who re-reads the instruction board every few
minutes. If someone moved a chair against the board, the manager puts it
back. If the board itself changed, the manager rearranges the room to match.
The board = git. ArgoCD = manager. `kubectl` = you moving chairs by hand
(undone on the next walk).

## 1. Concepts, defined from zero

**Definition — drift:** any difference between git's desired state and the
cluster's actual state. Causes: manual `kubectl`, crashed sync, a deleted
object. ArgoCD reports it as **OutOfSync**.

**Definition — reconcile loop:** "compare, then fix, then sleep, repeat".
ArgoCD never stops doing this; nobody triggers it manually.

**Definition — sync:** applying git's state to the cluster (create/update
objects). **Definition — prune:** deleting cluster objects that git no
longer contains (otherwise deleted-from-git things live forever). **Definition
— selfHeal:** re-applying git when someone changes the cluster by hand.

**Definition — Application (ArgoCD):** the object describing *what to
deploy from where to where*, plus sync policy. It is itself a Kubernetes
custom resource (`argoproj.io/v1alpha1`). One file, fully reviewable in git.

**Status vocabulary you must read correctly:**
| Status | Meaning | Normal? |
|---|---|---|
| `Synced` | cluster matches git | yes, steady state |
| `OutOfSync` | differs from git | yes, briefly after a push |
| `Progressing` (health) | rolling out / not ready yet | yes, during sync |
| `Healthy` | all objects report healthy | steady state |
| `Degraded` | something is unhealthy | **no**, investigate |
| `ComparisonError` | ArgoCD cannot compare (bad repo/path/render) | **no**, fix config |

**Definition — webhook:** a push notification from GitHub to ArgoCD so it
syncs instantly. **We do not have one** — ArgoCD polls every ~3 min, which
we measured and recorded as an honest limit.

**Definition — the image-tag problem:** GitOps can only deploy what is in
git, but CI produces a new tag after the push. So *some* step must write the
new SHA into values and commit it. Options: CI commit-back (planned),
Argo Image Updater. Today: we update the tag by hand in
`charts/dockyard/values.yaml` and say so honestly.

## 2. Read the Application — `infra/argocd/application.yaml`, field by field

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dockyard
  namespace: argocd
```
The object lives *in* the `argocd` namespace (where ArgoCD watches), not in
the app's namespace. Name `dockyard` is what you see in `kubectl get app`.

```yaml
spec:
  project: default
```
**Definition — AppProject:** ArgoCD's permission grouping (which repos,
destinations, kinds are allowed). `default` allows normal use; a stricter
project is a Week-4 hardening option.

```yaml
  source:
    repoURL: https://github.com/mohamedait-abbou/zero-downtime-delivery.git
    targetRevision: main
    path: charts/dockyard
    helm:
      valueFiles:
        - values-dev.yaml
```
Read as one sentence: *"From this repo, branch main, folder charts/dockyard,
render Helm with values-dev.yaml on top of values.yaml."* Note it uses the
**HTTPS** URL (public repo → no credentials needed). `targetRevision` could
also be a tag or SHA — pinning a SHA would be stricter but less convenient
for a demo.

```yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: dockyard
```
"Deploy into this same cluster, into namespace `dockyard`." The
`kubernetes.default.svc` is the in-cluster API address — ArgoCD applying to
its own cluster. (Another cluster would have another URL.)

```yaml
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```
`automated` = no manual click. `prune` = delete what git deleted.
`selfHeal` = undo manual drift. `CreateNamespace` = create `dockyard`
namespace if missing (otherwise first sync fails with "namespace not found").

**What is NOT in git, on purpose:** the TLS Secret `api-tls`. It is created
by hand per namespace from gitignored mkcert files (Lesson 06). ArgoCD does
not manage it, will not prune it, and a fresh cluster needs it re-created
before HTTPS works. Recorded as an honest gap, to be automated in Week 4.

## 3. The ArgoCD components (so the 7 pods make sense)
| Pod / component | Job in one line |
|---|---|
| `argocd-repo-server` | clones git, renders Helm (the reader/translator) |
| `argocd-application-controller` | compares, syncs, self-heals (the manager) |
| `argocd-server` | UI + API (the window humans use) |
| `argocd-redis` | cache/queue between components (plumbing) |
| `argocd-dex-server` | optional SSO login broker (idle here) |
| `argocd-applicationset-controller` | generates many Applications from templates (unused) |
| `argocd-notifications-controller` | sends sync/health notifications (unconfigured) |

All 7 were `1/1 Running` after install — measurements 2026-12-09.

## 4. Install — the commands, including the real bug fix

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
**Incident (recorded in debug-log):** the huge `applicationsets` CRD was
rejected: `metadata.annotations: Too long: may not be more than 262144 bytes`.
Why: plain `kubectl apply` stores the whole manifest in a
`last-applied-configuration` annotation; this CRD exceeds the annotation
size limit. Most of the install actually succeeded — read *which* object
failed.

Fix — apply only the CRDs **server-side** (no giant annotation):
```bash
curl -sL .../install.yaml -o /tmp/opencode/argocd-install.yaml
# extract documents whose kind is CustomResourceDefinition -> argocd-crds.yaml (3 docs)
kubectl apply --server-side -f /tmp/opencode/argocd-crds.yaml
kubectl get crd | grep argo
# applications.argoproj.io / applicationsets.argoproj.io / appprojects.argoproj.io
kubectl wait --for=condition=available deployment -n argocd --all --timeout=300s
kubectl get pods -n argocd
```
**Definition — server-side apply:** the API server merges the manifest
itself instead of kubectl storing the whole text as an annotation. Preferred
for big CRDs.

**Definition — CRD:** Custom Resource Definition — it teaches Kubernetes a
new object type. `Application` is not built-in; the CRD makes it exist.

Password for the UI (never commit it):
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```
**Definition — base64:** an encoding, not encryption. Anyone can decode it;
that is why the secret stays in the cluster, not in git.

UI access (8080 is busy with system nginx on this laptop, so pick 8081):
```bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
# browser: https://localhost:8081  (accept the self-signed cert)  user: admin
```

## 5. The handover + both demos (what was really run 2026-12-09)

Handover — one owner only:
```bash
helm uninstall api -n default        # remove the manual release (Lesson 07)
kubectl create namespace dockyard
kubectl -n dockyard create secret tls api-tls \
  --cert=infra/tls/api.pem --key=infra/tls/api.key
kubectl apply -f infra/argocd/application.yaml
kubectl get application -n argocd -w
```
Recorded sequence: `sync=.../health=Progressing` for ~60 s → **Synced /
Healthy**, revision `f1b622b`. Curl proof: `HTTP 200`, version `b89e2d60...`,
host `api-c9c79bb5c-vpqjm`.

**Demo 1 — self-heal (drift):**
```bash
kubectl scale deployment/api -n dockyard --replicas=0
kubectl get deploy api -n dockyard          # 0/0 immediately
# ~11 seconds later:
kubectl get deploy api -n dockyard          # replicas=2 again, Synced/Healthy
```
Why: ArgoCD compares live `replicas: 0` with git `replicaCount: 2`, sees
drift, re-applies. Kubernetes alone (Lesson 05) would have accepted 0.
**This is the Week 2 definition of done, demonstrated.**

**Demo 2 — git push rolls the pods:**
```bash
sed -i 's/replicaCount: 2/replicaCount: 3/' charts/dockyard/values-dev.yaml
git commit -am "demo: scale dev replicas 2 to 3 via git" && git push
kubectl get application -n argocd -w
```
Recorded: detected within one polling cycle (~3 min, no webhook), events
`Synced → OutOfSync → Synced` at rev `025b022`, `replicas=3`, Healthy.
Revert commit `bd9dcfb` → back to 2, Synced/Healthy. **You changed git, not
the cluster — that is GitOps in one demo.**

## 6. Break it — beyond the two demos
1. **ComparisonError drill:** change `path:` to `charts/wrong` in the
   Application, apply, watch it fail to compare. Fix, apply again. Proves
   error messages are your friends.
2. **Prune drill:** add a harmless ConfigMap file to the chart, sync, then
   remove it and sync. It disappears from the cluster (`prune: true`).
3. **Self-heal battle (the trap to understand):** `kubectl rollout undo`
   changes the cluster, git still says the new tag → ArgoCD heals you back.
   Real rollback = revert the tag **in git** (or pause sync deliberately).
   That is the bridge into Lesson 09.

## 7. Explain back — model answers
1. **What is drift?** Difference between git (desired) and cluster (actual).
2. **Why uninstall Helm before applying the Application?** One owner per
   object; two managers fight and make rollbacks/status meaningless.
3. **Why is the TLS Secret not in git?** It contains a private key;
   secrets never go to git. It is created manually per namespace (honest gap).
4. **Why did detection take ~3 minutes?** No GitHub webhook; ArgoCD polls.
5. **What does `prune` add to `selfHeal`?** selfHeal repairs modified
   objects; prune deletes objects that git no longer contains.
6. **Why does `kubectl rollout undo` fight GitOps?** It changes the cluster
   only; the next reconcile restores git's version. Revert in git instead.
7. **What is the image-tag problem, in one sentence?** CI creates the new
   tag after the push, but ArgoCD deploys only what is committed — so the
   tag must be written back to git (manually today; automated later).

## 8. Checklist
- [ ] I can define GitOps, drift, reconcile, sync, prune, selfHeal
- [ ] I can read every field of `application.yaml` aloud
- [ ] I know the 7 ArgoCD components' jobs (one line each)
- [ ] I can retell the CRD annotation bug and the server-side fix
- [ ] I did the scale-to-0 self-heal demo myself
- [ ] I did the 2→3→2 git demo and watched both syncs
- [ ] I can explain why the TLS secret is outside GitOps, honestly
