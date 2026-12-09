# Lesson 07 — Helm: one form, many filled copies

## Why Helm exists (the problem)
Lesson 05's Kubernetes YAML had placeholders we filled with `sed`/copy-paste.
Two environments (dev/prod) meant two near-identical folders drifting apart.
And five YAML files per app, each repeated name in five places, is a typo
factory. Helm fixes all three problems with **templates + values**.

**Definition — Helm:** the package manager for Kubernetes. A **chart** is a
folder of templates plus metadata. `helm install` renders templates with
values and sends the result to the cluster.

**Analogy:** the chart is a *form* with blanks
(`Name: ______`, `Copies: ______`). Values files are *filled copies* of the
form. Rendering = printing the final document Kubernetes reads. Same form,
different copies, zero duplication.

## 1. Concepts, defined from zero

**Definition — chart:** a directory: `Chart.yaml` (metadata) +
`templates/` (YAML with `{{ }}` blanks) + `values.yaml` (default answers) +
optional other files (NOTES, helpers).
**Definition — template:** a YAML file with **Go template** placeholders.
`{{ .Values.name }}` = insert the value named `name`. `{{- ... }}` trims
whitespace before it (cosmetic, keeps YAML clean).
**Definition — values:** the data filling the form. Defaults live in
`values.yaml`; environment files **override** only what differs.
**Definition — render:** run templates + values → final plain YAML. Nothing
is sent to the cluster: you get text to inspect (upgrade of a printed form).
**Definition — release:** one installed instance of a chart, with a name
(`api`) and a revision number (1, 2, ...). Different names allow several
installs of the same chart; each tracks its own history.
**Definition — lint:** static checking of a chart for obvious problems
(missing fields, bad YAML) *before* installing. Cheap, run it always.
**Definition — upgrade:** re-render with new values/chart and apply the
difference, keeping the release name and history.
**Definition — chart version vs app version:** two independent numbers.
`version: 0.1.0` = version of the *packaging* (the form); `appVersion` =
version of the *software inside* (roughly our image). Say which one you
mean; confusing them is a classic interview slip.

## 2. Read the chart — `charts/dockyard/`

`Chart.yaml`:
```yaml
apiVersion: v2
name: dockyard
description: Local zero-downtime delivery demo (api service)
type: application
version: 0.1.0        # packaging version
appVersion: "0.1.0"   # software version note
```

`templates/deployment.yaml` — every blank and where its answer lives:
| Blank in template | Answer in values |
|---|---|
| `{{ .Values.replicaCount }}` | `2` |
| `{{ .Values.image.repository }}` | `ghcr.io/.../api` |
| `{{ .Values.image.tag }}` | `b89e2d60...` (commit SHA) |
| `{{ .Values.name }}` | `api` (name used in 5 places, defined once) |
| `{{ .Values.probes.livenessPath }}` | `/health` |
| `{{ .Values.resources }}` | requests/limits map, injected with `nindent 12` |

**Definition — `toYaml` + `nindent`:** `toYaml .Values.resources` turns a
map into YAML text; `nindent 12` indents it 12 spaces under its parent so
the YAML stays valid. This is *the* common Helm idiom for blocks.

`values.yaml` (defaults): `name: api`, `replicaCount: 2`, image repo+tag,
service ClusterIP 8000, ingress host/secret, probe paths, resources.

`values-dev.yaml` (environment overrides — only the differences):
```yaml
replicaCount: 2
ingress:
  enabled: true
  host: api.127.0.0.1.sslip.io
  tlsSecret: api-tls
```
Why duplicate `replicaCount: 2` if it is also in defaults? Because this file
is ArgoCD's *explicit* dev contract (Lesson 08) — it documents exactly what
dev expects, even where it agrees with defaults. That is a style choice;
the mechanical rule is: **later files override earlier ones, key by key.**

**Definition — override:** if both files define `replicaCount`, the `-f`
file wins. If a file defines only `ingress`, the rest still comes from
`values.yaml`. Maps merge key-by-key; scalar values are replaced.

## 3. Commands — render, inspect, diff, install (all real)

Lint (static check, changes nothing):
```bash
helm lint ./charts/dockyard
# ==> Linting ./charts/dockyard
# [INFO] Chart.yaml: icon is recommended
# 1 chart(s) linted, 0 chart(s) failed
```

Render with defaults and inspect:
```bash
helm template api ./charts/dockyard | head -60
```
You will see real YAML: `kind: Deployment`, `replicas: 2`, the pinned
image, probes, resources, Service, ConfigMap, Ingress. **Nothing is
installed** — this is the printed form.

Render dev values and **diff** — the highest-value command in this lesson:
```bash
helm template api ./charts/dockyard > /tmp/base.yaml
helm template api ./charts/dockyard -f charts/dockyard/values-dev.yaml > /tmp/dev.yaml
diff -u /tmp/base.yaml /tmp/dev.yaml
```
Expected: only differences that dev values actually change (e.g. none if
base already has the same ingress values — read the diff, do not assume).
This habit (render + diff) is how you review Helm changes before ArgoCD sees them.

Install manually (we did this once; ArgoCD now owns it, Lesson 08):
```bash
helm install api ./charts/dockyard -n default            # first install
helm list -A                                            # release 'api', revision 1
helm get values api -n default                          # what values were stored
helm upgrade api ./charts/dockyard -f charts/dockyard/values-dev.yaml -n default
helm rollback api 1 -n default                          # back to revision 1
helm history api -n default
```
Note: these commands only work if the release still exists. After Lesson 08
we uninstalled it — running them now would create a *second* owner of the
same objects. **Definition — conflict ownership:** two managers (Helm +
ArgoCD) applying the same object fight; each thinks it is the truth. That
is exactly why the handover in Lesson 08 starts with `helm uninstall`.

Render error drill (no cluster impact):
```bash
helm template api ./charts/dockyard --set replicaCount=notanumber
# error: ... failed to parse ...  <- caught BEFORE the cluster sees it
```

## 4. Break it — the silent default trap
Copy `values.yaml` to a scratch file, change a key to a typo:
```bash
sed 's/replicaCount:/replicaCont:/' charts/dockyard/values.yaml > /tmp/typo.yaml
helm template api ./charts/dockyard -f /tmp/typo.yaml | grep replicas
# replicas: 2   <- the real replicaCount still came from values.yaml
```
**Definition — silent default:** unknown keys do not error; the template
just keeps using defaults. So `helm template` output — not your intention —
is the truth. Read the rendering, never assume.
Lesson: always render + grep/diff what you think you changed.

## 5. Explain back — model answers
1. **Template vs values?** Form vs filled answers; render combines them.
2. **Why keep the image tag in values (git)?** GitOps needs the desired
   version in git; templates stay generic; ArgoCD renders and applies.
3. **`helm template` vs `helm install`?** Print the result vs send it (and
   record a release) to the cluster.
4. **Chart version vs image/app version?** Packaging revision vs software
   inside; independent numbers.
5. **Override rules?** Later `-f` files win key by key; maps merge; missing
   keys fall back to defaults.
6. **Why uninstall Helm before ArgoCD?** One owner per object; two managers
   would fight and confuse rollbacks/status.

## 6. Checklist
- [ ] I can define chart, template, values, render, release, override
- [ ] `helm lint` passes on my machine
- [ ] I rendered base and dev values and diffed them, reading every change
- [ ] I found in the rendered output: Deployment/Service/Ingress/ConfigMap
- [ ] I ran the typo drill and saw the silent default
- [ ] I can explain the Helm→ArgoCD ownership handover
