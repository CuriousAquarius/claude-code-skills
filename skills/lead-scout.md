# Lead Scout

**What it does:** Monitors Reddit (or other platforms) for people who need your product or service, scores each lead 1-10, and drafts a human-sounding reply for you to post manually.

---

## Setup

Configure a background scanner that watches relevant subreddits for pain points matching your offer. Each lead is saved to a file (e.g. `LEADS_RAW.md`) with these fields:

```
Platform | Product | Score | Author | Title | Body | URL | Matched | Time | Reviewed
```

## Step 1 — Load Leads

Read your leads file. If empty, tell the user to start the scanner and wait for the first scan.

## Step 2 — Filter

Show ONLY leads where:
- Score >= 7
- Reviewed = false

## Step 3 — Display Leads

For each qualifying lead, show:

```
Lead #[N] — Score [X]/10
Platform: [platform]
Product:  [product]
Author:   u/[author]
Title:    [title]
URL:      [url]
Time:     [time]
```

## Step 4 — Draft a Reply

Ask: "Which lead do you want to respond to?"

When the user picks one, draft a reply using these rules:
- Tone: helpful, not salesy — like someone who built something that solves their exact problem
- Mention what your product does in plain English
- Keep it under 3 sentences — Reddit replies should feel human
- Do NOT mention pricing unless they asked
- End with an invitation: "Happy to show you a demo if you're interested"

## Step 5 — Mark as Reviewed

After drafting:
> "Copy the reply above and post it manually. Say 'done' when posted."

When done, mark the lead as `Reviewed: true` in your leads file.

## Key Rules

- User always posts manually — never auto-post anything
- Replies must sound like a real person, not marketing copy
- If a lead is borderline, flag it and let the user decide
