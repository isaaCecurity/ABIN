# 5. Security architecture

This applies `rules/security.md`, `rules/identity-secrets.md`, `rules/app-design.md` and OWASP ASVS 5.0 **level 2**. The threat-by-threat view is in [../threat-model.md](../threat-model.md); this document describes how the controls are built.

## 5.1 Principles
1. **Defence in depth.** Every important control has a second layer: the edge plus the app, the code plus Postgres row-level security, the Nigerian disclosure check plus the public re-check.
2. **Least privilege.** Each process, key and person gets only what its job needs (see the tables in [04 §4.3](04-data-platform.md) and §5.4).
3. **Fail closed.** If a setting is missing, a signature is bad or a licence is unknown, refuse.
4. **Assume breach.** For every component, know what it can reach, how we would notice, and how we recover ([../threat-model.md](../threat-model.md)).
5. **Evidence from normal work.** PRs, CI runs, the audit log and restore drills are the compliance record.

## 5.2 Customer identity (people at lenders)
- **Use an established identity provider (IdP).** Requirements:
  - OIDC with PKCE;
  - TOTP and **passkeys** (passkeys resist phishing);
  - per-organization **enterprise SSO (SAML/OIDC)**, because banks will ask to sign in with their own directory;
  - an admin API for invites and disabling users;
  - a data processing agreement (DPA) and a known data region;
  - a reasonable free or startup tier.
- **Shortlist** (prices are not checked; **verify before choosing**, then record in D-11): Zitadel Cloud, WorkOS, Auth0 and Clerk. Self-hosting Keycloak or Zitadel is possible, but it adds a critical service to run and patch, so we don't do it in Stage A.
- **Policies:**
  - MFA is required for every user.
  - Passkeys are offered first.
  - Passwords (where used) must be at least 15 characters, or 8 with MFA. They are checked against breached-password lists, with no composition rules and no forced rotation (NIST 800-63B-4).
  - Login throttling is handled by the IdP.
- **We key accounts on the IdP's `sub`, never on email.** We verify the ID token's signature, `iss`, `aud`, `exp` and `nonce`, and we reject `alg=none`.
- **Self-service sign-up from Phase 1** (D-35, which replaces "invites only in Phases 1–2"): verified email, a bot check, a sign-up rate limit per IP, and the terms accepted at sign-up. Each new user gets their own `research` tenant on the free tier (D-37). Instant sign-up or a waitlist is still open (C1).
- **Invites** still add users to an existing org (lenders' teams). An org admin invites users by email; the invite is single-use, expires after 72 h, and is bound to that email.
- **Leavers:** an org admin removes the user. We then delete their sessions and revoke any API keys they created, unless another org admin keeps them.

## 5.3 Workforce identity (ABIN staff and machines)
- **Accounts:** every account (GitHub, cloud, Cloudflare, registrar, IdP admin, secrets manager, email) uses MFA with **hardware security keys, two per person** (FIDO2). SMS is never used.
- **Admin accounts:** separate admin identities for `abin_admin` in the app, and least-privilege roles in the cloud.
- **Break-glass:** one break-glass account per critical vendor. Its credentials are sealed offline, a use alerts at once, and access is tested twice a year.
- **Second administrator:** every critical account has two named admins (the recovery rule).
- **Machine identities:** CI deploys to the cloud using **OIDC federation** (short-lived tokens, no stored cloud keys) where the provider supports it. Every machine identity has an owner, a scope and an expiry date, listed in the key inventory (§5.4).

## 5.4 Secrets
- **Secrets manager:** Infisical Cloud or Doppler (choose after a pricing and DPA check; record as D-27). There are separate projects for `staging` and `production`, plus `ng-restricted` from Phase 2.
- **Injection at run time:** on the host, a systemd unit uses a **machine identity scoped to that host's environment** to fetch secrets into the container environment at start-up. Nothing is baked into images; no `ENV` or `ARG` holds a secret. `.env` is for local development only and is git-ignored from the first commit.
- **Scanning in three places:** a gitleaks pre-commit hook, gitleaks over the full history in CI, and GitHub push protection. The `abin_live_` key prefix makes our own keys detectable.
- **Key inventory**, kept in `Docs/Ops/key-inventory.md` (names, owners and rotation dates only, **never values**):

| Secret | Used by | Rotation | Owner |
|---|---|---|---|
| Postgres app password | web, worker | 90 days, on any exposure, when an admin leaves | Isaac |
| Object storage keys (one per role) | worker, web, backup | 90 days | Isaac |
| API-key HMAC pepper | web | Yearly with dual-pepper overlap (verify against old and new) | Isaac |
| Release signing key (Ed25519) | worker (private), web (public) | Yearly, or on compromise; old public keys kept to verify old releases | Isaac |
| Session signing / CSRF key | web | 90 days with overlap | Isaac |
| IdP client secret | web | 180 days | Isaac |
| Cloudflare tunnel token | cloudflared | Yearly | Isaac |
| Backup encryption key | backup job | Yearly; two holders; restore-tested | Isaac + co-founder |

- **If a secret leaks:** revoke, rotate, read the issuer's logs, then clean git history, and record the lesson. Prove the old value no longer works by presenting it and expecting a 401.

## 5.5 Encryption
- **In transit:** TLS everywhere ([02 §2.4](02-edge-and-network.md)).
- **At rest:** provider encryption on volumes, managed Postgres and object storage. That protects against stolen disks, not against a stolen credential, so it's one layer, not the whole answer.
- **Field-level (Phase 3, personal zone):** names and identifiers of directors and sole proprietors are encrypted with AES-256-GCM through a vetted library (envelope encryption: a data key per table, wrapped by a key-encryption key held in the secrets manager or a KMS). We never build our own crypto.
- **Backups:** encrypted before they leave the host (age or restic), with the key held separately by two people. A restore is tested monthly ([06](06-reliability.md)).
- **Hashing:** HMAC-SHA-256 for API keys (high entropy, see [03 §3.5](03-application.md)), SHA-256 for session IDs, and Argon2id only if we ever store a human password (we don't: the IdP does).

## 5.6 Hosts and containers
- **OS:** Ubuntu LTS with automatic *security* updates (unattended-upgrades). Kernel reboots happen in a weekly window, one host at a time from Stage B. We alert on update failures and on "no update applied in 7 days" (the patching rule).
- **Hardening:**
  - SSH by key only, reachable only through ZTNA;
  - no root login and one named admin user;
  - an NTP-synced clock;
  - IPv6 off unless used;
  - the cloud metadata endpoint blocked from containers;
  - host firewall plus provider firewall, default deny.
- **Containers:**
  - built from slim, **digest-pinned** base images;
  - run as a non-root user with a read-only root filesystem (with writable `tmpfs` only where needed);
  - `--cap-drop ALL`, `no-new-privileges`, the default seccomp profile, and CPU and memory limits;
  - no Docker socket mounted anywhere.
- **The server is disposable.** It is rebuilt from OpenTofu plus cloud-init, never repaired by hand. A suspect host is preserved (logs and a snapshot), then replaced.

## 5.7 Supply chain
- **Python:** dependencies are locked with hashes (`uv lock`), and installs use `--require-hashes`. `pip-audit` and GitHub dependency review run on every PR. Renovate (or Dependabot) opens update PRs weekly, with security updates opened immediately.
- **CI:**
  - GitHub Actions are pinned to full commit SHAs;
  - `permissions: {}` is the default at the top of every workflow, with `persist-credentials: false`;
  - PR runs get no secrets.
- **Images:** an **SBOM** is generated (Syft) and the image is **scanned** (Trivy). The build fails on critical vulnerabilities that have a fix available. Images are **signed** (cosign keyless via GitHub OIDC). Deploys reference **image digests**, not tags, and verify the signature before running.
- **Data supply chain:** source snapshots are hashed and object-locked, and releases are signed ([04](04-data-platform.md)).

## 5.8 Application security controls (ASVS L2 highlights)
| Area | Control |
|---|---|
| Input | Pydantic models with an allowlist of codes, size limits on everything, and rejection of unknown fields (`extra='forbid'`) |
| Output | Jinja autoescape on. JSON is serialized by the framework. CSV is formula-escaped. |
| Injection | Parameterized SQL only (SQLAlchemy Core or psycopg). No string-built SQL outside the sandboxed console. No `eval`, no shell calls with user input. |
| Headers (set in Caddy) | `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` (everything off), `Cross-Origin-Opener-Policy: same-origin`, and the CSP below |
| CSP (app) | `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'self'; font-src 'self'; frame-ancestors 'none'; form-action 'self'; base-uri 'none'; object-src 'none'`. No inline scripts; htmx and chart code are self-hosted. |
| CORS | `api.` allows no browser origins by default. API clients are servers, not browsers. |
| Errors | Generic messages plus a `request_id`. Details are logged only on the server. |
| Files (Phase 2 uploads) | Size caps, a content check (not just the extension), generated names, a virus scan, and storage outside any web root |
| Outbound | Host allowlist, no redirects, timeouts (SSRF protection) |
| Business logic | Quotas, the free tier's daily cap (D-35), idempotency keys, invite expiry, and a second person approving any change to disclosure parameters |

## 5.9 Security testing
| Test | When | Gate |
|---|---|---|
| Unit and integration tests for authz, including cross-tenant and every route covered | Every PR | Must pass |
| SAST: CodeQL and Semgrep (Python rules) | Every PR | Fails on high-severity findings |
| Secret scan (gitleaks) | Every PR, plus the full history weekly | Must pass |
| Dependency and image scan | Every PR, plus nightly | Critical with a fix available fails |
| DAST: OWASP ZAP baseline scan against staging | Weekly, and before each release | High-severity findings fail the release |
| Outside port scan and header scan of production | Weekly | Anything unexpected opens an incident ticket |
| External penetration test | Before the first partner data arrives (Phase 2), then yearly. Phase 1 goes public (D-35) with the DAST, port and header scans above instead, because Phase 1 holds only public data and the budget can't cover a paid test. | Findings tracked to closure |

**Fix targets:** known-exploited or critical internet-facing issues within 48 h, high within 7 days, medium within 30 days, low at the next planned work. Each gets an owner and date, or a written decision not to fix.

## 5.10 Incident response essentials
- The runbook (`Docs/Ops/runbooks/incident.md`, to be written) covers who declares an incident, who can cut off a system, the contact list held outside our systems, and evidence handling.
- **Clocks:**
  - Under NDPA, NDPC must be notified **within 72 h** of becoming aware of a personal-data breach that is a risk to people, and the affected people immediately if the risk is high.
  - Under the Cybercrimes Act (summary only), cyber incidents are reported within 72 h.
  - Each supplier contract sets its own notice clock.
- **Who records "aware":** a named person records the time when we became aware. That moment starts the 72-hour clock.
