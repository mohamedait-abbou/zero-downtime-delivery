# Lesson 07 — Helm: the form + the filled values

## 1. Concept
Raw Kubernetes YAML for one app is many files with repeated placeholders.
**Helm chart** = reusable **templates** (the form, with `{{ .Values.x }}`
blanks) + **values** (the filled-in answers). Rendering form+values =
final YAML. Same form, different values = dev/prod without copying files.

## 2. Words
Chart, template, values file, release (one installed chart instance),
render, override, lint (static check before installing).

## 3. Our project — `charts/dockyard/`
- `Chart.yaml`: name `dockyard`, version/appVersion `0.1.0` (chart version ≠ app version — say which you mean!)
- `templates/deployment.yaml` etc.: blanks like
  `image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"`,
  `replicas: {{ .Values.replicaCount }}`
- `values.yaml`: defaults — repository, pinned SHA tag, service port 8000,
  ingress block, probe paths, resources
- `values-dev.yaml`: **environment override only** (replicaCount,
  ingress host/secret). Base stays neutral; dev changes only what differs.
  This file is what ArgoCD applies (Lesson 08).

## 4. Commands
```bash
helm lint ./charts/dockyard                                   # 0 failed
helm template api ./charts/dockyard -f charts/dockyard/values-dev.yaml | grep -E '^kind:|replicas:|image:'
helm template api ./charts/dockyard | diff - <(helm template api ./charts/dockyard -f charts/dockyard/values-dev.yaml)
# ^ see exactly what the dev override changes — that diff IS the lesson
helm list -A        # releases: note after Lesson 08, ArgoCD owns 'api', helm list may be empty
```

## 5. Break it
Change `replicaCount` in a *copy* of values, render, confirm only that line
moves. Render with a typo'd key (`replicaCont`) and see Helm silently use
defaults — learn: lint/template output is your proof, never assume.

## 6. Explain back
Q: Template vs values? A: form vs filled answers.
Q: Where does the image tag live and why there? A: in values (git) —
because GitOps needs it in git (Lessons 08–09), templates stay generic.
Q: `helm template` vs `helm install`? A: print the result vs apply it.

## 7. Checklist
- [ ] I rendered the chart and found Deployment/Service/Ingress/ConfigMap
- [ ] I diffed base vs dev values and can name every difference
- [ ] I can explain chart version vs app image tag
- [ ] `helm lint` passes on my machine
