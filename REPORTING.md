# How Codex and Claude report

Asked for by the owner on Dec 27, 2026. The split below is a proposal until the owner approves it. The report format does no harm to follow now.

## Who does what (proposed)

- One tool per project at a time. The owner hands a project to a tool; the other does not edit it.
- Codex: the projects the owner hands it.
- Claude: every other project, plus the briefings, status reports, tracker and rulebook. Claude reads both tools' notes and reports to the owner.

## How to report (both tools)

- Before starting, open a draft pull request whose title begins with your tool's name, for example `[Codex] short task`.
- In `HANDOFF.md`, newest first, start each entry with these lines:
  - Tool:
  - Status: working, done, or waiting on owner
  - Task:
  - Files:
  - Next:
  - Needs the owner: one plain line, or "nothing"
- Update the entry when you finish or stop, and push. Only pushed notes are seen.
- `HANDOFF.md` does not count as an overlap: both tools add to it, and a conflict keeps both entries.
- Technical notes only: no chats, personal data or keys. A note is not permission.
