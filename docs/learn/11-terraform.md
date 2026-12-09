# Lesson 11 — Terraform: the same declarative idea, one level down (Week 2/4 — not built)

> **Honest status 2026-12-09:** `terraform` is **not installed** on this
> machine and `infra/terraform/` **does not exist**. This lesson teaches the
> full model + the exact plan from ROADMAP Week 2/4. Nothing here has been
> applied yet; never claim otherwise.

## Why Terraform exists (the problem)
GitOps fixed the cluster (Lesson 08). But the cluster is not everything:
the **GitHub repository itself** — description, topics, branch protection,
the one secret — was created by clicking in a web UI. Clicks are: not
reviewable, not repeatable, not reproducible if the repo is deleted, and
invisible to a colleague. Same disease as manual `kubectl`, one level up.

**Definition — Terraform:** a tool that manages external infrastructure
from **declarative files**: you write what should exist; it computes and
performs the changes needed to make reality match, and records what it did.

**Definition — declarative vs imperative:**
- Imperative: "create repo, then set public, then add topic, then set
  protection" (a script: steps in order; re-running duplicates/errors).
- Declarative: "this repo exists with these settings" (a state; re-running
  is safe, it converges).
Same shift as Dockerfile→K8s→ArgoCD: you described **what**, not **how**.

**Definition — IaC (infrastructure as code):** infrastructure described in
files, versioned in git, reviewed like code. Terraform is one IaC tool.

## 1. The vocabulary, precisely

**Definition — provider:** a plugin that knows how to talk to one system's
API (here: the GitHub provider). The provider maps Terraform resources to
real API calls. Without the provider, Terraform knows nothing about GitHub.

**Definition — resource:** one managed object, declared in HCL. Example
shape (plan only — not applied):
```hcl
resource "github_repository" "dockyard" {
  name        = "zero-downtime-delivery"
  description = "Zero-downtime delivery platform on kind + ArgoCD"
  visibility  = "public"
  has_issues  = true
}
```
**Definition — HCL:** HashiCorp Configuration Language — Terraform's syntax
(blocks with `{}`, key = value).

**Definition — state:** a file (default `terraform.tfstate`) mapping your
declarations to real object IDs, so Terraform can tell create/update/delete
apart. **State can contain sensitive values** (like a token in a secret
resource). It must be stored securely and **never committed**. In a team you
use a remote backend with locking; solo-local means a gitignored local state
+ a private backup. `terraform destroy` without state would orphan real objects.

**Definition — plan:** the calculated diff between state/reality and your
files. It changes nothing. You read it, fully, before applying.

**Definition — apply:** execute the planned changes. Real-world side effects.

**Definition — drift:** same word as GitOps: someone changed reality outside
Terraform (clicked in the GitHub UI) → next plan shows the correction.

**Analogy:** Terraform is a surgeon with an X-ray. `plan` is the X-ray
showing exactly what will be cut; `apply` operates; `state` is the patient
file. Operating without reading the X-ray is malpractice.

## 2. What Terraform will manage in THIS project (ROADMAP, not built)
Per ROADMAP Week 2: "Terraform manages the GitHub repo, one secret and
branch protection." Concrete future scope:
- repo description + topics (README already contains the exact About text)
- branch protection on `main` (require CI checks, no force-push)
- **one** repository secret (e.g. a value the future automation needs)
- *not* the repo creation necessarily (it exists and holds this code) —
  managing an existing repo is `import`-style adoption; decide and document.

Boundary to memorize: **Terraform = outside/around the cluster (GitHub).**
**Helm/ArgoCD = inside the cluster (workloads).** Both are declarative; do
not mix their jobs.

## 3. The token problem (a real security decision, plan it now)
The GitHub provider must authenticate with a **personal access token** you
create in the GitHub UI. Rules:
- store it in an environment variable (`GITHUB_TOKEN`), never in `.tf`/git;
- never in shell history if avoidable (`export` from your own terminal);
- it is *your* credential: least scope (repo admin only if branch protection
  requires it), rotate if exposed;
- `*.tfstate`, `*.tfvars` containing secrets → `.gitignore` *before* first apply.
No secrets in git is a project-wide rule (AGENTS.md) — Terraform is no exception.

## 4. Commands — what you will run when installed (not runnable yet)
Install per `dockyard-course/02-INSTALL-FREE.md` §5 (HashiCorp apt repo).
Then, in a future `infra/terraform/`:
```bash
terraform version
terraform init        # download the GitHub provider plugin; creates .terraform/
terraform fmt         # canonical formatting (harmless; do it first)
terraform validate    # syntax + provider schema check; no API changes
terraform plan        # the X-ray: read EVERY line of the diff
terraform apply       # only after the plan is exactly what you intend
terraform state list  # what Terraform believes it owns
terraform destroy     # remove what it owns (dangerous: read plan first)
```
Reading a plan: `+` create · `~` update in place · `-` delete ·
`-/+` replace (destroy+create). A surprise `-/+` on a repo is an incident
waiting; that is why plan is sacred.

## 5. Break it (concept drill, zero side effects today)
Look at the example `github_repository` block: change the repo name to a
typo. Because the name is what identifies the repo, Terraform would plan a
**replacement** (`-/+`: delete the old repo, create a new one) — the plan
would show that you are about to destroy the real repository. The drill:
*always read the plan, every line*, especially `-/+`. This is also how you
catch a wrong variable before it touches real GitHub settings. (Whether
Terraform even owns the existing repo is the `import` decision noted earlier.)

## 6. Explain back — model answers
1. **Declarative vs imperative, one sentence each.** "This must exist"
   (state, convergent, re-runnable) vs "do these steps in this order"
   (script, order-dependent).
2. **Why is state sensitive and never in git?** It maps to real objects and
   can contain secrets; leaking it leaks configuration/identity. Gitignore +
   private backup or remote backend.
3. **Why plan before apply, always?** Plan is real-world review in the
   terminal + code review: it shows exactly what will change.
4. **Terraform vs ArgoCD, one line.** Terraform manages the world around the
   cluster (GitHub settings); ArgoCD manages workloads inside it.
5. **Where does the token live?** In an environment variable you set
   yourself, scoped minimally — never committed, never in state files.
6. **What is not built yet?** Installation, `infra/terraform/`, repo
   settings/branch protection/secret management. Say it plainly.

## 7. Checklist
- [ ] I can define provider, resource, state, plan, apply, drift
- [ ] I can explain declarative vs imperative with the repo example
- [ ] I know Terraform (outside) vs ArgoCD (inside) precisely
- [ ] I know the token/state secrecy rules and will follow them
- [ ] I know none of this is installed/applied yet — and I say so honestly
