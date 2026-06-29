# Requirements Elicitation — Adaptive Renko / Event-Driven AI Crypto Platform

> Derived from `renko-platform-plan.md`. The purpose of this document is to
> elicit, sharpen, and validate the requirements needed to implement and
> validate the system(s) described in the plan. Questions are grouped by
> concern. Each group ends with **Validation / acceptance** prompts so that
> every requirement is testable.

---

## 0. Strategic Framing & Scope

1. What is the single primary objective of the platform: (a) a proprietary trading engine for BlocksVentures' own capital, (b) an institutional product sold/licensed to external clients, (c) a tokenized fund/investment-product issuer, or (d) a research platform? If more than one, what is the priority order?
2. What is the minimum viable product (MVP) you want first, and what is explicitly *out of scope* for v1?
3. What does "success" look like quantitatively (e.g., Sharpe ratio, max drawdown, AUM, latency, uptime) at 6, 12, and 24 months?
4. Who are the named stakeholders and decision-makers, and who signs off on go-live?
5. What is the budget envelope and team size assumed for the first delivery?
6. Is the goal to publish research contributions (per the "research gap" note) in parallel with building a commercial product, and if so, do those two goals ever conflict on data/IP disclosure?

**Validation / acceptance:** What evidence would convince you the MVP has met its objective? Who reviews and accepts it?

---

## 1. Markets, Instruments & Trading Universe

1. Which assets are in scope for v1 (BTC, ETH only, or a broader basket)? What is the target universe at maturity?
2. Spot only, or also perpetual futures, dated futures, and options? On which venues?
3. Which exchanges must be supported at launch (Binance, Bybit, OKX, KuCoin were named)? Centralized only, or also DEXs/on-chain venues?
4. What are the position-sizing limits, leverage limits, and concentration limits per asset and per venue?
5. Long-only, long/short, or market-neutral? Is shorting / borrowing in scope?
6. What is the expected trade frequency and average holding period per strategy (the plan implies low-frequency, noise-filtered trading — confirm)?
7. Are there assets, jurisdictions, or counterparties that must be excluded for compliance reasons?

**Validation / acceptance:** Define the reference universe and a frozen test period used to validate every strategy claim.

---

## 2. Renko / Event-Bar Engine (Core Abstraction)

1. Which bar types must the engine produce: classic Renko, fixed-dollar bricks, ATR bricks, volatility-normalized bricks, point-and-figure, event bars, imbalance bars, dollar bars (all named in the plan)? Which are required for v1 vs. later?
2. How is a "brick" defined precisely — close-based bricks only, or also high/low (wick) bricks? This materially changes signals.
3. What price source defines a brick boundary: last trade, mid, mark price, index price, or VWAP? How is this chosen per venue?
4. How are reversals handled (single-brick reversal vs. the classic 2-brick reversal)? Must this be configurable?
5. How does the engine treat gaps, exchange outages, bad ticks, and crossed/locked books when forming bricks?
6. Must bricks be reproducible deterministically from raw tick data (i.e., given the same input + parameters, identical output)? This is critical for backtest/live parity.
7. Is real-time (streaming) brick formation required, batch/historical only, or both? What is the acceptable latency from tick to confirmed brick?
8. Does a partially-formed (open) brick need to be exposed to downstream consumers, or only confirmed bricks?

**Validation / acceptance:** What is the golden dataset and tolerance for verifying brick formation correctness? How do we prove backtest bricks == live bricks bit-for-bit?

---

## 3. Adaptive Brick Sizing (The Core Research Contribution)

1. The plan's "hot future work" is brick size continuously optimized by reinforcement learning or Bayesian optimization. Which approach is the primary candidate, and is a simpler baseline (e.g., ATR-scaled brick size) required first for comparison?
2. What is the optimization *objective function* for brick size (risk-adjusted return, signal-to-noise ratio, regime-detection accuracy, turnover cost)? Who defines and approves it?
3. At what cadence does brick size adapt — every brick, every N bricks, on detected regime change, scheduled re-fit? What constraints prevent thrashing/instability?
4. Are there hard bounds (min/max brick size) and rate-of-change limits on the adaptive parameter?
5. How do you prevent overfitting / look-ahead bias in the adaptive loop? What out-of-sample and walk-forward protocols are mandatory?
6. Per-asset adaptive sizing, or shared across correlated assets? How is cross-asset volatility handled?
7. How is the adaptive policy versioned, frozen for audit, and rolled back if it degrades?
8. What is the fallback behavior if the optimizer fails, diverges, or produces an out-of-bounds value live?

**Validation / acceptance:** What statistical test demonstrates the adaptive scheme beats a fixed/ATR baseline with significance (not just in-sample luck)? Define the benchmark and the significance threshold.

---

## 4. Multi-Resolution Market Representation

1. The plan lists resolutions of 0.25%, 0.5%, 1%, 2%, … — is this the fixed set or itself adaptive? Who decides the resolution ladder?
2. Are all resolutions computed for every asset simultaneously, and what is the storage/compute cost budget for that?
3. How are signals across resolutions combined or reconciled when they disagree (e.g., 0.25% bullish, 2% bearish)?
4. Is there a canonical "primary" resolution for execution, with others as context, or is the decision genuinely multi-scale?

**Validation / acceptance:** Show a worked example where multi-resolution improves a decision vs. single-resolution, on held-out data.

---

## 5. Data Sources & Ingestion

1. The architecture lists blockchain data, exchange market data, on-chain data, and macroeconomic data. For each: which specific providers/feeds, what fields, what history depth is required?
2. What is the required data granularity for each source (full L2/L3 order book, trades, OHLCV, on-chain events)?
3. What are the real-time latency and throughput requirements per feed? Peak message rates during volatility spikes?
4. How are data quality, gaps, revisions, and provider outages detected and handled? Is there feed redundancy/failover?
5. What historical dataset is available *today* for backtesting, and what is its quality/coverage? Do we need to purchase or backfill data?
6. How is point-in-time correctness guaranteed (no future leakage of macro/on-chain data that arrived with delay)?
7. What are the licensing/redistribution terms of each data source, given a commercial BVI entity?

**Validation / acceptance:** Define data-quality SLAs and the reconciliation tests that must pass before a feed is trusted for live trading.

---

## 6. Specialized AI Agents

1. What does "specialized AI agent" mean concretely — separate models per strategy, per asset, per regime, per market function (trend, mean-reversion, liquidity, risk)? List the intended agents.
2. For each agent: what are its inputs (which bars/resolutions/features), its output (signal, probability, position target), and its decision authority?
3. What model classes are intended (classical ML, deep RL, sequence models on event bars, LLM-based reasoning)? Any constraints on model type for explainability/regulatory reasons?
4. How are agents trained, retrained, and validated? What triggers retraining? How is training/serving skew prevented?
5. What is the explainability requirement per agent (the plan names "explainable AI") — feature attributions, rule traces, natural-language rationales? Who consumes these and for what (audit, client reporting, risk)?
6. How do agents handle regime changes and novel market conditions they were not trained on (distribution shift)?
7. What are the compute, latency, and cost budgets per agent at inference time?

**Validation / acceptance:** Per agent, define offline metrics, a champion/challenger protocol, and the live A/B or shadow-mode criteria required before an agent gets capital.

---

## 7. Consensus & Governance Layer

1. The plan separates a "consensus and governance layer." What is the decision rule when agents disagree — voting, weighted ensemble, meta-model, risk-parity allocator, human override?
2. Is "governance" here algorithmic (model ensembling/consensus) or organizational (DAO governance, the plan mentions DAO)? Or both, and where is the boundary?
3. If DAO governance is in scope: what decisions are on-chain governable (parameters, strategy activation, capital allocation, fees) and who are the token-holders/voters? What is the proposal/voting/timelock mechanism?
4. What human-in-the-loop controls exist — kill switch, position caps, manual veto — and who is authorized to use them?
5. How are governance decisions logged immutably for audit?
6. What prevents a governance action (on-chain or off) from creating an unsafe trading state (e.g., conflicting parameter changes mid-execution)?

**Validation / acceptance:** Define test scenarios for agent disagreement, governance override, and kill-switch activation, with expected safe outcomes for each.

---

## 8. Execution Engine

1. What are the latency requirements end-to-end (signal → order → ack)? Is this latency-sensitive or latency-tolerant given the low-noise philosophy?
2. Which order types and execution algorithms are required (market, limit, TWAP/VWAP, iceberg, smart order routing across venues)?
3. How is slippage, fee, and funding-rate modeling incorporated both in backtest and live?
4. How are partial fills, rejects, rate limits, and venue-specific quirks handled? Is there an order-management system (OMS) requirement?
5. What are the pre-trade risk checks (max order size, max position, fat-finger, exposure limits) and where do they sit in the path?
6. Multi-venue: how is capital and inventory managed across exchanges? Is cross-venue netting/hedging required?
7. What custody model is used (exchange-held, MPC/qualified custodian, self-custody)? How do keys and withdrawals get authorized?
8. How is reconciliation between internal state and exchange state performed, and how often?

**Validation / acceptance:** Define a paper-trading / testnet phase and the reconciliation tolerance that must hold before live capital. What is the rollback/halt procedure on divergence?

---

## 9. Tokenized Investment Products

1. What product(s) are tokenized — a fund share, a strategy index, a basket? What rights does the token confer (redemption, profit share, governance)?
2. On which chain(s) are tokens issued, and what token standard? Why that chain (cost, compliance, liquidity)?
3. How is NAV calculated, how often, and by whom (independent administrator)? On-chain or off-chain oracle?
4. What are subscription/redemption mechanics, lock-ups, gating, and fee structures (management/performance)?
5. Who can hold the token (KYC/AML whitelisting, accreditation, jurisdiction restrictions)? Transfer restrictions?
6. How are smart-contract risks addressed (audits, upgradeability, admin keys, emergency pause)?
7. How does the on-chain product reconcile with off-chain trading P&L and custody?

**Validation / acceptance:** What independent audit (smart-contract + financial) and what regulatory opinion are required before issuance? Define the NAV-accuracy test.

---

## 10. Regulatory, Legal & Compliance (BVI / BlocksVentures)

1. What is the exact regulatory posture in the BVI for this entity and product (e.g., SIBA, VASP registration, investment-business licensing)? Has counsel confirmed it?
2. Which client jurisdictions are targeted, and what marketing/eligibility restrictions apply (e.g., US persons excluded)?
3. What KYC/AML/CTF, travel-rule, and sanctions-screening obligations apply, and which provider implements them?
4. What records must be retained, for how long, and in what form for regulator audit?
5. What are the reporting obligations to investors and regulators (frequency, content)?
6. Are there model-governance / algorithmic-trading regulatory requirements (documentation, testing evidence, kill-switch) that the system must satisfy?
7. How is conflict-of-interest handled between proprietary trading and client products?

**Validation / acceptance:** What is the compliance sign-off checklist that gates go-live, and who in legal/compliance owns it?

---

## 11. Risk Management

1. What are the firm-level risk limits (VaR, max drawdown, leverage, single-asset exposure, venue exposure)?
2. How are stop-losses defined in Renko terms (the plan suggests "stop loss = two bricks") and how does that translate to absolute risk limits?
3. What real-time risk monitoring and automated de-risking/liquidation rules exist?
4. How is counterparty/exchange risk (insolvency, withdrawal freeze, hack) modeled and mitigated?
5. How are correlation/regime risks handled when many strategies become correlated in a crisis?
6. What stress tests and scenario analyses are required (flash crash, exchange outage, stablecoin depeg, liquidity evaporation)?
7. What is the escalation path and authority matrix when limits are breached?

**Validation / acceptance:** Define the stress-test suite and the pass criteria. Who reviews risk reports and how often?

---

## 12. Backtesting, Simulation & Validation Methodology

1. What backtesting framework is required, and how is it kept consistent with live (same brick engine, same feature code)?
2. How do you guarantee no look-ahead bias, survivorship bias, or data snooping across the adaptive optimizer and the AI agents?
3. Is walk-forward / out-of-sample / cross-validation mandatory, and what are the protocol details (window sizes, embargo periods)?
4. Are transaction costs, slippage, funding, and latency modeled realistically in backtest? Calibrated against live fills?
5. What is the required shadow-trading / paper-trading duration before any strategy gets capital?
6. How is statistical significance of performance established versus a benchmark (e.g., buy-and-hold BTC, ATR-Renko baseline)?
7. How are results reproducible and audit-able (seeded runs, versioned data, versioned models, versioned parameters)?

**Validation / acceptance:** Define the formal "promotion criteria" a strategy must clear to move research → paper → live, and who approves each promotion.

---

## 13. System Architecture, Engineering & Operations

1. What are the availability/uptime targets (the market is 24/7) and the disaster-recovery / failover requirements?
2. Real-time streaming vs. batch boundaries — what is the required architecture (message bus, stream processing, storage)?
3. What are the observability requirements: metrics, logging, tracing, alerting, and trade/audit trails?
4. How is the system deployed (cloud, region, on-prem), and are there latency-driven colocation needs near exchanges?
5. What are the security requirements: key management, secrets, access control, network isolation, intrusion detection?
6. What is the CI/CD, testing, and release process for trading-critical code (and the safeguards against shipping a bad strategy live)?
7. How are model/parameter/config changes promoted to production safely (canary, shadow, staged rollout)?
8. What is the on-call / incident-response model for a continuously trading system?

**Validation / acceptance:** Define the operational readiness review (ORR) checklist required before live, including DR drill, security review, and runbook completeness.

---

## 14. Explainability, Reporting & Auditability (Cross-Cutting)

1. The plan emphasizes "explainable AI." What must be explainable, to whom, and at what depth — every trade, every parameter change, every governance vote?
2. What client-facing reporting is required (performance, holdings, attribution, risk)?
3. What internal/regulator audit trail is required, and is any of it anchored on-chain for tamper-evidence?
4. How are model decisions reconstructed after the fact for dispute resolution?

**Validation / acceptance:** Produce a sample audit trail for one trade end-to-end (data → bricks → agent decision → consensus → execution → settlement → NAV impact) and confirm it satisfies auditors.

---

## 15. Roadmap, Phasing & Open Items

1. Given the architecture (data → event generation → multi-resolution → agents → consensus/governance → execution → tokenized products), which layers are built first, and what are the integration milestones?
2. Which components are buy vs. build (data feeds, OMS, custody, KYC, smart contracts, ML infra)?
3. What are the top technical risks and unknowns, and how will each be de-risked with a spike/prototype?
4. The original plan was truncated at two points (the seven "defensible positions" beyond #1, and the final architecture description ending at "blo…"). Can you provide the missing items — specifically (a) the full list of the seven defensible positions, and (b) the remainder of the "fusion of …" list — so requirements can cover them?
5. Are there existing assets (code, models, data, partnerships) to build on, or is this greenfield?
6. What are the hard external deadlines or dependencies (fundraising, licensing, audits, exchange onboarding)?

**Validation / acceptance:** Agree on a phase-gated roadmap where each phase has explicit entry/exit criteria and a demonstrable, validated deliverable.
