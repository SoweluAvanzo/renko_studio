# Evaluation — Technology Stack & Implementation Guide
## Adaptive Renko / Event-Driven Proprietary Trading System (MVP)

> Critical assessment of `05-technology-stack.md` and `06-implementation-guide.md`
> for **feasibility, quality, correctness, completeness**, with **limitations
> explicitly addressed**. Continues the evaluation discipline of `04`.
> Scoring: 1 (poor) – 5 (excellent).

---

## 1. Executive Verdict

The stack and the Claude-driven implementation plan are **coherent, realistic
for a small team, and well-matched to the requirements** — most importantly to
the one requirement that dominates everything (deterministic backtest↔live
parity, NFR-101). The single-language Python decision and the phase-gated,
verify-before-claim implementation discipline are the two strongest choices.

The plan's residual risk is **not** in the engineering approach — it is in the
two things no amount of good tooling fixes: **whether a tradable edge exists
(alpha risk)** and **whether a small team sustains the discipline the guide
demands**. Both are named and gated rather than hidden.

**Stack feasibility 4.5/5 · Implementation-plan quality 4.5/5 · Correctness of approach 4.5/5 · Completeness 4/5.**

---

## 2. Technology Stack — Evaluation

### 2.1 Feasibility — **4.5/5**
- A 3-developer team can realistically build and run the chosen stack: one primary language (Python), a near-monolith topology (trading service + independent safety service + managed Postgres), and managed infra. Nothing here demands a platform team.
- The deliberate exclusions (Kubernetes, Kafka, microservices, GPU/DL, chain tooling) are exactly the items that sink small teams; removing them is the right call.

### 2.2 Correctness of choices — **4.5/5**
- **Single-language for parity** is the correct architectural-to-technical translation: parity is guaranteed *by construction* because live and backtest import the same core.
- **Latency-tolerant ⇒ Python is sufficient** is sound; the plan resists the common over-engineering reflex toward Rust/C++ while keeping a **scoped escape hatch** (PyO3 for a proven hot path) — pragmatic, not dogmatic.
- **Integer/`Decimal` money math** and the **no-`float`-in-core** lint rule attack the most likely determinism defect at its source.
- **Independent safety service** honors AD-2 without microservice sprawl.

### 2.3 Quality of the stack reasoning — **4.5/5**
- Every choice is justified against drivers and records a rejected alternative — decisions are auditable, not asserted.
- Stack-level risks (S1–S7) are identified *with* mitigations, including the subtle ones (Pandas ordering, asyncio backpressure, Timescale as SPOF).

### 2.4 Stack limitations (named) and how addressed
| Limitation | Addressed by |
|---|---|
| Python determinism is **discipline-dependent**, not language-enforced | Lint ban on `float` in core + CI parity test + property tests; escape hatch to Rust if ever needed |
| **Single Postgres/Timescale = SPOF** | Managed HA + backups + tested restore; halt-safe if store down |
| **In-process monolith won't scale horizontally** | Acceptable for single-venue MVP; interfaces already allow later extraction to services |
| **CCXT/exchange quirks** | Native WS for data, CCXT for trading, version-pinned, testnet contract tests |
| **TLA+ skill barrier** | Limited to two small safety models; mirrored by property tests |

**Stack residual risk:** the SPOF and monolith choices trade scale/HA for small-team operability — correct for MVP, but they are *accepted* risks that must be revisited before scaling to client capital or multiple venues.

---

## 3. Implementation Guide — Evaluation

### 3.1 Feasibility — **4/5**
- The waterfall + hard-gate structure is executable and matches the SRS acceptance gates and the stack's phased adoption — the three documents sequence consistently (Phase 0→9 ↔ stack §6 ↔ SRS §5).
- **Tension:** the guide is demanding (design note per component, property tests, TLA+ models, contract tests, pen test, audit). For a 3-person team this is *a lot of process*. It is justified for a money-handling system, but it will feel heavy and the schedule must budget for it. This is the main feasibility caveat (−1).

### 3.2 Quality — **4.5/5**
- The **Claude operating contract (§2)** is the strongest part: it pairs each known LLM failure mode with a concrete, enforceable guardrail (CI gate, human review, mutation testing, pasted output). This is materially better than generic "use AI carefully" guidance.
- The **clarification protocol (§3)** correctly inverts the dangerous default (LLMs guess) into "stop and ask on money/safety/ambiguity," with a required question format and a decisions log.
- **Verify-don't-assert (§4)** directly counters the most damaging LLM behavior in this domain — claiming unrun tests pass and fabricating metrics.

### 3.3 Correctness of approach — **4.5/5**
- The testing pyramid is appropriate and complete for the domain: unit · property · **parity** · contract(testnet) · integration · e2e/paper · chaos · soak · mutation · formal · pen · audit.
- **Formal verification is correctly *scoped*** to the two money/safety state machines (risk/halt, order/reconciliation) rather than the whole system — proportionate rigor, with each TLA+ invariant bridged to a runtime assertion + property test.
- Security is correctly **not self-certified**: pen test and audit are assigned to independent humans, not the implementer.

### 3.4 Completeness — **4/5**
- Covers planning, design, implementation, formal verification, the full test spectrum, and security — all requested. Each phase has inputs, tasks, pitfalls, tests, and a named gate owner.
- **Gaps (−1):**
  1. **Numeric thresholds remain placeholders** (capital cap, drawdown/daily-loss limits, significance level, reconnect/stale/reconciliation tolerances). The guide *routes* these to the clarification protocol rather than fixing them — correct mechanism, but they must be pinned before Phases 4/5/7 or those gates stall.
  2. **Data-licensing/compliance sign-off** is referenced (Phase 9 gate 7) but the legal track runs largely outside the guide; it needs its own mini-plan with counsel.
  3. **Quant/research effort** (designing the actual agents and proving edge) is gated but not *methodologically* detailed — the guide ensures the *engineering* is sound, but the *alpha* is assumed to be found by the quant. This is intentional scoping, but worth stating plainly (see §4).

---

## 4. Cross-Cutting Limitations (and how they are handled)

| # | Limitation | Severity | Handling in the plan |
|---|---|---|---|
| L1 | **Alpha/edge may not exist** — perfect engineering, no profit | **High** | Phase 7 is an explicit kill-gate; pre-agreed significance threshold; honest-reporting rule forbids in-sample cherry-picking. *The plan cannot manufacture edge — it can only prevent fooling ourselves.* |
| L2 | **Process heaviness vs. small-team capacity** | Medium-High | Phased gates; "small reversible PRs"; managed infra to free human time; but schedule must accept the overhead — do not compress test/formal/security phases |
| L3 | **Determinism depends on sustained discipline** | Medium | Encoded as CI rules + parity test, not left to vigilance |
| L4 | **LLM remains fallible despite guardrails** | Medium | Defense-in-depth: human review + CI + mutation testing + independent pen test/audit; no self-certification on money/security |
| L5 | **Single venue / single region** | Medium | Accepted, documented; manual exit playbook; clean seams for second venue later |
| L6 | **Placeholder numbers** | Medium | Clarification protocol + must-pin-before-phase rule |
| L7 | **Truncated original plan** (6 of 7 "defensible positions" missing) | Low-Med | Flagged in `04` R6; does not block MVP; reconcile before external G10 claims |

---

## 5. Consistency Across the Whole Document Set

Checked end-to-end (`00`/plan → `01` responses → `02` SRS → `03` architecture → `04` eval → `05` stack → `06` guide → `07` this):

- **Scope is uniform.** The same deferrals (tokenization, DAO, RL sizing, multi-venue, derivatives, client money) appear identically in every layer down to stack exclusions and guide phasing. No layer silently re-introduces a deferred item.
- **The dominating requirement propagates cleanly.** NFR-101 (parity) → AD-1 (shared core) → single-language Python → Phase 1 parity gate → CI parity test. One thread, unbroken.
- **Safety propagates cleanly.** AD-2/AD-7 (independent, superior safety plane; fail-safe default) → separate risk service in the stack → Phase 4 TLA+ verification → halt-safe tests across phases.
- **Acceptance gates align.** SRS §5 (7 gates) = stack §6 phasing = guide Phase 9 readiness. The three reinforce rather than diverge.

**Consistency score: 4.5/5.** The only friction is the set of placeholder numbers that several layers defer to "agree later" — consistent, but a standing to-do.

---

## 6. Strengths (what to keep)

1. **Parity-first, single-language stack** — the correct keystone, cleanly executed.
2. **LLM-failure-mode-to-guardrail mapping** — turns Claude's known weaknesses into enforced CI/human gates rather than hopes.
3. **Clarification protocol** — inverts the dangerous "LLM guesses" default for money/safety/ambiguity.
4. **Proportionate formal verification** — rigor exactly where capital lives, restraint everywhere else.
5. **Independent security** — pen test and audit not self-certified.
6. **Full traceability** — goals → requirements → architecture → stack → phases → acceptance gates form one consistent chain.

## 7. Weaknesses / Watch-items

1. **Edge existence is assumed, not produced** (L1) — the highest project risk and outside any tooling's power; keep the Phase 7 kill-gate honest.
2. **Process weight vs. team size** (L2) — real; protect the schedule, don't cut the safety/test/security phases to catch up.
3. **Open numeric thresholds** (L6) — must be pinned before Phases 4/5/7.
4. **Legal/compliance track is thin** in the engineering docs — needs its own counsel-led plan even at proprietary-only scope.

---

## 8. Recommendation

**Proceed to implementation using `06` as the operating manual — conditionally**, with these pre-conditions enforced before the phases they gate:

1. **Before Phase 1:** confirm a usable, profiled historical dataset (Phase 0 exit) — the most common silent schedule killer.
2. **Before Phase 4:** sponsor + quant **pin all numeric limits and thresholds** (capital cap, drawdown/daily-loss, reconnect/stale/reconciliation tolerances, brick-size bounds).
3. **Before Phase 7:** pre-agree the **edge significance threshold and the no-edge stop/pivot rule** — and commit to honoring it.
4. **Throughout:** do not let small-team schedule pressure compress the parity, formal-verification, fault-injection, pen-test, or audit work — those *are* the product's credibility.
5. **In parallel:** stand up a lightweight counsel-led compliance track for proprietary-capital operation and data licensing.

If these hold, the plan is **feasible, high-quality, correct in approach, and complete enough to begin** — with its two genuine limitations (alpha existence and disciplined execution) named, gated, and owned rather than wished away.

**Final scores:** Stack feasibility 4.5/5 · Implementation-plan quality 4.5/5 · Approach correctness 4.5/5 · Completeness 4/5 · Whole-set consistency 4.5/5.
