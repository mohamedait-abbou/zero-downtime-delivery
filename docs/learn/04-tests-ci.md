# Lesson 04 — Tests and CI: the robot that refuses to ship a mistake

## Why tests exist (the human problem)
You change one line at 23:00, check `/health` once by hand, push. Next day
users hit `/work?n=0` and get a 500 because you broke validation. Nobody
was watching. A test is the watcher: a promise written as code, runnable by
a machine, forever, without getting tired or forgetting.

## 1. The concepts, defined from zero

**Definition — test:** code that calls other code and **asserts** what
must be true. Example: "calling `/health` returns status 200 and
`status == "ok"`". If the assertion is false, the test *fails loudly*.

**Definition — assertion:** a claim the test checks, e.g.
`assert response.status_code == 200`. In pytest, a false assertion raises
an exception → the test is marked failed.

**Definition — pytest:** the Python test runner. It finds files/functions
named `test_*`, runs each, and prints a summary. What matters to the world
outside is its **exit code**: `0` = all passed, non-zero = something failed.
Machines read exit codes, humans read the pretty text.

**Definition — exit code:** a number a program returns on exit to say how
it ended. Shell stores it in `$?` right after the command. This is the
bridge between "test result" and "should we build an image?" — CI checks
the number, not the text.

**Definition — TestClient:** a FastAPI helper that sends HTTP requests to
the app **in memory**. No port, no server process, no waiting. It exercises
the same routing and JSON conversion as a real request, which makes it
fast and free of flaky "is the port free?" problems.

**Definition — CI (Continuous Integration):** every push triggers an
automated run on a **clean machine** (a disposable VM): install exactly the
pinned dependencies, run the tests. "Clean" is the point: it proves the
repo alone is sufficient, not your laptop's accumulated state.

**Definition — CD (Continuous Delivery/Deployment):** taking a passing
build to the running system automatically. In this project that part is
ArgoCD reading git (Lesson 08). CI tests/builds/publishes; CD deploys.

## 2. Read our tests — `apps/api/tests/test_main.py`

```python
from fastapi.testclient import TestClient
from app.main import app
client = TestClient(app)
```
Import the app object, wrap it in a test client. (The import works because
`apps/api/pytest.ini` contains `pythonpath = .` — see §5, it was a real bug.)

```python
def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"
```
Two promises frozen: reachable (200) and truthful (`status` is `"ok"`).

```python
def test_ready():
    assert client.get("/ready").json() == {"ready": True}
```
Exact JSON equality — even an extra field added later fails this test.
Deliberately strict: changing the contract must be a conscious act.

```python
def test_work_ok():
    body = client.get("/work", params={"n": 5}).json()
    assert body["processed"] == 5
    assert body["version"] == "dev"
```
Checks the computation and the default env value (no APP_VERSION set in
tests). Note: does **not** check `host` — why? The hostname changes per
machine/container; asserting it would make the test environment-dependent.
Choosing what *not* to assert is part of writing good tests.

```python
def test_work_rejects_zero():
    assert client.get("/work", params={"n": 0}).status_code == 400
```
The boundary contract from Lesson 01, frozen.

Why only four tests? Each freezes one meaningful promise. More tests are
not automatically better; each test is a maintenance cost. These four
cover the three endpoints' core behaviour (health, readiness, success
path, rejection path).

## 3. Read the CI workflow — `.github/workflows/ci.yaml` line by line

```yaml
name: ci
```
The workflow's display name in GitHub Actions.

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```
**Definition — trigger:** when the workflow runs. Here: on every push to
`main` **and** on every pull request targeting `main`. (PRs get tested but
cannot publish — enforced later by `if:`.)

```yaml
permissions:
  contents: read
  packages: write
```
**Definition — permissions (least privilege):** the workflow token gets
exactly two abilities: read the repo code, write packages (images). It
cannot delete the repo, change settings, or touch anything else. If an
attacker compromises a step, damage is bounded. This is a security
decision, not boilerplate (Lesson 12).

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
```
**Definition — job:** a group of steps running on one machine. **Definition
— runner:** the machine (`ubuntu-latest` = GitHub-hosted, disposable VM).
Jobs are isolated: `test` and `image` do not share filesystem or state.

```yaml
    defaults:
      run:
        working-directory: apps/api
```
Every `run:` command executes inside `apps/api` — so pytest finds the app
without `cd` in every step.

```yaml
    steps:
      - uses: actions/checkout@v4
```
**Definition — step:** one unit inside a job. **Definition — action
(`uses:`):** a reusable packaged step published by GitHub/community;
`checkout` copies your repo onto the runner. Without it the VM is empty.

```yaml
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
```
Installs the exact Python version the image uses (Lesson 02). Matching
versions matters: a test passing on 3.14 and failing on 3.12 is a lie.

```yaml
      - run: python -m pip install -r requirements.txt
      - run: python -m pytest -q
```
**Definition — `run:`:** a shell command. Install pinned deps, then run
the tests. `-q` = quiet output. If pytest's exit code is non-zero, this
step fails → the job fails → **the image job never starts**.

```yaml
  image:
    needs: test
    if: github.event_name == 'push'
```
`needs: test` = the hard gate. Tests fail → no image. Ever.
`if:` = only publish on a *push*; a pull request is tested but can never
put an image on the shelf. **Why:** untrusted code (a PR from a fork) must
not publish artifacts. Two independent safety rules, both one line.

```yaml
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
```
`buildx` = the modern Docker builder (better caching, multi-platform
capable). We do not cache across runs here — a known, honest limitation;
adding registry cache is a Week-4 improvement.

```yaml
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```
**Definition — GHCR:** GitHub Container Registry, our image shelf.
**Definition — `${{ secrets.GITHUB_TOKEN }}`:** a token GitHub creates
automatically for each run, scoped by the `permissions:` block above.
Important: it is **never written in the repo**, and it expires. This is the
project-wide rule "no secrets in git" working as designed (Lesson 12).

```yaml
      - uses: docker/build-push-action@v6
        with:
          context: ./apps/api
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/api:${{ github.sha }}
            ghcr.io/${{ github.repository }}/api:latest
```
Builds `apps/api` and pushes **two tags**:

- `${{ github.sha }}` — the commit SHA. Unique, immutable, traceable:
  this image *is* this commit.
- `latest` — convenience only. It moves with every push, so it must never
  be the only tag. Ranking: **SHA/digest = truth, latest = shortcut**.

**Definition — digest:** the image's content fingerprint,
`@sha256:...`. Unlike tags, it cannot be repointed. Signing and pinning
should use digests (Lesson 12). Our first published digest was recorded in
`docs/measurements.md`.

## 4. Commands — run the gate yourself, break it, read the results

```bash
cd apps/api
python3 -m pytest -q
# 4 passed in ~1s
echo "exit=$?"        # exit=0  -> CI would continue
```

Break one promise locally (do **not** push it):
```bash
# temporarily change assert response.status_code == 200 to == 201
python3 -m pytest -q
# FAILED tests/test_main.py::test_health - assert 200 == 201
echo "exit=$?"        # exit=1  -> CI would stop, no image built
# revert the change (git checkout -- tests/test_main.py)
```
Feeling the exit code flip 0 → 1 is the single most important part of this
lesson. Everything else is packaging around that number.

Ask GitHub what actually happened (public API, no token):
```bash
curl -s https://api.github.com/repos/mohamedait-abbou/zero-downtime-delivery/actions/runs \
  | jq '.workflow_runs[0] | {run_number, status, conclusion, head_sha}'
# conclusion: "success" means test AND image succeeded (or are still running: status)
curl -s https://api.github.com/repos/mohamedait-abbou/zero-downtime-delivery/actions/runs/<RUN_ID>/jobs \
  | jq -r '.jobs[] | "\(.name): \(.status) \(.conclusion)"'
```
Verify the published image exists and which tags it has (requires a
logged-in Docker for private images; ours is public):
```bash
docker manifest inspect ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:latest >/dev/null && echo "latest exists"
docker manifest inspect ghcr.io/mohamedait-abbou/zero-downtime-delivery/api:<a-known-sha> >/dev/null && echo "SHA tag exists"
```

## 5. Recorded failures worth knowing (real, from docs/debug-log/measurements)
- **`ModuleNotFoundError: No module named 'app'`** when running pytest: the
  import path depended on *how* pytest was invoked. Fix committed:
  `apps/api/pytest.ini` with `pythonpath = .`. Lesson: put environment
  decisions in the repo, not in your shell history.
- **Actions HTML showed "0 workflow runs" while the API already reported
  `in_progress`.** Lesson: the API is the truth; UI caches. Wait/verify,
  do not panic.
- **CI was written but not executed for days.** Lesson: unexecuted code is
  a hypothesis, not a feature. The first real run (`#1`) is recorded with
  its URL in `docs/measurements.md`.

## 6. Explain back — model answers
1. **Why both pytest and CI if pytest runs locally?** Local run uses your
   machine's state; CI proves the repo alone suffices, on a clean VM, every
   push.
2. **What exactly does `needs: test` do?** Makes the image job depend on
   the test job; a failed test means no image is built/pushed.
3. **Why does a PR never publish an image?** `if: github.event_name == 'push'`
   — only pushes to main publish; PRs are tested only.
4. **Why tag by SHA *and* `latest`?** SHA = immutable truth for GitOps and
   auditing; `latest` = human convenience. Never rely on `latest` alone.
5. **Where does the GHCR password live?** Nowhere in the repo: GitHub
   injects a per-run, permission-scoped token (`secrets.GITHUB_TOKEN`).

## 7. Checklist
- [ ] I can define test, assertion, pytest, exit code, CI, CD
- [ ] I broke one assert, saw exit 1, reverted, saw exit 0 again
- [ ] I can walk `ci.yaml` top-to-bottom without notes
- [ ] I found the `needs:` gate and the `if:` publishing rule
- [ ] I verified a run via the public API and a SHA tag in GHCR
- [ ] I can explain SHA vs `latest` and why GitOps needs the SHA
