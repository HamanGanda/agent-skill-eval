# Parallel workflow steps (Phase 5)

**Status:** Not implemented. Spec only — for the next agent implementing this phase.

See also [workflow-chain.md](workflow-chain.md), [conditional-branches.md](conditional-branches.md),
[agent-workflow.md](agent-workflow.md).

## Problem

Phase 4 **conditional branches** choose **one** path: steps still run **sequentially**,
and inactive branches are **skipped** (`when`).

**Parallel steps** run **multiple** steps **concurrently** within the same case (same
wall-clock window), then a later step may **merge** their outputs. This is orthogonal
to branching:

| Feature | Runs | Timing |
|---------|------|--------|
| Conditional branch (`when`) | One of N paths | Sequential |
| Parallel group | All members of the group | Concurrent (Task invocations in parallel) |

Do not confuse parallel groups with `when`: a parallel group executes every member;
branching skips non-matching steps.

## Proposed `workflow.json` shape

Introduce a **parallel group** as a pseudo-step or wrapper in `steps[]`:

```json
{
  "id": "workers",
  "parallel": true,
  "steps": [
    {
      "id": "billing",
      "type": "agent",
      "agent": "billing-subagent",
      "input_from": "step.triage.payload"
    },
    {
      "id": "compliance",
      "type": "agent",
      "agent": "compliance-subagent",
      "input_from": "step.triage.payload"
    }
  ],
  "join": {
    "id": "merge",
    "type": "skill",
    "skill": "reply-merger",
    "input_from": "parallel.workers.outputs"
  }
}
```

Alternative (flatter): mark siblings with `"parallel_group": "workers"` and document
that all steps sharing a group id run together before the next non-group step.

**Recommendation for implementer:** pick one syntax, document in this file, add one
example bundle under `evals/`.

### Input binding (new)

| Value | Meaning |
|-------|---------|
| `parallel.<group_id>.outputs` | Map of step id → output for each member that ran |
| `parallel.<group_id>.<step_id>.output` | One member’s output |

### `final_output_from`

Extend resolution:

- `last_executed` — unchanged (last non-skipped sequential step)
- `step.<id>.output` — unchanged
- `parallel.<group_id>.joined` — output of explicit `join` step if present

## Execution (eval agent)

1. When entering a parallel group, resolve inputs for **each** member.
2. Invoke **all** members via Task (or skill) **in parallel** (multiple Task tool calls
   in one turn, same as batching triage across cases).
3. Wait for all to complete; record each in `cases[].workflow[]` with
   `parallel_group: "<id>"` and `parallel_index` (order in group).
4. If any member fails, record failure; define whether join still runs (recommend:
   skip join unless `join.optional_on_partial: true`).
5. Run join step (if defined) sequentially after the group completes.

**Task count:** for a group of size K, K Task invocations per case (not 1).

## Run JSON additions

Per workflow step record:

| Field | Description |
|-------|-------------|
| `parallel_group` | Group id, if part of a parallel group |
| `parallel_index` | 0-based order within group |
| `parallel_wait_ms` | Optional timing for debugging |

Top-level case optional:

```json
"parallel_groups": [
  {
    "id": "workers",
    "step_ids": ["billing", "compliance"],
    "all_passed": true
  }
]
```

## Metrics

| Metric | Proposed behavior |
|--------|-------------------|
| `step_exact` | Per parallel member, same as today |
| `handoff_schema` | Per member |
| `parallel_all` (new?) | Pass when every member in group passed |
| `join_exact` (new?) | Join step output vs golden |

Skipped-branch rules from Phase 4 do **not** apply inside a parallel group (no member
is skipped unless `optional` on that member).

## Example bundle to add (Phase 5)

Suggested name: `evals/support-triage-parallel/` (or extend branched bundle — prefer
**new** bundle to avoid breaking `support-triage-branched` goldens).

Scenario sketch:

1. **triage** (sequential)
2. **parallel group:** `billing-subagent` + stub `audit-subagent` (new agent file)
3. **merge** skill combines both replies

Dataset: 2–3 cases with `expected_steps` per parallel member + final merged output.

## Implementation checklist

Use this when picking up Phase 5:

- [ ] Finalize syntax: nested `parallel` block vs `parallel_group` on flat steps
- [ ] Update [workflow-chain.md](workflow-chain.md) phase table (Phase 5 done)
- [ ] Update [SKILL.md](../SKILL.md) workflow execution section
- [ ] Update [run-schema-workflow.md](run-schema-workflow.md)
- [ ] Update [metric-types.md](metric-types.md) (`parallel_all` / join metrics)
- [ ] Add `.agents/agents/` entries for any new sub-agents
- [ ] Add `evals/<bundle>/` with dataset, workflow, metrics, sample `results/`
- [ ] Run full eval via Task; confirm parallel Task count in report
- [ ] Update [README.md](../../../../README.md) roadmap (Phase 5 implemented)

## Out of scope (Phase 5)

- Dynamic fan-out (N agents based on runtime list length)
- Cross-case parallelism (already done by eval agent batching cases)
- Replacing conditional branches — both features should compose (branch then parallel
  within a branch)

## References

- Phase 4 branching: [conditional-branches.md](conditional-branches.md)
- Task invocation: [agent-workflow.md](agent-workflow.md)
- Example sequential agent eval: `evals/support-triage-branched/`
