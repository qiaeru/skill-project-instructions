# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.3.0] - 2026-12-28

### Added

- The skill looks for lines written for older models that now do harm: writing rules such as "sacrifice grammar", standing orders to delegate to subagents, and requests to write out reasoning. For a broad "ask first" rule, it suggests a narrower version and leaves the decision to the user.
- New loading facts: a shell command such as `sed -i` does not trigger a path-scoped rule, imports on Windows need forward slashes, and `CLAUDE_CONFIG_DIR` stops `~/.claude` instructions from loading since Claude Code 2.1.347.

### Changed

- The skill is rewritten for current models, from about 6,800 words to 2,300. The step-by-step procedure, the worked examples, and the lists of things Claude already does unprompted are gone. The loading rules, the failure modes, and the working rules that change the result stay.
- The report names the gaps to look for: environment variables the code reads, generated directories, and non-obvious scripts.
- The `Evals` workflow pins Claude Sonnet 5.6, with Claude Haiku 5.5 as the judge.

### Fixed

- The `InstructionsLoaded` hook also fires for an `AGENTS.md` that Claude Code reads natively, since 2.1.346.
- The size warning for instruction files appears in `/status`, and the docs no longer mention one at startup.
- The deny rule the skill gave for force-pushes, `Bash(git push --force*)`, missed `git push origin main --force`. The skill now explains what a `Bash` rule misses and keeps the prose line when the rule covers only part of a ban.
- A `SessionStart` hook that prints `AGENTS.md` is removed only when the file also loads another way.
- Graders in three eval cases penalized correct answers, such as a true statement about when `AGENTS.md` stops loading.
- The `lean` eval fixture, meant to need no change, held an inverted `HOST_TEST` rule.

## [2.2.1] - 2026-12-08

### Changed

- `SKILL.md` drops three items of its "Don't" list that restated procedure steps: rewriting kept lines, writing before proposing, and moving a team fact to auto memory. The steps still carry each rule.

### Fixed

- The scoped-rules reference announced three silent failures and listed five.
- The README now names `.claude/CLAUDE.md` among the files that switch off native `AGENTS.md` reading, and says the final report gives character counts as well as line counts.

## [2.2.0] - 2026-12-02

### Added

- A `Read` deny rule can hide a rule or a nested CLAUDE.md, so the diagnosis of an ignored rule now looks for the `Instruction file not loaded` notice, and a new deny rule is checked against the rules and the files that pointers target.
- Two more glob failures: a `[` that matches nothing, and an unquoted glob in a file with Windows line endings. The skill now asks for quoted globs.
- Advice for a procedure moved to a skill: keep `SKILL.md` under 500 lines and put the steps that must survive compaction at the top.
- After adding a skill, a hook, or an output style, the skill suggests `/status` to catch broken files and hook matchers that never match.
- The hook audit also runs the other way: a hook or deny rule that only enforces a preference goes.

### Changed

- A fact the team needs stays in CLAUDE.md even when Claude discovered it. Auto memory stays on one machine, so the skill no longer routes such facts there, and only personal notes leave the shared file.
- A fact found in the repo is cut only if Claude would actually look for it; one that takes digging every session keeps its line.
- A "When compacting, always preserve..." line is no longer kept by default, since the docs stopped describing it. The skill points to `/compact <focus>` and a `SessionStart` hook instead.

### Fixed

- Symlinked rules: a link that points outside the project needs the user's approval for external imports, then loads only its unscoped rules, and a link to a network path never loads.
- `mcp_tool` hooks count as enforcement, alongside `command` and `http`.
- `InstructionsLoaded` also fires for an `AGENTS.md` that a CLAUDE.md symlinks to.
- `/init` with `CLAUDE_CODE_NEW_INIT=1` also reads Devin, Windsurf, and Cline rules.
- A skill in a subdirectory's `.claude/skills/` loads only after `/cd` there when the Bash sandbox is on.

## [2.1.0] - 2026-11-08

### Added

- A diagnosis for a rule Claude keeps ignoring: before trimming anything, the skill checks whether the file loads, whether another instruction conflicts, whether the rule is vague or competes with built-in guidance, and whether it needs a hook.
- A verification step after writing: pointers and imports resolve, `paths:` globs match tracked files, and every kept or moved line reaches its destination.
- Checks for rules that look scoped but are not: a `globs:` key copied from another tool, YAML that does not parse, or a glob that matches nothing.
- The size limit past which Claude receives only the start of a nested CLAUDE.md or a path-scoped rule.
- New routes and cut targets: output styles for rules about replies, `disable-model-invocation: true` for procedures with side effects, and coaxing written for older models. Notes on code that misleads stay.
- The skill reads a puzzling rule's Git history before cutting it, and stops once every remaining line passes both tests, even when asked to cut more.
- A `scoped-rules` eval case.

### Changed

- Style rules are cut only after reading the linter or formatter config, and a contradiction is reported only with both lines quoted.
- Hooks and deny rules are kept for rules where "almost always" is not enough, and a check's command stays in CLAUDE.md even when a hook enforces it.
- Moved content goes word for word, prose pointers say when to follow them, and moving content to `CLAUDE.local.md` comes with a `.gitignore` check.

### Fixed

- The skill no longer recommends `IMPORTANT` for a rule Claude keeps skipping, in line with the best practices page.
- `/context all` replaces `/context` for reading the Memory files list.
- Import syntax covers paths with spaces and quoted paths.
- A prose pointer counts as one line at launch everywhere, and `disable-model-invocation: true` is listed as a second case where a skill's description costs nothing.

## [2.0.1] - 2026-10-23

### Changed

- The skill description says what the skill does, then when to use it, then how, like the owner's other plugins.
- The skill and its references state their points plainly, without announced emphasis or empty adverbs.

### Fixed

- The bloated fixture's `vitest` range moved past another Dependabot advisory.

## [2.0.0] - 2026-10-21

### Added

- Flat bans on a path or a command ("never edit `dist/`", "never force-push") move to `permissions.deny` rules, which the docs prefer over a hook for a hard deny; hooks stay for actions that must run every time.
- Guidance for current models: give the reason for a non-obvious rule, and tone down `CRITICAL`, `YOU MUST`, and all-caps written for older models, which now cause overtriggering.
- Commit or PR rules that conflict with Claude Code's built-in git guidance point to the `includeGitInstructions` and `attribution` settings.
- The combined startup size warning: splitting a file into rules or imports does not escape it.

### Changed

- **Breaking.** Renamed to fit `AGENTS.md` as well as CLAUDE.md, after the **Project instructions** setting that chooses between them: the repository and marketplace `skill-claudemd` become `skill-project-instructions`, the plugin `claudemd` becomes `project-instructions`, and the skill `optimizing-claude-md` becomes `optimizing-project-instructions`. An existing install does not follow the rename: uninstall `claudemd@skill-claudemd`, remove the old marketplace, and install again (see the README).
- Positioning against `/doctor` now covers `/doctor prompt-audit` (Claude Code 2.1.283), which also flags contradictions, stale references, and instructions written for older models.
- The skill's launch cost and the `InstructionsLoaded` hook are each stated once in the references.

### Fixed

- `AGENTS.md` native reading works on Amazon Bedrock and with telemetry disabled since 2.1.281; the built-in plugin is `cc-plugin-agents-md@builtin` since 2.1.285; the `managed-only` setting value is listed.
- Path-scoped rules, like nested CLAUDE.md files, are not re-injected after `/compact`.
- Dropped version numbers the docs no longer state (`/doctor` 2.1.206, `/import` 2.1.213).

## [1.6.0] - 2026-09-23

### Added

- `AGENTS.md` support for the native reading Claude Code 2.1.277 ships: a loaded `AGENTS.md` is optimized like a CLAUDE.md, and the setups that hide or double-load it are checked (a CLAUDE.md that does not import it, a sentence pointing to it, a `SessionStart` hook printing it, the **Project instructions** setting).
- A `CLAUDE.local.md` created in a repo with only `AGENTS.md` starts with the `@AGENTS.md` import, since its existence alone stops `AGENTS.md` from loading.
- The inventory searches the code for the environment variables and scripts it uses, feeding the report's gap list; in a large repo the scan can go to a subagent.
- A `license: MIT` frontmatter field, so a manually copied skill folder carries its license.

### Changed

- When the user already asked to apply the changes without review, the skill shows the classification and the diff and writes in the same turn instead of waiting for a confirmation.
- Kept commands are verified by reading the manifests and files, never by running them.
- The report gives measured line and character counts, before and after.
- `when_to_use` also names `AGENTS.md` and the project's agent or memory instructions.
- SKILL.md no longer repeats its reference files: the quick keep-or-cut table, the load-time table, and two Don't items that restated the procedure are gone.
- The eval suite moves to the native `claude plugin eval` format at the plugin root, `evals/`, replacing the skill-creator `evals.json`: every case runs with and without the plugin, most graders are free regex checks, and new cases cover the `AGENTS.md` setups and triggering. A manually started `Evals` workflow runs it on GitHub with pinned models and a cost ceiling.
- The validator checks the suite's shape and that a line count quoted in a case matches its fixture.

### Fixed

- The skill said Claude Code never reads `AGENTS.md`, untrue since 2.1.277.
- A zero-exception rule was cut from CLAUDE.md even when its replacement hook could not be written; the line now goes only once the hook exists.
- The lint hook example now lints only the edited file: `npm run lint:fix -- <file>` still linted the whole tree.

## [1.5.0] - 2026-09-04

### Added

- The report lists the gaps noticed during the inventory (an env var read in the code, a non-obvious script, a generated directory absent from CLAUDE.md) as suggestions, never as unrequested additions.
- Personal or machine-specific content found in the shared file is relocated to `CLAUDE.local.md`, completing the relocation targets.
- Leftover boilerplate joins the cut list: the `/init` opening line, unfilled template placeholders, empty sections, stale TODO items.

## [1.4.1] - 2026-09-04

### Fixed

- The two fixture CLAUDE.md files were caught by the root `.gitignore` rule and missing from the 1.4.0 tag, so the eval cases could not run from a clone; they are now tracked, and the validator refuses a gitignored fixture.
- The bloated fixture's `vitest` range moved past a Dependabot advisory (a fixture dependency is never installed, but the alert was noise on the repo).

## [1.4.0] - 2026-09-04

### Added

- Positioning against the bundled `/doctor` (Claude Code 2.1.206 and later), which trims a checked-in CLAUDE.md natively: the skill suggests it as the first pass and adds what it does not do (contradictions, stale content, choice of referencing mechanism, hooks).
- A propose-then-write step: the block-by-block classification and the diff are shown, and confirmed when interactive, before any file is touched.
- A minimal-diff rule: lines that pass both tests keep their wording and order.
- Same-level duplicates (`./CLAUDE.md`, `./.claude/CLAUDE.md`, `CLAUDE.local.md`, all concatenated at launch) join the contradiction pass, and character counts join the line counts in the report.
- `when_to_use` frontmatter with the extra trigger phrases (shrink, slim down, clean up, prune, review, a `/doctor` follow-up).
- Eval cases under `skills/optimizing-claude-md/evals/`: two fixture projects with the prompts and expectations to run against them through the `skill-creator` plugin. The first iteration showed the skill's edge over the bare model is the propose-before-write step and the minimal diff; the expectations check both.
- Facts from the current docs: a CLAUDE.md over 4 MiB is skipped; a skill in a subdirectory's own `.claude/skills/` costs zero at launch; the hook `if` field and the `InstructionsLoaded` load reasons; the Linux managed-policy path; `/import`.
- Validator checks for a bare `@path` outside code in the skill's markdown, for the `description` plus `when_to_use` length, and for the eval file's shape and fixture paths.

### Changed

- `/init` reads `AGENTS.md` only with `CLAUDE_CODE_NEW_INIT=1` (by default it reads Cursor and Copilot rules); the previous wording said it always did.
- The final checklist folded into the procedure and the Don't list; the five-mechanism bullets compressed into a table.
- README layout brought up to date with the 1.3.0 CI files, plus a Testing section.

### Fixed

- The hook example's portability note: it needs `jq` and a POSIX shell.

## [1.3.0] - 2026-07-05

### Added

- Continuous validation: a GitHub Actions workflow (pushes, pull requests, weekly) checks the repo invariants with a local script, markdown hygiene with markdownlint-cli2, and the plugin manifests with `plugin validate`; Dependabot keeps the workflow's actions current.
- The bare `@` trap when converting an import into a prose pointer: import parsing only skips backticked spans and code blocks, so the path must lose its `@` or gain backticks for the conversion to save anything.
- `/context` suggested alongside the line-count report to show the actual token footprint of the memory files before and after.
- Two facts from the memory docs: `claudeMdExcludes` cannot exclude a managed policy CLAUDE.md, and `/init` on an existing CLAUDE.md suggests improvements rather than overwriting it.

### Changed

- The `PostToolUse` hook example now reads the edited file path from the tool call JSON on stdin instead of linting the whole tree on every edit.

## [1.2.0] - 2026-06-30

### Added

- Currency check on surviving content: the procedure and final checklist now verify that every command and path the skill keeps still runs or resolves, since a stale rule misleads worse than a missing one.

## [1.1.0] - 2026-06-12

### Added

- Plugin distribution: the repository is now a Claude Code plugin (`claudemd`) and its own marketplace, installable with `/plugin marketplace add qiaeru/skill-claudemd` then `/plugin install claudemd@skill-claudemd`, with updates through `/plugin update`. Manual copy into `.claude/skills/` remains supported.
- Nested CLAUDE.md as a fifth referencing mechanism (loads on demand when Claude reads files in that directory, not at launch).
- Hooks as a relocation target for rules that must run every time without exception, with a fourth worked example converting a shouted lint rule into a `PostToolUse` hook.
- Auto memory awareness: discovered learnings route to Claude-written `MEMORY.md` instead of staying in CLAUDE.md.
- Verification steps: `/memory` to confirm which memory files load, the `InstructionsLoaded` hook to confirm a path-scoped rule fires.
- Memory hierarchy completed: managed policy (file or `claudeMd` settings key), project and user rules; monorepo ancestor files excluded via `claudeMdExcludes` rather than edited.
- Compaction behavior as optimization input: the root CLAUDE.md is re-injected after `/compact`, nested ones reload only on the next read, and compaction-preservation instructions join the keep list.
- The worktree caveat for `CLAUDE.local.md` (gitignored, so per-worktree) with the home-directory import as the fix.
- Skills can carry a `paths:` frontmatter field, so a procedure tied to one part of the codebase activates only on matching files.
- `$schema` and `keywords` fields in `plugin.json` for editor validation and discovery.

### Changed

- The skill folder moved from `optimizing-claude-md/` to `skills/optimizing-claude-md/`, the layout Claude Code expects inside a plugin.
- Details refreshed against the current official docs: HTML comments in code blocks are preserved, Windows symlinks also work with Developer Mode, declined import approvals stay disabled, and `/init` incorporates an existing `AGENTS.md`.
- Path-scoped rules described as triggering when Claude reads a matching file, aligning with the docs' wording.
- The skill mechanism's launch cost corrected from "zero" to "its description line": skill descriptions are always in context, only the body loads on demand, so moving a block to a skill costs about the same at launch as a prose pointer.

## [1.0.0] - 2026-06-04

### Added

- Skill `optimizing-claude-md`: trims a project's CLAUDE.md to what is strictly necessary, following Anthropic's memory and best-practice guidance (keep test, under 200 lines, specific and verifiable phrasing). It scans the project's documentation and replaces derivable or duplicated content with on-demand references rather than rewriting it in CLAUDE.md, saving context tokens and preventing the file from contradicting the docs. Three reference files cover the include/exclude table, the four referencing mechanisms and their load-time costs, and before/after examples.

[Unreleased]: https://github.com/qiaeru/skill-project-instructions/compare/v2.3.0...HEAD
[2.3.0]: https://github.com/qiaeru/skill-project-instructions/compare/v2.2.1...v2.3.0
[2.2.1]: https://github.com/qiaeru/skill-project-instructions/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/qiaeru/skill-project-instructions/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/qiaeru/skill-project-instructions/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/qiaeru/skill-project-instructions/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.6.0...v2.0.0
[1.6.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/qiaeru/skill-project-instructions/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/qiaeru/skill-project-instructions/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/qiaeru/skill-project-instructions/releases/tag/v1.0.0
