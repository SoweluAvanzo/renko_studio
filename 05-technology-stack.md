# Technology Stack Selection — Waterfall
## Adaptive Renko / Event-Driven Proprietary Trading System (MVP)

> Derived from `03-architecture-design.md`. Selects concrete technologies for
> each component (C1–C12) and cross-cutting concern, constrained by the
> interface contracts (I-1…I-11) and architectural decisions (AD-1…9).
> Every choice is justified against the architecture's priority drivers and
> records the main rejected alternative. The bias throughout: **fewest moving
> parts a small team can operate, maximum determinism, buy/managed over build
> for anything non-differentiating.**

---

## 1. Selection Principles (in priority order)

1. **Parity by construction (NFR-101).** The brick/feature core must be *literally the same code* in live and backtest. → strongly favors **one primary language** with a single shared core library, not a polyglot split.
2. **Determinism is a coding discipline, not a product.** The strategy is latency-tolerant (seconds), so we do **not** need C++/ultra-low-latency. We need *exact, reproducible* arithmetic and ordering. → favors a high-productivity language with integer/decimal numerics.
3. **Small-team operability (NFR-501–503).** Prefer **managed services** and a **near-monolith topology** over distributed infrastructure the team would have to run 24/7.
4. **Fail-safe & auditable (AD-2, AD-7, NFR-601).** The safety plane runs as an independent process; the audit store is append-only and tamper-evident.
5. **Evolvability at the seams (Arch §9).** Choose tools whose abstractions don't block later additions (second venue, RL sizing, tokenization).

---

## 2. Primary Language Decision (the keystone)

**Chosen: Python 3.12+ as the single primary language** for the core, agents, consensus, risk, execution, and backtester.

**Why:**
- One language ⇒ the brick engine (C3) and feature builder (C4) are a single shared library imported identically by the live service and the backtester ⇒ **parity by construction** (the dominating driver).
- The strategy is latency-tolerant (seconds), which removes the usual reason to reach for a systems language. The bottleneck is correctness and operability, not nanoseconds.
- Best-in-class quant/ML/data ecosystem for a small team; fastest path to a *working* system.

**How determinism is guaranteed in Python (non-negotiable rules):**
- All price and brick-boundary arithmetic uses **integer minor units (ticks)** or `Decimal` — **never `float`** for any decision-affecting comparison.
- The core (C3/C4) is **synchronous, single-threaded, and free of wall-clock, randomness, locale, env, and dict/set-iteration-order dependence.** Time is always *event time* carried in the data (AD-1, AD-3).
- No multiprocessing/threading inside the deterministic core.

**Rejected alternatives:**
- *Rust/C++ for the whole system* — over-built for seconds-latency; higher small-team burden; slower to a working product.
- *Polyglot (Rust core + Python research)* — directly threatens parity unless bound into one binary. **Kept as a deferred escape hatch only:** if profiling later proves a hot path, port *that function* to Rust via PyO3 and run the identical compiled core in both live and backtest. Not adopted in MVP.
- *Go* — fine for services, weaker quant/ML ecosystem, would still need Python for research ⇒ polyglot parity risk.

---

## 3. Component-by-Component Stack

| Comp | Responsibility | Chosen technology | Rejected / deferred |
|------|----------------|-------------------|---------------------|
| **C1 Ingestion** | Venue connectivity, canonical events | Native exchange **WebSocket** SDK for the chosen venue for market data; **CCXT** for unified REST (order/balance) to ease later multi-venue | *CCXT for market-data WS* (extra layer, more latency/quirks) — use native WS for the data feed, CCXT for trading calls |
| **C2 Data Quality & Store** | Validation, durable raw/canonical events, point-in-time | **PostgreSQL + TimescaleDB** (live event log, hypertables) | *Kafka* (operational weight a small team shouldn't run for single-venue MVP) |
| **C3 Brick/Event Engine** | Deterministic bricks, multi-resolution | **Pure-Python core**, integer/`Decimal` math, no external deps | Rust/PyO3 (deferred escape hatch) |
| **C4 Feature Builder** | Deterministic features | **Pure-Python + NumPy** with controlled, deterministic ops | Pandas in the hot path (index/ordering footguns) — confine Pandas/**Polars** to research |
| **C5 Signal Agents** | Explainable signals | **scikit-learn** (classical ML) + Python rules; **Polars** for feature frames | Deep-learning frameworks (no black-box in MVP, FR-404) |
| **C6 Consensus** | Deterministic aggregation | **Pure-Python** weighted-vote rule | — |
| **C7 Execution & Reconciliation** | Order state machine, fills, reconcile | **CCXT** (REST) + venue WS for order/fill updates; hand-written deterministic order state machine | *Off-the-shelf OMS* (overkill; opaque) |
| **C8 Audit & Observability** | Append-only audit; metrics/logs/traces | **PostgreSQL append-only, hash-chained** audit tables; **Prometheus + Grafana** (metrics), **structured JSON logs** + **Loki** (or managed logging), **OpenTelemetry** correlation-ids, **Alertmanager** | *On-chain anchoring* (deferred, FR-905); *blockchain audit* (unneeded weight) |
| **C9 Risk & Limits** | Limits, halt/flatten authority | **Separate Python service**, independent liveness; in-memory limit state + Postgres persistence | Embedding risk in the pipeline process (violates AD-2 independence) |
| **C10 Operator Control & Kill-Switch** | Human controls, dashboard | **FastAPI** control API + **Grafana** for monitoring + a minimal admin web UI; **OIDC/SSO + RBAC** | Building a heavy custom frontend (use Grafana for read-only views) |
| **C11 Config & Versioning** | Versioned params/models/limits | **Git** as source of truth + **Pydantic**-validated config; promotion via PR/CI; **MLflow** for model/experiment versioning | Live-editable config DB (violates AD-5 "no live hand-edits") |
| **C12 Backtest/Paper** | Replay over shared core | **Same Python core**, deterministic event-replay harness; **Parquet on S3-compatible object storage** for historical datasets; **MLflow** run tracking | A separate research re-implementation (forbidden — breaks parity) |

---

## 4. Cross-Cutting Stack

| Concern | Choice | Justification |
|---------|--------|---------------|
| **Runtime** | Python 3.12+, typed, **mypy/pyright strict** | Static typing catches a large class of LLM-introduced errors early |
| **Async/IO** | `asyncio` for IO-bound C1/C7 only; core stays synchronous | Determinism in core; concurrency only at the edges |
| **Numerics** | integer ticks / `Decimal` for decisions; NumPy for vectorized features | Exact, reproducible arithmetic (NFR-101) |
| **Data validation** | **Pydantic v2** on every interface boundary (I-1…I-11) | Enforces contracts; rejects malformed events early |
| **Inter-component flow (MVP)** | **In-process** pipeline within one trading service; raw events + audit persisted to Postgres for replay/recovery | Simplest deterministic, debuggable topology; durability via the store, not a broker |
| **Topology** | 2 services: (a) trading pipeline C1–C7, (b) safety/control C9/C10; shared Postgres; object storage for history | Honors AD-2 (independent safety plane) without a microservice sprawl |
| **Secrets** | **Cloud secret manager / Vault**; trade-only API keys, withdrawals disabled | NFR-401/403; the worst case cannot move funds |
| **Containerization** | **Docker**; **Docker Compose** (single VM) or a **managed container service** (e.g. Fargate/Fly/Render) | Avoid Kubernetes for a small team in MVP |
| **IaC** | **Terraform** | Reproducible, reviewable infra; no click-ops |
| **CI/CD** | **GitHub Actions** | Runs lint, type-check, unit, property, **parity**, integration, security scans; gated promotion |
| **Testing** | **pytest**, **Hypothesis** (property-based), coverage, optional **mutmut** (mutation) | Property tests are ideal for the deterministic core and risk invariants |
| **Formal verification** | **TLA+/TLC** for the safety plane (C9) and order state machine (C7) invariants only | Proportionate formal rigor where money/safety lives |
| **Security tooling** | **Bandit/Semgrep** (SAST), **gitleaks** (secret scan), **Trivy** (container scan), **Dependabot** (deps) | Catches the security mistakes LLMs most commonly introduce |
| **Observability** | Prometheus + Grafana + Alertmanager + OpenTelemetry + structured logs | First-class per FR-901; small-team-operable |
| **Hosting** | **Single cloud region**, managed Postgres, managed container runtime | NFR-201/204; minimal ops; DR via managed backups + tested restore |

---

## 5. Stack-Level Risks & Mitigations

| # | Risk | Mitigation |
|---|------|-----------|
| S1 | **Python float nondeterminism** sneaking into the core | Lint rule banning `float` in C3/C4 decision paths; integer/`Decimal` only; CI parity test |
| S2 | **Pandas index/ordering footguns** breaking determinism | Pandas/Polars confined to research; core uses explicit NumPy/Python with fixed ordering |
| S3 | **CCXT/exchange API drift or hidden quirks** | Pin versions; contract tests against the venue **testnet**; native WS for data; treat CCXT as trading-only adapter |
| S4 | **Postgres/Timescale as a single point of failure** | Managed HA + automated backups; tested restore (NFR-204); halt-safe if store unavailable |
| S5 | **In-process monolith limits horizontal scale** | Acceptable for single-venue MVP; interfaces (I-1…I-11) already allow extracting components to services later |
| S6 | **asyncio complexity at the IO edges** (reconnects, backpressure) | Keep async strictly at C1/C7; explicit reconnect/heartbeat logic; backpressure → halt-safe |
| S7 | **TLA+ skill barrier for a small team** | Limit formal models to the two safety-critical state machines; keep them small; pair with property tests that encode the same invariants |

---

## 6. Phased Adoption (don't stand up everything on day one)

- **Phase 0:** Python repo + types + lint + CI + Postgres/Timescale + object storage + secret manager + Terraform skeleton.
- **Phase 1–2:** core (C3/C4), ingestion (C1/C2), parity harness — minimal infra.
- **Phase 3–5:** agents/consensus/risk/control/execution + TLA+ models + testnet contract tests.
- **Phase 6–7:** backtester/paper + full observability + integration/soak.
- **Phase 8+:** security tooling hardening, pen test, audit; only then live-small.

This sequencing matches the implementation guide (`06-implementation-guide.md`) and keeps the operational surface proportional to progress.

---

## 7. What This Stack Deliberately Excludes (and why)

- **Kubernetes, Kafka, microservice mesh** — operational weight unjustified for a single-venue, latency-tolerant, small-team MVP.
- **Deep-learning / GPU infrastructure** — FR-404 mandates explainable models in MVP.
- **Smart-contract / chain tooling** — tokenization & DAO deferred (G8, full G5).
- **Multi-region, colocation** — single region suffices (NFR-201); revisit only with latency-sensitive or multi-venue phases.

The result is a stack a 3-developer team can actually build, run 24/7, and audit — while leaving every deferred capability a clean place to attach.
