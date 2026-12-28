# Loading rules and failure modes

What each mechanism does that its name does not tell you. Most of these failures are silent.

## `@path` import

- Relative paths resolve from the importing file, up to four hops deep. Escape spaces with a backslash (`@Design\ Docs/api.md`); a quoted path is not imported. On Windows, separate folders with forward slashes.
- In a project file, a path outside the working directory needs the user's approval, asked once. After a refusal it stays off without a word. An `AGENTS.md` read natively never asks, so such an import is skipped until approved.
- A gitignored `CLAUDE.local.md` exists in one worktree only. To share it, import a file from the home directory (`@~/.claude/my-project.md`).

## Path-scoped rule

```markdown
---
paths:
  - "src/api/**/*.ts"
---
```

- `paths` is the only key Claude Code reads. With `globs:`, `applyTo:`, or YAML that does not parse, the rule loads every session.
- A glob that matches nothing never loads the rule. Check it against `git ls-files`, and quote it. A `[` that opens no valid bracket expression matches nothing.
- The rule loads when Claude reads or edits a matching file, not when a shell command such as `sed -i` changes one. A rule about a command, or about a moment with no file open, stays unscoped.
- A symlink that leaves the project counts as an external import, and even once approved only its unscoped rules load. Links to network paths never load. Share rules through `~/.claude/rules/` instead.

## Nested CLAUDE.md

- Use it for a subtree, and a path-scoped rule for a pattern that crosses directories (`**/*.test.ts`).
- After `/compact`, the root CLAUDE.md reloads at once. Nested files and scoped rules come back only with the next matching file, so a rule that must hold all session belongs at the root.
- On-demand files are cut off past 40,000 characters on a 200K window, or 150,000 on a 1M window with current models.
- Files above the working directory load in full at launch. Another team's file is not yours to edit: exclude it with `claudeMdExcludes` in `.claude/settings.local.json`. A managed policy file cannot be excluded.

## Skill

- The description costs its length every session. It costs nothing with `disable-model-invocation: true`, which suits procedures with side effects, or in a subdirectory's own `.claude/skills/`, which loads only when Claude works there (with the Bash sandbox on, only when the session starts there or moves there with `/cd`).
- A skill fires on a recognizable task. A rule whose moment Claude cannot foresee ("ask before deleting a test") stays in CLAUDE.md.
- After compaction only the first 5,000 tokens of the body return, so put what must survive at the top.

## Hook

- Use it for an action at a fixed point. Only `command`, `http`, and `mcp_tool` hooks enforce; `prompt` and `agent` hooks ask a model. Add `onFailure: "block"` when a crash must also stop the action.
- A `PostToolUse` hook gets the call as JSON on stdin. Pass `tool_input.file_path` straight to the linter: `npm run lint:fix -- <file>` appends to `eslint . --fix` and lints the whole tree. Exit code 2 sends stderr back to Claude.
- Check that the tools the command needs (`jq`, a POSIX shell on Windows, installed dependencies) are there, and say when the hook is untested.
- Keep the enforced set small. A preference stays prose. Suggest removing an existing hook that only enforces one.

## `permissions.deny`

- Use it for a flat ban on a path: `"deny": ["Edit(dist/**)"]`. `Edit(...)` covers every file-writing tool, but not a script that writes the file itself. `Write(path)` is accepted and never matched.
- A `Bash` rule matches the text before its first `*` as written: `Bash(git push --force*)` misses `git push origin main --force` and `git push -f`. To ban a command, inspect it in a `PreToolUse` hook, or keep the prose line beside the rule.
- An `Edit` deny also blocks new files, so an append-only rule ("add a migration, never edit one") needs a `PreToolUse` hook or stays prose.
- A `Read` deny also hides the instruction files and pointer targets under that path.

## Output style

A rule about the shape of replies rather than the project ("always answer in a table") fits an output style, which the user can switch off.

## `AGENTS.md`

Read natively, every `AGENTS.md` and `.claude/AGENTS.md` from the working directory up loads at launch, and a subdirectory's loads when Claude reads a file there. `~/.claude/CLAUDE.md`, the managed file, and `.claude/rules/` do not switch this off. It needs Claude Code 2.1.277 (2.1.281 on Amazon Bedrock or with telemetry disabled) and the built-in `AGENTS.md` plugin enabled. Elsewhere only an import works. The **Project instructions** setting changes the default: `claude-md-and-agents-md` loads both, `claude-md` ignores `AGENTS.md`, and `managed-only` drops every project and user instruction file at launch. It lives in `/config` and user or managed settings, never in project settings. Optimize a loaded `AGENTS.md` like a CLAUDE.md, and never copy it into one.

| Setup found | Do |
| --- | --- |
| CLAUDE.md that does not import the `AGENTS.md` beside it | Put `@AGENTS.md` at the top, Claude-specific lines below |
| CLAUDE.md that asks in words to read `AGENTS.md` | Replace the sentence with the import, or delete the file if it holds nothing else and native reading works |
| CLAUDE.md holding only `@AGENTS.md`, or a symlink to it | Harmless. Prefer the import to a symlink, which breaks on Windows checkouts |
| `SessionStart` hook that prints `AGENTS.md` | Remove it once the file loads natively or by import, since it then loads twice |
| `CLAUDE.local.md` in a repo with only `AGENTS.md` | Start it with `@AGENTS.md`, or set `claude-md-and-agents-md` when there are several |

`/import` appends a one-time copy of another agent's instructions, which then drifts. Import the file instead when it stays maintained.

## Other limits

- Block-level HTML comments are stripped before loading, so maintainer notes cost nothing there.
- `/status` warns when a launch file passes 40,000 characters on a 200K window, or when smaller files add up. Splitting into imports or unscoped rules does not help.
- With `CLAUDE_CONFIG_DIR` set, `~/.claude/CLAUDE.md` and `~/.claude/rules/` stop loading (2.1.347). Import the first from the new directory's CLAUDE.md, and link the second.
- An `InstructionsLoaded` hook receives each instruction file as it loads, with a `load_reason`. Log it to see whether a scoped rule fires. It covers a natively read `AGENTS.md` since 2.1.346.
- "When compacting, always preserve..." lines are not a documented control. `/compact <focus>` and a `SessionStart` hook matching `compact` are.
