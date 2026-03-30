# Session Handoff

**What it does:** Automatically saves and restores your work session so Claude always knows where you left off — even across multiple conversations.

---

## At Session Start

If user says "load session":
1. Read your `session_summary.md` file (wherever you store it)
2. Read your `MEMORY.md` bootstrap file
3. Summarize in 3-5 bullet points: what was done, decisions made, next step

## Warning: Context Getting Full

When the conversation is getting very long, proactively say:
> "Hey — this session is getting long. Before we continue, let me save our progress and we can start fresh. Give me a moment."

Then immediately write the session summary before the session ends.

## At Session End

Auto-write `session_summary.md` with this exact format:

```
# Session Summary

*Auto-written by Claude. Read this at the start of the next session.*

---

## Last Session: [Date]

### What We Did
[3-7 bullet points of what was actually accomplished]

### Decisions Made
[Bullet list of decisions — not actions, but choices that were locked in]

### What's Next (in order)
[Numbered list — specific, actionable next steps]

### Open Questions
[Anything unresolved that needs to be answered]

---
*Next session: say "load session" and Claude will read this file.*
```

## Git Commit — After Every Session End

After writing session_summary.md, commit it to keep version history:

```bash
cd [your-memory-folder] && git add . && git commit -m "Session: [Date] — [one line summary]" && git push
```

Only run this at real session ends — not for casual chats.

## Key Rules

- User never summarizes anything — Claude does it automatically
- Always overwrite session_summary.md (don't append — keep only the latest)
- Be specific in "What's Next" — vague next steps are useless
- If session is cut short, write a partial summary — something is better than nothing
