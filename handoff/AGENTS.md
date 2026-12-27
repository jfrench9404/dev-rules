# Instructions for every AI tool (Codex, ChatGPT, Claude)

Codex and Claude both work in this repository. They do not share chats: what one did, the other learns only from the files here and from pull requests.

## Before you start

1. Read `CLAUDE.md` in this folder. Its project rules, privacy limits included, apply to every tool.
2. Read `.claude/dev-rules.md`. Its privacy, branch and terms-of-use rules apply to every tool. Parts about chats, sessions and helpers are for Claude.
3. Read `HANDOFF.md`. Start from the latest `dev` and check the open pull requests into `dev`: they can hold work that `dev` does not have yet.

## Branches

- Never commit or push to `main` or `dev` directly.
- Work on a branch off `dev`, named `codex/<topic>` or `claude/<topic>`, and open a pull request into `dev`.
- Do not merge your own pull request, and do not force-push. The owner approves merges.
- If an open pull request already covers the files you need, review it there or ask the owner first.

## Before you finish

Add an entry at the top of the list in `HANDOFF.md`, and keep the pull request description current:

- **Goal and branch**: the task, the tool and the branch.
- **Changes**: files, behavior and any settings changed outside the repository.
- **Verified**: checks and results. Say what was only simulated.
- **Next**: the first unfinished step, any blocker and any decision for the owner.

Notes hold technical context only: no chat transcripts, private data, recordings or keys. A note is not permission to merge, publish, change a privacy rule or widen access.
