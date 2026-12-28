# Project instructions optimization skill

A Claude Code skill that trims a project's `CLAUDE.md` or `AGENTS.md` down to what is strictly necessary.

Claude loads `CLAUDE.md` in full into the context window at the start of every session, so every line costs tokens for the whole conversation and competes with your instructions. A bloated file wastes context and lowers adherence: when the file runs too long, Claude loses the load-bearing rules in the noise.

This skill applies Anthropic's published guidance for [memory files](https://code.claude.com/docs/en/memory) and [Claude Code best practices](https://code.claude.com/docs/en/best-practices). It scans the project's existing documentation and replaces anything derivable or already written down with an on-demand reference, instead of rewriting it inside `CLAUDE.md`. The file stays short, saves context tokens, and stops drifting out of sync with the docs it would otherwise duplicate.

## Layout

```text
skill-project-instructions/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── .github/
│   ├── dependabot.yml
│   ├── FUNDING.yml
│   ├── scripts/
│   │   └── validate.mjs
│   └── workflows/
│       ├── evals.yml
│       └── validate.yml
├── .gitattributes
├── .gitignore
├── .markdownlint-cli2.jsonc
├── README.md
├── CHANGELOG.md
├── LICENSE
├── evals/
│   ├── <case>/
│   │   ├── prompt.md
│   │   ├── case.yaml
│   │   ├── scaffold.sh
│   │   └── graders/
│   └── fixtures/
└── skills/
    └── optimizing-project-instructions/
        ├── SKILL.md
        └── references/
            └── referencing-techniques.md
```

The repository doubles as a Claude Code plugin named `project-instructions` and as its own plugin marketplace: `plugin.json` describes the plugin (the whole repository, with the skill under `skills/`), and `marketplace.json` lists it so Claude Code can install and update it straight from GitHub.

## How it works

The skill runs every block of a `CLAUDE.md` through two tests, in order:

1. **Keep or cut.** "Would removing this cause Claude to make a mistake?" If not, it goes. The skill drops self-evident advice, standard conventions, and anything Claude already does correctly.
2. **Copy or reference.** For what survives: "Is this already in the code or the docs?" If so, the skill replaces the copy with a pointer to the source, so there is one source of truth and a one-line launch cost.

It also looks for lines written for older models that now do harm, such as all-caps emphasis, "be thorough", or "sacrifice grammar", and suggests a narrower version of blanket "ask first" rules without loosening them on its own.

Lines that pass both tests keep their wording, so the diff shows only real changes. The skill checks that every command and path it keeps still exists by reading the manifests and files, never by running a command. Content in the wrong place moves out to a skill, a path-scoped rule, or a nested CLAUDE.md. A rule with no exceptions becomes a hook or a permission deny rule. You see what happens to each block and the diff before anything is written. The final report gives line and character counts before and after, and suggests anything the file should mention and does not, such as an environment variable the code reads.

If you came because Claude keeps ignoring a rule, the skill works out why before trimming anything.

Not every reference saves tokens. A prose pointer loads on demand and costs one line, while an `@path` import loads the whole file at launch and saves nothing. [SKILL.md](skills/optimizing-project-instructions/SKILL.md) compares when each mechanism loads, and [referencing-techniques.md](skills/optimizing-project-instructions/references/referencing-techniques.md) lists how each one fails.

The skill stays short on purpose. Current models already know how to trim a file, so it holds the loading rules they cannot guess and the few working rules that change the result.

It also handles `AGENTS.md`. Claude Code 2.1.277 and later reads it natively, but by default only when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists, so the skill optimizes a loaded `AGENTS.md` like a `CLAUDE.md` and fixes the setups that silently hide it: a `CLAUDE.md` next to it that does not import it, a sentence asking Claude to read it, or a new `CLAUDE.local.md` created in a repo that relied on it.

## Installation

The recommended path is the Claude Code plugin; copying the folder by hand stays available as a fallback. The two modes coexist: the `.claude-plugin/` manifest does not interfere with a manual copy into `.claude/skills/`.

### As a plugin (recommended)

The plugin installs once and updates through Claude Code, with no re-copying. Inside Claude Code, add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add qiaeru/skill-project-instructions
/plugin install project-instructions@skill-project-instructions
```

When a new version of the plugin is published, update it with `/plugin update project-instructions`, or let Claude Code's automatic update pick it up. You can confirm the skill was loaded by asking Claude for the list of available skills.

The repository was called `skill-claudemd` and the plugin `claudemd` before 2.0.0. An install made under the old names does not update to the new ones: remove it, then install again with the two commands above.

```text
/plugin uninstall claudemd@skill-claudemd
/plugin marketplace remove skill-claudemd
```

### By manual copy

Claude Code also loads a project's standalone skills from the `.claude/skills/` folder at the root of that project, and global skills from `~/.claude/skills/`.

To install the skill this way, copy the [skills/optimizing-project-instructions/](skills/optimizing-project-instructions/) folder into that project's `.claude/skills/` directory, creating that directory if it does not exist. For an installation that applies to all your projects, copy the same folder into `~/.claude/skills/` instead. Restart Claude Code so the skill is detected.

When you change the skill in this repo, re-copy the `skills/optimizing-project-instructions/` folder into the target project's `.claude/skills/` (or its global equivalent) and restart Claude Code, since skill content is not hot-reloaded.

## Usage

Once installed, ask Claude to "optimize the CLAUDE.md" (or trim, audit, shrink, clean up, improve it). Claude recognizes the request from the skill's `description` and runs the procedure: it reads the current `CLAUDE.md`, inventories the project's docs, then cuts, references, de-duplicates, and restructures, ending with the line and character counts before and after.

You can also invoke it explicitly by name for a full pass (`/project-instructions:optimizing-project-instructions` when installed as a plugin, `/optimizing-project-instructions` when copied manually), or point it at a specific file (`CLAUDE.local.md`, a nested `CLAUDE.md`, or an `AGENTS.md`).

If the project has no `CLAUDE.md` yet, the skill suggests running `/init` first to generate a starting point from the codebase, then optimizes the result.

Claude Code's bundled `/doctor` already proposes a first-pass trim of a checked-in `CLAUDE.md`: it cuts what Claude can derive from the codebase and offers to migrate procedures out, and `/doctor prompt-audit` (2.1.283 and later) flags instructions written for older models, missing files or commands, and contradictions. Run them first if you like; this skill is the deeper pass on what remains: checking every block against the project's docs to pick the right referencing mechanism, turning zero-exception rules into hooks or permission rules, wiring up `AGENTS.md`, and moving personal notes out of the shared file.

## Testing the skill

The eval suite lives in [evals/](evals/) at the plugin root, in the format of `claude plugin eval` (Claude Code 2.1.269 and later). Each case is a directory holding the prompt, a scaffold script that copies a fixture project from `evals/fixtures/` into the run's empty workspace, and its graders. Most graders are free regex checks on the files Claude wrote; a few ask a judge model about the reply. Every case also runs without the plugin, so the report shows what the skill adds over the bare model. Cases tagged `trigger` check that the skill fires on the right requests and stays quiet on the others.

Run it from the repository root:

```text
claude plugin eval . --scaffold --allow-tools Edit Write
```

Every run is a real model call billed to your account, roughly cases × 3 runs × 2 arms plus the judge calls; add `--tag trigger`, `--runs 1`, or `--ablation none` to keep a check cheap. The `Evals` workflow runs the same suite on GitHub when started by hand, with pinned models and a cost ceiling; it needs an `ANTHROPIC_API_KEY` repository secret. The free checks run on every push: `node .github/scripts/validate.mjs` covers the repo invariants (frontmatter, links, style, version) and the suite's shape (graders, regexes, fixtures). Run results (`evals/results/`) are gitignored.

## Limits

- The skill optimizes an existing `CLAUDE.md`; it does not author one from scratch. Use `/init` for that, then optimize.
- It overlaps with `/doctor` on the derivable-content cut and with `/doctor prompt-audit` on contradictions and stale references, on purpose: those are the quick native passes, and this skill adds the checks they do not make.
- It does not edit auto memory (`MEMORY.md`, the notes Claude Code writes for itself). Auto memory stays on one machine, so a fact the team needs stays in `CLAUDE.md` even when Claude discovered it, and only personal notes leave the shared file, for `CLAUDE.local.md`.
- It only points to documentation that exists. It will not invent references, and it verifies each pointer resolves before writing it.
- It reports a rule that the code or the docs contradict, but it cannot tell whether a convention is a good one. That stays your call.
- The 200-line target is a soft ceiling. The skill never deletes a load-bearing rule just to hit a number.

## License

MIT, see [LICENSE](LICENSE).
