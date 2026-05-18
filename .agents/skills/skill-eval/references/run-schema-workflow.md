# Run schema — workflow extensions

Extends [run-schema.md](run-schema.md) when the bundle uses
[workflow-chain.md](workflow-chain.md).

## Top-level additions

| Field | Required | Description |
|-------|----------|-------------|
| `workflow_id` | yes | `id` from `workflow.json` |
| `workflow` | yes | Path to `workflow.json` |
| `bundle` | yes | Eval folder name (e.g. `greeting-pipeline`) |

Use `bundle` instead of overloading `skill` when the eval is not a single skill.

For backward compatibility, single-skill runs may keep `skill` + `target_skill`
only; workflow runs include `bundle`, `workflow`, `workflow_id`.

## cases[] additions

| Field | When | Description |
|-------|------|-------------|
| `workflow` | skill/agent chain | Array of step records (below) |
| `routing` | agent workflows | Summary routing decisions (optional) |
| `actual_output` | always | From `final_output_from` in workflow |

`expected_output` remains the final golden.

## cases[].workflow[]

| Field | Required | Description |
|-------|----------|-------------|
| `id` | yes | Step id |
| `type` | yes | `skill` or `agent` |
| `input` | yes | Resolved input for this step |
| `actual_output` | yes | Step output text |
| `passed` | yes | All step-level metrics for this step passed |
| `skill` | if type=skill | Skill name |
| `agent` | if type=agent | Agent id |
| `expected_output` | no | From `expected_steps.<id>` |
| `payload_out` | no | Structured handoff out (orchestrator / agent) |
| `payload_in` | no | Structured handoff in (worker agent steps) |
| `routed_to` | no | Actual sub-agent chosen |
| `expected_route` | no | From dataset or step.route |
| `route_passed` | no | Routing metric result |
| `handoff_passed` | no | handoff_schema metric result |
| `task_invoked` | yes (agent steps) | `true` when this step was run via the Task tool (sub-agent) |
| `task_run_id` | yes (agent steps) | Sub-agent run id from Task (for traceability in eval UI) |
| `skipped` | no | `true` when step was not run (conditional `when` or `optional`) |
| `skip_reason` | no | Human-readable skip explanation |

## cases[].metrics[]

Unchanged. May include results for `step_exact`, `route_match`,
`handoff_schema`, `exact`, `llm_rubric`, etc.

## Example

See workflow-chain spec → "Run results (workflow extension)".
