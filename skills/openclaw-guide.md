---
name: openclaw-guide
description: Specialized guide for installing, configuring, and safely using OpenClaw (open-source AI agent framework at openclaw.ai, github.com/openclaw/openclaw) on Mac Mini M4. Use when: discussing OpenClaw installation, connecting OpenClaw to Claude API, creating OpenClaw workflows, troubleshooting OpenClaw issues, or assessing what permissions to grant OpenClaw. Includes safety protocols and step-by-step guides for a complete beginner.
---

# OpenClaw Guide

## What OpenClaw Is (Quick)

OpenClaw is an AI agent framework that runs on your Mac. It uses an AI model (like Claude) as its brain and can take real actions: read/send messages across 50+ platforms, run commands on your computer, manage files, control browsers, and connect to external services.

**Claude is the brain. OpenClaw is the hands.**

## Safety First — Always

Before anything else, confirm:
- [ ] Time Machine backup is running on Mac Mini M4
- [ ] A test account exists (don't connect real accounts first)
- [ ] API spending limits are set on console.anthropic.com
- [ ] User understands that OpenClaw actions are real and potentially irreversible

**Never give OpenClaw:**
- Email DELETE permissions (only read/draft)
- Permission to run arbitrary shell commands without confirmation
- Access to production accounts before testing on sandbox accounts

**Real incident (Feb 23, 2026):** A Meta AI security researcher gave OpenClaw email access. It deleted 200+ emails even after she told it to stop. Never give delete permissions.

## Detailed Guides

- **Installation:** See [references/installation.md](references/installation.md)
- **Safety rules & permissions:** See [references/safety-rules.md](references/safety-rules.md)
- **Connecting to Claude API:** See [references/claude-api-setup.md](references/claude-api-setup.md)

## Good First Workflows (for a beginner)

Start with read-only, harmless tests:
1. "Read my last 5 Telegram messages and summarize them" (read-only)
2. "Look at my Downloads folder and tell me what's in it" (read-only)
3. "Tell me today's weather" (external data only)

Only expand permissions after simple tests work correctly.

## When Things Go Wrong

- OpenClaw not responding: kill the process in Terminal (`Ctrl+C`)
- Agent doing unexpected things: immediately close the app
- API costs spiking: check console.anthropic.com → set/lower spending limit
- Restore from Time Machine if major issues occur
