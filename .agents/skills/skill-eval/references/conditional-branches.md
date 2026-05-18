# Conditional branches (Phase 4)

**Status:** Implemented. Run only the workflow steps whose `when` condition matches;
skip others and record `skipped: true` in run JSON.

See also [workflow-chain.md](workflow-chain.md), [agent-workflow.md](agent-workflow.md).

## Problem

Phase 3 workflows are **linear**: every step runs in order. Agent bundles that route
to different sub-agents (billing vs general) required **duplicate eval folders**
(`support-triage` and `support-triage-general`).

Conditional branches let one `workflow.json` express multiple paths after a routing
step.

## Step field: `when`

Optional on any step. If omitted, the step always runs (same as Phase 1–3).

```json
{
  "id": "billing",
  "type": "agent",
  "agent": "billing-subagent",
  "input_from": "step.triage.payload",
  "when": {
    "route_from": "triage",
    "equals": "billing-subagent"
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `route_from` | yes | Step id of a prior **agent** step that recorded `routed_to` |
| `equals` | one of | Normalized route must equal this agent id |
| `in` | one of | Normalized route must be in this list |

Apply `route.aliases` from the `route_from` step before comparing (e.g. `"billing"`
→ `"billing-subagent"`).

**Skip when:** condition is false. Do **not** invoke Task for skipped agent steps.

**Still run when:** `optional: true` and prior output empty — existing rule; `when`
is evaluated first; if `when` fails, skip regardless of `optional`.

## Orchestrator `route` without `expected`

For branched workflows, triage often has **no** fixed golden on the workflow step:

```json
"route": {
  "allowed": ["billing-subagent", "general-subagent"],
  "aliases": { "billing": "billing-subagent" }
}
```

Per-case goldens live in `expected_routes.triage` on the dataset. `route_match`
passes when normalized `routed_to` equals `expected_routes.<step>` **or** (no case
golden) is in `route.allowed`.

## `final_output_from` (branched)

When multiple tail steps are mutually exclusive, use:

```json
"final_output_from": "last_executed"
```

**Resolution:** `actual_output` = `actual_output` of the last step in
`workflow.json` order that ran (not skipped).

Alternatively, list candidates (first executed wins):

```json
"final_output_from": ["step.billing.output", "step.general.output"]
```

## Execution (eval agent)

For each step in order:

1. If `when` is set, resolve `route_from` step’s `routed_to` (normalized).
2. If condition false → append workflow record with `skipped: true`,
   `skip_reason` (e.g. `when.route_from triage != billing-subagent`), **do not**
   run skill/agent; continue.
3. If condition true or no `when` → run step as today.
4. Set case `actual_output` from `final_output_from` (`last_executed` or list).

Do **not** run a skipped branch’s sub-agent after a routing failure on triage —
that was the old linear behavior this phase removes.

## Run JSON — skipped steps

```json
{
  "id": "general",
  "type": "agent",
  "agent": "general-subagent",
  "skipped": true,
  "skip_reason": "when.route_from triage equals billing-subagent (expected general-subagent)",
  "passed": true
}
```

Skipped steps **pass** step-level scoring by default (`passed: true` on the step
record). Metrics that target a skipped step also **pass** unless
`fail_if_skipped: true` on the metric (rare; for negative tests).

## Dataset (branched bundle)

One `dataset.json` mixes billing and general cases. Each case specifies:

- `expected_routes.triage` — which branch should run
- `expected_handoffs.<worker_step>` — only for the worker that executes
- `expected_output` — final golden for that branch

Do **not** require `expected_handoffs` for skipped worker steps.

## Metrics

| Metric | Skipped step behavior |
|--------|------------------------|
| `route_match` | Unaffected (orchestrator step) |
| `handoff_schema` | **Pass** if step skipped |
| `step_exact` | **Pass** if step skipped |
| `exact` / `contains` | Uses `final_output_from` from executed branch |
| `llm_rubric` | Score only if `step` ran; pass if skipped |

## Example bundle

`evals/support-triage-branched/` — replaces separate billing-only and general-only
bundles for regression of routing + both workers in one run.

```text
Run skill-eval for support-triage-branched
```

Legacy linear bundles (`support-triage`, `support-triage-general`) remain valid for
narrower, single-route CI checks.

## Parallel steps (Phase 5)

Not in scope for Phase 4. Steps still run **sequentially**; only branch **skip** is
conditional. Concurrent multi-step groups are Phase 5 — see
[parallel-steps.md](parallel-steps.md) and README roadmap.
