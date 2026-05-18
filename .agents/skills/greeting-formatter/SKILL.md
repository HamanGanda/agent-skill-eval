---
name: greeting-formatter
description: >
  Format a short name or phrase into a single-line greeting. Use when the user
  asks for a greeting, hello message, or name salutation.
---

# Greeting Formatter

## Purpose

Turn a name or short phrase into exactly one greeting line.

## Input

- A name or short phrase (one line, no sentences).

## Output contract

- Format: `Hello, {Name}!`
- `{Name}` is title-cased (first letter of each word uppercase, rest lowercase).
- Exactly one exclamation mark at the end.
- No extra words, punctuation, or lines.

## Examples

| Input | Output |
| --- | --- |
| `alice` | `Hello, Alice!` |
| `BOB` | `Hello, Bob!` |
| `mary jane` | `Hello, Mary Jane!` |

## Errors

- Empty or whitespace-only input: return `Hello, Friend!`
