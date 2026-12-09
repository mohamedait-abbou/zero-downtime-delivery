# Lesson 11 — Terraform: infrastructure as paper too (NOT built yet)

> Honest status: Terraform is not installed on this machine and
> `infra/terraform/` does not exist yet (verified 2026-12-09). This lesson
> teaches the concept + the exact future plan from ROADMAP Week 2/4.

## 1. Concept
Same GitOps idea, one level down: instead of clicking in a web UI to
create a GitHub repo/setting, you write **declarative desired state**
("repo X exists, public, branch protection on, one secret set") and the
tool converges reality to it. Repeatable, reviewable in git, rebuildable.

## 2. Words
IaC (infrastructure as code), provider (plugin that talks to GitHub API),
resource (one managed object), state (record of what Terraform believes
exists — can contain secrets: treat like gold, keep out of git), plan
(show diff, change nothing), apply (make it real), destroy.

## 3. Our project — future plan (ROADMAP Week 2 item + Week 4 bootstrap)
`infra/terraform/` with GitHub provider managing: this repository's
description/topics, branch protection on `main`, and **one** secret.
Needs a GitHub personal token created by *you* in the GitHub UI, passed
via environment variable — never written in a file, never committed.
Until that token exists: scaffold + `validate` only, no `apply`, say so.

Contrast to memorize: Helm/ArgoCD manage *inside* the cluster (Lesson 07–08);
Terraform manages things *outside/around* it (here: GitHub itself).

## 4. Commands (future, after install per dockyard-course/02-INSTALL-FREE.md §5)
```bash
terraform version
cd infra/terraform
terraform init       # download provider plugin
terraform fmt        # format code (harmless, do first)
terraform validate   # syntax/logic check, changes nothing
terraform plan       # SHOW the diff — always read it fully
terraform apply      # only when plan is exactly what you intend
```
Install itself is apt/HashiCorp repo steps in course lesson 02 — do not
improvise curl|sudo blindly; read each line (Lesson 13 debug method applies).

## 5. Break it
`plan` with a wrong repo name shows a create you did not intend — that is
the safety moment: plan is the break-it-and-see stage. Never skip to apply.

## 6. Explain back
Q: Declarative vs imperative? A: "repo exists with these settings"
(state) vs "run these clicks in this order" (script steps).
Q: Why is state sensitive? A: it mirrors real config incl. secrets;
leaking state = leaking config. `.gitignore` it, back it up privately.
Q: Why plan before apply — always? A: apply is real-world change; plan is review in terminal + git diff.

## 7. Checklist
- [ ] I can explain IaC + provider + state + plan in one sentence each
- [ ] I know Terraform manages GitHub here, ArgoCD manages the cluster
- [ ] I know apply needs my personal token via env, never a committed file
- [ ] Not installed yet: I will not claim `terraform apply` ran until it did
