# Lesson 12 — Security supply chain: know, check, prove (Week 4 — mostly not built)

> **Honest status 2026-12-09:** `trivy`, `syft`, `cosign` are **not
> installed**, not in CI, not in the repo. What *is* real and already
> protects this project: non-root containers, pinned versions, least-privilege
> CI permissions, SHA image tags, and a hard no-secrets-in-git rule. This
> lesson teaches those + the three Week 4 tools.

## Why this exists (the problem)
Your image is not only your code: it contains a base OS, Python, FastAPI,
dozens of libraries, plus build metadata. **You did not write most of what
ships.** Attackers exploit exactly that: old library versions with known
holes, tampered images, stolen credentials. Security here is not "add a
firewall"; it is **provenance and ingredients** for every artifact.

**Definition — supply chain:** every actor and step an artifact passes
through: your code → dependencies → build system → registry → deployment.
Each step is a place to inject or discover risk.

**Definition — CVE:** a publicly catalogued vulnerability (ID + affected
versions + severity). "Known holes" — the ones scanners find.

**Definition — vulnerability scanning:** comparing the packages inside your
image (a list) against CVE databases. That is exactly what Trivy does.

## 1. The three tools, one sentence each (memorize verbatim)

- **Trivy — scans the image for known vulnerabilities** (OS packages +
  language dependencies), reports severity, and can fail CI on high/critical.
  It answers: *"does this build contain anything known-bad?"*
- **Syft — generates the SBOM (Software Bill of Materials)**: the complete
  ingredient list (every package + version) of the image. It answers:
  *"what exactly is inside?"* — useful for audits and for future "were we
  affected?" questions.
- **cosign — signs and verifies the image digest**: cryptographic proof that
  *this exact image* was built by *this* pipeline. It answers:
  *"is this the image we built, or something swapped in?"*

**Definition — SBOM:** a machine-readable list of components and versions —
like the ingredients label on food. Without it, "are we affected by CVE-X?"
takes days instead of seconds.

**Definition — image digest:** the content fingerprint `@sha256:...`
(Lessons 02/04). **Tags move; digests do not.** Sign and verify the
**digest**, never `latest` — otherwise an attacker repoints the tag and
your "signature" means nothing.

**Definition — signature verification at deploy:** a policy step (in CI or
a cluster admission controller) that refuses unsigned/untrusted images.
Signing without verifying is a ritual, not a control.

## 2. What is already true in this repo (say these with pride — they're real)
- **Non-root runtime** (`USER appuser`, Lesson 02) — smaller blast radius.
- **Pinned dependencies** (`fastapi==0.115.6`, Lesson 02) — no surprise
  version drift; SBOM/scans are meaningful because versions are fixed.
- **Pinned base image** (`python:3.12-slim`) — same base every build.
- **Least-privilege CI token** (`contents: read`, `packages: write`,
  Lesson 04) — a compromised step cannot rewrite the repo.
- **SHA tags in git / GitOps** (Lessons 04/08) — you deploy identified bits;
  traceability from cluster to commit.
- **No secrets in git** — TLS key gitignored and checked by name (Lesson 06);
  GHCR password is a per-run injected token (Lesson 04); Terraform token rule
  (Lesson 11). `.env` is gitignored; `.key`/`.pem` too.
- **No fake evidence** — measurements carry date+command; incidents are real
  (project rules; it is a security property of the *documentation* too).

## 3. What is missing (Week 4 ROADMAP — do not claim it exists)
| Item | Status | Where it will live |
|---|---|---|
| Trivy scan gate in CI | **missing** | `.github/workflows/` new job, `needs: test` |
| Syft SBOM artifact | **missing** | CI upload + `docs/` reference |
| cosign sign/verify | **missing** | CI after push; verify before deploy |
| SOPS + age secrets in git | **missing** (Week 2 item, still open) | encrypted values; TLS secret automation |
| Branch protection / repo settings as code | **missing** | Terraform (Lesson 11) |
| Secret scanning / dependabot | **optional** | GitHub settings |

## 4. Commands — future Week 4 (install per course lesson 02 §7; not runnable today)
```bash
trivy image ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:<sha>
# table of CVEs by severity; gate idea: --exit-code 1 --severity HIGH,CRITICAL
syft packages ghcr.io/.../api:<sha> -o json > sbom.json
# the ingredient list as a committed/downloadable artifact
cosign sign ghcr.io/.../api@sha256:<digest>      # digest, NOT a tag
cosign verify ghcr.io/.../api@sha256:<digest> --certificate-identity ... --certificate-oidc-issuer ...
```
Exact `verify` flags depend on the signing mode chosen in Week 4 (keyless
via GitHub OIDC vs a stored key). Decide, document the choice in an ADR, and
record the real output in `docs/measurements.md`.

## 5. Break it (concept drill — no install needed)
Thought experiment, write the answer: GHCR `latest` is replaced by a
malicious image. Which controls catch it? (a) `latest` alone: **nothing**.
(b) SHA tag pinned in git: the deploy keeps using the recorded digest; the
swap is irrelevant. (c) cosign verify: fails for an unsigned/foreign digest.
Conclusion: **(b) identification + (c) proof**. This is why Lesson 04 forbids
`latest`-only and why signing is by digest.

## 6. Explain back — model answers
1. **Trivy vs Syft?** Known holes vs full ingredient list (now vs future audit).
2. **Why sign a digest, not a tag?** Tags are mutable pointers; a digest is
   the exact bytes. Otherwise the signature can be bypassed by repointing.
3. **What is an SBOM for?** Fast "are we affected?" answers and auditability;
   ingredient transparency.
4. **Where are secrets in this project?** Nowhere in git: injected CI token,
   gitignored TLS key, future SOPS/Terraform-managed secret; state files private.
5. **What does least privilege buy you here?** A compromised CI step can
   publish packages but cannot rewrite the repo or read unrelated secrets.
6. **What is not built?** Trivy/Syft/cosign/SOPS — Week 4, honestly missing.

## 7. Checklist
- [ ] I can define supply chain, CVE, SBOM, digest, signature verification
- [ ] One sentence each: Trivy, Syft, cosign — from memory
- [ ] I can list the six security basics already true in this repo
- [ ] I can explain the `latest`-swap drill and why digests win
- [ ] I know what is missing and will not claim it in interviews
