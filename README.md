# SKILLS.MD

A curated collection of reusable, vendor-agnostic **AI Agent Skills** designed to give coding assistants deep, structured engineering workflows instead of generic answers.

Drop these Markdown files into your agent harness (`AGENTS.md`, `CLAUDE.md`, `.agents/skills/`, `.claude/skills/`, `.cursor/rules/`, or any prompt/context window) to unlock repeatable, production-grade results across stacks and models.

---

## Skills Included

| Skill | File | Best For |
| :--- | :--- | :--- |
| **Universal SIM + GUARD Agent Harness Architect** | [`SIM-GUARD RSI.md`](./SIM-GUARD%20RSI.md) | Bootstrapping, evolving, auditing, or migrating a frozen-weight Recursive Self-Improvement (RSI) layer around any AI agent harness |
| **Backend System Design Architect** | [`backend_system_design_skill_guide.md`](./backend_system_design_skill_guide.md) | Designing scalable, fault-tolerant, cost-aware backend & distributed systems from requirements through HLD, LLD, math, and trade-offs |

---

## 1. Universal SIM + GUARD Agent Harness Architect

**File:** [`SIM-GUARD RSI.md`](./SIM-GUARD%20RSI.md)

Operationalizes two Google Research papers (November 2026) to add **frozen-weight Continual Recursive Self-Improvement (CRSI)** to any repository's agent harness—without modifying model weights or locking into a single vendor:

1. **SIM — Self-Improvement Memory** (*arXiv:2611.18856*): Persistent optimizer memory (`sim_memory.jsonl`) grouping harness edits by recurring problem with rationale, predicted outcomes (written *before* evaluation), observed outcomes, and provenance.
2. **GUARD — Regret-Guided Stabilized Self-Improvement** (*arXiv:2611.23476*): Closed-loop **Analyze → Propose → Gate** cycle using pre-execution self-checks, pinned mastered rules, directional regret (ranking regressions above unsolved gaps), critic-free group-relative candidate selection, Soft-HURT promotion gating, and a rejection ledger.

### Core Workflow
- **Phase 0 — Auto-Detect & Confirm:** Inspects stack, existing harness files, and native verification gates (`tsc`, `vitest`, `pytest`, `ruff`, etc.) before touching code.
- **Phase 1 — Isolated Eval Layer:** Splits `evolve.jsonl` and `held_out.jsonl` strictly and pairs deterministic checks with pre-execution self-checks.
- **Phase 2 — SIM Memory:** Queries persistent memory before proposing or selecting edits; supports `migrate` across new models/benchmarks while preserving history.
- **Phase 3 — GUARD Loop:** Generates `K` parallel scoped candidates in isolated worktrees, enforces skill size caps (`< 500 lines` / `< 24 KB`) and negative triggers, and gates promotions with Soft-HURT + `rejection_ledger.jsonl`.
- **Phase 4 — Portable CLI & Tests:** Exposes `eval`, `evolve`, `migrate`, `rollback`, and `inspect-sim`, verified with a deterministic `MockAdapter` before any live paid API spend.

### When to Trigger
- **Use when:** Adding SIM/GUARD, building a self-improving agent harness, creating an RSI eval/gating loop, or migrating an evolved harness to a new model or benchmark.
- **Do NOT trigger on:** Normal feature coding, single-file bug fixes, UI styling, read-only code reviews, documentation edits, or general conceptual Q&A.

---

## 2. Backend System Design Architect

**File:** [`backend_system_design_skill_guide.md`](./backend_system_design_skill_guide.md)

Turns your AI assistant into a systematic backend & distributed systems architect that balances **scalability, fault tolerance, and cost optimization**—avoiding premature complexity while explicitly naming trade-offs and Single Points of Failure (SPOFs).

### 6-Phase Architecture Workflow
1. **Requirements & Traffic Profile:** Functional vs. non-functional scope, consistency vs. availability stance, and traffic shape (steady, predictable bursts, viral spikes).
2. **Back-of-the-Envelope Estimations:** Explicit assumptions, rounded power-of-10 math with units (`QPS`, `MB`, `TB`, `PB`, `seconds`), peak QPS, storage, and lean starting infrastructure sizing.
3. **High-Level Architecture (HLD):** Edge/CDN, rate limiting (Fixed Window vs. Sliding Window Log), API Gateway, load balancing, monolith vs. microservices, Redis, and Bloom filters.
4. **Data, Replication & Partitioning:** Eliminating DB SPOFs, Shared DB vs. Database-per-Service, Leader-Follower vs. Peer-to-Peer (Gossip), Consistent Hashing with virtual nodes, and selective CQRS/Event Sourcing.
5. **Async Pipelines & Resilience:** Push (RabbitMQ) vs. Pull (SQS + DLQ + exponential backoff), SNS + SQS fan-out, Kafka partitioning for per-entity ordering, circuit breakers, and WebRTC P2P mesh limits.
6. **Compute Selection & Review:** VMs vs. containers vs. serverless, burst handling, failure modes, and a pre-delivery SPOF/trade-off checklist.

### Highlights Included
- Built-in **Decision Matrices** (default simpler option vs. scale-out option + key trade-off).
- Standardized **Output Blueprint** for HLD/LLD responses.
- **10 Common Gotchas** (e.g., FIFO queue myth, SQS polling cost traps, fixed-window boundary bursts, reactive CPU auto-scaling lag, hidden DB SPOFs, over-engineering simple CRUD apps).

---

## How to Use & Leverage These Skills

### Option 1: Drop into Your Agent Harness
Clone this repo and copy the skill file(s) you need into your project's agent directory:

```bash
git clone https://github.com/Mahaveer369/SKILLS.MD.git
```

Common locations depending on your tool:
- **Antigravity / `.agents`:** `.agents/skills/<skill-name>/SKILL.md`
- **Claude Code:** `.claude/skills/<skill-name>/SKILL.md`
- **Cursor:** `.cursor/rules/<skill-name>.mdc`
- **Universal:** Reference or paste the file into your `AGENTS.md` or system prompt.

### Option 2: Use Directly in Any Chat
1. Open the skill file you need (`SIM-GUARD RSI.md` or `backend_system_design_skill_guide.md`).
2. Attach or paste it into your AI session.
3. Give a concrete task prompt, for example:
   - *For SIM-GUARD RSI:* `"Audit my repo's agent harness and propose a Phase 0 SIM + GUARD plan without modifying code yet."`
   - *For Backend System Design:* `"Design a notification delivery backend for 5M DAU with predictable burst traffic using the 6-phase architecture workflow."`

---

## Repository Structure

```text
SKILLS.MD/
├── README.md
├── SIM-GUARD RSI.md
└── backend_system_design_skill_guide.md
```

---

## License & Sharing

Feel free to star, fork, adapt, and share these skills in your own workflows. If you build something useful with them or want to suggest improvements, feel free to open an issue or pull request.
