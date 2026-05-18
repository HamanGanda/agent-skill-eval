# LLM rubric judge (Phase 4)

**Status:** Implemented. Batched readonly **Task** judge for `llm_rubric` metrics.

## Goals

- Score non-deterministic outputs (tone, quality, completeness) where `exact` /
  `step_exact` are insufficient.
- Use a **readonly judge** via the **Task** tool (same mechanism as Phase 3 agent
  steps; batched, not per-case) — **no HTTP judge API**
  required.
- **Batch all cases** into one judge invocation per `llm_rubric` metric per eval
  run (not one sub-agent per case).
- Keep the **eval agent** as orchestrator: run skills, run deterministic metrics,
  call judge, merge results, write run JSON.

Prefer `exact` / `step_exact` / `regex` / `contains` when behavior is
deterministic. See [metric-types.md](metric-types.md).

## Orchestration

```text
1. Resolve bundle; load dataset, metrics, workflow (if any).
2. For each case: run target skill(s) → actual_output (+ workflow[] if chain).
3. Score deterministic metrics per case (exact, step_exact, …).
4. For each llm_rubric metric in metrics.json (usually one):
     a. Build judge batch from all cases (see Batch payload).
     b. If batch exceeds chunk budget → split into chunks; one judge call per chunk.
     c. Spawn readonly judge sub-agent with batch payload.
     d. Parse judge JSON; merge score + passed + reason per case into cases[].metrics[].
5. Set each case passed = all metrics passed.
6. Write results/<run-id>.json + latest.json; report in chat.
```

**Do not** interleave judge calls between cases. **Do not** let the same session
that produced `actual_output` score itself — use a separate judge sub-agent.

### Judge sub-agent settings

| Setting | Value |
|---------|--------|
| `readonly` | `true` |
| Role | Judge only — no skill re-runs, no repo edits |
| Inputs | Batch JSON only (criteria, threshold, cases) — not full eval transcript |
| Output | Single JSON object (see Judge response) |

Optional: `subagent_type: "generalPurpose"` or a future dedicated judge type if
the project adds one.

## Metric definition (`metrics.json`)

```json
{
  "name": "tone_ok",
  "type": "llm_rubric",
  "criteria": "Reply is polite, acknowledges the issue, and does not blame the customer.",
  "threshold": 0.8
}
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `name` | yes | — | Metric id in run results |
| `type` | yes | `"llm_rubric"` | — |
| `criteria` | yes | — | Prose rubric applied to every case in the batch |
| `threshold` | no | `0.8` | Pass when `score >= threshold` |
| `step` | no | — | If set, judge `workflow[].actual_output` for this step id instead of final `actual_output` |
| `include_input` | no | `true` | Include dataset `input` in each batch row |

Multiple `llm_rubric` metrics → **one batched judge call per metric** (not one
mega-call for all rubrics).

## Batch payload (orchestrator → judge)

Send as the body of the judge sub-agent prompt. Use stable case ids (dataset
`id` if present, else `0` … `n-1` index as string).

```json
{
  "metric": "tone_ok",
  "criteria": "Reply is polite, acknowledges the issue, and does not blame the customer.",
  "threshold": 0.8,
  "instructions": [
    "Score each case independently; do not compare cases to each other.",
    "Return only valid JSON matching the response schema below.",
    "score is a number from 0.0 to 1.0."
  ],
  "cases": [
    {
      "id": "0",
      "input": "I was charged twice",
      "actual_output": "We're sorry about the duplicate charge. We'll review your account.",
      "reference": "optional — from dataset `notes` when present"
    },
    {
      "id": "1",
      "input": "This is ridiculous",
      "actual_output": "You should have read the terms."
    }
  ]
}
```

For workflow bundles with `"step": "billing"`, set `actual_output` from that
step's record in `cases[].workflow[]`, not the final output.

## Judge response (judge → orchestrator)

The judge returns **only** this JSON (no markdown wrapper if possible):

```json
{
  "results": [
    { "id": "0", "score": 0.92, "reason": "Polite, acknowledges issue." },
    { "id": "1", "score": 0.15, "reason": "Blames customer; not apologetic." }
  ]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `results` | yes | One entry per batch case |
| `results[].id` | yes | Must match batch `cases[].id` |
| `results[].score` | yes | `0.0`–`1.0` |
| `results[].reason` | yes | Short justification |

The orchestrator computes `passed = score >= threshold` (from the metric, not
the judge). Do not ask the judge to set `passed` — avoids threshold drift.

## Run JSON (`cases[].metrics[]`)

After merge, each case includes:

```json
{
  "name": "tone_ok",
  "type": "llm_rubric",
  "passed": true,
  "score": 0.92,
  "threshold": 0.8,
  "reason": "Polite, acknowledges issue."
}
```

On judge failure (malformed JSON, missing ids, wrong count):

```json
{
  "name": "tone_ok",
  "type": "llm_rubric",
  "passed": false,
  "reason": "Judge sub-agent returned invalid JSON (expected 16 results, got 0)."
}
```

Optionally record top-level `judge_runs[]` on the run file (future): chunk id,
case ids, sub-agent id — for debugging. Not required for Phase 4 MVP.

## Chunking

Default: **one judge sub-agent call per metric** with **all cases**.

Chunk when either limit is exceeded (orchestrator estimates before calling):

| Limit | Suggested default |
|-------|-------------------|
| Max cases per chunk | `50` |
| Max characters in batch JSON | `80_000` |

Chunking algorithm:

1. Build full batch array from all cases.
2. If within limits → single judge call.
3. Else split `cases` into contiguous chunks; same `criteria` / `threshold` each call.
4. Merge `results` by `id` before writing per-case metrics.
5. If a chunk's judge response is invalid, retry that chunk once; then fail those case ids.

**Do not** spawn one judge sub-agent per case unless chunk retry exhausted and
the user explicitly requests per-case fallback.

## Judge sub-agent prompt template

Replace `<BATCH_JSON>` with the payload. Set Task `readonly: true`.

```markdown
You are an evaluation judge. You do not fix outputs, run tools, or edit files.

Given the batch below, score each case's `actual_output` against `criteria`.
Score each case independently (0.0 = fails rubric, 1.0 = fully meets rubric).

Return ONLY a JSON object of this shape (no markdown fences):
{"results":[{"id":"<case id>","score":<number>,"reason":"<short string>"}, ...]}

One result per case, same ids as input, same order not required but every id required.

<BATCH_JSON>
```

## Failure handling

| Failure | Orchestrator action |
|---------|---------------------|
| Invalid / unparsable JSON | Retry judge once with "fix JSON only"; else fail metric for affected chunk |
| Missing `id` in results | Fail those cases; pass others if scores present |
| `len(results) != len(cases)` | Retry once; else fail whole chunk |
| Sub-agent error / timeout | Fail metric for chunk; `reason` cites Task error |

Deterministic metrics already scored in step 3 are unchanged.

## Cost and quality notes

- Batching saves **invocation overhead** vs N judge calls; total tokens are still
  proportional to all `actual_output` text read once.
- Very large batches may reduce scoring consistency — prefer chunking over
  single huge prompts.
- Same `criteria` applies to every case in the batch; per-case rubrics need
  separate metrics or future `criteria_from` field (out of scope for MVP).

## Related docs

- [metric-types.md](metric-types.md) — `llm_rubric` fields
- [run-schema.md](run-schema.md) — `cases[].metrics[]` including `score`
- [workflow-chain.md](workflow-chain.md) — Phase 4 roadmap, support-triage example
