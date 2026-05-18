---
name: skill-eval
description: >
  Run skill evaluations from eval bundles (dataset + metrics). Supports single
  skills, skill-chain workflows (workflow.json), and agent workflows with routing
  and handoff checks. Agent steps use Task sub-agents by default. Executes target
  skills/agents, scores outputs, writes JSON
  run results, and reports pass/fail. Use when the user asks to run evals, test a
  skill, score skill output, validate a pipeline, or validate against a golden dataset.
---

# Skill Eval

Evaluate skills using committed **eval bundles** — no Python app or external
eval platform required.

## References

| Topic | File |
| --- | --- |
| Run results JSON schema | [references/run-schema.md](references/run-schema.md) |
| Run schema (workflows) | [references/run-schema-workflow.md](references/run-schema-workflow.md) |
| Metric types | [references/metric-types.md](references/metric-types.md) |
| Agent workflows (Phase 3) | [references/agent-workflow.md](references/agent-workflow.md) |
| LLM rubric judge (Phase 4) | [references/llm-rubric-judge.md](references/llm-rubric-judge.md) |
| Conditional branches (Phase 4) | [references/conditional-branches.md](references/conditional-branches.md) |
| Parallel steps (Phase 5, spec) | [references/parallel-steps.md](references/parallel-steps.md) |
| Skill & agent chains | [references/workflow-chain.md](references/workflow-chain.md) |

## Bundle types

### Single skill

```text
evals/<name>/
  dataset.json
  metrics.json
  results/
```

`<name>` matches `.agents/skills/<name>/`. No `workflow.json`.

### Skill chain

```text
evals/<bundle>/
  dataset.json
  workflow.json
  metrics.json
  results/
```

Example: `evals/greeting-pipeline/`. Steps are `type: "skill"` only.

### Agent workflow (Phase 3)

Same layout as skill chains. Steps may be `type: "agent"`. Agent definitions live
in `.agents/agents/<agent-id>.md`.

Examples: `evals/support-triage/`, `evals/support-triage-general/`,
`evals/support-triage-branched/` (conditional branches). See
[agent-workflow.md](references/agent-workflow.md) and
[conditional-branches.md](references/conditional-branches.md).

**Branched workflows** — steps may include `when` to skip by route; use
`final_output_from: "last_executed"` when tail steps are mutually exclusive.
Legacy linear bundles (one route per folder) remain valid.

## Artifacts

| Role | File | Contains |
|------|------|----------|
| **Inputs** | `dataset.json` | `input`, `expected_output`, optional `expected_steps`, `expected_routes`, `expected_handoffs` |
| **Runner** | `workflow.json` | Ordered skill/agent steps |
| **Scoring** | `metrics.json` | metric definitions |
| **Results** | `results/<run-id>.json` | outputs, per-step trace, routing, pass/fail |

Do **not** store `actual_output` in `dataset.json`.

## Workflow (eval agent)

1. **Resolve bundle** — e.g. `greeting-formatter`, `greeting-pipeline`, `support-triage`.
2. **Load** — `dataset.json`, `metrics.json`, and `workflow.json` if present.
3. **For each case:** run [workflow execution](#workflow-execution) → `actual_output`,
   `workflow[]`, and `routing[]` (when agent steps exist).
4. **Score deterministic metrics** — per case in the orchestrator session (skip
   `skill_chain` / `workflow_chain` runners).
5. **Score `llm_rubric`** — one batched readonly **Task** judge per metric; see
   [llm-rubric-judge.md](references/llm-rubric-judge.md). Run **after** all cases
   have `actual_output` and deterministic metrics are scored.
6. **Write** — `results/<run-id>.json` + `latest.json`.
7. **Report** — chat summary; link run file; include judge Task invocation(s).

`<run-id>`: UTC `YYYY-MM-DDTHHMMSSZ` (no colons).

## Workflow execution

When `workflow.json` exists or a metric has `"type": "skill_chain"` / `"workflow_chain"`:

1. Load steps from `workflow.json` (or inline `steps` on the metric).
2. For each step in order:
   - If `when` is set, evaluate against `route_from` step’s normalized `routed_to`;
     if false, record `skipped: true` and **do not** run this step. See
     [conditional-branches.md](references/conditional-branches.md).
   - Resolve `input_from` (see [workflow-chain.md](references/workflow-chain.md)).
   - **`type: "skill"`:** read `.agents/skills/<skill>/SKILL.md`, run on input →
     `actual_output`. Store `{ id, type, skill, input, actual_output }`.
   - **`type: "agent"`:** **must** invoke via the **Task** tool (one sub-agent per
     step). Do not role-play the agent in this session. See
     [agent-workflow.md](references/agent-workflow.md) → *Invoke agent step*. Record
     `task_invoked`, `task_run_id`, `routed_to`, `payload_out`, `payload_in`,
     `actual_output`, routing fields.
   - Copy goldens: `expected_steps.<id>`, `expected_routes.<id>`, route from
     workflow `step.route`.
3. Set case `actual_output` from `final_output_from` (`step.<id>.output`,
   `last_executed`, or first executed entry in a list).
4. Build `routing[]` summary for each agent step with `routed_to`.

Also skip when `optional: true` and prior step output is empty. Do **not** run
agent steps whose `when` condition failed (skipped branch).

## Scoring

| Type | Pass condition |
|------|----------------|
| `exact` | `actual_output == expected_output` |
| `step_exact` | `workflow` step `<step>.actual_output == expected_steps.<step>` (pass if step skipped) |
| `contains` | `expected_output in actual_output` |
| `regex` | full match of `actual_output` to metric `pattern` |
| `route_match` | `routed_to` matches `expected_routes.<step>` or `step.route` (see [metric-types.md](references/metric-types.md)) |
| `handoff_schema` | payload has `required_keys`; values match `expected_handoffs.<step>` (pass if step skipped) |
| `skill_chain` / `workflow_chain` | runner only — no pass/fail |
| `llm_rubric` | judge `score` ≥ metric `threshold` (batched readonly Task; see [llm-rubric-judge.md](references/llm-rubric-judge.md)) |

A case **passes** only when every scoring metric passes.

### `llm_rubric`

1. After workflow + deterministic scoring, build a batch JSON payload per metric.
2. Include each case: `id`, `input` (if `include_input` not false), `actual_output`,
   optional `reference` from dataset `notes`.
3. Spawn **one** readonly Task judge per metric (chunk if needed).
4. Parse `results[]`; set `passed = score >= threshold` on each `cases[].metrics[]`.
5. Record top-level `judge_runs[]` with `task_run_id`, metric name, case ids.

Set `route_passed` / `handoff_passed` on workflow step records when scoring
`route_match` / `handoff_schema`.

## Run JSON

**Single skill:** `skill`, `target_skill` → one `SKILL.md`. See [run-schema.md](references/run-schema.md).

**Workflow / agent bundle:** `bundle`, `workflow`, `workflow_id`; `cases[].workflow[]`,
optional `cases[].routing[]`. See [run-schema-workflow.md](references/run-schema-workflow.md).

## Report template

```markdown
# Skill eval: <bundle>

**Bundle:** `evals/<bundle>/`
**Workflow:** `workflow.json` (if present)
**Results:** `evals/<bundle>/results/<run-id>.json`

| Metric | Pass | Fail |
|--------|------|------|
| <name> | n    | n    |

**Cases:** <passed>/<total> passed

**Agent steps:** <N> Task sub-agent invocations (workflow agents)

**Judge:** <M> batched Task judge invocation(s) (`llm_rubric`)

## Step failures

| Input | Step | Expected | Actual |
|-------|------|----------|--------|

## Routing failures

| Input | Step | Expected agent | Actual agent |
|-------|------|----------------|--------------|

## Final failures

| Input | Expected | Actual | Failed metrics |
|-------|----------|--------|----------------|
```

## Rules

- Do not invent goldens; derive from skill/agent contracts or dataset.
- Run target **skills** per `SKILL.md` in this session.
- Run target **agents** via **Task** sub-agents per [agent-workflow.md](references/agent-workflow.md) — **default and required** for scored agent-bundle runs.
- Do **not** simulate agent steps in the orchestrator session unless the user sets
  `agent_invoke: "orchestrator"` on `workflow.json` (debug only; report as non-standard).
- Every agent step in run JSON must have `task_invoked: true` and a `task_run_id` for scored runs.
- No Python reimplementation of skills or agents.
- Always write run JSON before the chat report.
- `skill_chain` (or `workflow_chain`) must appear in metrics when using `workflow.json`.

## Examples

> Run skill-eval for greeting-formatter

Single skill, `exact` on final output.

> Run skill-eval for greeting-pipeline

Skill chain: `name-normalizer` → `greeting-formatter`; `step_exact` + `exact`.

> Run skill-eval for support-triage

Agent workflow: orchestrator → billing; `route_match` + `handoff_schema` + `exact`.

> Run skill-eval for support-triage-general

Agent workflow: orchestrator → general sub-agent (linear).

> Run skill-eval for support-triage-branched

Agent workflow: triage → billing **or** general via `when`; one bundle, six cases.
