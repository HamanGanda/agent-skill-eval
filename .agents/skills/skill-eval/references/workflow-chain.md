# Workflow & skill chain (spec)

**Status:** Phase 1–4 implemented (`llm_rubric`, conditional branches). Phase 5
parallel steps — spec only: [parallel-steps.md](parallel-steps.md).

Extends single-skill evals to **ordered steps** (skills or sub-agents) with
per-step outputs, routing checks, and handoff validation.

## Concepts

| Term | Meaning |
|------|---------|
| **Workflow** | Ordered steps from one dataset `input` to a final `actual_output` |
| **Step** | One skill or one sub-agent invocation |
| **Handoff** | Output of step N becomes input (or context) for step N+1 |
| **Routing** | Which sub-agent/tool was chosen (orchestrator decision); record each agent step with `task_invoked: true` |
| **Case** | One row in `dataset.json` — still the user-facing input |

Single-skill eval (today): 1 step, score final output.

Skill chain: N skills, fixed order, score final (+ optional per-step goldens).

Agent workflow: orchestrator + sub-agents; score routing, handoffs, and final.

## Eval bundle layout

### Single skill (implemented)

```text
evals/greeting-formatter/
  dataset.json
  metrics.json
  results/
```

`target_skill` in run JSON → one `SKILL.md`.

### Skill chain (implemented)

```text
evals/greeting-pipeline/
  dataset.json      # input + expected final (+ optional per-step expected)
  workflow.json     # ordered skill steps
  metrics.json      # step + final metrics
  results/
```

### Agent workflow (Phase 3 — implemented)

```text
evals/support-triage/
  dataset.json
  workflow.json     # orchestrator + sub-agents, routes
  metrics.json
  results/
```

`<bundle-name>` is the folder under `evals/`. It may differ from any single
skill name (e.g. `greeting-pipeline` vs `greeting-formatter`).

## workflow.json

Defines **how to run** the case. Scoring stays in `metrics.json`.

```json
{
  "id": "greeting-pipeline",
  "description": "Normalize raw name, then format greeting",
  "steps": [
    {
      "id": "normalize",
      "type": "skill",
      "skill": "name-normalizer",
      "input_from": "case.input"
    },
    {
      "id": "greet",
      "type": "skill",
      "skill": "greeting-formatter",
      "input_from": "step.normalize.output"
    }
  ],
  "final_output_from": "step.greet.output"
}
```

### Step fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | yes | Stable step id (referenced by `input_from`, goldens) |
| `type` | yes | `skill` or `agent` |
| `skill` | if type=skill | Folder name under `.agents/skills/` |
| `agent` | if type=agent | Sub-agent id (project-defined; see agents registry below) |
| `input_from` | yes | Where this step's input comes from (see Input binding) |
| `optional` | no | If true, skip when prior step yields empty (default false) |
| `when` | no | Conditional run — see [conditional-branches.md](conditional-branches.md) |

### Input binding (`input_from`)

| Value | Meaning |
|-------|---------|
| `case.input` | Raw input from dataset |
| `case.<field>` | Another dataset field (e.g. `case.context`) |
| `step.<id>.output` | Text output from a previous step |
| `step.<id>.payload` | Structured handoff object (agents) |

### Agent steps (Phase 3)

```json
{
  "id": "triage",
  "type": "agent",
  "agent": "support-orchestrator",
  "input_from": "case.input",
  "route": {
    "expected": "billing-subagent",
    "allowed": ["billing-subagent", "general-subagent"]
  }
}
```

```json
{
  "id": "billing",
  "type": "agent",
  "agent": "billing-subagent",
  "input_from": "step.triage.payload",
  "handoff": {
    "required_keys": ["issue_type", "customer_id"]
  }
}
```

**Agents registry:** `.agents/agents/<agent-id>.md` — skill-eval resolves `agent`
id to that file. **Default invocation:** Task sub-agent per agent step (required for
scored runs). Optional `workflow.json` field `"agent_invoke": "task"` (default) or
`"orchestrator"` (debug only). See [agent-workflow.md](agent-workflow.md).

## dataset.json (workflow cases)

Minimum (unchanged):

```json
{
  "input": "  bob!!!  ",
  "expected_output": "Hello, Bob!"
}
```

**Workflow bundles:** list **every step id** in `expected_steps` for readability.
`expected_output` must equal the final step’s golden (same value as
`expected_steps.<final_step_id>`).

Field order: `input` → `expected_steps` → `expected_output` (reads as in → steps → out).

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

Optional routing goldens (agents):

```json
{
  "input": "I was double-charged",
  "expected_output": "...",
  "expected_routes": {
    "triage": "billing-subagent"
  },
  "expected_handoffs": {
    "billing": {
      "issue_type": "duplicate_charge",
      "customer_id": "present"
    }
  }
}
```

`expected_handoffs` values: exact string, `"present"` (non-empty), or regex
string — scored by `handoff_schema` metric.

## metrics.json (workflow scoring)

Workflow bundles combine a **runner** metric + **assertion** metrics.

### skill_chain (runner)

Runs `workflow.json` steps in order. Does not pass/fail alone — produces
`cases[].workflow[]` in run JSON. Often paired with `exact` on final output.

```json
{
  "name": "run_pipeline",
  "type": "skill_chain",
  "workflow": "workflow.json"
}
```

Shorthand when workflow is embedded:

```json
{
  "name": "run_pipeline",
  "type": "skill_chain",
  "steps": [
    { "id": "normalize", "skill": "name-normalizer", "input_from": "case.input" },
    { "id": "greet", "skill": "greeting-formatter", "input_from": "step.normalize.output" }
  ],
  "final_output_from": "step.greet.output"
}
```

### workflow_chain (runner, agents)

Same as `skill_chain` but steps may be `type: "agent"` and include
`route` / `handoff` blocks. References full `workflow.json`.

### step_exact

Pass when `step.<id>.output` equals `expected_steps.<id>`.

```json
{
  "name": "normalize_output",
  "type": "step_exact",
  "step": "normalize"
}
```

### route_match

Pass when actual routed sub-agent matches `expected_routes.<step>` or
`route.expected` on the step.

```json
{
  "name": "triage_routing",
  "type": "route_match",
  "step": "triage"
}
```

### handoff_schema

Pass when `step.<id>.payload` contains required keys and values per
`expected_handoffs.<id>` or metric-level `required_keys`.

```json
{
  "name": "billing_handoff",
  "type": "handoff_schema",
  "step": "billing",
  "required_keys": ["issue_type", "customer_id"]
}
```

### exact (final)

Unchanged — compares `actual_output` (from `final_output_from`) to
`expected_output`.

## Execution flow (eval agent)

For each case in `dataset.json`:

```text
1. Load workflow.json (or inline steps from skill_chain metric)
2. Initialize context: { case, steps: {} }
3. For each step in order:
     a. Resolve input_from → step input text or payload
     b. If type=skill: read .agents/skills/<skill>/SKILL.md, run on input → output
     c. If type=agent: invoke via **Task** sub-agent (required by default; see
        [agent-workflow.md](agent-workflow.md)); record `task_invoked`, `task_run_id`,
        routed agent id, handoff in/out, output text and/or payload
     d. Store in context.steps[step.id]
4. Set case.actual_output from final_output_from
5. Run all metrics in metrics.json (step + final)
6. case.passed = all metrics passed
7. Write results JSON
```

**Rules**

- Skip when `when` condition is false (record `skipped: true`) or when
  `optional: true` and prior output is empty.
- Do **not** run skipped branch agent steps after triage (Phase 4).
- Record **actual** routing and payloads even on failure (for debugging).
- Do not substitute Python; execute skills/agents per SKILL.md / agent defs.

## Run results (workflow extension)

Extends [run-schema.md](run-schema.md). Top-level changes:

| Field | Single-skill | Workflow |
|-------|--------------|----------|
| `skill` | skill name | **bundle** name (e.g. `greeting-pipeline`) |
| `target_skill` | one SKILL.md | **workflow.json** path |
| `workflow_id` | — | from workflow.json `id` |

Per case, add optional:

```json
{
  "input": "  bob!!!  ",
  "expected_output": "Hello, Bob!",
  "actual_output": "Hello, Bob!",
  "workflow": [
    {
      "id": "normalize",
      "type": "skill",
      "skill": "name-normalizer",
      "input": "  bob!!!  ",
      "actual_output": "bob",
      "expected_output": "bob",
      "passed": true
    },
    {
      "id": "greet",
      "type": "skill",
      "skill": "greeting-formatter",
      "input": "bob",
      "actual_output": "Hello, Bob!",
      "expected_output": "Hello, Bob!",
      "passed": true
    }
  ],
  "routing": [],
  "metrics": [...],
  "passed": true
}
```

Agent step with routing:

```json
{
  "id": "triage",
  "type": "agent",
  "agent": "support-orchestrator",
  "input": "I was double-charged",
  "routed_to": "billing-subagent",
  "expected_route": "billing-subagent",
  "route_passed": true,
  "payload_out": { "issue_type": "duplicate_charge", "customer_id": "c-123" },
  "handoff_passed": true
}
```

## Report template (workflow)

```markdown
# Skill eval: <bundle-name> (workflow)

**Workflow:** `evals/<bundle-name>/workflow.json`
**Results:** `evals/<bundle-name>/results/<run-id>.json`

**Cases:** <passed>/<total> passed

## Step failures

| Case input | Step | Expected | Actual |
|------------|------|----------|--------|
| ...        | normalize | bob | bob!!! |

## Routing failures

| Case input | Step | Expected agent | Actual agent |
|------------|------|----------------|--------------|

## Final failures

(same as single-skill table)
```

## Example: greeting-pipeline (skills only)

**workflow.json** — see above (normalize → greet).

**dataset.json** (one case):

```json
{
  "input": "  bob!!!  ",
  "expected_steps": { "normalize": "bob", "greet": "Hello, Bob!" },
  "expected_output": "Hello, Bob!"
}
```

**metrics.json:**

```json
{
  "metrics": [
    { "name": "run", "type": "skill_chain", "workflow": "workflow.json" },
    { "name": "normalize_ok", "type": "step_exact", "step": "normalize" },
    { "name": "final", "type": "exact" }
  ]
}
```

## Example: support triage (agents)

1. **triage** (orchestrator) — reads user message; must route to `billing-subagent`.
2. **billing** — receives payload with `issue_type`, `customer_id`; produces reply.

Metrics: `route_match` on triage, `handoff_schema` on billing, `llm_rubric` on
final reply tone (optional), `exact` or `contains` on required disclaimer text.

## Implementation phases

| Phase | Scope |
|-------|--------|
| **0** (done) | Single skill, `exact`, run JSON |
| **1** | `skill_chain` + `workflow.json` + `step_exact` + `cases[].workflow[]` — **done** |
| **2** | Example bundle `evals/greeting-pipeline/` — **done** |
| **3** | Agent steps, `route_match`, `handoff_schema`, `cases[].routing[]` — **done** |
| **4** | `llm_rubric` — **done**; conditional branches (`when`, `last_executed`) — **done** |
| **5** | Parallel workflow steps (concurrent Task per group, join step) — **pending** — [parallel-steps.md](parallel-steps.md) |

Example bundles: `evals/support-triage/`, `evals/support-triage-general/`,
`evals/support-triage-branched/`.

## Phase 3 decisions

Documented in [agent-workflow.md](agent-workflow.md): registry path, JSON payloads,
Task invocation. Phase 4 branching: [conditional-branches.md](conditional-branches.md).
