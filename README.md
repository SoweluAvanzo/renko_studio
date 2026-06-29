# Renko Studio — Planning & Requirements

Planning, requirements, architecture, and implementation documents for an
**adaptive Renko / event-driven proprietary crypto trading system** (MVP).

The documents are written to be read in order. Each later document is derived
from the earlier ones, and several include their own evaluation of feasibility,
quality, and internal consistency.

## Documents

| # | Document | Purpose |
|---|----------|---------|
| — | [renko-platform-plan.md](renko-platform-plan.md) | The original plan, transcribed faithfully into Markdown |
| — | [requirements-elicitation-questions.md](requirements-elicitation-questions.md) | Detailed questions to elicit requirements from the plan |
| 01 | [01-requirements-responses.md](01-requirements-responses.md) | MVP-first answers to the elicitation questions |
| 02 | [02-requirements-specification.md](02-requirements-specification.md) | Functional & non-functional requirements (conceptual, waterfall) |
| 03 | [03-architecture-design.md](03-architecture-design.md) | Conceptual/logical architecture (no technology stack) |
| 04 | [04-plan-evaluation.md](04-plan-evaluation.md) | Feasibility, quality, and compatibility assessment |
| 05 | [05-technology-stack.md](05-technology-stack.md) | Optimal technology stack selection |
| 06 | [06-implementation-guide.md](06-implementation-guide.md) | Waterfall guide for implementing the platform (LLM-assisted) |
| 07 | [07-stack-and-implementation-evaluation.md](07-stack-and-implementation-evaluation.md) | Evaluation of the stack and implementation guide |

## Scope (MVP)

A proprietary, single-venue, spot BTC/ETH, event-driven trading engine with
deterministic backtest↔live parity, volatility-normalized adaptive brick
sizing, a small ensemble of explainable signal agents, a simple consensus plus
a hard human kill-switch, and full audit logging. Tokenized products and DAO
governance are explicitly deferred to later phases.
