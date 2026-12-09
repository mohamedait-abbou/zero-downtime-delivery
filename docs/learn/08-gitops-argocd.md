# Lesson 08 — GitOps + ArgoCD: git is the desired state

## 1. Concept
**GitOps**: desired state lives in git only. A controller inside the
cluster (*ArgoCD*) continuously compares git (desired) vs cluster (actual).
Difference = **drift**. ArgoCD syncs drift away and **self-heals** manual
changes. Nobody `kubectl apply`s by hand anymore — the paper rules.

Statuses: `Synced` (match) · `OutOfSync` (differs, normal right after a
push) · health `Healthy/Progressing/Degraded` (app works or not).

## 2. Words
Application (ArgoCD's form), sync, prune (delete what git no longer has),
selfHeal, drift, webhook (instant push notification — we do **not** have
one yet, so detection takes ~3 min polling; honest limit).

## 3. Our project — `infra/argocd/application.yaml`, field by field
- `source.repoURL/targetRevision: main/path: charts/dockyard` — read this git+path
- `source.helm.valueFiles: [values-dev.yaml]` — dev environment values (Lesson 07)
- `destination.namespace: dockyard` — deploy there; `CreateNamespace=true` makes it
- `syncPolicy.automated.prune+selfHeal` — auto-sync both directions
ArgoCD internals (1 line each): repo-server clones git + renders Helm;
application-controller compares/syncs/heals; server = UI/API; redis = cache/queue.

## 4. Commands — the full story we ran 2026-12-09
```bash
# install (note the CRD fix below):
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply --server-side -f <extracted CRD docs only>   # the fix, see §5
kubectl wait --for=condition=available deployment -n argocd --all --timeout=300s
# handover from manual Helm to GitOps:
helm uninstall api -n default
kubectl create namespace dockyard
kubectl -n dockyard create secret tls api-tls --cert=infra/tls/api.pem --key=infra/tls/api.key
kubectl apply -f infra/argocd/application.yaml
kubectl get application -n argocd -w        # OutOfSync -> Synced, Healthy
# password for UI: kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
# port-forward svc/argocd-server -n argocd 8080:443  (8080 busy? laptop nginx — use another host port if needed)
```

Result recorded: first sync ~63s to Synced/Healthy at rev `f1b622b…`.

## 5. Break it (all real, recorded 2026-12-09 in measurements/debug-log)
1. **CRD bug**: `applicationsets` CRD rejected, annotation >262144 bytes
   (client-side apply stores whole manifest in an annotation). Fix: apply
   only CRDs with `--server-side`. Lesson: read *which* object failed.
2. **Self-heal drill**: `kubectl scale deploy/api -n dockyard --replicas=0`
   → ArgoCD restored 2 in ~11s.
3. **Git drill**: edit `values-dev.yaml` replicas 2→3, commit, push →
   detected in one refresh cycle (~3 min), `Synced→OutOfSync→Synced`,
   replicas=3. Revert commit → back to 2. **You** change git, never kubectl.

## 6. Explain back
Q: Why uninstall Helm first? A: one owner per object; two managers fighting = chaos.
Q: What object does ArgoCD *not* manage? A: the TLS secret — created manually per namespace, never in git.
Q: Image tag problem? A: git holds the tag (`b89e2d6…` now), CI does not write
it back yet — hand update today; options later: CI commit-back or Image Updater.

## 7. Checklist
- [ ] I can explain every field of `application.yaml` without looking
- [ ] Application shows Synced/Healthy; pods live in `dockyard` ns
- [ ] I did the scale-to-0 self-heal drill myself
- [ ] I did the git-change drill (2→3→2) and watched both syncs
- [ ] I can retell the CRD annotation bug + server-side fix in 3 sentences
