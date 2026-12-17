# Glossary

Plain definitions of the terms used in this folder.

| Term | Meaning |
|---|---|
| **API key** | A long random secret a customer's program sends with each request to prove which tenant it acts for. We store only a keyed hash of it. |
| **Audit log** | An append-only record of security-relevant actions (who did what, when). Used as evidence; never edited. |
| **Availability / SLO** | The share of time (or of requests) the service works. An *SLO* (service level objective) is our target, such as 99.5%. |
| **Backpressure** | Refusing new work quickly when a queue is full, instead of letting everything slow down. |
| **Cache** | A fast copy of an answer so it doesn't have to be computed again. Ours are keyed by release ID, so they never go stale. |
| **CDN** | Content Delivery Network: servers near users (for example Cloudflare's Lagos data centre) that terminate connections and serve cached files. |
| **CI/CD** | Continuous Integration (automatic checks on every change) and Continuous Delivery (a repeatable path to production). |
| **Container** | A packaged app with its dependencies, run in isolation (Docker). One image can run as several containers. |
| **CSP** | Content Security Policy: a browser header listing where scripts and styles may come from. It blocks most injected-script attacks. |
| **CSRF** | Cross-Site Request Forgery: a trick that makes a signed-in browser send an unwanted request. Stopped with tokens and SameSite cookies. |
| **DDoS** | Distributed denial of service: flooding a service with traffic. Absorbed at the CDN edge. |
| **Dead-man's switch** | A check that alerts when an expected "I ran" signal *doesn't* arrive. |
| **Disclosure control** | Rules that stop published statistics revealing one merchant or supplier (minimum counts, dominance rules, suppression). |
| **DuckDB** | A small, fast analytical database that runs inside our process and reads files directly. No server to run. |
| **dbt** | A tool for writing data transformations as SQL models, with tests and lineage. |
| **Egress / ingress** | Traffic leaving / entering a system. |
| **Error budget** | The amount of failure an SLO allows, such as 43 minutes a month at 99.9%. |
| **Expand / contract migration** | Changing a database in two safe steps: add the new thing first, remove the old one later, so running code never breaks. |
| **Health check (liveness / readiness)** | Liveness: is the process alive? Readiness: can it serve traffic right now? |
| **High availability (HA)** | Running redundant copies so one failure doesn't stop the service. |
| **htmx** | A small JavaScript library that lets server-rendered HTML update parts of a page without a full reload. |
| **IaC (Infrastructure as Code)** | Describing servers, DNS and networks in files (OpenTofu) that are reviewed and applied, instead of clicking in consoles. |
| **IdP (identity provider)** | The service that signs users in and handles passwords, passkeys and MFA, then tells us who the user is (OIDC). |
| **Idempotent** | Safe to repeat: doing it twice has the same effect as once. |
| **Immutable** | Never changed after creation. A fix is a new version. |
| **Load balancer** | Spreads requests across several servers and stops sending to unhealthy ones. |
| **Modular monolith** | One deployable application divided into strictly separated modules. Simpler to run than microservices. |
| **mTLS** | Mutual TLS: both sides present certificates, so the server knows exactly which supplier is connecting. |
| **Object storage** | Cheap storage for files ("objects") reached over HTTP (S3-compatible). Can be versioned and locked. |
| **Object lock** | A storage setting that prevents anyone, including us, from deleting or overwriting an object for a set period. Protects against ransomware. |
| **OIDC / PKCE** | OpenID Connect: the standard sign-in protocol between our app and the IdP. PKCE is an extra check that stops stolen sign-in codes being used. |
| **p95 / p99** | 95th / 99th percentile: 95% (99%) of requests were faster than this. |
| **Pepper** | A secret mixed into a hash and kept outside the database, so a database leak alone isn't enough to check guesses. |
| **Processor (NDPA)** | A company that handles personal data on our behalf (cloud, IdP, Cloudflare). Needs a written agreement. |
| **Rate limit / quota** | A rate limit caps requests per second; a quota caps total use per month. |
| **Release** | One immutable, signed, versioned set of published data files. The API serves exactly one current release. |
| **Reverse proxy** | A server in front of the app (Caddy) that receives requests, adds headers and limits, and forwards them to app containers. |
| **RLS (Row-Level Security)** | A Postgres feature that filters rows by a rule (for example tenant) inside the database, as a second line of defence. |
| **RPO / RTO** | Recovery Point Objective (how much data we may lose) / Recovery Time Objective (how long we may be down). |
| **Stateless** | A server that keeps nothing important locally, so it can be replaced or copied freely. |
| **Tenant** | One customer organization. Its data and keys are isolated from other tenants. |
| **TLS** | The encryption behind HTTPS. |
| **Tunnel (Cloudflare Tunnel)** | An outbound-only encrypted connection from our server to Cloudflare, so the server needs no open inbound ports. |
| **Valkey** | An open-source in-memory store (a Redis fork) used for counters and short-lived cache. |
| **WAF** | Web Application Firewall: edge rules that block common attack patterns. |
| **WCAG 2.2 AA** | The international web accessibility standard, at its middle conformance level. |
| **ZTNA** | Zero-Trust Network Access: reaching admin tools per user and per service with identity checks, instead of a VPN that puts you "on the network". |
