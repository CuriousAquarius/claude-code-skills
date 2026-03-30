# Claude Code Skills for Solo Builders

A collection of custom Claude Code skills and automation tools built for solo builders, freelancers, and indie hackers who use AI to run their business.

These aren't theoretical — they grew out of actually running a web design service, a local outreach campaign, an AI chatbot SaaS, and a photography business.

---

## Claude Code Skills

Drop these into `~/.claude/skills/` to activate them in Claude Code.

### Productivity & Workflow

| Skill | What it does |
|---|---|
| [session-handoff](skills/session-handoff.md) | Auto-saves and restores your work session so Claude always knows where you left off |
| [btw](skills/btw.md) | Answers a quick off-topic question without polluting your main session context |
| [subagent-driven-development](skills/subagent-driven-development.md) | Dispatches fresh Claude subagents per task step — higher quality, cleaner context |
| [learning-partner](skills/learning-partner.md) | Turns Claude into a strategic thinking partner for beginners — analogies first, code second |

### Lead Generation & Outreach

| Skill | What it does |
|---|---|
| [lead-scout](skills/lead-scout.md) | Monitors Reddit for people who need your product, scores leads 1–10, drafts human replies |
| [lead-research-assistant](skills/lead-research-assistant.md) | Finds and qualifies high-value leads with fit scores and personalized outreach strategies |
| [competitive-ads-extractor](skills/competitive-ads-extractor.md) | Pulls competitor ads from Facebook/LinkedIn ad libraries to analyze what's working |
| [website-audit](skills/website-audit.md) | Runs a Lighthouse audit + UX critique and generates a scored pitch report with price quote |

### System & Setup

| Skill | What it does |
|---|---|
| [mac-system-manager](skills/mac-system-manager.md) | macOS system management for Mac Mini M4 (Homebrew, launchd, Apple Silicon) |
| [openclaw-guide](skills/openclaw-guide.md) | Install, configure, and safely use OpenClaw (open-source AI agent framework) |
| [passive-income-researcher](skills/passive-income-researcher.md) | Evaluates passive income ideas using a 5-factor scoring formula before you build |

---

## Custom Automation Tools

Python scripts that run on a Mac Mini M4 as a personal AI server — triggered by launchd, a web dashboard, or a Telegram bot.

### Clipread — Video Transcription
Transcribes any YouTube video locally using `yt-dlp` + OpenAI Whisper. Audio never stored permanently. Output saved to a dashboard tab and sent as a Telegram preview.

```bash
python3 transcribe.py --url "https://youtube.com/..." --notify
```

### Local Lead Finder
Scrapes Google search results for local businesses by type (dental, salon, medspa, auto repair), visits each website to find publicly listed emails, and saves to CSV.

```bash
python3 local_lead_finder.py --types dental salon medspa --limit 20
```

### Local Outreach
Reads the leads CSV and sends personalized cold emails using Claude API — unique email per lead, no templates. Tracks status and syncs to Google Sheets.

```bash
python3 local_outreach.py --product website --types autorepair --dry-run
python3 local_outreach.py --product website --types autorepair --limit 2
```

### Pain Point Scout
Scans Reddit for business pain points matching your offer, scores each one, and delivers a ranked list with a product scoring formula (5 factors × 1–5, multiply all — 500+ = build it).

### Morning Briefing
Runs daily at 8am — compiles calendar events, budget status, weather, and notes → sends to Telegram.

### Budget Guard
Hourly watchdog that reads OpenClaw JSONL logs for real API costs. Warning at $18, hard stop at $20 — switches the Telegram bot to a free Gemini fallback automatically.

### Document Generator (CJA Photography)
Generates professional PDFs for a photography business: quotes, invoices, contracts, cover letters — all from CLI with a single command.

### Web Dashboard
Custom dark-themed web dashboard at `localhost:2014` — monitors launchd jobs, quick action buttons, Clipread transcript viewer, Joy chat sidebar, and a live Serra AI status card.

---

## How to Install a Claude Code Skill

```bash
# Single-file skill
cp skills/session-handoff.md ~/.claude/skills/session-handoff.md

# Folder-based skill
mkdir -p ~/.claude/skills/lead-scout
cp skills/lead-scout.md ~/.claude/skills/lead-scout/skill.md
```

Then invoke in Claude Code:
```
/session-handoff
/lead-scout
/website-audit
```

---

## Stack

- **Claude Code** — AI coding assistant (Claude Sonnet 4.6)
- **OpenClaw** — open-source AI agent framework (Telegram bot)
- **Python 3** — automation scripts
- **launchd** — macOS job scheduler
- **yt-dlp + faster-whisper** — video transcription
- **Google Sheets API** — outreach tracking
- **Mac Mini M4** — always-on personal AI server

---

## Built By

Solo builder working on [Serra AI](https://serrachat.com) (AI chatbot SaaS) and [Serra Studio](https://serra-studio.vercel.app) (web design service).

---

## Coming Soon

- Full script source code for select tools
- Twitter/X + Reddit post templates
- More skills as they get battle-tested

---

*Built with [Claude Code](https://claude.ai/code)*
