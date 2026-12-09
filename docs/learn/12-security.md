# Lesson 12 — Security supply chain: score your ingredients (Week 4, mostly NOT built)

> Honest status 2026-12-09: `trivy`, `syft`, `cosign` are **not installed**
> and not in CI yet. What already exists: non-root containers, pinned
> dependencies, least-privilege CI permissions, no secrets in git, SHA tags.
> This lesson = those basics + the three Week 4 tools, one sentence each to memorize.

## 1. Concept
**Supply chain** = every hand your image passes through: code → deps →
build → registry → cluster. Attackers hide in dependencies and tamper
in transit. Defenses, in order: know what's inside, check for known
holes, prove nobody swapped it.

## 2. The three tools (memorize these sentences)
- **Trivy** — scans the image for known vulnerabilities (CVEs); gate CI: fail on high severity.
- **Syft** — writes the **SBOM**: full ingredient list (every package + version) for later audit.
- **cosign** — **signs** the image digest (cryptographic signature) and can verify it before deploy: "this exact image is the one CI built".

## 3. Our project today
- Lesson 02: `USER appuser` non-root, `python:3.12-slim`, pinned `==` deps
- Lesson 04: CI `permissions: contents: read, packages: write`; token auto-scoped, never in files
- Lesson 06: TLS private key gitignored; `git check-ignore` verifies
- Lessons 04/08: image addressed by SHA/digest, tag lives in git (traceability)
- Missing (Week 4 ROADMAP): Trivy gate in CI, Syft SBOM artifact, cosign signing
- Missing (Week 2 ROADMAP, still open): SOPS+age encrypted secrets in git —
  today TLS secret is manual per namespace (Lesson 08). State it honestly.

## 4. Commands (future Week 4, after installing per course lesson 02 §7)
```bash
trivy image ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:<sha>   # holes report
syft packages ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:<sha> -o json > sbom.json
cosign sign ghcr.io/.../api@sha256:<digest>     # sign by DIGEST, not tag (tags move!)
cosign verify ghcr.io/.../api@sha256:<digest>   # proof before deploy
```
Key trap: sign/verify the **digest** (`@sha256:...`), never the mutable
`latest` tag — a tag can be repointed to different bits.

## 5. Break it (concept drill)
Imagine GHCR `latest` is replaced by a malicious image. SHA-in-git +
cosign verify catches it; `latest` alone catches nothing. This is *why*
Lesson 04 insists on SHA tags — security, not just tidiness.

## 6. Explain back
Q: Trivy vs Syft? A: Trivy = known holes now; Syft = ingredient list for future questions.
Q: Why sign digest not tag? A: tags move, digests don't.
Q: Where do secrets live in this project? A: nowhere in git — CI token auto-scoped, TLS key local/gitignored, future SOPS+age or Terraform-managed (Lesson 11).

## 7. Checklist
- [ ] One sentence each: Trivy, Syft SBOM, cosign — from memory
- [ ] I can list the security basics already true in Lessons 02/04/06
- [ ] I know signing/verification is Week 4, not installed, not in CI yet
- [ ] I will never commit `.env`, tokens, or `*.key` — and I check with `git status` before every commit
