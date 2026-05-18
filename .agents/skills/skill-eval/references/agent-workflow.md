# Agent workflows (Phase 3)

**Status:** Implemented. Extends skill chains with `type: "agent"` steps,
`route_match`, and `handoff_schema` metrics.

See also [workflow-chain.md](workflow-chain.md), [metric-types.md](metric-types.md).

## Decisions (Phase 3 open questions)

| Question | Decision |
|----------|----------|
| Agent registry | `.agents/agents/<agent-id>.md` — one file per agent id |
| Payload format | JSON object on orchestrator steps as `payload_out`; downstream `input_from: step.<id>.payload` passes stringified JSON or the object |
| Invocation | **Task tool** — one sub-agent per `type: "agent"` step (**required by default**) |
| Branching | **Conditional** — `when.route_from` skips branch steps; see [conditional-branches.md](conditional-branches.md). Linear single-route bundles still supported. |

Parallel agent steps are Phase 5 — see [parallel-steps.md](parallel-steps.md).

## Invoke agent step (required — default)

For every `type: "agent"` step in a scored eval run, the orchestrator **must** call
the **Task** tool. Do **not** apply the agent definition in the orchestrator chat
(role-play). That path is invalid for scored runs.

### Task parameters

| Parameter | Value |
|-----------|--------|
| `subagent_type` | `generalPurpose` |
| `readonly` | `false` |
| `description` | Short label, e.g. `support-triage triage case 2` |
| `prompt` | [Task prompt template](#task-prompt-template-agent-step) below |

### After Task returns

1. Parse the sub-agent’s reply into step fields (JSON for orchestrators, plain text for workers).
2. Set `task_invoked: true` and `task_run_id` on the workflow step record (use the Task run id when available).
3. If Task fails or output is unparseable, record the step as failed and continue scoring.

### Debug override (non-default)

`workflow.json` may set `"agent_invoke": "orchestrator"` to allow role-play in the
orchestrator session **only when the user explicitly requests a debug run**. For those runs:

- Set `task_invoked: false` on agent steps.
- State in the chat report: **non-standard run (orchestrator simulation)**.
- Do not treat as a valid regression baseline for agent routing.

Omit `agent_invoke` or set `"agent_invoke": "task"` for normal evals (default).

## Agent registry

```text
.agents/agents/
  support-orchestrator.md
  billing-subagent.md
  general-subagent.md
```

Resolve `workflow.json` `"agent": "<id>"` → `.agents/agents/<id>.md`.

Each agent file defines: purpose, input, routing rules (orchestrators), output /
payload contract, and examples. The eval agent does **not** invent behavior beyond
these files.

## Orchestrator step output

Orchestrator agents (`support-orchestrator`) must return **only** JSON:

```json
{
  "routed_to": "billing-subagent",
  "payload": {
    "issue_type": "duplicate_charge",
    "customer_id": "c-123"
  }
}
```

Record in `cases[].workflow[]`:

| Field | Description |
|-------|-------------|
| `routed_to` | From JSON `routed_to` |
| `payload_out` | From JSON `payload` |
| `actual_output` | Same JSON string (or human summary if agent adds one; prefer full JSON) |
| `expected_route` | From `expected_routes.<step>` or `step.route.expected` |

Allowed ids must match `route.allowed` on the workflow step when present.

## Worker agent step output

Worker agents (`billing-subagent`, `general-subagent`) receive payload JSON as input.

Record:

| Field | Description |
|-------|-------------|
| `input` | Resolved payload (string or object) |
| `actual_output` | Final reply text |
| `payload_in` | Parsed payload received (for handoff_schema on this step) |

## Task prompt template (agent step)

Use this as the Task `prompt` body (paste the full agent file from `.agents/agents/<agent-id>.md`):

```markdown
You are executing one eval workflow step. Follow ONLY the agent definition below.
Return ONLY the output required by that definition (JSON for orchestrators, plain text for workers).
Do not use tools unless the agent definition requires them.

Agent definition path: .agents/agents/<agent-id>.md

<paste full agent file contents>

---

Step input:
<resolved input>
```

## Scoring

### route_match

**Pass when:**

1. Normalize `routed_to` using `step.route.aliases` (e.g. `"billing"` →
   `"billing-subagent"`) before comparing.
2. Normalized `routed_to` equals `expected_routes.<step>` on the case, **or**
   `step.route.expected`, **or**
3. No exact golden but normalized `routed_to` is in `step.route.allowed`.

Record both `routed_to` (raw) and normalized value in run JSON when they differ.

**Fail** otherwise. Set `route_passed` on the workflow step record.

### handoff_schema

**Pass when:**

1. `payload_in` or `payload_out` (metric `payload_field`, default `payload_in` for
   workers, `payload_out` for orchestrators) is an object with every `required_keys`, and
2. For each key in `expected_handoffs.<step>`, value matches, or `"present"` means
   non-empty string.

Set `handoff_passed` on the workflow step record.

## cases[].routing[]

After the workflow, append one summary row per agent step that recorded routing:

```json
{
  "step": "triage",
  "expected": "billing-subagent",
  "actual": "billing-subagent",
  "passed": true
}
```

## Runner metric

Use existing `skill_chain` with `workflow.json` — it runs both `skill` and `agent`
steps. Optional alias `workflow_chain` in metrics (same behavior).

## Example bundles

| Bundle | Workflow | Cases |
|--------|----------|-------|
| `evals/support-triage/` | triage → billing (linear) | Billing (4) |
| `evals/support-triage-general/` | triage → general (linear) | General (2) |
| `evals/support-triage-branched/` | triage → billing **or** general (`when`) | Both (6) |

Run:

```text
Run skill-eval for support-triage
Run skill-eval for support-triage-general
Run skill-eval for support-triage-branched
```
