# Lesson 04 — Tests + CI/CD: the robot quality gate

## 1. Concept
**pytest**: promises written as code. Each test freezes one behavior;
a machine can read pass/fail as exit code (`0` = all good, non-zero = bad).
**CI** (Continuous Integration): on every push, a *clean* machine runs the
tests + builds the image. Proof it works somewhere else, not just
"works on my laptop". **CD** in this project = ArgoCD deploying from git (Lesson 08).

## 2. Words
Exit code, assertion, clean runner, registry (GHCR = GitHub's image
shelf), tag, secret token, permission (least privilege).

## 3. Our project
**`apps/api/tests/test_main.py`** — 4 promises: health 200+ok; ready true;
work n=5 processed=5 version=dev; work n=0 → 400. `TestClient` calls the
app in memory: no port, no server needed.

**`.github/workflows/ci.yaml`** (read line by line):
- Lines 3–7: run on push/PR to `main`
- Lines 9–11: permissions — read code, **write packages only** (least privilege)
- Lines 14–25 job `test`: clean Ubuntu, Python 3.12, install pinned deps, `pytest -q`
- Lines 27–29 job `image`: `needs: test` (gate: no tests pass = no image),
  `if: push` (pull requests test but can never publish)
- Lines 33–45: buildx, login GHCR with auto-provided `secrets.GITHUB_TOKEN`
  (never written in code), push tags: **commit SHA** + `latest`

Why SHA tag: `latest` moves and lies; a SHA names exactly one build and
matches one git commit. Lesson 08 pins this tag in git.

## 4. Commands
```bash
cd apps/api && python3 -m pytest -q; echo "exit=$?"     # expect 0
# break one promise locally (do NOT push it):
#   edit a test assert 200 -> 201, run pytest, see failure + exit=1, revert
docker manifest inspect ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:latest >/dev/null && echo exists
curl -s https://api.github.com/repos/mohamedait-abbou/zero-downtime-delivery/actions/runs \
  | jq '.workflow_runs[0] | {status, conclusion, head_sha}'
```

## 5. Break it
The local assert edit above. Also recall the recorded bug: pytest first
failed `ModuleNotFoundError: app` → fixed by `apps/api/pytest.ini`
(`pythonpath = .`) so the fix lives in the repo, not in how you type it.

## 6. Explain back
Q: Why both pytest *and* CI? A: pytest is the checklist; CI is the
inspector who runs it on a clean machine every push.
Q: Why can't a PR publish an image? A: `if: push` — untrusted code must
not reach the shelf. Q: Why is the token safe? A: GitHub creates it per
run, scoped by `permissions:`, never stored in files.

## 7. Checklist
- [ ] I ran pytest: 4 passed, exit code 0; broke one assert: exit non-zero
- [ ] I can walk `ci.yaml` top to bottom in my own words
- [ ] I found the SHA tag and `latest` lines
- [ ] I can explain `needs:` as a gate in one sentence
