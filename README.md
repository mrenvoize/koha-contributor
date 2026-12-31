# koha-contributor

Claude Code skills for contributing to [Koha ILS](https://koha-community.org/).

Bundles eighteen skills:

| Skill | Triggers | What it does |
|-------|----------|--------------|
| `koha-bz` | "file a Koha bug", "submit patch to bugzilla", "git bz" | Creates a Bugzilla bug on `bugs.koha-community.org` and attaches commits non-interactively via `git bz`. Encodes the `-y` flag and required-field workflow that otherwise hangs the agent. |
| `koha-bz-fetch` | "fetch bug NNNNN", "what does bug NNNNN say" | Pulls a bug's summary, description, test plan, and recent comments from bugs.koha-community.org by bug number. |
| `koha-bz-apply` | "apply bug NNNNN", "pull down this patch to test it" | Applies a bug's patches and its "Depends on" chain via `git bz apply --non-interactive`, including the worktree `core.bare` fix that otherwise breaks `git am`. |
| `koha-workflow` | "start work on bug NNNNN", "set up a worktree for this bug" | Asks once whether you work in one shared `kohadev` instance or one worktree + one proxied KTD instance per bug, then sets up, resumes, or cleans up the per-bug worktree and instance and points the other skills at it via `KTD_INSTANCE`. |
| `koha-prove` | "run koha tests", "prove t/..." | Runs Perl tests inside the KTD container (`kohadev-koha-1`). Never runs `prove` on the host. |
| `koha-cypress` | "run cypress", "e2e tests" | Runs Cypress E2E tests from the host (KTD exposes the UI on localhost). Container fallback included. |
| `koha-qa` | "run qa", "qa script", "before submit" | Runs `koha-qa.pl` inside KTD with `-v 2 --more-tests`. Triages real failures vs known KTD limitations. |
| `koha-build` | "yarn build", "rebuild", "after editing swagger" | Builds CSS / JS / OpenAPI inside KTD. Reminds about `restart_all` after swagger YAML changes (the #1 trap). |
| `atomicupdate` | "create atomicupdate", "scaffold a DB change for bug NNNNN" | Scaffolds a Koha atomicupdate `.pl` file, makes it executable, and reminds about the wider workflow. |
| `koha-schema-apply` | "apply schema change", "regenerate dbic" | End-to-end DB workflow: runs `updatedatabase.pl`, `dbic --force`, and reminds about manual `is_boolean` / relation edits below the marker line. |
| `koha-syspref` | "add a system preference", "new syspref" | Generates the atomicupdate INSERT and the matching `.pref` YAML entry so the syspref shows up in the admin UI. |
| `koha-review` | "QA this patchset", "review my branch", "review last N commits" | Auto-detects patchset scope, fans out specialist review agents in parallel, applies a Koha-specific checklist, compares behaviour across preference and configuration combinations before and after the patch, and synthesises Critical / Important / Suggestion findings with file:line citations. |
| `koha-review-walkthrough` | "record walkthrough videos", "compare before and after", "test the preference combinations" | Records matching before/after Playwright videos per scenario and preference combination against an unpatched and a patched KTD instance, verifies the database outcome, and builds a side-by-side compare player and results table. |
| `koha-security-verify` | "verify this security fix", "curl test plan", "restricted security bug" | Proves a security fix in KTD: fail-then-pass regression test, and a Setup / Reproduce / Fix / Control browser or curl plan, with the auth, Plack and timing traps that give false confirmations. |
| `koha-clean-series` | "clean up the commits", "squash the follow-ups", "untangle these branches" | Gets a branch ready for its first Bugzilla submission without interactive rebase: one bug per branch, self-caught fixes squashed into their parents, no specs or plans in the series. |
| `koha-dashboard-queue` | "what's in Ready to push", "show my Failed QA", "list the Needs QA queue" | Reads a queue or a user's section from the dashboard.koha-community.org JSON API with your personal Bugzilla API key, presents it in the dashboard's order, and hands bugs to the other skills. Read-only. |
| `koha-rm-queue` | "work the Ready to push queue", "release manager queue", "push the QA'd bugs" | Release-manager loop over the Ready to push queue: apply, QA review, RM follow-ups, DBRev, sign-off, push and Bugzilla updates, with the maintainer gating signing, pushing and every Bugzilla change. |
| `koha-manual` | "document bug NNNNN", "write the manual docs", "/koha-manual NNNNN" | Writes or updates Koha Manual pages for a bug, branch or commit range, checking every claim against the code, then builds, spell-checks and reports the evidence. Commits, pushes to your fork, opens a draft merge request for you to review and links it from the bug. |

## Requirements

- **Claude Code** with plugin support
- **`git bz`** (perl-git-bz 1.4.0 or newer for `git bz show`) installed and authenticated (`git bz --help` once interactively to populate `~/.git-bz`) — for `koha-bz` and `koha-bz-fetch`
- **KTD** ([Koha Testing Docker](https://gitlab.com/koha-community/koha-testing-docker)) running, with container name `kohadev-koha-1` — for `koha-prove`, `koha-cypress`, `koha-qa`, `koha-build`, `koha-schema-apply`
- **`curl` and `jq`**, plus a personal Bugzilla API key in `KOHA_DASHBOARD_API_KEY` — for `koha-dashboard-queue` and `koha-rm-queue` (see below)
- **Playwright MCP** (the `playwright` plugin) and `python3` — for `koha-review-walkthrough`
- A [koha-manual](https://gitlab.com/koha-community/koha-manual) clone (set `KOHA_MANUAL_DIR`, and give Claude Code access with `--add-dir`) with its Python environment and `enchant`, your fork as a remote, [`glab`](https://gitlab.com/gitlab-org/cli) logged in, and `git bz` — for `koha-manual`
- A local Koha checkout — for `atomicupdate`, `koha-syspref`, `koha-review` (run from the repo root)

### Dashboard credentials (`koha-dashboard-queue`, `koha-rm-queue`)

These skills read dashboard.koha-community.org through its JSON API and use
environment variables, exported in the shell Claude Code runs in:

- `KOHA_DASHBOARD_API_KEY` — a Bugzilla API key (Bugzilla -> Preferences ->
  API Keys). The dashboard shows what the key's owner can see in Bugzilla.
  The skills only send it in a request header and never print, log or store it.
  Without it `koha-dashboard-queue` can fall back to anonymous access, but
  only if you agree: that lists public bugs only (restricted/security bugs
  are missing). `koha-rm-queue` never falls back; it stops and asks for the key.
- `KOHA_DASHBOARD_URL` — optional, defaults to `https://dashboard.koha-community.org`.
- `KOHA_DASHBOARD_USER_ID` — optional, non-secret numeric Bugzilla user id,
  used for the per-user queues (Failed QA, Patch doesn't apply, ...); the skill
  asks once if it is unset.

Two separate credentials are involved: `git bz` authenticates with your
Bugzilla login (`~/.git-bz`), while the dashboard needs the separate API key above.

#### Keeping the key available

Keep the key out of your shell profile and out of chat. A private file works
well:

```bash
# once: store the key, typed silently so it never shows on screen or in history
mkdir -p ~/.config/koha-dashboard && chmod 700 ~/.config/koha-dashboard
read -rs k && (umask 077; printf %s "$k" > ~/.config/koha-dashboard/api-key); unset k
```

then load it from your shell startup:

```bash
[ -r ~/.config/koha-dashboard/api-key ] && export KOHA_DASHBOARD_API_KEY="$(<~/.config/koha-dashboard/api-key)"
```

Where that line goes matters. `~/.zshrc` and `~/.bashrc` are only read by
*interactive* shells, so a variable exported only there is missing from
anything that starts Claude Code through a non-interactive command: for
example the agent window that `kd tmux` opens (tmux runs it as `zsh -c claude`,
which reads `~/.zshenv` but not `~/.zshrc`). For zsh put the line in
`~/.zshenv`; otherwise export the variable in the shell before launching
Claude Code. Restart the Claude Code session after changing it.

Check it without printing the key:

```bash
[ -n "$KOHA_DASHBOARD_API_KEY" ] && echo "key is set"
curl -s -o /dev/null -w '%{http_code}\n' \
  --config <(printf 'header = "X-BUGZILLA-API-KEY: %s"\n' "$KOHA_DASHBOARD_API_KEY") \
  https://dashboard.koha-community.org/api/queues/needs-push
```

`200` means the key works; `401` means the dashboard rejected it (wrong or
revoked key). Revoke a key on the same Bugzilla preferences page where you
created it.

### Recommended companion plugins

`koha-review` orchestrates specialist review agents in parallel. It works
without these, but is significantly more thorough when they're installed:

- **`pr-review-toolkit`** (Anthropic, on the `claude-code-plugins`
  marketplace) — provides `code-reviewer`, `silent-failure-hunter`,
  `pr-test-analyzer`, `comment-analyzer`, and `type-design-analyzer`
  agents that `koha-review` fans out to based on what's in the diff.

  ```
  /plugin marketplace add anthropics/claude-code-plugins
  /plugin install pr-review-toolkit
  ```

If `pr-review-toolkit` isn't installed, `koha-review` falls back to direct
review by the model — you lose the parallel speedup but still get the
Koha-specific checklist.

## Installation

### Via marketplace (recommended)

Inside Claude Code:

```
/plugin marketplace add mrenvoize/koha-contributor
/plugin install koha-contributor
```

The marketplace name and plugin name are both `koha-contributor`.

### Local install (for development)

Clone, then point your `~/.claude/settings.json` at the local path:

```bash
git clone <repo-url> ~/Projects/koha-contributor
```

Then in Claude Code:

```
/plugin marketplace add ~/Projects/koha-contributor
/plugin install koha-contributor
```

### Manual install (without the plugin system)

Copy the skills into your user-global skills dir:

```bash
cp -r ~/Projects/koha-contributor/skills/* ~/.claude/skills/
```

A skill may ship companion files next to its `SKILL.md` (for example
`skills/koha-rm-queue/*.md`); `cp -r` copies those subdirectory files too, so the
command above installs them. This gets the skills working but skips version tracking via the plugin manager.

## Verifying

After install, run `/help` inside Claude Code and confirm the skills
appear under "Skills" (namespaced as `koha-contributor:<skill>`). Trigger
one with a phrase like:

> Please file a Koha bug for the changes on this branch.

The `koha-bz` skill should activate.

## Skill design notes

- **Why skills, not MCP servers?** Every skill here wraps an existing CLI tool (`git bz`, `prove`, `cypress`, `koha-qa.pl`, `yarn build`, file scaffolding) or orchestrates other agents. Skills are markdown + workflow guidance with no process to run; MCP would be heavier with no capability gain.
- **Why split into many skills rather than one mega-skill?** Each has a distinct trigger surface and operates independently. Splitting keeps each skill's instructions short and targeted, and lets them compose (e.g. `koha-review` references `koha-qa` and `koha-prove`).
- **Component list in `koha-bz`** — the inline list is a hint, not authoritative. Bugzilla is case- and spelling-strict; the skill explicitly tells the model to ask the user when unsure rather than guess.
- **Soft dependency on `pr-review-toolkit`** for `koha-review` — see the Recommended companion plugins section. Hard-coding the agents into this plugin would duplicate maintenance; depending on a published plugin keeps responsibilities separate.

## Contributing

Issues and patches welcome on the bug tracker (this repo, not bugs.koha-community.org).

## License

GPL-3.0-or-later, matching Koha itself.
