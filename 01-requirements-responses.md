# Requirements Responses — MVP-First Answers to the Elicitation Questions

> Companion to `requirements-elicitation-questions.md`. These are decided,
> opinionated answers oriented toward a **viable MVP that actually trades
> live**, operated by a **small team (≈3 developers + 1 part-time quant/trader
> + shared external legal/compliance counsel)**. The guiding rule: ship a
> small system that genuinely works and realizes *some* of the plan's goals,
> defer the rest with an explicit phase line.

## Distilled Goals (referenced as G1…G10 throughout)

| ID | Goal | MVP status |
|----|------|-----------|
| G1 | Event-driven (not time-driven) market representation via Renko/event bars; reduce noise | **In MVP (core)** |
| G2 | Adaptive brick sizing (volatility-normalized → later RL/Bayesian) | **In MVP as ATR/vol-normalized baseline**; RL deferred |
| G3 | Multi-resolution market representation | **In MVP, limited** (fixed small ladder) |
| G4 | Specialized AI agents producing signals | **In MVP, limited** (2–3 simple agents) |
| G5 | Consensus + governance layer | **In MVP as simple ensemble + human controls**; DAO deferred |
| G6 | Reliable 24/7 automated execution on crypto venues | **In MVP, single venue, spot** |
| G7 | Explainability & auditability | **In MVP (core)** |
| G8 | Tokenized investment products | **Deferred (Phase 3)** |
| G9 | Disciplined, low-overtrading behavior encoded as hard constraints | **In MVP (core)** |
| G10 | Defensible advantage via vertical integration | **Partially in MVP** (event-driven core); full integration later |

---

## 0. Strategic Framing & Scope

- **Primary objective:** (a) a **proprietary trading engine for BlocksVentures' own capital**. Selling to external clients (b) and tokenized products (c) are deferred until the engine has a credible, audited live track record. Research outputs (d) are a *by-product*, not a deliverable.
- **MVP:** an automated, event-driven trading system that forms deterministic Renko/ATR bricks from one exchange's market data, generates signals from a small agent ensemble, aggregates them through a simple consensus rule with hard risk limits and a manual kill-switch, executes spot orders on a single venue, and logs every decision for audit.
- **Explicitly out of scope for v1:** token issuance, DAO/on-chain governance, multi-venue routing, derivatives/leverage, external client onboarding, reinforcement-learning brick optimization, options.
- **Success metrics:**
  - *6 months:* live on small proprietary capital (e.g., a capped test allocation), backtest↔live parity proven, zero uncontrolled-loss incidents, kill-switch drills passing.
  - *12 months:* statistically credible out-of-sample edge vs. a buy-and-hold and an ATR-Renko baseline; max drawdown within a pre-agreed limit; ≥99.5% engine uptime.
  - *24 months:* readiness review passed for a tokenized product and/or external mandate.
- **Decision-makers:** BlocksVentures principal(s) sign go-live; the quant/trader owns strategy acceptance; the lead developer owns operational readiness; external counsel owns the compliance gate.
- **Budget/team assumption:** ~3 engineers, 1 part-time quant, fractional compliance counsel; cloud-hosted; build-vs-buy biased heavily toward *buy/managed* for anything non-differentiating.

## 1. Markets, Instruments & Trading Universe

- **Universe v1:** BTC and ETH only, **spot only**, **single exchange**. No leverage, no shorting, no borrowing in v1.
- **Direction:** long/flat only (hold the asset or hold quote currency). This removes funding, borrow, and liquidation complexity.
- **Sizing/limits:** fixed fractional position sizing with a hard per-asset cap and a hard total-exposure cap; conservative defaults (e.g., a small max % of the allocation per position).
- **Frequency/holding period:** low frequency by design — the noise-filtering thesis (G1, G9) implies hours-to-days holding, not sub-minute. Confirmed as a *requirement*, not just an expectation.
- **Exclusions:** no privacy coins, no assets unavailable on the chosen venue, no jurisdictions disallowed by counsel.

## 2. Renko / Event-Bar Engine (Core)

- **Bar types v1:** **close-based classic Renko** plus **ATR/volatility-normalized bricks**. Imbalance/dollar/point-and-figure bars are deferred (the architecture must not preclude them).
- **Reversal rule:** configurable; default classic **2-brick reversal**.
- **Price source:** last-trade price from the venue's trade stream; mark/index reserved for later derivatives work.
- **Determinism (critical):** given identical raw ticks + parameters, the engine MUST produce identical bricks offline and live (bit-for-bit). This is the single most important correctness property and underpins backtest↔live parity.
- **Bad-data handling:** explicit rules for gaps, exchange outages, out-of-order ticks, and crossed books; bad ticks are filtered before brick formation and the filtering is itself logged.
- **Latency:** both streaming (live) and batch (historical) formation; tick→confirmed-brick latency target is *seconds*, not microseconds (the strategy is latency-tolerant).
- **Open bricks:** only **confirmed** bricks drive trading decisions; partial bricks may be exposed for monitoring but never for execution.

## 3. Adaptive Brick Sizing (Core Research Contribution — Staged)

- **MVP approach:** brick size = function of recent realized volatility (ATR-scaled), recomputed on a fixed schedule (e.g., daily) and held constant intraday. This is the honest, shippable form of G2. **RL/Bayesian optimization is explicitly Phase 2** and must beat this baseline to be adopted.
- **Objective for sizing:** maximize signal-to-noise (trend persistence vs. whipsaw) subject to a turnover ceiling; the quant approves the objective.
- **Stability controls:** hard min/max brick size, max per-update rate-of-change, and a freeze/fallback to last-known-good size if the calculation fails or goes out of bounds.
- **Anti-overfitting:** brick-size parameters are fit on a training window and validated walk-forward with an embargo; no parameter may be chosen on data that overlaps the evaluation window.
- **Scope:** per-asset sizing (BTC and ETH sized independently).
- **Versioning/rollback:** every sizing configuration is versioned, frozen for audit, and revertible.

## 4. Multi-Resolution Representation

- **Resolution ladder v1:** a **small fixed set** (e.g., three resolutions such as ~0.5%, 1%, 2% expressed via brick size). A fully adaptive ladder is deferred.
- **Combination rule:** a coarse resolution defines trend/bias; a finer resolution times entries; disagreements resolve in favor of the coarser (trend) resolution. One resolution is designated *primary for execution*.
- **Cost:** all resolutions are derived from the same tick stream, so storage/compute cost is bounded and budgeted.

## 5. Data Sources & Ingestion

- **MVP sources:** the chosen exchange's **trade and order-book(top-of-book)/OHLCV streams** are the only *required* live feed. On-chain and macroeconomic feeds are **deferred** (architecture leaves a seam for them).
- **Granularity:** trades (for brick formation) + top-of-book (for execution sanity checks). Full L2/L3 depth is not required in v1.
- **Quality/failover:** gap detection, sequence-number/heartbeat checks, automatic reconnect, and a "data-stale → halt trading" rule. A second read-only data source may be used for cross-checking NAV/marks.
- **History:** a vetted historical tick/trade dataset for the chosen venue and pairs is required *before* development of strategies; if not available, backfill/purchase is a Phase-0 task.
- **Point-in-time correctness:** all stored data is timestamped at ingestion; no feature may use information not available at decision time.
- **Licensing:** confirm the venue's market-data terms permit commercial proprietary use (counsel + venue ToS review).

## 6. Specialized AI Agents

- **Definition v1:** **2–3 simple, well-understood signal agents**, e.g. (i) a Renko trend-following agent (consecutive-brick rule), (ii) a mean-reversion/exhaustion agent, and optionally (iii) a volatility-regime classifier. Deep RL and LLM-based agents are **deferred**.
- **Per-agent contract:** defined inputs (which resolutions/bricks/features), a defined output (direction + confidence in [0,1]), and **no direct execution authority** — agents only emit signals.
- **Model class:** start rule-based / classical-ML for explainability (supports G7). No black-box models in v1.
- **Training/retraining:** scheduled, with strict train/validation/out-of-sample separation; champion–challenger before any change reaches live.
- **Explainability:** each signal carries a human-readable rationale (which rule/feature fired) — mandatory.
- **Distribution shift:** a volatility-regime guard can reduce or suspend agent influence in unseen conditions.

## 7. Consensus & Governance Layer

- **Decision rule v1:** a **transparent weighted vote / ensemble** of agent signals into a single target position (long or flat), with deterministic tie-breaking toward *flat* (conservatism, supports G9).
- **Governance meaning v1:** **organizational + operational, not DAO.** Parameter changes go through code review + the quant's sign-off; there is no on-chain governance.
- **Human-in-the-loop:** a **hard kill-switch** (flatten + halt), position caps, and a manual veto, all authorized to named operators.
- **Immutable logging:** every consensus decision and every governance/parameter change is appended to a tamper-evident audit log.
- **Safety:** parameter changes cannot be applied mid-execution-cycle; they take effect on the next clean cycle.

## 8. Execution Engine

- **Latency:** latency-tolerant; correctness and safety beat speed. End-to-end signal→order in low seconds is acceptable.
- **Order types v1:** market and limit orders; no execution algos (TWAP/VWAP/iceberg) in v1.
- **Cost modeling:** fees and realistic slippage modeled in backtest and calibrated against live fills.
- **Robustness:** explicit handling of partial fills, rejects, and rate limits; an internal order-state machine reconciles intended vs. actual exchange state.
- **Pre-trade risk checks:** max order size, max position, max total exposure, fat-finger bounds — enforced *in the order path*, before submission.
- **Custody v1:** funds held at the single exchange under tightly-scoped, **trade-only API keys with withdrawals disabled**; key management via a secrets vault; withdrawals (if ever) require manual multi-party authorization out-of-band.
- **Reconciliation:** continuous reconciliation of internal positions/balances against exchange state; divergence beyond tolerance triggers halt.

## 9. Tokenized Investment Products

- **Deferred to Phase 3.** Not built in MVP. The architecture exposes a clean P&L/NAV boundary so a tokenized wrapper can be added later without rework. No on-chain issuance, NAV oracle, or smart contracts in v1.

## 10. Regulatory, Legal & Compliance (BVI)

- **MVP posture:** trading **own/proprietary capital only** materially reduces the regulatory surface (no public offer, no client money). Counsel must still confirm the BVI entity may conduct proprietary crypto trading and that no licence is triggered at this scope.
- **Client products / tokenization:** out of scope until Phase 3, at which point full VASP/securities analysis, KYC/AML, travel-rule, and sanctions screening become hard gates.
- **Records:** retain all market data, decisions, orders, fills, and config versions for the period counsel specifies.
- **Model governance:** maintain documented testing evidence, a kill-switch, and change records from day one (cheap to do early, expensive to retrofit).

## 11. Risk Management

- **Firm-level limits v1:** max total exposure, max per-asset exposure, max daily loss (auto-halt), and a hard max drawdown (auto-halt + human review).
- **Stops in Renko terms:** stop = N bricks against position, translated to an absolute price/risk limit per trade.
- **Real-time monitoring:** continuous P&L, exposure, and limit monitoring with automated de-risking (flatten on breach).
- **Counterparty/exchange risk:** single-venue concentration is an accepted, *documented* v1 risk; mitigated by trade-only keys (no withdrawal access), capped allocation, and a manual exit playbook.
- **Stress scenarios:** flash crash, exchange outage, data-feed loss, stablecoin/quote depeg — each has a defined automatic response (default: flatten/halt) tested before go-live.

## 12. Backtesting, Simulation & Validation

- **Shared engine:** backtest and live MUST share the identical brick-formation and feature code (no separate research re-implementation) — this is how backtest↔live parity is guaranteed.
- **Bias controls:** walk-forward with embargo; no look-ahead; versioned, seeded, reproducible runs.
- **Cost realism:** fees + slippage + latency modeled and calibrated to live fills.
- **Paper-trading gate:** a mandatory shadow/paper-trading period (e.g., several weeks) before any live capital.
- **Significance:** edge must be demonstrated out-of-sample vs. (i) buy-and-hold BTC/ETH and (ii) a fixed-size ATR-Renko baseline, at a pre-agreed threshold.
- **Promotion path:** research → paper → live-small → live, each gate owned and signed off.

## 13. System Architecture, Engineering & Operations

- **Availability:** 24/7 operation; target ≥99.5% for the trading path; "fail safe" = halt-and-flatten rather than trade blindly on degraded inputs.
- **Streaming + batch:** real-time path for live trading; batch path for research/backtest sharing the same core code.
- **Observability:** metrics, structured logs, alerting, and a complete trade/audit trail are first-class, not afterthoughts.
- **Deployment:** single cloud region is acceptable in v1; documented disaster-recovery and a tested restart/restore procedure.
- **Security:** secrets vault, least-privilege keys (no withdrawal scope), network isolation, access control, change auditing.
- **Release safety:** trading-critical changes go through review + paper/canary before production; config and model versions are promoted, never hand-edited live.
- **On-call:** a documented incident-response runbook and a named on-call rotation appropriate to a small team (with automated halt as the safety net so humans aren't required in milliseconds).

## 14. Explainability, Reporting & Auditability

- **Explainable v1:** every trade reconstructable end-to-end (tick → brick → agent rationale → consensus → order → fill); every parameter change attributable to a person and version.
- **Reporting:** internal performance/risk/attribution reports; client/regulator reporting deferred with tokenization.
- **Audit trail:** append-only, tamper-evident; on-chain anchoring is *optional* and deferred.

## 15. Roadmap, Phasing & Open Items

- **Build order:** (Phase 0) data + deterministic brick engine + backtester; (Phase 1) agents + consensus + risk + paper trading; (Phase 2) live execution on small capital + monitoring + adaptive (RL) sizing R&D; (Phase 3) tokenization/governance/multi-venue.
- **Buy vs build:** *buy/managed* for data history, secrets, infra, monitoring, custody-at-venue; *build* only the differentiators (brick engine, agents, consensus, risk).
- **Top risks to de-risk first:** backtest↔live parity, data quality, and proving the edge is real (not overfit).
- **Truncated-plan items:** the original plan's seven "defensible positions" (only #1 survived) and the final "fusion of …" list remain **open inputs** — Alex to supply; until then the MVP commits only to the event-driven differentiator (#1).
- **Greenfield:** assume greenfield unless existing assets are provided.
