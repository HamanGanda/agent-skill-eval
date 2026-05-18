# Run results schema

Written to `evals/<skill-name>/results/<run-id>.json` after each eval.

`<run-id>`: UTC timestamp `YYYY-MM-DDTHHMMSSZ` (no colons), e.g. `2026-05-18T143022Z`.

Also write `evals/<skill-name>/results/latest.json` with the same content.

## Top level

| Field | Required | Description |
|-------|----------|-------------|
| `skill` | yes | Target skill name (folder name) |
| `run_id` | yes | Same as filename without `.json` |
| `run_at` | yes | ISO 8601 UTC datetime |
| `dataset` | yes | Path to `dataset.json` used |
| `metrics` | yes | Path to `metrics.json` used |
| `target_skill` | yes | Path to target `SKILL.md` |
| `summary` | yes | Aggregate counts |
| `cases` | yes | Per-case inputs, outputs, scores |

## summary

```json
{
  "passed": 15,
  "failed": 0,
  "total": 15,
  "pass_rate": 1.0
}
```

`pass_rate` = `passed / total` (0–1).

## cases[]

| Field | Required | Description |
|-------|----------|-------------|
| `input` | yes | From dataset (inputs) |
| `expected_output` | if in dataset | Golden reference |
| `actual_output` | yes | From running target skill (outputs) |
| `metrics` | yes | Per-metric results (scoring) |
| `passed` | yes | true only if every metric passed |
| `id` | no | From dataset |
| `notes` | no | From dataset |

## cases[].metrics[]

```json
{
  "name": "exact_match",
  "type": "exact",
  "passed": true,
  "reason": "actual_output matches expected_output"
}
```

For `llm_rubric` (Phase 4), also include `score` and `threshold`:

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

On failure, set `reason` to a short explanation (from deterministic check or
judge `reason`).

## Example

See `evals/greeting-formatter/results/latest.json`.

## Rules

- Do **not** put `actual_output` in `dataset.json`.
- Do **not** remove or rewrite `expected_output` in run files; copy from dataset.
- Timestamped files are immutable once written; update `latest.json` on each run.
