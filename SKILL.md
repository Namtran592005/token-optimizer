---
name: token-optimizer
description: Use when a task must cut LLM input/output tokens and cost without losing correctness - compressing context, trimming prompts, or making agent workflows cheaper.
---

# Token Optimizer

Goal: smallest sufficient context in, smallest sufficient answer out. Optimize for cost per correct result, not raw brevity.

## Principles

1. **Sufficiency over brevity** - remove what cannot change the answer; keep what can (exact identifiers, error text, constraints, acceptance criteria).
2. **Progressive disclosure** - summary/outline first; fetch detail only when a decision depends on it.
3. **Deterministic before generative** - grep/glob/regex/structured queries before asking the model to "look at everything".
4. **One source of truth** - never paste the same file, log, or config twice in a context.
5. **Measure** - estimate roughly 4 chars/token for English, 2-3 for Vietnamese; compare before/after and report savings when asked.

## Input reduction

- **Locate before reading**: search for the symbol or error string, then read only matching ranges (`offset`/`limit`) instead of whole files.
- **Prefer outlines**: function signatures, headings, schemas, table of contents, `git diff --stat` before full diffs.
- **Strip log noise**: keep first error, last stack frame, timestamps; drop heartbeats, progress bars, ANSI codes, repeated retries.
- **Summarize tool output before feeding it forward**: keep the raw result in a file and pass the path plus a short digest.
- **Deduplicate**: remove license headers, generated code, lockfiles, minified assets, base64/binary blobs, boilerplate.
- **Carry decisions, not transcripts**: keep constraints, chosen approach, and open questions; drop resolved back-and-forth.
- **Keep instructions stable**: put invariant system/instructions first and volatile content last to maximize prompt-cache hits.
- **Load skill resources on demand**: read `references/` or run `scripts/` only when needed instead of inlining everything.

## Output reduction

- **Deliverable first**: code, diff, table, or commands before any explanation.
- **No preamble, no restating**: skip "here's what I'll do" and repeating the question or file contents.
- **Diff over rewrite**: return a minimal patch when the change is unambiguous; full file only when structure changed.
- **Cap lists**: top N findings with one-line rationale; expand only on request.
- **Compact formats**: tables for comparisons, bullet fragments, JSON when machine-parsable.
- **Echo tool results verbatim** plus one line of interpretation instead of re-describing them.
- **Respect scope**: finish what was asked; list follow-ups in one line instead of doing them.

## Quality guards

- **Never drop**: exact names/IDs, numbers, units, error messages, security warnings, repro steps, acceptance criteria, licenses.
- Compress by removing **redundancy**, not by weakening constraints or hedging.
- If compression creates ambiguity, keep the ambiguous part and compress elsewhere.
- Test each cut: *would the answer change if this were removed?* If yes, keep it.

## Checklist before sending

- [ ] Every block has a purpose; duplicates removed.
- [ ] Whole files replaced by targeted ranges/outlines where possible.
- [ ] Logs/JSON trimmed to relevant fields.
- [ ] Output format chosen (diff/table/JSON) and scope bounded.
- [ ] Critical identifiers and constraints preserved.
- [ ] Estimated savings noted when the user asked for them.
