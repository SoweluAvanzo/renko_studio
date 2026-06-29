# Software Requirements Specification (SRS) — Conceptual Design
## Adaptive Renko / Event-Driven Proprietary Trading System (MVP)

> Waterfall-style specification derived from `01-requirements-responses.md`.
> This document defines **what** the system must do and **how well**, at the
> conceptual level. It deliberately avoids technology choices (the next step).
> Requirements are numbered, prioritized (MoSCoW), and traced to goals G1–G10.

---

## 1. Introduction

### 1.1 Purpose
Specify the functional and non-functional requirements for the MVP of an
event-driven, Renko-based automated trading system that trades BlocksVentures'
proprietary capital in spot BTC and ETH on a single exchange.

### 1.2 Scope (MVP)
The system ingests one venue's market data, transforms it into deterministic
Renko/ATR bricks at multiple resolutions, generates trading signals from a small
ensemble of explainable agents, aggregates them into a single position decision
under hard risk constraints and human oversight, executes spot orders, and
records every step for audit. Tokenization, DAO governance, multi-venue routing,
derivatives, leverage, shorting, and external client money are **out of scope**.

### 1.3 Definitions
- **Brick / bar:** a discrete unit of price movement of fixed (or vol-scaled) size; the atomic event of the system.
- **Confirmed brick:** a brick whose boundary has been definitively crossed; only confirmed bricks drive decisions.
- **Resolution:** a brick-size setting; the system maintains several simultaneously.
- **Agent:** a component that consumes bricks/features and emits a directional signal with a confidence and a rationale.
- **Consensus:** the deterministic rule that combines agent signals into one target position.
- **Parity:** identical brick/feature output between backtest and live for identical inputs and parameters.
- **Halt-safe:** the system's default degraded state — flatten and stop trading rather than trade on bad inputs.

### 1.4 Stakeholders
BlocksVentures principal (capital owner / go-live authority); quant-trader (strategy acceptance); lead developer (operational readiness); external counsel (compliance gate); operators (on-call).

### 1.5 Assumptions & Constraints
- Small team (~3 developers + part-time quant + fractional counsel).
- Proprietary capital only; no public offering in MVP.
- Trade-only exchange API access; withdrawals disabled.
- Latency-tolerant strategy (seconds, not microseconds).
- Single cloud region acceptable for MVP.

### 1.6 MoSCoW priorities
**M** = Must (MVP-blocking), **S** = Should (valuable, MVP if capacity allows), **C** = Could (nice-to-have), **W** = Won't (explicitly deferred).

---

## 2. Functional Requirements

### 2.1 Market Data Ingestion (FR-100) — traces G1, G6
- **FR-101 (M):** The system shall connect to the configured exchange and continuously receive the trade stream for each configured instrument (BTC, ETH).
- **FR-102 (M):** The system shall timestamp every received market event at ingestion with a monotonic, point-in-time-correct clock reference.
- **FR-103 (M):** The system shall detect feed anomalies — gaps, out-of-order events, sequence/heartbeat loss, crossed/locked books — and flag the stream as degraded.
- **FR-104 (M):** On a degraded or stale feed beyond a configurable threshold, the system shall enter the halt-safe state (FR-720).
- **FR-105 (M):** The system shall persist all raw ingested market events durably for replay, backtest, and audit.
- **FR-106 (S):** The system shall support a secondary read-only data source for cross-checking marks/balances.
- **FR-107 (W):** On-chain and macroeconomic feeds are deferred; ingestion interfaces shall not preclude their later addition (see FR-901).

### 2.2 Brick / Event-Bar Engine (FR-200) — traces G1, G2, G3
- **FR-201 (M):** The system shall transform the trade stream into **close-based classic Renko bricks** per instrument.
- **FR-202 (M):** The system shall additionally support **ATR/volatility-normalized brick sizing** per instrument.
- **FR-203 (M):** The engine shall be **deterministic**: identical input events and parameters shall yield bit-for-bit identical bricks in both live and backtest modes (parity).
- **FR-204 (M):** The engine shall expose only **confirmed** bricks to decision components; open/partial bricks may be exposed for monitoring only and shall never trigger orders.
- **FR-205 (M):** The engine shall support a **configurable reversal threshold**, defaulting to a 2-brick reversal.
- **FR-206 (M):** The engine shall apply documented, logged bad-tick filtering before brick formation.
- **FR-207 (M):** The system shall maintain **multiple resolutions simultaneously** (a fixed small ladder, e.g. three) derived from the same event stream (G3).
- **FR-208 (S):** The engine shall designate one resolution as **primary for execution** and expose the others as context.
- **FR-209 (W):** Imbalance/dollar/point-and-figure bars are deferred; the engine's bar abstraction shall be extensible to them.

### 2.3 Adaptive Brick Sizing (FR-300) — traces G2
- **FR-301 (M):** The system shall compute brick size for each instrument as a function of recent realized volatility, recomputed on a fixed schedule and held constant within the period.
- **FR-302 (M):** The system shall enforce hard minimum/maximum brick sizes and a maximum per-update rate of change.
- **FR-303 (M):** On computation failure or an out-of-bounds result, the system shall fall back to the last-known-good brick size and raise an alert.
- **FR-304 (M):** Every brick-sizing configuration shall be versioned, attributable, and revertible.
- **FR-305 (S):** The system shall record the inputs and rationale of each sizing update for audit and later comparison.
- **FR-306 (W):** Reinforcement-learning / Bayesian optimization of brick size is deferred to a research track and shall, before adoption, demonstrate out-of-sample superiority over the FR-301 baseline.

### 2.4 Signal Agents (FR-400) — traces G4, G7
- **FR-401 (M):** The system shall host **2–3 explainable signal agents** (e.g., Renko trend-following, mean-reversion/exhaustion, optional volatility-regime classifier).
- **FR-402 (M):** Each agent shall consume a defined set of bricks/resolutions/features and emit a structured signal: direction (long/flat), confidence ∈ [0,1], and a **human-readable rationale**.
- **FR-403 (M):** Agents shall have **no direct execution authority**; they only publish signals.
- **FR-404 (M):** Agent logic shall be rule-based or classical-ML only in the MVP (no black-box models), to preserve explainability.
- **FR-405 (S):** Agents shall be independently enable/disable-able and individually weighted in consensus.
- **FR-406 (S):** A volatility-regime guard shall be able to attenuate or suspend agent influence in unseen conditions.
- **FR-407 (W):** Deep-RL and LLM-based agents are deferred; the agent interface shall accommodate them later.

### 2.5 Consensus & Decision (FR-500) — traces G5, G9
- **FR-501 (M):** The system shall combine agent signals into a single **target position (long or flat)** via a deterministic, transparent weighted-vote/ensemble rule.
- **FR-502 (M):** Ties or sub-threshold conviction shall resolve toward **flat** (conservatism).
- **FR-503 (M):** Each consensus decision shall record the contributing agent signals, weights, and the resulting target, with rationale (G7).
- **FR-504 (M):** Configuration/parameter changes shall not take effect mid-cycle; they shall apply only on the next clean decision cycle.
- **FR-505 (S):** The decision cadence shall be event-driven (triggered by confirmed bricks), not clock-driven.

### 2.6 Risk Management (FR-600) — traces G9, G11(risk)
- **FR-601 (M):** The system shall enforce hard limits: max total exposure, max per-asset exposure, max daily loss, and max drawdown.
- **FR-602 (M):** Breach of a daily-loss or drawdown limit shall trigger automatic de-risking (flatten) and halt, pending human review.
- **FR-603 (M):** Position-level stops shall be expressible in bricks (N bricks against position) and translated to absolute risk per trade.
- **FR-604 (M):** Pre-trade risk checks (max order size, max position, total-exposure, fat-finger bounds) shall execute in the order path before submission and reject violating orders.
- **FR-605 (M):** The system shall continuously monitor P&L, exposure, and limits in real time.
- **FR-606 (S):** Each stress scenario (flash crash, exchange outage, data-feed loss, quote depeg) shall have a defined automatic response, defaulting to halt-safe.

### 2.7 Execution & Reconciliation (FR-700) — traces G6
- **FR-701 (M):** The system shall translate a target position into spot **market or limit orders** on the configured venue.
- **FR-702 (M):** The system shall maintain an internal order/position state machine and handle partial fills, rejects, and rate limits.
- **FR-703 (M):** The system shall continuously **reconcile** internal positions/balances against exchange state and halt-safe on divergence beyond tolerance.
- **FR-704 (M):** The system shall use trade-only credentials with **withdrawals disabled**; no withdrawal capability shall exist in the automated path.
- **FR-705 (M):** The system shall provide a **manual kill-switch** that flattens positions and halts trading immediately, available to named operators.
- **FR-706 (M):** Order cost assumptions (fees, expected slippage) shall be recorded with each order for later calibration.
- **FR-707 (S):** The system shall avoid order churn consistent with the low-overtrading goal (G9) — e.g., suppress orders below an economic-significance threshold.

### 2.8 Backtesting & Validation (FR-800) — traces G1, G2, G4
- **FR-801 (M):** The system shall provide a backtester that reuses the **identical** brick-engine and feature code paths used live (parity, FR-203).
- **FR-802 (M):** Backtests shall be reproducible: versioned data, parameters, code, and seeds yield identical results.
- **FR-803 (M):** The backtester shall model fees, slippage, and latency, calibrated against observed live fills.
- **FR-804 (M):** The validation process shall support walk-forward evaluation with embargo and prohibit look-ahead.
- **FR-805 (M):** The system shall support a **paper/shadow-trading mode** running the full live path against live data without sending real orders.
- **FR-806 (S):** The system shall report performance against benchmarks (buy-and-hold; fixed-size ATR-Renko baseline) with the agreed significance criteria.

### 2.9 Observability, Audit & Reporting (FR-900) — traces G7
- **FR-901 (M):** The system shall emit structured logs, metrics, and alerts across all components.
- **FR-902 (M):** The system shall maintain an **append-only, tamper-evident audit trail** enabling full end-to-end reconstruction of any trade (tick → brick → agent rationale → consensus → order → fill).
- **FR-903 (M):** Every parameter, model, and config change shall be versioned and attributable to a person and time.
- **FR-904 (S):** The system shall produce internal performance, risk, and attribution reports.
- **FR-905 (W):** Client/regulator reporting and on-chain audit anchoring are deferred (Phase 3).

### 2.10 Administration & Control (FR-1000) — traces G5
- **FR-1001 (M):** The system shall provide operator controls to start/stop trading, flatten, and enable/disable agents and instruments.
- **FR-1002 (M):** All control actions shall be authenticated, authorized to named roles, and logged.
- **FR-1003 (S):** The system shall expose a live dashboard of positions, P&L, limits, feed health, and recent decisions.
- **FR-1004 (W):** On-chain/DAO governance of parameters is deferred (Phase 3).

---

## 3. Non-Functional Requirements

### 3.1 Correctness & Determinism (NFR-100) — *highest priority*
- **NFR-101 (M):** Backtest and live brick/feature output shall be identical for identical inputs (zero tolerance). This is the system's defining correctness property.
- **NFR-102 (M):** All decisions shall be reproducible from the audit trail.

### 3.2 Reliability & Availability (NFR-200)
- **NFR-201 (M):** The trading path shall target ≥99.5% availability.
- **NFR-202 (M):** The system shall **fail safe**: any unrecoverable degradation results in halt-and-flatten, never in trading on unverified inputs.
- **NFR-203 (M):** The system shall recover to a correct, reconciled state after a crash or restart without manual data surgery.
- **NFR-204 (S):** A documented, tested disaster-recovery procedure shall restore operation within an agreed RTO/RPO.

### 3.3 Performance (NFR-300)
- **NFR-301 (M):** Tick→confirmed-brick→decision latency shall be within low seconds under normal load.
- **NFR-302 (M):** The system shall sustain peak market-event rates during volatility spikes without data loss or unbounded lag (else halt-safe).

### 3.4 Security (NFR-400)
- **NFR-401 (M):** Exchange credentials shall be least-privilege (trade-only, no withdrawal) and stored in a managed secret store, never in code or logs.
- **NFR-402 (M):** Access to controls and secrets shall be role-based, authenticated, and audited.
- **NFR-403 (M):** Any withdrawal of funds shall require out-of-band, multi-party manual authorization (and is excluded from the automated path).
- **NFR-404 (S):** Network isolation and intrusion monitoring shall protect the trading environment.

### 3.5 Maintainability & Operability (NFR-500) — *small-team critical*
- **NFR-501 (M):** The system shall be operable by a small team: automated safety (halt-safe) shall not depend on millisecond human reaction.
- **NFR-502 (M):** Trading-critical changes shall pass review and paper/canary validation before production; no hand-editing of live config/models.
- **NFR-503 (M):** Components shall be modular with clear interfaces so the differentiating parts (engine, agents, consensus, risk) can evolve independently.
- **NFR-504 (S):** Operational runbooks and an incident-response procedure shall exist and be exercised.

### 3.6 Auditability & Compliance (NFR-600)
- **NFR-601 (M):** All market data, decisions, orders, fills, and config versions shall be retained for the period counsel specifies.
- **NFR-602 (M):** The audit trail shall be sufficient to reconstruct any decision for internal or regulator review.
- **NFR-603 (M):** Model-governance evidence (tests, change records, kill-switch) shall be maintained from day one.

### 3.7 Data Quality (NFR-700)
- **NFR-701 (M):** Ingested data shall pass defined quality checks (continuity, ordering, sanity bounds) before influencing decisions.
- **NFR-702 (M):** Point-in-time correctness shall be guaranteed; no decision shall use data unavailable at decision time.

### 3.8 Portability & Evolvability (NFR-800)
- **NFR-801 (S):** Venue, instrument, resolution, and agent set shall be configuration-driven, not hard-coded, to ease adding a second venue or asset later.
- **NFR-802 (S):** Interfaces shall be defined so deferred capabilities (RL sizing, new bar types, additional feeds, tokenization boundary) can be added without redesign.

### 3.9 Usability (NFR-900)
- **NFR-901 (S):** Operators shall be able to understand system state (health, positions, limits, recent decisions) at a glance and act (halt/flatten) within one step.

---

## 4. Requirement → Goal Traceability (summary)

| Goal | Primary requirements |
|------|----------------------|
| G1 Event-driven core | FR-101–105, FR-201–207, NFR-101 |
| G2 Adaptive sizing | FR-202, FR-301–306 |
| G3 Multi-resolution | FR-207–208 |
| G4 AI agents | FR-401–407, FR-801 |
| G5 Consensus/governance | FR-501–505, FR-1001–1004 |
| G6 Execution 24/7 | FR-701–707, NFR-201–203, NFR-301–302 |
| G7 Explainability/audit | FR-402, FR-503, FR-901–903, NFR-601–603 |
| G8 Tokenized products | *Deferred* (FR-905, FR-1004, NFR-802) |
| G9 Discipline / low overtrading | FR-502, FR-601–603, FR-707 |
| G10 Vertical-integration advantage | Emergent from G1+G2+G4+G5 in MVP; full integration deferred |

## 5. Acceptance Criteria (go-live gates)
1. **Parity proven:** backtest and live produce identical bricks/features on a shared dataset (NFR-101).
2. **Halt-safe proven:** induced feed loss, divergence, and limit breach each trigger correct automatic flatten/halt (FR-104, FR-602, FR-703).
3. **Kill-switch drill passed** (FR-705).
4. **Paper-trading period completed** with results consistent with backtest expectations (FR-805).
5. **Edge demonstrated** out-of-sample vs. benchmarks at the agreed threshold (FR-806).
6. **Audit reconstruction** of a sample trade end-to-end succeeds (FR-902).
7. **Compliance sign-off** from counsel for proprietary-capital operation (NFR-601–603).
