# dev-rules

My rulebook and slash commands for Claude Code, kept in one place and copied into every other repo so I don't have to repeat them.

## What's here

| File | Purpose |
| --- | --- |
| `rules.md` | The always-on rules: privacy, the dev branch workflow, where a rule belongs, how status is reported and pull requests are named, how a session ends, and when an agent gets its own session |
| `skills/<name>/SKILL.md` | One slash command each; the folder name is the command |
| `handoff/` | Starter `AGENTS.md` and `HANDOFF.md`, so Codex and Claude can leave each other notes in a project |
| `sync.sh` | Copies the rules and commands into a repo, or into `~/.claude` |
| `CLAUDE.md` | Loads the rules when working in this repo, and explains the layout to Claude |

## Commands

| Command | What it does |
| --- | --- |
| `/get-issue <number>` | Reads a GitHub issue, restates it, implements it on a dev branch, verifies it and reports back |
| `/privacy-check` | Asks whether private information is involved, then lays out the project's privacy features and records them in `PRIVACY.md` |
| `/promote` | Verifies the dev branch, shows what is going to `main`, and merges it once I say yes |
| `/new-project` | Sets up a new project: privacy questions first, then the dev branch, synced rulebook, project notes and a `tracked-project` session (with its `group:` tag) so the briefings include it |
| `/wrap-up` | Closes a session: ties up loose ends, then delivers a PDF status report (to-do table on page 1, then a grouped section per project with what the next session should tackle) |

## Two layers

- **Shared:** this repo. General habits that apply to every project, nothing project-specific. It is public, so nothing private goes in it.
- **Project:** each repo's own `CLAUDE.md`, below the `@.claude/dev-rules.md` import line. What the project is, where it stands, and rules only it needs. `sync.sh` only appends the import line, so these survive a re-sync.

A change here reaches a project only when you re-sync that repo and merge the result.

## Using it

Claude Code on the web only sees what is committed in the repo it cloned, so each repo needs its own synced copy.

**For a repo (works in cloud and local sessions):**

```bash
./sync.sh /path/to/other-repo
cd /path/to/other-repo
git add .claude CLAUDE.md && git commit -m "Sync dev-rules"
```

This writes `.claude/dev-rules.md` and `.claude/skills/*`, and adds one `@.claude/dev-rules.md` line to the repo's `CLAUDE.md` (creating it if needed). Existing contents of `CLAUDE.md` are left alone. A repo with no `AGENTS.md` or `HANDOFF.md` also gets the starter ones; existing ones are never touched. Commit it on the repo's dev branch.

**For all local repos on one machine:**

```bash
./sync.sh --user
```

This installs into `~/.claude/`. Cloud sessions never see `~/.claude`, so it does not replace the per-repo sync.

## Changing it

- **A rule:** edit `rules.md`. Keep it short, because every line costs context in every project.
- **A command:** add `skills/<name>/SKILL.md`. Use `skills/get-issue/SKILL.md` as the template. Set `disable-model-invocation: true` if it should only run when I type it.
- **Then re-sync** each repo. The copies in other repos are overwritten, so edit here and never there. Commands removed from this repo are removed from the targets on the next sync.

## Not built yet

- Subagents (`.claude/agents/`), once there is a specialist worth having.
- A GitHub Action that opens a sync pull request in each repo whenever this one changes.
- A plugin marketplace, for local-only auto-updates. Cloud sessions ignore plugins that a repo turns on.
