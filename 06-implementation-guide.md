# Implementation Guide — Driving a Claude LLM to Build the Platform (Waterfall)
## Adaptive Renko / Event-Driven Proprietary Trading System (MVP)

> Synthesizes the whole chain (`01`–`05`) into an operational guide for using a
> **Claude LLM as the primary implementer**, in a waterfall sequence with hard
> human gates. It is written *to Claude and to the humans supervising it*. It
> encodes Claude's strengths to exploit and its known failure modes to fence
> off, a strict clarification protocol, and a full quality regime: planning,
> design, implementation, formal verification, and testing (unit, property,
> integration, penetration, and security audit).
>
> **This is a money-handling system. The governing rule is: correctness and
> capital safety beat speed and feature count, always.**

---

## 1. How to Use This Guide

- Work **strictly phase by phase (0 → 9)**. Do not begin a phase until the previous phase's **exit gate** is signed off by a human (the lead developer or quant, as noted).
- Each phase has: *Inputs · Tasks · Claude-specific guidance · Pitfalls to avoid · Tests · Exit gate (human sign-off)*.
- Claude produces **small, reviewable increments** (one component or one slice at a time), each on its own branch/PR, each with tests **actually executed** and real output shown.
- When anything is unclear, ambiguous, or money/safety-affecting, **Claude stops and asks** per §3. Guessing on those is a defect, not initiative.

---

## 2. Operating Contract for Claude (Strengths & Failure Modes)

### 2.1 Strengths to exploit
- **Spec-faithful coding** from explicit contracts → feed Claude the interface contracts (I-1…I-11), requirement IDs (FR/NFR), and acceptance gates verbatim; ask it to cite the requirement each unit of code satisfies.
- **Test generation & property reasoning** → use Claude heavily for unit/property tests, edge-case enumeration, and invariants.
- **Refactoring & documentation** → keep modules small; let Claude maintain docstrings, ADRs, and runbooks alongside code.
- **Mechanical breadth** → adapters, serialization, config schemas, boilerplate, and exhaustive error-branch handling.

### 2.2 Known failure modes — and the guardrail for each
| Failure mode | Guardrail (mandatory) |
|---|---|
| **Hallucinating library/exchange APIs** (CCXT, venue endpoints, lib methods) | Claude must **verify every external API against current official docs** before use, and write a **contract test against the venue testnet** before relying on it. No API used from memory. |
| **Claiming tests pass without running them** | Claude must **run** tests and **paste real terminal output**. A claim of success without pasted output is rejected at review. Never state "tests pass" unverified. |
| **Reward-hacking tests** (weakening asserts, `xfail`/`skip`, trivial tests to go green) | Tests are **human-reviewed**; assertion-weakening or skips require explicit justification; **mutation testing** periodically checks the suite actually catches bugs. Changing a test to make code pass is forbidden without sign-off. |
| **Float/determinism slips** | Lint rule bans `float` in C3/C4 decision paths; **parity test** in CI; property tests assert determinism. |
| **Spec drift / over-engineering / scope creep on long tasks** | Small PRs scoped to one component; each PR states which FR/NFR it implements and **what it deliberately does not do**. Anything beyond scope → propose, don't build. |
| **Shallow edge-case handling** (partial fills, reconnects, races) | Edge cases are **enumerated up front** in the component design doc and each becomes a named test; reviewer checks coverage of the enumerated list. |
| **Concurrency/time bugs** | Core is single-threaded/synchronous; async only at C1/C7 with explicit, tested reconnect/backpressure logic. |
| **Security mistakes** (hardcoded secrets, weak auth, logging secrets, broad keys) | SAST + secret-scan in CI; secret-handling rules in §9; pen test + audit phase (Phase 8). |
| **Overconfidence / fabricated metrics** | Any performance/edge claim must be backed by a reproducible run artifact; no invented numbers. |
| **Context loss across a large codebase** | Maintain a living `ARCHITECTURE.md`/`DECISIONS.md`; re-read the relevant contract before each change; keep modules independently comprehensible. |

### 2.3 Three standing rules
1. **Verify, don't assert.** Run it, show the output, then claim it works.
2. **Small and reversible.** One slice, one PR, green CI, human review, merge.
3. **When in doubt, ask (§3).** On anything touching money, safety, or an ambiguous spec, stop.

---

## 3. Clarification Protocol (when Claude must stop and ask a human)

Claude **must pause and request human clarification** — rather than guess — whenever a decision is:

- **Money-affecting:** position sizing, limits, order types, fee/slippage assumptions, what "flatten" does, rounding of order quantities.
- **Safety-affecting:** any halt/kill-switch/reconciliation/limit-breach behavior, or any failure-mode response.
- **Spec-ambiguous:** the requirement docs (`01`–`05`) are silent, contradictory, or under-specified for the case at hand.
- **External-uncertain:** exchange API semantics that can't be confirmed from official docs/testnet.
- **Security-sensitive:** key scope, auth, data retention, what may be logged.
- **Numeric/threshold gaps:** any currently-placeholder value (capital cap, drawdown/daily-loss limits, uptime, significance threshold, brick-size bounds, reconnect/stale thresholds, reconciliation tolerance).

**How to ask (required format):**
> **Decision needed — [area].** Context: … . Options: (A) … [implication], (B) … [implication], (C) … . **Recommendation:** (A) because … . **Blocking:** yes/no.

Claude proposes a recommended option with rationale; the human decides; the decision is recorded in `DECISIONS.md` with date and owner. **Do not silently default on any item above.**

---

## 4. Verification Discipline (applies to every phase)

- **Definition of Done (global):** code + types pass strict checks · unit + property tests written and **executed with pasted output** · the FR/NFR it implements cited · edge cases from the design doc covered · docs/runbook updated · human review approved.
- **CI is the gate, not Claude's judgment.** A PR merges only when the pipeline (lint, mypy/pyright, unit, property, **parity**, integration where applicable, SAST, secret-scan) is green on the runner.
- **No mocking away the thing under test.** Mocks are for external IO (exchange, clock at the edges), never for the deterministic core's logic.
- **Reproducibility:** every backtest/experiment result is a versioned, seeded artifact (MLflow run id) — never a number typed into chat.

---

## 5. Waterfall Phase Plan

### Phase 0 — Foundations & Data *(gate owner: lead dev)*
**Inputs:** `02`–`05`. **Tasks:**
- Repo, strict typing, lint (incl. the **no-`float`-in-core** rule), CI skeleton, Terraform skeleton, Postgres/Timescale, object storage, secret manager.
- **Acquire and validate the historical dataset** (trades for BTC/ETH on the chosen venue); profile gaps/quality; load to Parquet/object storage.
- Define **all interface schemas (I-1…I-11)** as Pydantic models first (contracts before code).
**Claude guidance:** generate the config schema, CI, and data-quality report tooling; do **not** invent data you don't have — if the dataset is missing/poor, **stop and ask** (R2 in `04`).
**Pitfalls:** assuming clean data; hidden time-zone/epoch issues in raw data.
**Tests:** data-quality checks (continuity, ordering, sanity) with pasted reports.
**Exit gate:** usable, profiled dataset present; schemas reviewed; CI green. *(This is the most common hidden schedule sink — do not skip.)*

### Phase 1 — Deterministic Core (C3 brick engine + C4 features) *(gate owner: quant + lead dev)*
**Tasks:** implement classic Renko + ATR/vol-normalized bricks, multi-resolution, confirmed-vs-partial distinction, integer/`Decimal` math; build the **parity harness** (same code, replay vs. live-shaped input).
**Claude guidance:** write the **spec and invariants first**, then property-based tests (Hypothesis) for: determinism (same input ⇒ same bricks), monotonic brick ids, reversal correctness, no look-ahead. Implement to pass them.
**Pitfalls:** float creeping in; wall-clock/ordering dependence; off-by-one on reversals; partial bricks leaking into decisions.
**Tests:** property + unit + **parity test** (bit-for-bit) in CI (NFR-101).
**Exit gate:** parity proven on the historical dataset; invariants hold under property testing. *(This is the keystone — do not proceed until parity is bit-for-bit.)*

### Phase 2 — Ingestion & Persistence (C1 + C2) *(gate owner: lead dev)*
**Tasks:** native WS market-data client, canonicalization, validation, durable append to Timescale, replay capability, feed-health + **stale → halt-safe** signal.
**Claude guidance:** async confined here; explicit reconnect/heartbeat/backpressure; verify WS message formats against **official docs**, not memory.
**Pitfalls:** silent gap-dropping; unbounded buffers; reconnect storms; out-of-order handling.
**Tests:** fault-injection (drop/dup/reorder/disconnect) → assert halt-safe; replay reproduces stored bricks.
**Exit gate:** induced feed faults each produce correct halt-safe behavior.

### Phase 3 — Agents & Consensus (C5 + C6) *(gate owner: quant)*
**Tasks:** 2–3 explainable agents (rule/classical-ML) emitting {direction, confidence, rationale}; deterministic weighted-vote consensus, flat-on-tie; event-triggered cadence; config-driven weights/toggles.
**Claude guidance:** keep models explainable (FR-404); rationale text mandatory; no execution authority in agents.
**Pitfalls:** look-ahead in features; overfitting via excessive tuning; non-deterministic model inference.
**Tests:** determinism of signals; consensus truth-table tests incl. ties; no-look-ahead property; walk-forward harness exists (edge proof deferred to Phase 7).
**Exit gate:** signals/consensus deterministic and explainable; consensus matches its spec table exactly.

### Phase 4 — Risk Plane & Control (C9 + C10) + **Formal Verification** *(gate owner: lead dev + sponsor for limits)*
**Tasks:** independent risk service: exposure/P&L/daily-loss/drawdown limits, pre-trade checks, **halt/flatten authority** over the pipeline (I-8); operator control API + kill-switch (I-9) with OIDC/RBAC; dashboard.
**Formal verification:** model the **risk/halt state machine in TLA+** and check safety invariants, e.g.:
- *no order may be emitted while a halt is active;*
- *exposure never exceeds the configured maximum;*
- *a limit breach eventually forces flatten+halt;*
- *kill-switch ⇒ no new orders and flatten initiated.*
Property tests mirror each TLA+ invariant in code.
**Claude guidance:** **stop and ask** for every numeric limit (placeholders) and for the precise semantics of "flatten" and "halt". Implement only after sign-off.
**Pitfalls:** risk logic coupled into the pipeline (must be independent, AD-2); race between breach detection and order emission; auth gaps on control endpoints.
**Tests:** TLC model check passes; property tests for each invariant; control-API authz tests; **kill-switch drill** test.
**Exit gate:** TLA+ invariants verified; kill-switch and limit-breach drills pass; sponsor-approved limits in versioned config.

### Phase 5 — Execution & Reconciliation (C7) + order state machine FV *(gate owner: lead dev + quant)*
**Tasks:** target-position → order translation; deterministic **order/position state machine**; partial fills, rejects, rate limits; continuous reconciliation; churn suppression; trade-only keys.
**Formal verification:** model the **order state machine in TLA+** — invariants: *no duplicate/orphan orders after crash-restart (idempotency); internal position converges to exchange truth; reconciliation divergence ⇒ halt-safe.*
**Claude guidance:** all venue calls via CCXT verified against **testnet**; never use mainnet for development; **stop and ask** on rounding/min-notional/quantity-precision rules.
**Pitfalls:** double-submitting on retry; mis-handling partial fills; assuming instant fills; reconciliation tolerance guesswork (ask).
**Tests:** **contract tests against the exchange testnet**; crash-restart idempotency tests; reconciliation-divergence → halt test.
**Exit gate:** testnet round-trips correct; idempotent recovery proven; divergence triggers halt.

### Phase 6 — Backtester/Paper (C12) & Audit/Observability (C8) *(gate owner: quant + lead dev)*
**Tasks:** deterministic replay backtester over the **same core**; fee/slippage/latency models calibrated to live fills; MLflow run tracking; **paper/shadow mode** (full live path, simulated C7); append-only **hash-chained audit** with end-to-end correlation-ids; metrics/logs/alerts/dashboard.
**Claude guidance:** the backtester must **import the same C3/C4** — any divergent re-implementation is rejected. Audit must allow reconstructing one trade tick→fill.
**Pitfalls:** backtest/live drift; look-ahead in cost models; audit gaps breaking reconstruction; unrealistic fills.
**Tests:** backtest⟷paper consistency; **audit reconstruction** test for a sample trade (FR-902); alerting fires on induced faults.
**Exit gate:** reproducible backtests; audit reconstruction succeeds; observability verified.

### Phase 7 — Integration, End-to-End & Paper Trading *(gate owner: quant + lead dev + sponsor)*
**Tasks:** wire all components; run **full end-to-end on live data in paper mode** for the agreed duration; run **walk-forward edge proof** vs. buy-and-hold and the ATR-Renko baseline at the **pre-agreed significance threshold** (must be fixed before this phase — see clarification protocol).
**Claude guidance:** present results as MLflow artifacts; **no invented numbers**; if the edge fails the threshold, **report it honestly** — this is the project's alpha kill-gate (R1 in `04`).
**Pitfalls:** declaring success on in-sample luck; ignoring transaction costs; cherry-picking windows.
**Tests:** soak/stability over the paper period; chaos/fault-injection across the whole pipeline; performance under peak event rate (NFR-302).
**Exit gate:** paper period completed; edge demonstrated out-of-sample **or** an explicit stop/pivot decision recorded.

### Phase 8 — Penetration Testing & Security Audit *(gate owner: lead dev + external reviewer)*
**Tasks:** threat model (STRIDE) of the control API, secrets, key scope, data store, and deployment; **penetration test** of the control/admin surface (authn/authz, injection, rate-limit, secret exposure); dependency/container/secret scans; verify **no withdrawal path** exists; verify least-privilege keys and that secrets never appear in logs.
**Claude guidance:** Claude assists with the threat model, SAST triage, and fixes; **independent humans (not the author)** run/validate the pen test and audit — do not let the implementer self-certify security.
**Pitfalls:** self-attested security; over-broad API keys; verbose logging of sensitive data; unauthenticated internal endpoints.
**Tests:** SAST/secret/container scans clean or risk-accepted; pen-test findings remediated; key-scope and log-redaction verified.
**Exit gate:** security audit sign-off; all high/critical findings closed.

### Phase 9 — Go-Live Readiness *(gate owner: sponsor)*
**Tasks:** verify **all seven SRS §5 acceptance gates** (parity, halt-safe, kill-switch, paper, edge, audit reconstruction, compliance sign-off); operational readiness review (DR drill, runbooks, on-call); start **live-small** with a capped allocation under heightened monitoring.
**Exit gate:** sponsor go-live decision; capital cap and monitoring in effect.

---

## 6. Testing Strategy (depth, and who does what)

| Layer | Purpose | Owner | Notes |
|-------|---------|-------|-------|
| **Unit** | Per-function correctness | Claude (run + paste) | Fast, deterministic, no network |
| **Property-based (Hypothesis)** | Invariants & determinism of core/agents/consensus/risk | Claude, human-reviewed | The primary defense for the deterministic core |
| **Parity** | Bit-for-bit backtest⟷live bricks/features | CI gate | NFR-101; blocks merge on any drift |
| **Contract (testnet)** | Real exchange semantics for C1/C7 | Claude + human | Against venue **testnet**, never mainnet in dev |
| **Integration** | Component-to-component via real interfaces (I-1…I-11) | Claude + human | Minimal mocking; real Postgres |
| **End-to-end / Paper** | Full pipeline on live data, no real orders | quant + lead dev | Phase 7 soak |
| **Fault-injection / Chaos** | Halt-safe under feed loss, divergence, crash, peak load | lead dev | Asserts AD-7 fail-safe everywhere |
| **Performance / Soak** | Sustained 24/7 + volatility peaks (NFR-301/302) | lead dev | Multi-day paper run |
| **Mutation (periodic)** | Does the suite actually catch bugs? | lead dev | Anti reward-hacking check |
| **Formal (TLA+)** | Safety invariants of C9 & C7 state machines | lead dev + Claude assist | Proportionate, two models only |
| **Penetration** | Control/admin attack surface | **independent human** | Not self-certified |
| **Security audit** | Secrets, key scope, deps, containers, retention | **independent human** + Claude assist | Phase 8 gate |

**Coverage philosophy:** chase *invariant coverage and edge-case coverage*, not a line-coverage percentage. Every enumerated edge case (from each component's design doc) maps to a named test.

---

## 7. Formal Verification — Scope & Restraint

- **Model only the two money/safety state machines:** the risk/halt machine (C9) and the order/reconciliation machine (C7), in **TLA+**, checked with **TLC**.
- **Invariants to prove (examples):** halt ⇒ no new orders; exposure ≤ max; breach ⇒ eventual flatten; kill-switch ⇒ flatten + no orders; crash-restart ⇒ no duplicate/orphan orders; divergence ⇒ halt.
- **Do not** attempt to formally verify the whole system, the ML agents, or the brick math (covered by property tests + parity). Over-investing in formal methods would sink a small team.
- **Bridge to code:** each TLA+ invariant has a corresponding runtime assertion + property test, so the spec and the implementation are checked against the same statements.

---

## 8. Design Discipline (between requirements and code)

For **each component**, before coding, Claude produces a short **component design note** containing: the contract (inputs/outputs from I-…), the FR/NFR satisfied, the **enumerated edge cases and failure modes**, the invariants, and the test list. Humans review the design note *before* implementation. This front-loads the thinking where Claude is strongest (enumerating cases from a spec) and catches drift before it becomes code.

---

## 9. Coding & Security Standards (always-on rules)

- **Determinism:** no `float`, wall-clock, randomness, locale, env, or iteration-order dependence in C3/C4; event time only.
- **Money math:** integer minor units / `Decimal`; explicit rounding rules confirmed with humans; never lose precision silently.
- **Secrets:** only from the secret manager; **never** in code, config files, logs, error messages, or chat; trade-only keys, withdrawals disabled.
- **Fail-safe:** any unhandled/ambiguous degraded state ⇒ halt + flatten, never trade-through.
- **Idempotency:** all execution and persistence operations safe under retry/restart.
- **Auditability:** every decision carries a correlation-id from tick to fill; all config/model changes versioned and attributable.
- **No live hand-edits:** all config/model changes go through Git + CI promotion (AD-5).
- **Honesty:** Claude never claims a test/result it did not run; never fabricates metrics; reports failures plainly.

---

## 10. Per-Phase Definition of Done (summary)

A phase is done when: its tasks are merged via small reviewed PRs; **all listed tests are executed with pasted real output and green in CI**; FR/NFR traceability is cited; the design notes and runbooks are updated; the named **human gate owner has signed off**; and any decisions taken under §3 are recorded in `DECISIONS.md`. Only then does the next phase begin.
