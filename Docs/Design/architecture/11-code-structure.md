# 11. Code structure: repo layout, modules, boundaries, key interfaces

The goal is a codebase where the **boundaries are enforced by tools, not by memory**. That way a future analyst or engineer, or Claude, can change one part without breaking another.

## 11.1 Repository layout
```
ABIN/
├─ AGENTS.md, CLAUDE.md            routing for people and agents
├─ Docs/                           research, design, architecture, ops runbooks
├─ abin/                           the Python package (one image, three process roles)
│  ├─ core/                        shared kernel: config, errors, ids, time, logging, typing helpers
│  ├─ auth/                        sessions, OIDC callback, API keys, policy (authorize), roles
│  ├─ tenancy/                     tenants, users, memberships, invites
│  ├─ audit/                       append-only audit writer + usage metering buffer
│  ├─ catalog/                     sources, licences, releases (read side): the licence gate lives here
│  ├─ releases/                    release loader for web (pointer polling, verify, swap) + publisher for worker
│  ├─ reference/                   geo + sector reference queries (read from release)
│  ├─ overlays/                    Layer 2 read API
│  ├─ benchmarks/                  Layer 3 read API (hides LEGAL_UNCONFIRMED)
│  ├─ exports/                     export jobs, CSV/Parquet writers with formula escaping
│  ├─ console/                     SQL console: validator (sqlglot) in web, runner in sql-console process
│  ├─ ingest/                      SourceAdapter base, framework (licence gate, snapshots), adapters/<source>.py
│  ├─ disclosure/                  disclosure-control rules, secondary suppression, suppression_log
│  ├─ scoring/                     confidence scoring
│  ├─ web/                         FastAPI app factory, routers (api/, app/), templates/, static/, middleware
│  ├─ worker/                      job definitions and schedules
│  └─ entities/                    (Phase 3) entity graph, consent tokens
├─ transform/                      dbt project (models/staging, models/int, models/pub, tests, contracts)
├─ migrations/                     Alembic migrations for the Postgres control plane
├─ infra/                          OpenTofu: modules/ and stacks/ (edge, network, data, compute)
├─ deploy/                         desired state: staging.yaml, production.yaml; host agent script; compose files; Caddyfile
├─ tests/                          unit/, integration/, security/, a11y/, load/
├─ .github/                        workflows, PR template, CODEOWNERS
├─ pyproject.toml, uv.lock         dependencies locked with hashes
└─ .env.example                    names only, dummy values
```

## 11.2 Layers inside each module
Every feature module (`overlays`, `benchmarks`, `tenancy`, …) has the same internal shape:

```
<module>/
├─ api.py        HTTP layer: FastAPI router, request/response schemas, calls service; no SQL here
├─ service.py    business logic: calls authorize(), repositories, other modules' *public* service functions
├─ repo.py       data access: parameterized SQL against Postgres or the release; tenant_id required
├─ models.py     Pydantic / dataclass types used across the module
└─ __init__.py   exports the module's public interface (what other modules may import)
```
**The direction of calls is always** `api → service → repo`. A `repo` never calls a `service`. A router never touches SQL.

## 11.3 Boundary rules (enforced by import-linter in CI)
| Contract | Rule |
|---|---|
| Layers | `web` → feature modules → `core`. `core` imports nothing from `abin`. |
| Independence | Feature modules import each other **only through their `__init__` public interface**, never `other_module.repo`. |
| Isolation of the console runner | `abin.console.runner` may import only `abin.core` and DuckDB. It must not import `auth`, `tenancy`, Postgres drivers or HTTP clients. |
| Restricted code | `abin.disclosure` and the Phase 2 restricted-zone code must not import `web`. Nothing in the public `web` image imports restricted-zone credentials code. |
| No direct DB from web routers | `abin.web.*` must not import `psycopg`, `sqlalchemy` or `duckdb`. |

A PR that breaks a contract fails `lint`. To change a contract, edit `.importlinter`. That edit is a design change and gets a slow read.

## 11.4 Key interfaces (sketches)
```python
# abin/ingest/base.py
class SourceAdapter(Protocol):
    source_id: str                                 # must exist in ref_source / licensing log
    allowed_hosts: frozenset[str]                  # outbound allowlist
    def fetch(self, ctx: RunContext) -> list[RawFile]: ...

def run_adapter(adapter: SourceAdapter, ctx: RunContext) -> SnapshotId:
    licence = catalog.licence_for(adapter.source_id)
    if licence.status not in {"GREEN", "PERMISSION_GRANTED"} or (
        licence.status == "PERMISSION_GRANTED" and not licence.evidence_ref):
        raise LicenceRefused(adapter.source_id, licence.status)   # nothing fetched, nothing written
    ...

# abin/auth/policy.py
def authorize(actor: Actor, action: Action, resource: Resource) -> None:
    """Raise Forbidden or NotFound. Called by every service function; tests enumerate all routes."""

# abin/releases/loader.py
class ReleaseLoader:
    def current(self) -> Release: ...              # lock-free read of the active release
    def poll_once(self) -> None: ...               # read pointer → download → verify sha256 + Ed25519 sig → swap

# abin/disclosure/rules.py
@dataclass(frozen=True)
class DisclosureParams:
    min_merchants: int; min_merchants_quantile: int; min_suppliers: int
    p_percent: float; max_supplier_share: float

def protect(cells: Table, params: DisclosureParams) -> ProtectedTable: ...   # primary + secondary suppression

# abin/console/runner.py  (runs inside the sql-console container)
def run(query: str, *, timeout_s: float = 10, row_cap: int = 10_000) -> QueryResult: ...
```

## 11.5 Errors and configuration
- **One error hierarchy** in `abin/core/errors.py`: `DomainError` → `NotFound`, `Forbidden`, `Invalid`, `Conflict`, `RateLimited`, `Unavailable`, `LicenceRefused`. One handler maps them to RFC 9457 responses. Unknown exceptions become a 500 with only a `request_id` shown to the user.
- **Config** lives in `abin/core/config.py` (pydantic-settings) as one typed `Settings` object, validated at start-up. Each process role reads only the settings it needs. For example, `web` has no release-signing *private* key setting at all.
- **IDs:** UUIDv7 from `abin/core/ids.py`. **Time:** `abin/core/clock.py`, which is injectable so tests can control "now".

## 11.6 Testing pyramid
| Level | Share | Examples | Speed |
|---|---|---|---|
| Unit | Most | Disclosure rules (with property tests via Hypothesis), confidence formula, the licence gate, key hashing, CSV escaping, the SQL validator | ms |
| Integration | Many | Repositories against real Postgres, RLS, cross-tenant access, release load/verify/swap, console sandbox escapes, dbt build on fixtures | seconds |
| Security | Dedicated suite | Every route has authz; tokens never in logs; the console can't read files or the network; signed-release tampering is rejected | seconds |
| End-to-end | Few | Playwright: sign in with the mock IdP → tree → KPI → export; axe checks | tens of seconds |
| Load | Before each stage | k6 scenario from [01 §1.6](01-workload-and-capacity.md) | minutes |

**Every bug fix starts with a test that fails.** Every security test has been seen to fail once, by breaking the control on purpose (skill rule 6).

## 11.7 Conventions
- Python 3.12, `ruff format`, `mypy --strict` on `abin/`. Docstrings say *why*, not what.
- **No float for money:** `Decimal` in Python, `DECIMAL(18,2)` in SQL, integer kobo in supplier files.
- **Dependencies:** each new dependency needs a sentence in the PR about why, and a check that the package is the real one (name, publisher, downloads). AI-suggested package names are checked before they're installed.
- **Feature flags** are named `ff_<area>_<what>` and default to off.
