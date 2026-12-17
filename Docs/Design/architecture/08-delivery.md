# 8. Delivery: from a commit to production

Rules applied: `rules/delivery.md` and `rules/review.md`. The central rule: **the system that checks isn't the system that changes.** CI tests and builds, and holds **no production credential**. Production *pulls* what a person approved.

## 8.1 Branches and pull requests
- **Trunk-based:** `main` is always deployable. Short-lived branches (`feat/…`, `fix/…`, `docs/…`) live for days, not weeks.
- **Every change is a PR**, including docs and infrastructure. A person reads every line before merging. Claude may write the change, but a human always reviews and merges it.
- **Small PRs:** about 100 lines is comfortable, 1,000 is too many. Refactors go in their own PRs.
- **PR template** (`.github/pull_request_template.md`): **Why** / **Change** / **Testing** (including the test that fails without this change) / **Not verified** / **Rollback**.
- **Branch protection on `main`:** a PR is required; the `ci-gate` check must pass; no force-push; linear history. A required approving review turns on when a second person gets write access (until then the boundary is who can push). The settings are checked by hand monthly, because console settings don't show up in diffs.

## 8.2 CI pipeline (GitHub Actions, no secrets on PRs)
| Job | What | Fails on |
|---|---|---|
| `lint` | ruff (lint + format check), mypy (strict on `abin/`), import-linter (module boundaries, see [11](11-code-structure.md)) | Any error |
| `test-unit` | pytest, with coverage reported (not gated at first; gated once the codebase settles) | Any failure |
| `test-integration` | pytest against Postgres and Valkey service containers; cross-tenant tests; SQL console sandbox tests | Any failure |
| `dbt` | `dbt build` on fixture snapshots: models, tests, contracts, release-gate checks | Any failure |
| `security` | gitleaks, pip-audit, CodeQL, Semgrep | High-severity findings, secrets |
| `a11y` | Playwright + axe-core on key pages ([09](09-frontend-and-accessibility.md)) | Any serious or critical violation |
| `infra` | `tofu fmt -check`, `tofu validate`, tflint, Checkov/Trivy config scan (**no cloud credentials**) | Any error |
| `build` (on `main` only) | Build the image with pinned base digests, SBOM (Syft), scan (Trivy), push to GHCR, **sign with cosign keyless** | Critical vulnerability with a fix available, or signing failure |
| **`ci-gate`** | One required job that **fails unless every needed job succeeded**, including when a job was skipped or cancelled | Any non-success |

- Workflows start with `permissions: {}` and grant per job only what's needed (for example `packages: write` and `id-token: write` for `build`). Checkout uses `persist-credentials: false`. Actions are pinned to full SHAs with the version in a comment.
- **Fork and PR runs get no secrets.** Their code is untrusted.

## 8.3 Deploy: a pull model with a human approval
```
 merge to main ─▶ CI builds + signs image (digest D) ─▶ bot opens PR "deploy D to staging" ─▶ auto-merge
                                                       ─▶ staging host agent sees new digest, verifies signature, rolls out
 person checks staging (smoke tests pass automatically) ─▶ opens/approves PR "deploy D to production" (human merge)
                                                       ─▶ production host agent pulls, verifies, migrates (expand), rolls out
```
- **Desired state** lives in the repo: `deploy/staging.yaml` and `deploy/production.yaml` list image digests, migration version and config version. **Changing production means merging a PR** to `deploy/production.yaml`, read by a person.
- **The deploy agent on each host** is a small systemd timer plus a script. It is ours, kept short and reviewed. Every 60 s it:
  1. reads the desired-state file through a **read-only deploy key** scoped to this repo;
  2. if the digest changed: **verifies the cosign signature** (identity is our GitHub workflow on `main`), pulls the image by digest, runs pending **expand** migrations with the migration role, and does a **rolling restart** (container 1, wait until ready, container 2);
  3. if ready fails, rolls back to the previous digest and alerts;
  4. reports the result to the deploy log and metrics.
- **Production credentials stay in production.** GitHub can't reach the hosts, and the hosts only read from GitHub. This meets the delivery rule without a paid deploy tool.
- **Rollback:** revert the deploy PR (or let the agent roll back automatically on a failed ready check). Images are immutable and stay in GHCR for 90 days. If the change included a contract migration, the PR must say "cannot be undone" and explain why.

## 8.4 Infrastructure changes (OpenTofu)
- All infrastructure is code under `infra/`: DNS, Cloudflare tunnel and rules, hosts, firewalls, Postgres, buckets, buckets' lifecycle and locks, and billing alerts.
- **State** sits in a remote S3-compatible backend with **OpenTofu client-side state encryption** turned on, locking, versioning and restricted access. State holds secrets.
- **State is split by layer** (`infra/stacks/edge`, `network`, `data`, `compute`), so a mistake in one can't destroy another. Irreplaceable resources (buckets with raw data, Postgres) have `prevent_destroy`.
- **Stage A process:**
  1. CI checks syntax and policy only.
  2. Isaac runs `tofu plan -out` from the admin workstation (through ZTNA, with credentials from the secrets manager, never kept in a shell profile).
  3. The plan output goes into the PR.
  4. A person reads every create, update and destroy.
  5. Merge, then run `tofu apply` on that saved plan.
- **Later:** move plan and apply to a dedicated IaC runner with its own credentials and an approval step (for example a hosted Terraform/OpenTofu runner), once there are two engineers.
- **A cost check in the PR:** the price of planned resources (Infracost or similar) is compared with the monthly ceiling.

## 8.5 Environments
| Env | Where | Data | Access | Purpose |
|---|---|---|---|---|
| `local` | Developer laptop, `docker compose` | Fixture snapshots, synthetic benchmarks, a mock IdP | Developer | Build and test |
| `staging` | Its own small host, its own cloud project and secrets, `staging.app.<domain>` | Real public data, synthetic partner data | **Behind Cloudflare Access** (team only) | Rehearse deploys, migrations, load tests, DAST |
| `production` | Stage A host(s) | Real | Customers and free analyst accounts (open sign-up from Phase 1, D-35) | Serve |

- Differences between environments live in **configuration**, never in branches.
- Destroying staging can't touch production: separate state, secrets, cloud project and cost ceiling.
- **Production secrets never enter a laptop shell.**

## 8.6 Versions
- **App:** each image is identified by its digest. Releases are tagged `vYYYY.MM.DD-N` for people.
- **Data:** release IDs `YYYY-MM-DD.N` ([04](04-data-platform.md)).
- **API:** `/v1` path version ([03](03-application.md)).

## 8.7 Measuring delivery
We track monthly from Stage A: lead time from merge to production, deploy frequency, change failure rate, time to restore, and rework. Each emergency change is recorded and reviewed within a few days.
