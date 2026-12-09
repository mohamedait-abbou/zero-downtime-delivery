# Post — GitOps week 2 (publishable NOW, with real screenshots)

**Post when:** today (Week 2 is done and recorded). Take the screenshots first.
**Why this one is safe:** every claim below maps to a real run recorded in
`docs/measurements.md` on 2026-12-09. No canary, no Trivy, no Terraform claims.
**Images:** ArgoCD app `Synced/Healthy` + terminal proving HTTPS 200 + green
Actions run. Optional: `kubectl get pods` after the self-heal.

---

## English (main post)

I deleted my own deployment on purpose.

It was back in 11 seconds.

Not because I ran a command. Because ArgoCD saw the cluster no longer matched
git, and fixed it.

Here is the setup I built to learn this:

→ GitHub Actions tests the code on every push
→ the image is tagged with the commit SHA in GHCR, never only `latest`
→ a Helm chart renders the Kubernetes objects
→ a kind cluster with nginx ingress + local TLS (real HTTPS on my laptop)
→ ArgoCD reads the repo and owns the deployment

Two demos I recorded:

1. `kubectl scale deployment/api --replicas=0`
   → ArgoCD restored 2 replicas in about 11 seconds.

2. Changed `replicaCount` 2 → 3 in `values-dev.yaml` and pushed.
   → Synced → OutOfSync → Synced, pods rolled, the app stayed up.
   (Detection took ~3 minutes: no webhook yet, ArgoCD polls git. Honest limit.)

The lesson that changed how I think:

Kubernetes obeys the last `kubectl` command.
ArgoCD obeys git.

A human at 2 a.m. can type anything. A repo can be reviewed.

Honest limits, because they matter:

- single-node kind cluster, it stops when my PC stops
- ArgoCD polls git, ~3 min to notice a push
- the image tag in git is still updated by hand
- no canary or automated rollback yet — that is next

Cost: €0.

Repo: https://github.com/mohamedait-abbou/zero-downtime-delivery

#DevOps #Kubernetes #GitOps #ArgoCD #CICD

---

## Français (post 1–2 jours après)

J'ai supprimé mon propre déploiement exprès.

Il est revenu en 11 secondes.

Pas parce que j'ai tapé une commande : ArgoCD a vu que le cluster ne
correspondait plus à git, et il a corrigé.

Ce que j'ai construit pour apprendre ça :

→ GitHub Actions teste le code à chaque push
→ l'image est taguée avec le SHA du commit dans GHCR, jamais seulement `latest`
→ un chart Helm génère les objets Kubernetes
→ un cluster kind avec ingress nginx + TLS local (du vrai HTTPS sur mon PC)
→ ArgoCD lit le dépôt et possède le déploiement

Deux démos enregistrées :

1. `kubectl scale deployment/api --replicas=0`
   → ArgoCD a restauré 2 replicas en ~11 s.

2. `replicaCount` 2 → 3 dans `values-dev.yaml`, puis push.
   → Synced → OutOfSync → Synced, les pods ont roulé, l'app est restée up.
   (Détection en ~3 min : pas de webhook, ArgoCD interroge git.)

La leçon qui a changé ma façon de penser :

Kubernetes obéit à la dernière commande `kubectl`.
ArgoCD obéit à git.

Un humain à 2 h du matin peut taper n'importe quoi. Un dépôt se relit.

Limites honnêtes :

- cluster kind mono-nœud, il s'arrête avec mon PC
- ArgoCD interroge git toutes les ~3 min
- le tag de l'image dans git est encore mis à jour à la main
- pas encore de canary ni de rollback automatique — c'est la suite

Coût : 0 €.

Dépôt : https://github.com/mohamedait-abbou/zero-downtime-delivery

#DevOps #Kubernetes #GitOps #ArgoCD #CICD

---

## Screenshots to take BEFORE posting
1. `kubectl get application -n argocd` → `Synced  Healthy` (and the ArgoCD UI if
   port-forward is running).
2. Terminal: the HTTPS curl returning `HTTP 200` + JSON with `host`/`version`.
3. GitHub Actions run green (screenshot the page, run 48306454833 or newer).
4. Optional: `kubectl get pods` right after the self-heal drill.

## Do NOT say in this post
- no canary / abort / analysis (Week 3)
- no Trivy / Syft / cosign (Week 4)
- no Terraform (not built)
- no "zero failed requests for users" (no production users exist)
- no invented percentages or times other than the recorded ones above

## First comment (optional)
> The fun bug: installing ArgoCD failed on a CRD annotation too large for
> client-side apply. Fix was `kubectl apply --server-side` for the CRDs only.
> Full incident: `docs/debug-log.md` in the repo.
