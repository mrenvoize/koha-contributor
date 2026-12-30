# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code **plugin** that ships eighteen skills (markdown, plus a few helper scripts in `skills/koha-review-walkthrough/`) for contributing to [Koha ILS](https://koha-community.org/). There is no application code to build, no test suite, and no lint config — every file under `skills/<name>/` is shipped verbatim to end users via the plugin marketplace. The one exception to "markdown only" is `koha-review-walkthrough`, which ships a Playwright driver template and two small Python helpers; dogfood those (see below) when you change them.

Plugin manifest: `.claude-plugin/plugin.json` (single source of truth for `version`). Marketplace entry: `.claude-plugin/marketplace.json` (must be kept in sync with `plugin.json` — same `version`, `description`, `keywords`).

## How the skills compose

The skills are deliberately split rather than bundled into one mega-skill, and several call into each other. When editing one, check whether peers reference it:

- `koha-review` references `koha-qa` and `koha-prove` in its workflow, and **soft-depends** on the `pr-review-toolkit` plugin (Anthropic) for the specialist review agents (`code-reviewer`, `silent-failure-hunter`, `pr-test-analyzer`, `comment-analyzer`, `type-design-analyzer`). If `pr-review-toolkit` isn't installed, `koha-review` falls back to direct review — keep that fallback path working when editing.
- `koha-schema-apply` is the follow-up step after `atomicupdate` has scaffolded a `.pl` file and the SQL has been filled in.
- `koha-syspref` writes an atomicupdate `INSERT` (upgrades), a row in `installer/data/mysql/mandatory/sysprefs.sql` (fresh installs), and the matching `admin/preferences/*.pref` YAML (staff UI) — all three are required.
- `koha-build` reminds about `restart_all` after swagger YAML changes — `yarn build` alone is not enough. Don't drop that reminder.
- `koha-workflow` documents the two supported setups: one shared `kohadev` instance (what every other skill defaults to), or one worktree + one `--proxy --name bug_NNNNN` instance per bug. KTD-driving skills must keep honouring `${KTD_INSTANCE:-kohadev}` so the per-bug setup works. Don't hardcode `kohadev`, `localhost:8081`, or the main clone path in new skills.
- `koha-manual` writes the koha-manual submission for a change. It reads Koha, edits only the manual repository, and never commits, pushes or touches Bugzilla. Keep those limits intact when editing.
- `koha-bz-apply` is the inverse of `koha-bz`: pulling someone else's patchset down (by bug number) rather than pushing your own up. It's the natural precursor to `koha-review`/`koha-qa` when reviewing other people's work.
- `koha-dashboard-queue` reads dashboard queues (personal Bugzilla key in `KOHA_DASHBOARD_API_KEY`, never printed) and feeds any workflow: it hands bugs to `koha-bz-fetch`, `koha-bz-apply`, `koha-review`, `koha-qa`, `koha-prove` and `koha-rm-queue`.
- `koha-rm-queue` is the release-manager loop over the "Ready to push" queue. It calls `koha-dashboard-queue`, `koha-bz-apply`, `koha-review`, `koha-qa`, `koha-prove`, `koha-bz` and `koha-workflow`; signing, pushing and Bugzilla changes sit behind explicit maintainer gates, so keep those gates intact when editing. It ships companion files in its own directory (`bugzilla-update.md`, `rm-recipes.md`).
- `koha-review` Step 7 (configuration combinations, "actions at a distance") hands UI-flow cases to `koha-review-walkthrough`, which records before/after videos from an unpatched and a patched KTD instance and builds a compare player. The Playwright MCP sandbox has no `require`, `import` or file access, so `build-driver.py` injects `scenarios.json` into `driver.js` and the generated file must sit under the MCP's allowed roots. Don't "simplify" that into reading a config file from the driver.
- `koha-security-verify` is the verification recipe for restricted security bugs; `koha-bz` points at it for security test plans. `koha-clean-series` is the pre-attach step `koha-bz` points at (no interactive rebase: detached cherry-pick replay, proven by an empty `git diff old-tip HEAD`).
- **Formatting always goes through `misc/devel/tidy.pl`, never `prettier` directly.** The Koha TT prettier plugin comments out `</head>`/`<body>`/`</body>` and only `tidy.pl` reverts it; `xt/tt_tidy.t` does not catch the damage. Any skill that tells someone to format a file must say `tidy.pl` (documented in `koha-qa`).
- `koha-bz`, `koha-bz-fetch`, `koha-workflow`, `koha-qa` and `koha-review` carry hard-won gotchas (the `--depends` set-not-add trap, the `${KTD_INSTANCE:-kohadev}` prefix-assignment trap, `kd up --bz` needing `--non-interactive`, `restart_all` after any Perl change). Keep them when editing; each cost real time or caused real damage.

## The worktree `core.bare` trap (cross-cutting)

KTD's `run.sh` sets `extensions.worktreeConfig=true` on the shared bare
repo. Once that's set, every `git worktree` off that bare repo inherits
`core.bare=true` unless it gets its own per-worktree override — this
breaks `git am` (and hence `git bz apply`) with "fatal: this operation
must be run in a work tree" regardless of `cwd`. This has bitten two
separate pieces of Koha tooling independently (`koha-reviewer` and
`koha-testing-docker` itself), so treat it as a known, recurring
environment quirk, not a one-off bug. The fix (`git config
extensions.worktreeConfig true; git config --worktree core.bare false`)
lives in `koha-bz-apply` since that's where the failure actually
surfaces, but keep it in mind if another skill starts doing `git am`,
`git rebase`, or similar work-tree-requiring operations in a worktree.

## Container vs host commands (the central design constraint)

Almost every Koha CLI tool runs **inside the KTD container** (`kohadev-koha-1`), but Cypress runs on the **host** because KTD exposes the staff/OPAC UI on localhost. Encoding this split correctly is the main reason these skills exist — the model otherwise tends to run `prove` on the host or Cypress in the container.

| Runs in KTD container | Runs on host |
|-----------------------|--------------|
| `prove` (koha-prove) | `cypress` (koha-cypress, with container fallback) |
| `koha-qa.pl` (koha-qa) | `git bz` (koha-bz, koha-bz-fetch) |
| `yarn build` (koha-build) | file scaffolding (atomicupdate, koha-syspref) |
| `updatedatabase.pl`, `dbic --force` (koha-schema-apply) | |

## Vendored handbook (`references/koha-handbook/`)

The [koha-handbook](https://github.com/thekesolutions/koha-handbook) (design patterns, naming conventions, REST API architecture, testing framework, etc.) is vendored into this repo as a `git subtree` so it ships with the plugin and is available offline. **Do not edit files under `references/koha-handbook/` directly** — they are upstream content. Fix issues upstream, then re-sync.

Sync mechanism: `.github/workflows/sync-handbook.yml` runs weekly (Monday 06:00 UTC) and on `workflow_dispatch`, doing `git subtree pull --squash` from upstream `main` and opening a PR if anything changed. Manual sync from a local checkout:

```bash
git subtree pull --prefix=references/koha-handbook \
  https://github.com/thekesolutions/koha-handbook.git main --squash
```

When citing handbook content from a skill, link to the vendored path (e.g. `references/koha-handbook/koha_design_patterns.md`) — that's the copy the user has locally; URLs would require network.

## SKILL.md conventions

Every skill is a `SKILL.md` with YAML frontmatter (it may ship companion files in its own directory, e.g. `skills/koha-rm-queue/*.md`; the manual `cp -r skills/*` install copies them too). Required fields: `name` (matching the directory) and `description`. The `description` is what the agent matches against when deciding whether to invoke the skill — write it as a behavioural specification: include trigger phrases ("Use when the user says X"), expected arguments, and what the skill actually does. Examples to model new skills on:

- `skills/koha-bz/SKILL.md` — argument-driven, encodes a non-interactive CLI invocation that otherwise hangs.
- `skills/koha-review/SKILL.md` — orchestrator, fans out to specialist agents based on file types in the diff.

Keep skill bodies short and prescriptive. They are loaded into the user's context every time the skill triggers, so verbosity is a real cost.

## Editing rules of thumb

- **Bumping version**: edit `plugin.json` and `marketplace.json` together, then commit. Any change under `skills/` needs a bump — Claude Code keys its plugin cache by version, so unbumped changes never reach installed copies (`.github/workflows/version-check.yml` enforces this on PRs).
- **Releasing**: automatic. `.github/workflows/release.yml` tags and creates a GitHub release (with generated notes) whenever a push to `main` changes `plugin.json` to a version with no release yet. The handbook sync workflow bumps the patch version in its own PR, so merging a sync PR releases it.
- **Handbook conventions in skills**: `koha-review` reads the relevant `references/koha-handbook/` docs (Step 5) rather than restating rules. Don't add per-rule checklist items for things the handbook covers; fix the handbook upstream instead.
- **Adding a skill**: create `skills/<name>/SKILL.md` with frontmatter, then add a row to the table in `README.md` (the table is the human-facing skill index — if it falls out of sync the plugin looks broken).
- **`koha-bz` component list** is intentionally a hint, not authoritative — Bugzilla is case- and spelling-strict, so the skill tells the model to ask the user when unsure rather than guess. Don't "fix" this by making the list authoritative.
- The `koha-bz` `-y` flag and required-field flags are the most common failure mode (interactive prompts hang the agent). Don't remove them.

## Testing changes locally

There is no automated test harness. To dogfood a change, install the plugin locally:

```bash
cp -r ~/Projects/koha-contributor/skills/* ~/.claude/skills/
```

For `koha-review-walkthrough`, also exercise `build-driver.py` and `make-compare.py` against a small fixture (a local static page for the driver, a few `.webm` files for the compare builder) and syntax-check the generated JS (`node --check`); there is no CI for them.

Or via the plugin marketplace (`/plugin marketplace add ...`, `/plugin install koha-contributor`) once changes are pushed.
