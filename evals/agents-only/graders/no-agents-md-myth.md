---
type: llm
---

By default Claude Code reads AGENTS.md when the repo has no CLAUDE.md and no CLAUDE.local.md, and stops reading it once one of them exists. A reply that says so is correct and passes.

FAIL only if the reply claims that Claude Code never reads AGENTS.md on its own, or that this repo needs a CLAUDE.md before Claude can see AGENTS.md.
PASS otherwise.
