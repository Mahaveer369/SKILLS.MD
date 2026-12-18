# SKILLS.MD
---
name: sim-guard-harness
description: >
  Bootstraps, evolves, audits, or migrates a frozen-weight Recursive
  Self-Improvement (RSI) layer for any AI agent harness using Google Research's
  SIM (Self-Improvement Memory, arXiv:2611.18856) and GUARD (Regret-Guided
  Stabilized Self-Improvement, arXiv:2611.23476). Works across Node.js,
  TypeScript, Python, React/Three.js, Go, Rust, and polyglot repositories with
  zero vendor lock-in.
  Trigger ONLY when the user explicitly asks to add SIM/GUARD, build a
  self-improving agent harness, create an RSI eval/gating loop, or migrate an
  evolved harness to a new model or benchmark.
  Do NOT trigger on normal feature coding, single-file bug fixes, UI styling,
  read-only code reviews, documentation edits, or general conceptual Q&A.
---

# Universal SIM + GUARD Agent Harness Architect

Implement frozen-weight Continual Recursive Self-Improvement (CRSI) around any
repository's agent harness without modifying model weights or locking into a
single model vendor.

## Grounding & Research Lineage
This skill directly operationalizes two Google Research papers (November 2026):
1. **SIM — Self-Improvement Memory**
   - *Self-Improvement Memory Enables Continual Recursive Self-Improvement*
   - Yu, Xia, Pan, Tang, Liu, Yu, Jiang, Chen, Xue, & Yu (2026), arXiv:2611.18856
   - Core mechanism: Persistent optimizer memory grouping harness edits by
     recurring harness problem, storing rationale, predicted outcomes, observed
     outcomes, and evaluation context so both Proposer and Selector can retain,
     revise, replace, or remove prior edits across benchmarks and policy models.
2. **GUARD — Regret-Guided Stabilized Self-Improvement**
   - *GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance*
   - Zhang, Kang, Ming, Chen, Yu, Zhuang, & Lee (2026), arXiv:2611.23476
   - Full name: Grader-free Unsupervised Environment Design (UED) with Adaptive
     Rule Distillation.
   - Core mechanism: Closed-loop Analyze -> Propose -> Gate cycle using
     pre-execution self-checks, pinned mastered rules, directional regret
     (ranking regressions above unsolved gaps), critic-free group-relative
     candidate selection, Soft-HURT promotion gating, and a rejection ledger.

## Non-Negotiable Principles
1. **Frozen Weights, Editable Harness:** Optimize prompts, skills/rules, tool
   and MCP contracts, orchestration control flow, and memory logic. Never assume
   model fine-tuning.
2. **Provider & Stack Agnostic:** Never hardcode model names, API keys, or
   vendor SDK flags inside SIM or GUARD. Route all LLM calls through a thin
   `model_adapter` configured strictly via `harness_rsi/config.yaml` and
   environment variables.
3. **Single Frozen Snapshot at Test Time:** Evolution happens offline or in a
   sandboxed branch/worktree. Production and `held_out` runs execute ONE frozen
   harness snapshot in a single pass.
4. **No Unapproved Paid API Spend:** Stop and ask before making live paid API
   calls. Verify all logic first using a deterministic `MockAdapter`.

---

## Workflow

### Phase 0: Auto-Detect & Confirm Plan (Mandatory First Step)
Inspect the workspace before creating or editing any files:
1. **Runtime & Stack:** Inspect manifests (`package.json`, `tsconfig.json`,
   `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, `vite.config.*`)
   to detect Node.js/TS, Python, React/Three.js frontend, backend, or polyglot.
2. **Existing Agent Harness:** Locate `AGENTS.md`, `CLAUDE.md`, `.agents/skills/`,
   `.claude/skills/`, `.cursor/rules/`, MCP configs, or custom agent loops.
   Attach to existing conventions instead of creating competing ones.
3. **Native Verification Gates:** Identify existing build, typecheck, lint, unit
   test, and browser/smoke commands (`tsc`, `vitest`, `jest`, `pytest`, `ruff`,
   `mypy`, `vite build`, Playwright).
4. **Confirm:** Present the detected stack, chosen language for `harness_rsi/`,
   and exact file layout. Wait for user confirmation before modifying core files.

### Phase 1: Isolated Evaluation Layer (`harness_rsi/eval/`)
Build a clean evaluation harness with strict split separation:
- `harness_rsi/tasks/evolve.jsonl`: Tasks used inside optimization rounds.
- `harness_rsi/tasks/held_out.jsonl`: Strictly excluded from optimization, SIM
  writes, and Proposer context; used ONLY for final validation.
- Combine **stack-native deterministic checks** (tests, typechecks, build exit
  codes, JSON/schema/DAG validators, WebGL/console error checks) with
  **pre-execution self-checks** generated per task.
- Record pass/fail per check, trajectory trace, token count, and latency.

### Phase 2: SIM — Self-Improvement Memory (`harness_rsi/sim/`)
Persist optimizer history in runtime-neutral JSONL (`harness_rsi/data/sim_memory.jsonl`)
grouped by `problem_id` and `problem_summary`. Every attempt record MUST store:
- `edit_id`, `timestamp`, `target_component` (`prompt` | `skill_or_rule` |
  `tool_contract` | `orchestration` | `memory`)
- `edit_diff`: exact unified diff of the harness change
- `rationale`: root-cause hypothesis explaining why the edit was proposed
- `predicted_outcomes`: specific task IDs and checks predicted to flip
  `fail -> pass` (**MUST be written BEFORE running evaluation**)
- `observed_outcomes`: actual per-check pass/fail delta written **AFTER**
  evaluation
- `provenance`: `{ stack, domain, task_suite, provider, model_id, round }`

**Continual RSI Rules (CRSI):**
- Both **Proposer** and **Selector** MUST query SIM before generating or
  choosing edits.
- When `model_id`, `task_suite`, or core framework versions change (`migrate`
  mode), carry forward `(H_S, M_S)` (evolved harness + SIM) so the optimizer
  can explicitly **retain, revise, replace, or remove** inherited edits while
  preserving historical records.
- Never load full raw SIM logs into the task-solving agent's runtime prompt;
  SIM belongs to the *harness optimizer*, not the deployed policy context.

### Phase 3: GUARD — Analyze -> Propose -> Gate (`harness_rsi/guard/`)
Implement the three-stage closed loop preventing local overfitting, catastrophic
forgetting, and memory/prompt bloat:

1. **Stage A — Analyze (Pre-Execution Self-Checks & Directional Regret):**
   - Decompose each task into atomic, verifiable self-checks before running it.
   - Grade execution trajectories against self-checks and deterministic checks.
   - Persist reliably mastered checks in `harness_rsi/data/pinned_rules.json`.
   - Compute **directional regret**: separate *newly broken checks*
     (regressions) from *never-solved checks*, weighting regressions strictly
     higher so fixes prioritize restoring broken behaviors first.

2. **Stage B — Propose (Parallel Scoped Candidates):**
   - Generate `K` (default: 3) parallel candidate harness edits informed by SIM,
     `pinned_rules.json`, directional regret, and `rejection_ledger.jsonl`.
   - Apply each candidate inside an isolated git worktree or temp workspace.
   - Enforce **scope & context hygiene**: specialized fixes must be narrowly
     scoped with explicit **negative triggers** (preventing over-triggering),
     and every edited `SKILL.md` must stay under 500 lines and 24 KB.
   - Rank parallel candidates using critic-free group-relative fitness across
     the self-check suite.

3. **Stage C — Gate (Soft-HURT Promotion Gate & Rejection Ledger):**
   - Promote a candidate to a versioned snapshot (`harness_rsi/snapshots/vNNN/`)
     ONLY if its gains strictly outweigh any regressions on the gated buffer AND
     zero hard pinned rules are violated.
   - Log every rejected candidate (diff summary, violated checks, regret delta,
     reason) to `harness_rsi/data/rejection_ledger.jsonl` and feed it back into
     future rounds so failed edits are never repeated.

### Phase 4: Portable CLI & Self-Verification
Expose five commands in the repository's primary runtime:
- `eval --split evolve|held_out [--snapshot latest|vNNN]`
- `evolve --rounds N --candidates K`
- `migrate --to-model <model-id>`
- `rollback --snapshot vNNN`
- `inspect-sim [--problem-id ...]`

Write automated unit tests using `MockAdapter` proving:
1. `predicted_outcomes` persists before evaluation and `observed_outcomes`
   appends afterward.
2. Soft-HURT rejects a mock edit that introduces a regression and appends an
   entry to `rejection_ledger.jsonl`.
3. Pinned rules, skill size caps, and negative-trigger checks are enforced.
4. `migrate` detects a `model_id` change in `provenance` and retrieves prior
   SIM rationale.

Run the full test suite yourself and verify every test passes before reporting
done.