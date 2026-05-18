# Metric types

Add entries to `metrics.json` → `"metrics"` array.

## exact

| Field | Required | Default |
|-------|----------|---------|
| `name` | yes | — |
| `type` | yes | `"exact"` |
| `threshold` | no | `1.0` |

**Needs:** `expected_output` on each case.

**Pass:** `actual_output == expected_output`

## contains

| Field | Required | Default |
|-------|----------|---------|
| `name` | yes | — |
| `type` | yes | `"contains"` |
| `threshold` | no | `1.0` |

**Needs:** `expected_output` on each case.

**Pass:** `expected_output in actual_output`

## regex

| Field | Required | Default |
|-------|----------|---------|
| `name` | yes | — |
| `type` | yes | `"regex"` |
| `pattern` | yes | — |
| `threshold` | no | `1.0` |

**Needs:** `pattern` on the metric (not per case).

**Pass:** full string match of `actual_output` against `pattern`.

## skill_chain (Phase 1)

**Runner metric** — executes steps in order; see [workflow-chain.md](workflow-chain.md).

Does not pass/fail alone. Populates `cases[].workflow[]` and sets
`actual_output` from `final_output_from`.

Requires `workflow.json` in the bundle (path via `"workflow": "workflow.json"`)
or inline `steps` on the metric.

## step_exact (Phase 1)

| Field | Required |
|-------|----------|
| `name` | yes |
| `type` | `"step_exact"` |
| `step` | yes — step id |

**Needs:** `expected_steps.<step>` on the case (or derive from workflow).

**Pass:** `step.<id>.output == expected_steps.<id>`

## route_match (Phase 3)

| Field | Required |
|-------|----------|
| `name` | yes |
| `type` | `"route_match"` |
| `step` | yes — orchestrator step id |

**Needs:** `routed_to` on the workflow step record (from a **Task** sub-agent run by
default). Golden from `expected_routes.<step>` on the case, else `workflow.json`
`steps[].route.expected`.

**Pass:** `routed_to` equals the golden after applying `steps[].route.aliases`
(e.g. `"billing"` → `"billing-subagent"`), **or** (no case golden) normalized
`routed_to` is in `steps[].route.allowed`.

See [agent-workflow.md](agent-workflow.md).

## handoff_schema (Phase 3)

| Field | Required | Default |
|-------|----------|---------|
| `name` | yes | — |
| `type` | yes | `"handoff_schema"` |
| `step` | yes | — worker or orchestrator step id |
| `required_keys` | yes | — array of key names |
| `payload_field` | no | `payload_in` (workers); use `payload_out` on orchestrator steps |

**Needs:** payload object on the step (`payload_in` or `payload_out`).

**Pass:** every `required_keys` entry exists; when `expected_handoffs.<step>` is set,
each key matches the golden or `"present"` (non-empty string).

See [agent-workflow.md](agent-workflow.md).

## workflow_chain (Phase 3)

Alias for `skill_chain` — runs `workflow.json` steps including `type: "agent"`.
Same fields and behavior as `skill_chain`.

## llm_rubric (Phase 4)

| Field | Required | Default |
|-------|----------|---------|
| `name` | yes | — |
| `type` | yes | `"llm_rubric"` |
| `criteria` | yes | — prose rubric (same for all cases in the batch) |
| `threshold` | no | `0.8` |
| `step` | no | — workflow step id; if set, score that step's `actual_output` |
| `include_input` | no | `true` — include dataset `input` in judge payload |

**Pass:** judge `score` ≥ `threshold` for the case's `actual_output`.

**Needs:** `actual_output` from running the target skill(s) first. No golden
`expected_output` required unless you also use `exact` / `contains`.

Use for non-deterministic outputs. Prefer `exact` / `step_exact` when possible.

**Judge:** readonly **Task** sub-agent only — no HTTP judge API. Batch **all
cases** into **one judge call per metric** (chunk if too large). Include dataset
`notes` as optional `reference` in the batch. Full contract:
[llm-rubric-judge.md](llm-rubric-judge.md).

## json_schema (spec)

**Pass:** `actual_output` parses as JSON and matches `schema` on the metric.

## Skipped steps (conditional branches)

When a workflow step has `skipped: true` in `cases[].workflow[]`:

| Metric | Behavior |
|--------|----------|
| `step_exact` | **Pass** (unless metric sets `fail_if_skipped: true`) |
| `handoff_schema` | **Pass** |
| `llm_rubric` with `step` | **Pass** if that step was skipped |
| `route_match` | Unaffected (targets orchestrator step) |

See [conditional-branches.md](conditional-branches.md).

## Future types (Phase 5)

Parallel workflow steps — [parallel-steps.md](parallel-steps.md). README roadmap
includes an implementer checklist.

Keep scoring deterministic unless the user explicitly wants LLM judging.
