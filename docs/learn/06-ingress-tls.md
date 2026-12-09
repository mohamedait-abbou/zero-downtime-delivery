# Lesson 06 — Ingress + TLS: the front door with a lock

## 1. Concept
ClusterIP Service (Lesson 05) is internal-only: laptop cannot reach it.
**Ingress** = layer-7 front door *inside* the cluster: by hostname →
which Service. The **ingress controller** (nginx here, its own namespace)
is the guard following those rules. **TLS/HTTPS** = encrypted door +
identity proof: browser checks the certificate was signed by a CA it trusts.

kind port tunnel: laptop `8080` → node `30080` → controller Service
`30080`; laptop `8443` → node `30443` → `30443`. **Both ends must use the
same numbers** (recorded bug: controller defaulted to 31500/32105).

## 2. Words
Ingress class, host rule, DNS, CA (certificate authority), mkcert (local
CA maker), TLS secret, redirect (308 = "go to the HTTPS door").

## 3. Our project
- `infra/kind/cluster.yaml`: host `8080→30080`, `8443→30443` — *not* 80/443
  because this laptop's system nginx owns them (recorded decision, do not
  kill another project's nginx). Node labeled `ingress-ready=true`.
- `charts/dockyard/templates/ingress.yaml`: class `nginx`, host
  `api.127.0.0.1.sslip.io`, TLS secret `api-tls`, path `/` Prefix → Service `api:8000`.
- `sslip.io` trick: that hostname's DNS always resolves to `127.0.0.1`,
  so it *looks* like a real public hostname on your laptop only.
- `infra/tls/api.pem` + `api.key`: mkcert files. **Both gitignored**
  (`*.pem`, `*.key` in `.gitignore`) — the private key is a secret, never
  committed (recorded near-miss: `.key` was missing from `.gitignore` once).
- The `api-tls` secret (`kubernetes.io/tls`) is created manually in-cluster
  from those files; recreate per namespace (Lesson 08).

## 4. Commands
```bash
kubectl get ingress,svc -n ingress-nginx        # ports must show 30080/30443
kubectl get pods -n ingress-nginx               # controller 1/1
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" https://api.127.0.0.1.sslip.io:8443/work?n=3   # HTTP 200
curl -I http://api.127.0.0.1.sslip.io:8080/health   # expect 308 redirect to HTTPS
```

## 5. Break it / known wrinkles (both recorded, both honest)
1. Wrong nodePort on controller Service → requests reset. Fix = patch both
   ends to 30080/30443. After cold start, controller needs ~25s before
   curl works (readiness lag, not a config bug).
2. The automatic redirect targets port 443, which is system nginx here —
   so always use the HTTPS URL with `:8443` directly. Local limit, stated
   in README/docs, not hidden.

## 6. Explain back
Q: Service vs Ingress? A: Service = internal stable address;
Ingress = public hostname door in front of Services.
Q: Why does curl need `--cacert mkcert root`? A: your laptop must trust
the local CA that signed the cert; browsers on other machines would not.
Q: Why is the `.key` file more dangerous than `.pem`? A: key = identity
itself; pem = public certificate anyone may see.

## 7. Checklist
- [ ] I traced one request: laptop:8443 → node:30443 → nginx → Service → pod
- [ ] HTTPS curl returns 200 with my local CA; HTTP returns 308
- [ ] `git check-ignore -v infra/tls/api.key` prints a match
- [ ] I can explain sslip.io + the 80/443-busy honest limit
