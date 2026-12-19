---
name: wrap-up
description: Close the session cleanly. Tie up loose ends, then deliver a PDF status report with the overall status and a section per project.
disable-model-invocation: true
---

Close this session at a good stopping point so I can move on with my day. Keep it short, bullets only.

1. **Tie up loose ends.** In every repo touched: uncommitted changes, unpushed commits, test servers or background jobs you started (stop only those), half-done edits, open questions you still need answered. Finish what is small. Park the rest cleanly: committed and pushed on its dev branch and noted in its PR. Nothing half-built and nothing mid-feature. Never merge or promote without my go-ahead.
2. **Collect the state.** Per project: what was done this session, what is being worked on, open PRs and their checks, what needs me, what is next. In a hub session, also read the projects' own sessions (the ones tagged `tracked-project`) and their repos.
3. **Build the PDF.**
   - Page 1: overall status. A one-line headline, a **Needs you** list, and a table of projects with status and what is open.
   - Then one section per project: **Done**, **Working on**, **Needs you**, **Next**.
   - Bullets, short fragments, dated. Use whatever PDF tool is available (the pdf skill, or reportlab or similar).
   - No secrets, tokens or real personal data in it. It is private: never commit it to a repo, and never put it in a public one. Save it in the session's scratchpad or working folder only.
4. **Deliver it.** Send me the file with a one-line caption.
5. **Confirm the stop.** Two bullets: everything is at a clean stopping point, and what (if anything) only I can do.
