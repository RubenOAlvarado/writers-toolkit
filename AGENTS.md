# AGENTS.md

## What this repo is

`writers-toolkit` — Agent Skills (markdown only) for developing narrative fiction. No code, no build/test/lint toolchain, no package manifest. The "source of truth" files are the `SKILL.md` documents. Canonical install: `npx skills add RubenOAlvarado/writers-toolkit`.

## Layout

- `skills/<name>/SKILL.md` — one skill per kebab-case folder; folder name MUST match the frontmatter `name` field.
- `skills/<name>/references/*.md` — supporting docs loaded on demand (progressive disclosure); only `plan-story` has one so far.
- `.claude-plugin/plugin.json` + `marketplace.json` — optional Claude Code plugin manifests. Names must stay `writers-toolkit`; the marketplace entry needs a non-empty `description` (a validator warning was fixed in 4ff321a). Bump `version` in `plugin.json` on releases.
- `.worktrees/` and `.claude/settings.local.json` are gitignored.

## The five skills form one pipeline

`new-story` → `story-bible.md` → `worldbuilding` → `worldbuilding.md` → `plan-story` → `plan.md` → `create-character` / `create-minor-character` → `[character-name].md`. Each skill runs a progressive interview and closes by generating exactly ONE self-contained markdown document with YAML frontmatter (`title`, `genre`, `status`, `story: <kebab-case-slug>`; `format` only in `story-bible.md`). Downstream skills "extract before asking" by reading the upstream documents.

## Skill-writing conventions (all five follow these exactly — don't drift)

- Frontmatter has only `name` + `description`; description starts "Use when..." and embeds literal user trigger phrases.
- SKILL.md files are written in English, but every skill instructs the agent to conduct the interview in whatever language the user writes in.
- Core interview rules, repeated verbatim-style across skills: one question per turn (two max if tightly related); extract before asking; beginner-vs-experienced register table; gloss every craft term but keep the term; escalation ladder (ask → explain with example → offer 2–3 options anchored to the user's premise).
- Closing sections must NOT ask permission to generate the document — generate it, then explain it in plain language, and offer `save to project folder?` exactly once (wording is harness-neutral and standardized; see 1b65ff2). Do not name a specific agent.
- Cross-references between skills use the skill's kebab-case name in backticks (e.g. `` `plan-story` ``).

## Renaming a skill

Rename the folder, the frontmatter `name`, every cross-reference in all other SKILL.md files, and the README table. Past renames missed nothing by accident (13dd994).

## Verification

There is no test suite. Check changes by reading the full diff for convention drift above. If plugin manifests change, validate them with Claude Code. Every user-facing claim in README.md must match actual skill behavior.
