# Architecture Design (Conceptual) — Waterfall
## Adaptive Renko / Event-Driven Proprietary Trading System (MVP)

> Derived from `02-requirements-specification.md`. This document defines the
> **conceptual/logical architecture**: components, responsibilities, data flow,
> interface contracts, key decisions, cross-cutting concerns, and an evolution
> path. **No technology stack is selected here** — that is the next step.
> Components are labelled C1…Cn; architectural decisions AD-1…; interfaces I-…

---

## 1. Architectural Goals & Drivers

The architecture is shaped, in priority order, by:
1. **Determinism / parity** (NFR-101) — the single dominating driver. The same code that forms bricks in research must form them live.
2. **Fail-safe operation** (NFR-202) — degraded inputs must lead to halt-and-flatten, never blind trading.
3. **Small-team operability** (NFR-501–503) — few moving parts, strong automation, clear module boundaries.
4. **Auditability** (NFR-601–603) — every decision reconstructable.
5. **Evolvability** (NFR-801–802) — deferred features (RL sizing, more venues/feeds, tokenization) attach at seams without redesign.

This yields a **modular pipeline (event-flow) architecture with a strict shared core and a safety/control plane that can override the trading plane at any time.**

---

## 2. Logical Architecture Overview

```
            ┌─────────────────────── CONTROL / SAFETY PLANE ───────────────────────┐
            │   C9 Risk & Limits   │   C10 Operator Control & Kill-Switch           │
            └──────────▲───────────┴───────────────▲───────────────────────────────┘
                       │ (can halt/flatten any time)│
 DATA PLANE            │                            │                 EXECUTION PLANE
 ┌──────────┐   ┌──────────────┐   ┌──────────────┐   ┌────────────┐   ┌────────────┐
 │C1 Market │ → │C2 Data Quality│→ │C3 Brick /    │→ │C4 Feature  │→ │C5 Signal   │
 │  Ingest  │   │  & Store      │   │  Event Engine│   │  Builder   │   │  Agents    │
 └──────────┘   └──────────────┘   └──────┬───────┘   └────────────┘   └─────┬──────┘
       │                                  │ (shared core, parity)             │
       │                            ┌─────▼──────┐                      ┌─────▼──────┐
       └─ raw events persisted ───► │C8 Audit &  │ ◄────── all components│C6 Consensus│
                                    │ Observ.    │                      │ & Decision │
                                    └─────▲──────┘                      └─────┬──────┘
                                          │                                   │
                                    ┌─────┴──────┐   ┌────────────┐   ┌───────▼──────┐
                                    │C12 Backtest│   │C11 Config &│   │C7 Execution &│
                                    │ / Paper    │   │  Versioning│   │ Reconciliation│→ Exchange
                                    └────────────┘   └────────────┘   └──────────────┘
```

**Three planes:**
- **Data/Decision plane (C1–C7):** the trading pipeline.
- **Control/Safety plane (C9, C10):** continuously evaluates risk and can pre-empt the pipeline (flatten/halt). Architecturally *superior* to the trading plane.
- **Supporting plane (C8, C11, C12):** audit/observability, configuration/versioning, and offline validation — sharing the same core code as live.

---

## 3. Component Responsibilities (C1–C12)

### C1 — Market Data Ingestion *(FR-101–104, FR-107)*
Connects to the venue, receives the trade stream, timestamps events, normalizes them to a canonical internal event format, and forwards them downstream. Emits feed-health signals. Single responsibility; no business logic.

### C2 — Data Quality & Store *(FR-103, FR-105, NFR-701–702)*
Validates continuity/ordering/sanity, filters/flags bad ticks (logging every filter action), persists all raw and canonical events durably for replay, and raises "degraded/stale" to the safety plane. Guarantees point-in-time correctness.

### C3 — Brick / Event Engine *(FR-201–209, NFR-101)* — **the shared core**
Transforms the canonical event stream into confirmed bricks at multiple resolutions, classic and ATR/vol-normalized. **This exact component runs identically in live, backtest, and paper modes** — the keystone of parity. Exposes only confirmed bricks to decisions; partial bricks to monitoring only.

### C4 — Feature Builder *(FR-402, FR-805)* — **part of the shared core**
Derives deterministic features from bricks (sequences, reversals, regime indicators) consumed by agents. Like C3, identical across live/backtest/paper. No external time dependency.

### C5 — Signal Agents *(FR-401–407)*
Hosts the 2–3 explainable agents. Each consumes defined features and emits {direction, confidence, rationale}. Agents are sandboxed, independently toggle-able and weightable, with no execution authority. Pluggable interface for future agents.

### C6 — Consensus & Decision *(FR-501–505)*
Combines agent signals deterministically into a single target position (long/flat), conservative on ties, event-triggered by confirmed bricks. Records contributing signals/weights/rationale. Applies config changes only on clean cycle boundaries.

### C7 — Execution & Reconciliation *(FR-701–707)*
Converts target position into orders via an internal order/position state machine; handles partial fills, rejects, rate limits; continuously reconciles internal vs. exchange state; suppresses economically-insignificant churn; uses trade-only credentials. Surfaces divergence to the safety plane.

### C8 — Audit & Observability *(FR-901–903, NFR-601–602)*
Append-only, tamper-evident record of every event, brick, feature, signal, decision, order, fill, and config change — sufficient for full end-to-end reconstruction. Also emits metrics/alerts. Written to by all components; never on the critical path for correctness (best-effort latency, guaranteed durability).

### C9 — Risk & Limits *(FR-601–606)* — **safety plane**
Continuously evaluates exposure, P&L, daily-loss and drawdown limits, and pre-trade checks. Authority to force flatten/halt independent of the pipeline. Implements stress-scenario responses.

### C10 — Operator Control & Kill-Switch *(FR-705, FR-1001–1003)* — **safety plane**
Human controls: start/stop, flatten, enable/disable agents and instruments, and the immediate kill-switch. Authenticated, role-based, logged. Provides the operational dashboard.

### C11 — Configuration & Versioning *(FR-304, FR-903, NFR-502)*
Single source of truth for all parameters, model/agent versions, brick-sizing configs, and limits. Everything versioned, attributable, promotable (not hand-edited live), and revertible. Feeds C3–C9.

### C12 — Backtest / Paper Engine *(FR-801–806, NFR-101)*
Drives the **same C3/C4 core** (and optionally C5/C6) over historical or live-shadow data, modelling fees/slippage/latency, supporting walk-forward/embargo and reproducible seeded runs. The mechanism that *proves* parity and edge before go-live.

---

## 4. Key Interfaces (Conceptual Contracts)

| ID | Between | Contract (conceptual) |
|----|---------|------------------------|
| I-1 | C1→C2 | Canonical timestamped market event (instrument, price, size, seq, ingest-time) |
| I-2 | C2→C3 | Validated event stream + feed-health status |
| I-3 | C3→C4/C5 | **Confirmed brick** (instrument, resolution, direction, open/close, brick-id, deterministic timestamp) |
| I-4 | C4→C5 | Feature vector keyed to brick-id (no look-ahead) |
| I-5 | C5→C6 | Signal {agent-id, direction, confidence∈[0,1], rationale, version} |
| I-6 | C6→C7 | Target position {instrument, target, decision-id, rationale} |
| I-7 | C7↔Exchange | Order intent / fill / balance reconciliation |
| I-8 | C9⇉(C6,C7) | **Override channel**: halt / flatten / reject (pre-emptive, highest authority) |
| I-9 | C10⇉all | Control commands (start/stop/flatten/toggle), authenticated |
| I-10 | all→C8 | Audit record (immutable, correlation-id linked end-to-end) |
| I-11 | C11→all | Versioned config snapshot (applied on cycle boundary only) |

**Correlation-id rule:** every event carries a lineage id from raw tick through fill, so C8 can reconstruct any trade (FR-902).

---

## 5. Architectural Decisions (AD)

- **AD-1 — Single shared deterministic core (C3+C4) for live and research.** Eliminates backtest/live drift at the source. *Driver:* NFR-101. *Consequence:* research cannot fork the engine; all experimentation goes through C12.
- **AD-2 — Safety plane is architecturally superior to the trading plane.** C9/C10 can pre-empt C6/C7 at any time via I-8/I-9. *Driver:* NFR-202, FR-602/705. *Consequence:* every trading action is conditional on no active halt.
- **AD-3 — Event-driven decision cadence.** Decisions are triggered by confirmed bricks, not a clock. *Driver:* G1, FR-505. *Consequence:* the pipeline is naturally idle when nothing economically meaningful happens (also serves G9).
- **AD-4 — Modular pipeline with narrow, versioned interfaces.** *Driver:* small-team operability and evolvability (NFR-503, 801–802). *Consequence:* components can be replaced/extended (e.g., RL sizing into C3, new agents into C5, tokenization at the P&L boundary) without redesign.
- **AD-5 — Configuration as a versioned, promoted artifact (C11); no live hand-edits.** *Driver:* NFR-502, FR-903. *Consequence:* all change is auditable and revertible; mid-cycle changes are forbidden (FR-504).
- **AD-6 — Trade-only credential boundary; no withdrawal path in software.** *Driver:* NFR-401/403. *Consequence:* worst-case software compromise cannot exfiltrate funds.
- **AD-7 — Fail-safe default state = flatten + halt.** *Driver:* NFR-202. *Consequence:* availability is sacrificed in favor of capital safety whenever inputs are unverifiable.
- **AD-8 — Audit is mandatory but off the correctness path.** C8 must be durable, but the trading decision never *waits* on audit write success beyond a bounded guarantee. *Driver:* performance vs. auditability balance.
- **AD-9 — Single venue, single region in MVP, behind config.** Accepted, documented concentration risk; abstracted so a second venue is additive later. *Driver:* MVP simplicity (responses §1, §10).

---

## 6. Cross-Cutting Concerns

- **Determinism:** no wall-clock, randomness, or external-time dependency inside C3/C4; all timestamps derive from event lineage. Any nondeterminism is a defect.
- **Time semantics:** ingestion-time vs. event-time separated; decisions use only point-in-time-available data (NFR-702).
- **Idempotency & recovery:** C7 order handling and C2 persistence are idempotent so a crash-restart reconciles to a single correct state (NFR-203).
- **Back-pressure:** if event rates exceed processing capacity, the system degrades to halt-safe rather than dropping silently (NFR-302).
- **Observability:** health, latency, queue depth, limit utilization, and decision counts are first-class metrics feeding C10's dashboard and alerts.
- **Security:** least-privilege secrets, role-based control access, network isolation (NFR-401–404), all administrative actions audited.

---

## 7. Operational Modes

| Mode | Active components | Orders sent? | Purpose |
|------|-------------------|--------------|---------|
| **Backtest** | C3,C4,C5,C6,C12 over stored data | No | Research, parity, edge proof |
| **Paper/Shadow** | Full live path incl. C1,C2; C7 simulated | No (simulated) | Pre-live validation on live data (FR-805) |
| **Live-small** | Full path, capped capital | Yes | Controlled go-live |
| **Live** | Full path | Yes | Production |
| **Halt-safe** | C9/C10 enforced | No (flatten) | Default degraded state |

The transition Backtest → Paper → Live-small → Live mirrors the promotion gates (SRS §5).

---

## 8. Deployment Topology (Conceptual)

- A **single deployment region** hosting the trading pipeline as cooperating services/processes behind the same core library (C3/C4 as a shared, versioned module).
- A **durable event/audit store** (C2/C8) co-located for low-latency persistence with off-region backup for DR (NFR-204).
- The **safety plane (C9/C10)** runs with independent liveness from the pipeline so it can halt even if the pipeline misbehaves.
- **Secrets** isolated in a managed store; the execution component (C7) is the only component holding trade credentials.
- No technology products named here — selection occurs in the next (technology-stack) step, constrained by the contracts in §4 and decisions in §5.

---

## 9. Evolution Path (how deferred goals attach)

| Deferred goal | Attachment seam | Change scope |
|---------------|-----------------|--------------|
| RL/Bayesian adaptive sizing (G2 full) | Replace the sizing function inside C3, validated via C12 against the ATR baseline | Localized to C3 + C11 |
| Additional bar types (imbalance/dollar) | Extend C3's bar abstraction (FR-209) | Localized to C3 |
| New data feeds (on-chain, macro) | Add ingestion adapters at C1; features at C4 | C1 + C4 |
| Multi-venue (G6 full) | C7 gains routing; C9 gains cross-venue exposure | C7 + C9 + config |
| More/deeper agents incl. RL/LLM (G4 full) | Add via C5 pluggable interface | C5 only |
| DAO governance (G5 full) | Drive C11 config changes via a governance adapter | C11 boundary |
| Tokenized products (G8) | Wrap the P&L/NAV boundary exposed by C8/C7 | New module at the audit/P&L seam |

The architecture's value is that **none of these require touching the deterministic core or the safety plane** — they attach at pre-defined seams, which is what makes the MVP a foundation rather than a throwaway.
