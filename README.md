[![English](https://img.shields.io/badge/lang-English-2ea44f?style=flat-square)](README.md) [![Tiếng Việt](https://img.shields.io/badge/lang-Ti%E1%BA%BFng%20Vi%E1%BB%87t-d73a4a?style=flat-square)](README.vi.md)

# Token Optimizer

An [OpenCode](https://opencode.ai) skill that cuts LLM input and output tokens to reduce cost while keeping answers correct and complete.

## Why

Long contexts and verbose answers are the main cost drivers. This skill gives the agent concrete rules for sending the smallest sufficient context and returning the smallest sufficient answer.

## What it covers

- **Input reduction** - targeted file reads, outlines, log trimming, deduplication, prompt-cache friendly ordering.
- **Output reduction** - deliverable first, diffs over rewrites, capped lists, compact formats.
- **Quality guards** - never drop IDs, numbers, error messages, security warnings, or acceptance criteria.
- **A pre-send checklist** to verify nothing important was compressed away.

## Install

Global (available in every project):

```powershell
# Windows (PowerShell)
git clone https://github.com/Namtran592005/token-optimizer.git "$HOME\.config\opencode\skills\token-optimizer"
```

```bash
# macOS / Linux
git clone https://github.com/Namtran592005/token-optimizer.git ~/.config/opencode/skills/token-optimizer
```

Project-local (only this repo):

```bash
git clone https://github.com/Namtran592005/token-optimizer.git .opencode/skills/token-optimizer
```

OpenCode discovers skills in those directories automatically.

## Usage

- **Explicit** - mention `@token-optimizer` in your prompt.
- **Automatic** - the agent loads it when a task matches its description.

## Files

| File | Purpose |
| --- | --- |
| `SKILL.md` | The skill instructions loaded by OpenCode |
| `README.md` | English documentation (this file) |
| `README.vi.md` | Vietnamese documentation |

## Notes

Token estimates are rough (about 4 characters per token for English, 2-3 for Vietnamese). Use your provider's tokenizer when you need exact numbers.
