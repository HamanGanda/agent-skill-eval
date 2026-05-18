---
name: name-normalizer
description: >
  Normalize a raw name string before greeting. Use as the first step in a
  greeting workflow when input may have extra whitespace or invalid characters.
---

# Name Normalizer

## Purpose

Clean user-provided name text before formatting a greeting.

## Rules

- Strip leading and trailing whitespace.
- Collapse internal runs of whitespace to a single space.
- Remove characters that are not letters, spaces, hyphens, or apostrophes.
- If nothing remains after cleaning, output empty string (downstream uses Friend).

## Examples

| Input | Output |
| --- | --- |
| `  alice  ` | `alice` |
| `bob!!!` | `bob` |
| `   ` | `` |
