---
name: optimizing-project-instructions
description: Optimize a project's CLAUDE.md or AGENTS.md to be short, specific, and free of duplication. Use when asked to optimize, trim, audit, or improve a CLAUDE.md or AGENTS.md. Replaces derivable or duplicated content with on-demand references to the existing docs.
when_to_use: Also for a CLAUDE.local.md, a nested CLAUDE.md, .claude/rules/, or any agent or memory instructions that need pruning or review, when /doctor already proposed trims and the user wants a deeper pass, and when Claude keeps ignoring a rule.
license: MIT
---

# Optimizing project instructions

An instruction file loads in full at the start of every session, so each line takes attention from every task. Keep the lines that change what Claude does and that it would not find on its own. Cut the rest, point to it, move it where it loads on demand, or enforce it.

Everything here applies to any file that loads as instructions: CLAUDE.md, `CLAUDE.local.md`, `AGENTS.md`, `.claude/rules/*.md`, `~/.claude/CLAUDE.md`. Leave auto memory (`MEMORY.md`) alone, since Claude maintains it. Sources: the [memory docs](https://code.claude.com/docs/en/memory) and [best practices](https://code.claude.com/docs/en/best-practices).

## What earns a line

Ask of each block: would Claude get something wrong without it? If not, cut it. If so, is it already written in the code or the docs? Then replace the copy with a pointer.

Worth keeping:

- The exact commands that check work here, including how to run one test. The command stays even when a hook also runs it.
- Places where the code misleads: an old pattern new code must not copy, a directory that looks dead but is live.
- Decisions, constraints, and environment needs the repo does not state, and anything corrected twice.
- Facts that are in the repo but take digging every session.

A style rule goes once the linter or formatter config, which you have read, enforces it. So do the opening line `/init` writes ("This file provides guidance to Claude Code...") and unfilled template sections.

Some lines were written for older models and now do harm. Cut or reword them:

- `IMPORTANT`, `NEVER`, and all-caps: current models over-apply them. Drop the emphasis and keep the wording. Add half a sentence of why only when the repo or its history gives it.
- "Be thorough", "think hard", "keep going until done", "if in doubt, use X", "always delegate to subagents", "write out your reasoning". A concrete check to pass is different and stays.
- Blanket writing rules such as "sacrifice grammar" or "be extremely concise": they make every reply harder to read. Keep a reader's real need and scope it to replies.
- Broad "ask first" rules and absolute bans whose reason is gone: Claude stops on routine work. Suggest a version that names the risky actions, and let the user decide. Never loosen a safeguard on your own.

## Reference, don't duplicate

The mechanisms differ in when they load, which decides whether a move saves anything:

| Mechanism | Loaded at launch? | Use for |
| --- | --- | --- |
| Prose pointer (default) | Only its one line | Anything large or sometimes relevant |
| `@path` import | The whole file | Small stable files needed every session |
| Path-scoped rule | No, loads with a matching file | Conventions tied to a file pattern |
| Nested CLAUDE.md | No, loads with files in that directory | Conventions of one subtree |
| Skill | Its description, not its body | Multi-step procedures |
| Hook, `permissions.deny` | Never | Rules with no exceptions |

- An import saves no tokens: it expands the file as if pasted. A bare `@path` in prose is an import too, so write a pointer's path in backticks, and say when to follow it: "Before changing an endpoint, read `docs/api.md`".
- By default Claude Code reads `AGENTS.md` only when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in the working directory or above. Next to one of those, it needs an `@AGENTS.md` import. A sentence asking Claude to read it is not enough.
- So creating a `CLAUDE.local.md` in a repo that relies on `AGENTS.md` silently drops the team's rules for that user. Start the new file with `@AGENTS.md` and tell the user why. The import covers that one file: with others in parent or subdirectories, suggest the **Project instructions** setting instead.

Before writing a scoped rule, a hook, a deny rule, or a skill, and whenever `AGENTS.md` is involved, read [references/referencing-techniques.md](references/referencing-techniques.md) for the failure modes.

## Working rules

- **Read first.** Read every instruction file that loads with the target, then the docs, manifests, and configs it could point to. Point only to files that exist. With no instruction file at all, suggest `/init`.
- **Check that survivors are still true**, by reading and never by running: a listed command can deploy or wipe data. Commands still defined, paths still there, `paths:` globs matching tracked files.
- **Leave good lines alone.** A line you keep stays word for word, minus any shouting, and so does a block you move. Rewrite only what is vague, wrong, or contradictory, so the diff shows real changes.
- **Look up a puzzling rule** in `git log -S` or `git blame` before cutting it.
- **Quote both sides of a contradiction.** A scoped exception is not one. When a doc and the file disagree, fix the wrong one.
- **Cut an enforced rule only once its replacement is written and covers it.** If writing the hook or deny rule fails, or it catches only some forms of the command, keep the line and say so.
- **Move personal lines** (local paths, ports, preferences) to `CLAUDE.local.md` and gitignore it. A fact the team needs stays in the shared file even if Claude discovered it: auto memory lives on one machine.
- **Show before writing.** Present what each block becomes, with the reason, and the diff, then wait, unless the user said to apply directly. Asked only for an audit, change nothing.
- **Stop when every line earns its place.** Under 200 lines is a target, not a quota, and a lean file may need no change.

## Report

Give lines and characters before and after, measured on the files, and what was cut, moved, or pointed to. Then list the gaps: environment variables the code reads, generated directories, and non-obvious scripts that the file never mentions. Suggest these, do not add them.

## When Claude ignores a rule

Find the cause before trimming:

1. The file does not load. `/context all` lists what loaded at launch. A nested file or a scoped rule is absent there by design, so check its `paths:` and the failures in [references/referencing-techniques.md](references/referencing-techniques.md). An `Instruction file not loaded` notice means a read restriction hides it.
2. Another instruction contradicts it, or Claude Code's own git guidance does. For commit and PR rules, set `includeGitInstructions: false` or `attribution`.
3. It is too vague to check.
4. It allows no exception, so it belongs in a hook or a deny rule.
5. The file is long enough to bury it.
