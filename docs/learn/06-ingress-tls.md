# Lesson 06 — Ingress and TLS: one locked front door with a name plate

## Why this lesson exists (the problem)
After Lesson 05, the API answers **inside** the cluster only. A Service is a
ClusterIP: reachable by pods, invisible to your laptop. Opening a Service of
type NodePort/LoadBalancer per app means one weird port per app (and no
hostnames). Real platforms need: one door, chosen by **hostname**, encrypted
with **HTTPS**. That door is an Ingress, and the guard is an ingress
controller.

## 1. Concepts, defined from zero

**Definition — Ingress:** a Kubernetes object containing *routing rules*:
"for host H, path P, send to Service S". It is only a rulebook — it does
nothing by itself.

**Definition — Ingress controller:** a real proxy program (here **nginx**)
running in the cluster that watches Ingress objects and configures itself
to obey them. Rulebook + guard. Without the controller your Ingress is
silently ignored — a classic beginner trap (status shows no ADDRESS).

**Definition — ingress class:** a name saying *which* controller should
handle an Ingress (`ingressClassName: nginx`). A cluster can run several
controllers; the class picks one.

**Definition — host rule:** matching on the HTTP `Host` header. Browsers
send the hostname you typed; nginx compares it to the rule. Same IP can
serve many hostnames; the header decides.

**Definition — HTTPS/TLS:** HTTP wrapped in encryption using a
**certificate**. TLS does two jobs: **confidentiality** (nobody on the wire
reads the traffic) and **identity** (the certificate proves the server is
who it claims).

**Definition — certificate / CA:** a certificate is a signed statement
"this public key belongs to this hostname". It is signed by a **CA**
(Certificate Authority) that clients already trust. Browsers ship with a
big list of trusted CAs; anyone can be their own CA *for their own
machines* — that is what mkcert does.

**Definition — mkcert:** a small tool that creates a **local CA** and
installs it in your system trust store, then issues certificates signed by
it. Result: `https://...` with a green padlock on *your* laptop, but
unknown to other machines. Perfect for local demos, useless (and unsafe)
in production.

**Definition — TLS secret:** a Kubernetes `Secret` of type
`kubernetes.io/tls` holding two keys: `tls.crt` (certificate) and
`tls.key` (private key). The ingress controller reads it to serve HTTPS.

**Definition — private key:** the secret half of identity. Whoever has it
can impersonate the site. Therefore: `api.key` is **gitignored**, never
committed, never pasted in chat, never in an image.

**Definition — sslip.io:** a public DNS service that returns an IP for any
hostname containing it: `api.127.0.0.1.sslip.io` always resolves to
`127.0.0.1`. Why use it at all? So the demo looks like a real hostname
(`https://api.something.sslip.io`) instead of an IP, and TLS certificates
can carry a proper name. It only works on your machine, because the name
resolves to *your* localhost.

**Definition — redirect (308):** nginx answers plain HTTP with "go to the
HTTPS URL". Browsers follow automatically. Our recorded wrinkle: the
redirect target is port 443, but 443 on this laptop belongs to system
nginx, so we always call `:8443` directly (honest local limit).

## 2. The kind port tunnel — why the numbers must match

kind is Docker (Lesson 02): a cluster inside containers. To let your laptop
reach the node, kind maps **host ports → node ports** in
`infra/kind/cluster.yaml`:

```
laptop 8080  ──► node 30080  ──► ingress controller Service (nodePort 30080)
laptop 8443  ──► node 30443  ──► ingress controller Service (nodePort 30443)
```

Why not 80/443? Because **system nginx already owns host port 80** on this
machine (recorded failure and decision in `docs/debug-log.md`: do not kill
another project's server; move the smallest thing). So:

1. `cluster.yaml` maps host `8080→30080`, `8443→30443`.
2. The ingress controller's Service **also** must listen on node ports
   `30080/30443`. The official kind manifest defaults to `31500/32105` —
   mismatch → every request reset (recorded bug).
**Definition — nodePort:** a port on every node that forwards to a Service.
A tunnel needs the same number at both ends: laptop map ↔ Service nodePort.

## 3. Read the rules — `charts/dockyard/templates/ingress.yaml`

```yaml
spec:
  ingressClassName: nginx
```
The class picks the nginx controller (the guard) — not another one.

```yaml
  tls:
    - hosts: [{{ .Values.ingress.host | quote }}]
      secretName: {{ .Values.ingress.tlsSecret }}
```
Serve HTTPS for this hostname using cert+key from Secret `api-tls`.
`| quote` = render the value safely as a YAML string.

```yaml
  rules:
    - host: {{ .Values.ingress.host | quote }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: api, port: { number: 8000 } } }
```
Read it as a sentence: *"For host `api.127.0.0.1.sslip.io`, any path starting
with `/`, send to Service `api` port 8000."* `Prefix` = longest match wins
(here `/` catches everything). This is a **layer 7** decision: nginx parsed
HTTP and looked at the Host header, not just the IP/port.

Where do the cert files live? `infra/tls/api.pem` and `infra/tls/api.key`.
`api.pem` = certificate (public), `api.key` = private key (secret). Both
are gitignored by `*.pem` and `*.key`. Proof you can demand any time:

```bash
git check-ignore -v infra/tls/api.key infra/tls/api.pem
# .gitignore:7:*.key  infra/tls/api.key
# .gitignore:6:*.pem  infra/tls/api.pem
```
The Secret itself is created by hand, per namespace. Why not in git? See
Lesson 12: secrets in git = secrets in every clone forever. Automating this
belongs to the Week 4 bootstrap script.

## 4. Commands — trace one request with your own eyes

Cluster and ingress controller must be up:
```bash
kubectl get pods -n ingress-nginx
# ingress-nginx-controller-... 1/1 Running
kubectl get svc -n ingress-nginx ingress-nginx-controller
# PORT(S): 80:30080/TCP,443:30443/TCP   <- these numbers must be 30080/30443
kubectl get ingress -n dockyard
# NAME CLASS HOSTS ADDRESS PORTS
# api  nginx api.127.0.0.1.sslip.io localhost 80,443
```
If `ADDRESS` is empty or requests fail, the first suspect is the
nodePort mismatch or the controller not Ready.

The real request (certificate validated against your mkcert CA):
```bash
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" \
     -w '\nHTTP %{http_code}\n' \
     'https://api.127.0.0.1.sslip.io:8443/work?n=3'
# {"processed":3,"host":"api-...-...","version":"b89e2d60..."}
# HTTP 200
```
Anatomy: `:8443` = laptop port → node 30443 → controller → Host header
matches the rule → Service api → one ready pod → JSON. **host** proves the
pod; **version** proves the image tag (Lesson 01/05).

Try without the CA (the browser-equivalent of not trusting the cert):
```bash
curl -sS 'https://api.127.0.0.1.sslip.io:8443/health'
# certificate verify failed ... unable to get local issuer certificate
# (use -k only to observe; it disables the identity check)
```
Why it fails: the curl *inside your shell* must also trust your local CA;
`--cacert` points it at mkcert's root certificate. Browsers on other
machines would fail too — the certificate is not publicly trusted. Honest
limit, stated.

Plain HTTP gives the redirect:
```bash
curl -I http://api.127.0.0.1.sslip.io:8080/health
# HTTP/1.1 308 Permanent Redirect
# Location: https://api.127.0.0.1.sslip.io/health   <- port 443, busy here
```
That `Location` line is the recorded wrinkle: follow it manually to
`:8443` instead.

## 5. Break it — the two recorded incidents (both real)

**Incident A — nodePorts mismatched.** After applying the official kind
manifest, controller Service used `31500/32105`, our tunnel maps
`8080→30080, 8443→30443`. Every curl hung or reset. Diagnose:
```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller -o wide
```
Fix: patch the Service to `nodePort: 30080/30443`. Lesson: **a tunnel needs
the same number at both ends.** After any cluster rebuild, re-check this.

**Incident B — `*.key` was not gitignored.** Earlier `.gitignore` had
`*.pem` only. `git check-ignore` showed the cert ignored, **the private key
not** — one `git add .` away from leaking identity. Fix: add `*.key` before
any commit. Lesson: check the dangerous file *by name*, not a category.

**Cold-start lag (recorded 2026-12-09).** After `docker start
dockyard-control-plane`, the first curls returned `000` for ~25 s: the
controller pod was still starting (`describe` showed `connection refused`
on `:10254`). Fix: wait for readiness, then test. This is not a config bug
— it is the same "started ≠ ready" theme from Lesson 01.

## 6. Explain back — model answers
1. **Service vs Ingress?** Service = internal stable address (L4);
   Ingress = hostname/path routing rules (L7) handled by a controller.
2. **What does the ingress controller actually do?** It watches Ingress
   objects and configures nginx to route/terminate TLS accordingly.
3. **Why does `curl --cacert` matter?** It supplies the local CA so the
   client can verify the certificate's signature and hostname.
4. **Why can you not commit `api.key`?** It is the private identity half;
   anyone with it can impersonate the site. It is gitignored, checked explicitly.
5. **Why 8080/8443 rather than 80/443?** System nginx owns 80 (recorded
   decision); we changed the smallest thing and documented the limit.
6. **Why does the redirect go to 443 and fail here?** nginx's automatic
   redirect hardcodes standard ports; ours live at 8443. Use HTTPS URL directly.

## 7. Checklist
- [ ] I can define Ingress, controller, class, host rule, TLS secret, CA, mkcert
- [ ] I traced laptop:8443 → node:30443 → nginx → Service → pod
- [ ] HTTPS curl with `--cacert` returns 200; plain HTTP returns 308
- [ ] `git check-ignore` proves BOTH `.pem` and `.key` are ignored
- [ ] I can retell both recorded incidents and their lessons
- [ ] I can explain sslip.io and why the certificate is not public
