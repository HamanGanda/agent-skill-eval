# agent-skill-eval

A small repo for **evaluating Cursor agent skills** without a separate Python app or
external eval platform. Skills define behavior; eval bundles define test cases and
scoring; an agent runs **skill-eval** to exOkay,ecute tests and write JSON results.

## Project layout

```text
.agents/skills/           # Skills under test + the eval framework
  skill-eval/             # How to run evals (start here)
  greeting-formatter/
  name-normalizer/
.agents/agents/           # Sub-agent definitions (Phase 3 workflows)
  support-orchestrator.md
  billing-subagent.md
  general-subagent.md

evals/                    # Eval bundles (datasets, metrics, results)
  greeting-formatter/     # Single-skill eval
  greeting-pipeline/      # Skill-chain eval (normalize → greet)
  support-triage/         # Agent workflow (orchestrator → billing, linear)
  support-triage-general/ # Agent workflow (orchestrator → general, linear)
  support-triage-branched/ # Agent workflow (billing OR general via when)

skills-lock.json          # Skill lockfile (if using skill sync)
```

## Quick start

Ask your agent (with **skill-eval** available):

```text
Run skill-eval for greeting-formatter
```

```text
Run skill-eval for greeting-pipeline
```

```text
Run skill-eval for support-triage
```

```text
Run skill-eval for support-triage-branched
```

The agent will:

1. Load the eval bundle under `evals/<name>/`
2. Run the target skill(s) on each case
3. Score with `metrics.json`
4. Write `evals/<name>/results/<run-id>.json` and `results/latest.json`
5. Report pass/fail in chat

There is no required install step for this repo.

## Concepts

| Piece | Role |
|-------|------|
| **Skill** | `.agents/skills/<name>/SKILL.md` — instructions the agent follows |
| **Eval bundle** | `evals/<name>/` — dataset, metrics, optional workflow, results |
| **skill-eval** | Meta-skill that runs bundles and records outcomes |

Evals are **agent-driven**: the runner reads skills and applies them per case; goldens
live in JSON, not in application code.

## Eval bundle types

### Single skill

For one skill in isolation:

```text
evals/greeting-formatter/
  dataset.json
  metrics.json
  results/
```

Bundle name matches the skill folder under `.agents/skills/`.

### Skill chain (workflow)

For ordered multi-skill pipelines:

```text
evals/greeting-pipeline/
  dataset.json
  workflow.json
  metrics.json
  results/
```

`workflow.json` defines step order and how output flows between steps. See
`.agents/skills/skill-eval/references/workflow-chain.md`.

### Agent workflow (Phase 3)

Same files as a skill chain, but steps may be `type: "agent"` (definitions under
`.agents/agents/`). Dataset may include `expected_routes` and `expected_handoffs`.

**Conditional branches (Phase 4):** steps may include `when` to run only when a
prior agent step routed to a given sub-agent. Use `final_output_from:
"last_executed"` when tail steps are mutually exclusive. Example:
`evals/support-triage-branched/`. See
`.agents/skills/skill-eval/references/conditional-branches.md`.

Linear single-route bundles (e.g. `support-triage` vs `support-triage-general`)
remain valid for narrower checks.

Agent steps run via **Task sub-agents by default** (`agent_invoke: "task"` in
`workflow.json`). See `.agents/skills/skill-eval/references/agent-workflow.md`.

## Dataset format

### Single skill

```json
{
  "input": "alice",
  "expected_output": "Hello, Alice!"
}
```

### Workflow bundle

Field order: **input → steps → output**.

```json
{
  "input": "  bob!!!  ",
  "expected_steps": {
    "normalize": "bob",
    "greet": "Hello, Bob!"
  },
  "expected_output": "Hello, Bob!"
}
```

- **`input`** — starting value for the workflow
- **`expected_steps`** — golden output per step id (every step in `workflow.json`)
- **`expected_output`** — final golden (must match the last step’s value in `expected_steps`)

Do not put `actual_output` in `dataset.json`; that belongs in run results only.

## Metrics

Defined in `metrics.json`. Implemented types include:

| Type | Use |
|------|-----|
| `exact` | Final output equals `expected_output` |
| `step_exact` | A workflow step equals `expected_steps.<step>` |
| `skill_chain` | Runner only — executes `workflow.json` (not scored) |
| `route_match` | Orchestrator routed to the expected sub-agent |
| `handoff_schema` | Step payload contains required keys (and optional goldens) |
| `llm_rubric` | LLM judge scores reply against a prose rubric (batched Task) |

`llm_rubric`: `.agents/skills/skill-eval/references/llm-rubric-judge.md`. All metrics:
`.agents/skills/skill-eval/references/metric-types.md`.

## Run results

After each eval:

```text
evals/<bundle>/results/
  <run-id>.json    # e.g. 2026-05-18T221914Z.json — immutable history
  latest.json      # most recent run
```

Workflow runs include `cases[].workflow[]` with per-step input, expected output,
actual output, and pass/fail. Schema:

- Single skill: `.agents/skills/skill-eval/references/run-schema.md`
- Workflows: `.agents/skills/skill-eval/references/run-schema-workflow.md`

## Example skills

| Skill | Purpose |
|-------|---------|
| **greeting-formatter** | `Hello, {Name}!` with title-casing; empty → `Hello, Friend!` |
| **name-normalizer** | Strip/clean raw name text before greeting |
| **greeting-pipeline** (eval) | Chains normalizer → formatter |
| **support-triage** (eval) | Agent orchestrator → billing sub-agent (linear) |
| **support-triage-general** (eval) | Agent orchestrator → general sub-agent (linear) |
| **support-triage-branched** (eval) | Triage → billing or general via `when` (6 cases) |

## Adding a new eval

1. Add or reuse a skill under `.agents/skills/<name>/`.
2. Create `evals/<name>/dataset.json` from skill examples and edge cases.
3. Add `metrics.json` (start with `{ "name": "exact_match", "type": "exact" }`).
4. For pipelines, add `workflow.json` and per-step `expected_steps`.
5. Ask the agent: `Run skill-eval for <name>`.

Full instructions: `.agents/skills/skill-eval/SKILL.md`.

## Roadmap (from spec)

- **Phase 1–2** — skill chains, `workflow.json`, `step_exact` (implemented)
- **Phase 3** — agent steps, `route_match`, `handoff_schema` (implemented)
- **Phase 4** — `llm_rubric`, conditional branches (`when`, `last_executed`) (implemented)
- **Phase 5** — parallel workflow steps (not yet) — see below

Details: `.agents/skills/skill-eval/references/workflow-chain.md`,
`.agents/skills/skill-eval/references/conditional-branches.md`.

### Phase 5: parallel steps (not implemented)

**Goal:** Run multiple workflow steps **at the same time** within one case (e.g. billing
+ compliance sub-agents after triage), then optionally **join** outputs in a later step.

This is **not** the same as Phase 4 conditional branches, which still run steps **one
after another** and **skip** inactive paths.

| | Conditional branches (Phase 4) | Parallel steps (Phase 5) |
|--|--------------------------------|---------------------------|
| Question | Which single path runs? | Which steps run together? |
| Mechanism | `when` on each step | Parallel group in `workflow.json` |
| Example | `support-triage-branched` | TBD — e.g. `support-triage-parallel` |

**For implementers (next agent):**

1. Read the full spec:
   `.agents/skills/skill-eval/references/parallel-steps.md`
2. Choose workflow syntax (nested `parallel` block vs flat `parallel_group` id) and
   document the decision in that file.
3. Extend skill-eval execution: spawn multiple **Task** sub-agents per parallel group
   per case; record `parallel_group` on each step in run JSON.
4. Add input bindings such as `parallel.<group_id>.outputs` for join steps.
5. Add an example eval bundle under `evals/`, run it, commit passing `results/`.
6. Update SKILL.md, workflow-chain phase table, metric-types, and this README.

**Suggested first bundle:** triage → parallel `[billing, audit]` → merge skill.
Do not change `support-triage-branched` goldens; add a new bundle instead.
