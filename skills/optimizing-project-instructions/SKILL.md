---
name: optimizing-project-instructions
description: Optimize a project's CLAUDE.md or AGENTS.md to be short, specific, and free of duplication. Use when asked to optimize, trim, audit, or improve a CLAUDE.md or AGENTS.md. Replaces derivable or duplicated content with on-demand references to the existing docs.
when_to_use: Also when asked to shrink, slim down, clean up, prune, or review a CLAUDE.md, CLAUDE.local.md, AGENTS.md, a nested CLAUDE.md, .claude/rules/, or the project's agent or memory instructions, when /doctor already proposed trims and the user wants a deeper pass, and when Claude keeps ignoring a rule.
license: MIT
---

# Optimizing project instructions

CLAUDE.md is loaded in full at the start of every session, so every line competes for Claude's attention on every task and adds to the cost of every request. The memory docs say longer files reduce adherence. Optimizing means keeping only what changes Claude's behavior and cannot be derived from the code, and pointing to everything else instead of copying it.

This skill follows Anthropic's own guidance for memory files and CLAUDE.md. See the [official memory docs](https://code.claude.com/docs/en/memory) and [best practices](https://code.claude.com/docs/en/best-practices).

The bundled `/doctor` makes a first-pass trim of a checked-in CLAUDE.md, and `/doctor prompt-audit` (Claude Code 2.1.283 and later) flags instructions written for older models, missing references, and contradictions. This skill is the deeper pass. When working interactively, suggest `/doctor` first, then run this skill on what remains.

## When to apply

Apply when the user asks to optimize, trim, audit, shrink, clean up, or improve a CLAUDE.md, or whenever a CLAUDE.md has grown well past 200 lines. The same procedure works on every memory file in the hierarchy:

- Managed policy, organization-wide: a platform-specific path (for example `/Library/Application Support/ClaudeCode/CLAUDE.md` on macOS, `/etc/claude-code/CLAUDE.md` on Linux) or the `claudeMd` key in `managed-settings.json`; usually read-only for the user, and `claudeMdExcludes` cannot exclude it, so flag conflicts instead of editing it
- User, all projects: `~/.claude/CLAUDE.md`
- Project, shared with the team: `./CLAUDE.md` or `./.claude/CLAUDE.md`; when both exist, both load
- Local, private to one checkout: `./CLAUDE.local.md` (gitignored)
- Rules: `.claude/rules/*.md` (project) and `~/.claude/rules/*.md` (user). A rule without a `paths:` field loads every session, same as CLAUDE.md, so it gets the same treatment.
- `AGENTS.md` and `.claude/AGENTS.md`: Claude Code 2.1.277 and later reads them natively, but by default only when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in the working directory or above it; otherwise only a `CLAUDE.md` import brings them in, and a sentence asking Claude to read `AGENTS.md` does not. An `AGENTS.md` that loads gets the same treatment as a CLAUDE.md; never copy it into one. The load rules and the wiring pitfalls are in [references/referencing-techniques.md](references/referencing-techniques.md).

Auto memory is a separate system: notes Claude writes for itself under `~/.claude/projects/<project>/memory/`, whose `MEMORY.md` index loads each session up to 200 lines or 25KB. Do not optimize it with this skill; it has its own size cap and Claude maintains it. It is not a routing target for team content: it stays on one machine, holds one person's preferences and corrections, and skips what the code shows or CLAUDE.md already says. A fact the team needs (a build flag, a service the tests depend on) stays in CLAUDE.md even when Claude discovered it.

If no CLAUDE.md exists yet, suggest running `/init` first to generate a starting point from the codebase, then optimize the result with this skill. On an existing CLAUDE.md, `/init` suggests improvements rather than overwriting it.

If the complaint is that Claude ignores a rule, diagnose before trimming, following "When Claude ignores a rule" in [references/include-exclude.md](references/include-exclude.md).

## The two tests

Run every block of the file through two questions, in order.

1. **Keep or cut.** "Would removing this line cause Claude to make a mistake?" If not, cut it. This filter cuts the most: self-evident practices, standard language conventions, anything Claude already does correctly without being told, all go.
2. **Copy or reference.** For what survives: "Can Claude derive this by reading the code, or is it already written down in the project's docs?" If yes, replace the copy with a pointer to the source instead of repeating it. This is what saves tokens and prevents the file from contradicting the docs as they drift.

## Procedure

1. **Read every memory file in scope.** Load the target CLAUDE.md and any others in the hierarchy that apply (parent directories, nested CLAUDE.md, `.claude/rules/`, `AGENTS.md`). When working interactively, suggest `/context all`: its **Memory files** list shows what actually loaded in the session, which confirms the scope. Record the line count and the character count so you can report the reduction; lines alone understate a file of long lines.
2. **Inventory the project's documentation.** Scan `README`, `docs/`, `CONTRIBUTING`, package manifests, linter and formatter configs, ADRs, existing skills under `.claude/skills/`, and any rules. Build a short map of what is documented where. This map is what lets you replace duplication with references rather than guesses. Also search the code for the environment variables it reads (`process.env`, `os.environ`, `getenv`) and the scripts it defines: those CLAUDE.md does not mention feed the gap list in step 10. In a large repo, delegate the scan to a subagent and keep only the map, so the file dumps stay out of the working context.
3. **Classify every block** as keep, cut, or reference using the include/exclude table in [references/include-exclude.md](references/include-exclude.md). Before cutting a rule whose purpose you cannot see, read its history (`git log -S`, `git blame`) for the incident behind it.
4. **Pick a mechanism for each "reference" block.** Default to a prose pointer, because it loads on demand and costs one line at launch. Reserve `@import`, path-scoped rules, and skills for the cases described in [references/referencing-techniques.md](references/referencing-techniques.md).
5. **Detect contradictions, duplicates, and stale survivors.** Check for instructions that conflict within the file, across nested CLAUDE.md files and rules, or against the docs you are about to point to. Quote both lines before calling it a contradiction: a scoped exception is not one. Resolve each to a single source of truth; when CLAUDE.md and a doc disagree, keep the correct one and delete the other. Files at the same level (`./CLAUDE.md`, `./.claude/CLAUDE.md`, `CLAUDE.local.md`) are concatenated at launch, so a rule repeated across them is paid twice: keep one copy. Commit or PR rules that fight Claude Code's built-in git guidance conflict too: suggest the `includeGitInstructions: false` and `attribution` settings so the CLAUDE.md rule stands alone. Then verify that the content you are keeping is still current: every command you keep is still defined (the manifest script, the Makefile target, the wrapper file), every path it names still exists, and every rule meant to be scoped is: its key is `paths:`, its YAML parses, and each glob matches a tracked file (`git ls-files`; the failure modes are in [references/referencing-techniques.md](references/referencing-techniques.md)). Check by reading, never by running: a kept command can deploy, migrate, or wipe data. A stale rule misleads worse than a missing one, so fix it or cut it.
6. **Restructure the survivors, with a minimal diff.** Markdown headers and bullets, concrete and verifiable phrasing ("Use 2-space indentation", not "format properly"), related rules grouped. Leave the wording and order of a line that passed both tests alone; rewrite only what is vague. The diff should show the substantive changes, not a rephrasing of everything.
7. **Relocate misplaced content.** Move multi-step procedures and rules that only matter for one part of the codebase out of CLAUDE.md into a skill, a path-scoped rule, or a nested CLAUDE.md, word for word, so they load only when relevant. Turn rules that must run at a fixed point with zero exceptions ("run the linter after every edit") into hooks, and flat bans on a path or a command ("never edit `dist/`", "never force-push") into `permissions.deny` rules: CLAUDE.md is advisory, both are enforced. Cut the CLAUDE.md line only once the hook or rule is written; if writing it fails or is declined, keep the rule and say so. Move personal or machine-specific content found in the shared file (sandbox URLs, local paths, individual preferences) to `CLAUDE.local.md`, and add that file to `.gitignore` if it is missing there. In a repo whose instructions live in `AGENTS.md` alone, creating `CLAUDE.local.md` stops Claude from reading `AGENTS.md` for that user: start the new file with the line `@AGENTS.md`.
8. **Propose, then write.** Before touching any file, show the classification block by block (kept, cut, pointed to where, moved to what) and the resulting diff. When working interactively, wait for confirmation, unless the user already told you to apply the changes without a review step; then show both and write in the same turn. Only then write the new CLAUDE.md and create the files it now points to or relies on.
9. **Verify what you wrote.** Every pointer and import resolves. Every `paths:` glob still matches. Every kept or moved line is present in its destination. When working interactively and the rewrite added a skill, a hook, or an output style, suggest `/status`: it lists broken skill, agent, and output style files and hook matchers that never match. Fix any failure before reporting.
10. **Report.** Show four numbers, lines before and after and characters before and after, measured on the files rather than estimated, summarize what was cut, referenced, or moved, and confirm that nothing load-bearing was lost. Add the gaps noticed during the inventory (a required env var read in the code, a non-obvious script, a generated directory, none of them mentioned in CLAUDE.md) as suggestions for the user, never as unrequested additions. When working interactively, suggest `/context all` before and after: it shows the actual token footprint of the memory files at launch. Also suggest running two or three tasks that relied on a cut or moved rule in a fresh session, since the numbers show size, and only a real task shows that behavior held.

## Reference, don't duplicate

Most optimizations go wrong here: there are five mechanisms, and they do not all save tokens.

| Mechanism | Loaded at launch? | Use for |
| --- | --- | --- |
| Prose pointer (default) | No, only its one line | Anything large or only-sometimes-relevant |
| `@path` import | Yes, the whole file | Small stable files needed every session, `@AGENTS.md` next to a CLAUDE.md |
| Path-scoped rule | Only when Claude reads or edits a matching file | Conventions tied to one file type or pattern |
| Nested CLAUDE.md | Only when Claude reads files in that directory | Conventions covering one whole subtree |
| Skill | Body on demand, description always | Repeatable multi-step workflows |

An `@docs/foo.md` import expands the whole file into context at launch, exactly as if you had pasted it, so it saves no tokens. A prose pointer ("Before moving a service boundary, read `docs/architecture.md`") is never auto-loaded; Claude reads the target on demand. Write its path in backticks or without the `@`: a bare `@path` outside backticks is still an import. Likewise, a skill's description is always in context, only its body loads on demand, so moving a block to a skill costs about the same at launch as a prose pointer (zero with `disable-model-invocation: true`, or when the skill lives in a subdirectory's own `.claude/skills/`, which loads only when Claude works there).

The decision tree, the detail of each mechanism, hooks, and the `AGENTS.md` wiring are in [references/referencing-techniques.md](references/referencing-techniques.md).

## Sizing and structure

- **Target under 200 lines.** Treat it as a soft ceiling, not a hard cap: never delete a load-bearing rule just to hit a number, but if you are over, you are almost certainly duplicating docs or keeping derivable facts. Claude Code warns at startup and in `/status` when one file runs long or when files that each fit add up past a combined limit; every CLAUDE.md, unscoped rule, and import counts, so splitting a file does not escape it. The hard cap is 4 MiB: a larger file is skipped entirely.
- **Structure with headers and bullets.** Claude scans structure the way readers do; grouped sections beat dense paragraphs.
- **Be specific and verifiable.** Prefer "Run `npm test` before committing" over "test your changes".
- **HTML comments are free.** Block-level `<!-- ... -->` comments are stripped before the file enters context, so use them for maintainer notes without spending tokens. Comments inside code blocks are preserved and do count.
- **Give the reason for a non-obvious rule.** Half a sentence of why ("never edit `dist/`: CI rebuilds it") lets Claude apply the rule to cases it does not name. State what to do rather than only what to avoid.
- **Emphasis sparingly, tuned for current models.** `IMPORTANT` probably won't fix a rule Claude keeps skipping: diagnose it instead. Current models follow instructions closely, so `CRITICAL`, `YOU MUST`, and all-caps written to push older models now cause overtriggering: tone them down to plain imperatives ("Use X when...").

## Don't

- Don't cut a rule just because it is long. Apply the keep test, not a word count. A non-obvious gotcha earns its lines.
- Don't rewrite what you keep. A line that passed both tests keeps its wording unless it is vague; churn hides the real changes in the diff.
- Don't invent or assume documentation. Only point to files that exist.
- Don't move a team fact to auto memory because Claude discovered it: auto memory stays on one machine, so the rest of the team never sees it.
- Don't move team-shared project rules into `CLAUDE.local.md`; that hides them from the team. Local is for personal, machine-specific notes only.
- Don't keep cutting because the user says it is still too big. A line count is a symptom, never the goal: when every line passes both tests, say so and stop.
- Don't write before proposing. Show the block-by-block classification and the diff first.

## Examples

See [references/examples.md](references/examples.md) for before and after optimizations: duplication turned into pointers, a contradiction resolved, a multi-step block moved out to a skill, and a zero-exception rule turned into a hook.
