---
name: website-audit
description: Audits a friend's or prospect's website using Google Lighthouse + visual analysis, then generates a scored pitch report with a rebuild price quote. Use when: given a URL and asked to analyze a site, generate a website report, assess a friend's site, or create a sales pitch for a web rebuild. Triggers on "audit this site", "analyze this URL", "how does this site score", "can I pitch a rebuild", "check this website", "look at this site", "what do you think of this site", "score this site", "review this website", "my friend's website is", "here's a URL", or /website-audit. Also triggers when user pastes a URL with no other context. Returns a scored report with Lighthouse metrics + design/UX critique + recommended price quote.
---

# Website Audit Skill

## Purpose

Given a URL, run a full multi-angle audit and generate a pitch-ready report that:
1. Scores the site (Performance, SEO, Accessibility, Best Practices)
2. Identifies visual/UX/content problems
3. Produces a professional pitch summary Josef can show the site owner
4. Suggests a rebuild price range

---

## Step 1 — Get the URL

If user hasn't provided a URL, ask: "What's the URL?"

---

## Step 2 — Run Lighthouse Audit

Use the `lighthouse` MCP tool to audit the URL.

**Tools to call** (in parallel if possible):
- `mcp__lighthouse__runAudit` with the URL
- OR use the available lighthouse tools to get performance, SEO, accessibility, best-practices scores

Capture:
- Performance score (0–100)
- SEO score (0–100)
- Accessibility score (0–100)
- Best Practices score (0–100)
- Key failing audits (top 3–5 issues per category)

---

## Step 3 — Fetch and Analyze the Page

Use the `fetch` MCP tool (or WebFetch) to load the page HTML and analyze:

**Design & UX check:**
- Is there a clear headline/value proposition above the fold?
- Is the CTA (call-to-action) obvious?
- Does the mobile layout make sense?
- Are images optimized/compressed?
- Is the font readable and brand-consistent?
- Does the nav make sense?

**Content check:**
- Is the copy clear and customer-focused?
- Is contact info easy to find?
- Are there testimonials/social proof?
- Is there a blog or SEO content?

**Technical red flags:**
- HTTP (not HTTPS)?
- No meta description?
- Broken links or missing images?
- No favicon?
- Slow load time?

---

## Step 4 — Score the Site

Calculate an overall score:

| Category | Weight | Source |
|----------|--------|--------|
| Performance | 25% | Lighthouse |
| SEO | 20% | Lighthouse |
| Accessibility | 15% | Lighthouse |
| Best Practices | 10% | Lighthouse |
| Design/UX | 20% | Manual analysis |
| Content | 10% | Manual analysis |

**Overall = weighted average × 100**

Grade scale:
- 85–100: Good — minor polish needed
- 70–84: Fair — several notable gaps
- 55–69: Poor — significant problems
- < 55: Critical — needs a full rebuild

---

## Step 5 — Rebuild Price Quote

Base the quote on the overall score and site complexity:

| Score | Complexity | Recommended Price |
|-------|------------|-------------------|
| < 55 | Any | $800–$2,000+ (full rebuild) |
| 55–69 | Simple | $400–$800 |
| 55–69 | Complex | $800–$1,500 |
| 70–84 | Simple | $200–$500 (refresh) |
| 70–84 | Complex | $500–$1,000 |
| 85+ | Any | $100–$300 (minor fixes) |

**Complexity signals:**
- Simple: single-page, few sections, no e-commerce
- Complex: multi-page, booking system, e-commerce, lots of content

---

## Step 6 — Output Format

Use this exact format. No intro. No closing remarks.

```
🔍 Website Audit — [domain] · [date]

📊 Lighthouse Scores
  Performance:    XX/100
  SEO:            XX/100
  Accessibility:  XX/100
  Best Practices: XX/100

🎨 Design & UX
  • [issue or strength]
  • [issue or strength]

✍️ Content
  • [issue or strength]
  • [issue or strength]

⚙️ Technical Issues
  • [issue]

━━━━━━━━━━━━━━━━━━━━
🏆 Overall Score: XX/100 · [Grade]
💰 Rebuild Quote: $XXX–$XXX
⚠️  Top 3 things to fix: [comma-separated]

---
📋 Pitch Summary (show this to the client):
"I ran an audit on [domain] and it scored [XX/100].
The biggest issues are: [top 3 in plain English].
I can fix all of this and deliver a clean, fast, mobile-friendly site for $[mid-range price].
Would you like to see a mockup?"
```

---

## Step 7 — Research Before Designing (MANDATORY)

**First:** Read `/Users/throttle/Documents/Obsidian Vault/Claude/design_research_industries.md` and match the client's industry. Use the listed palettes, fonts, and layout direction as your starting point.

**Then:** If the industry isn't in that file, or you want to supplement it, run a live agent search on Awwwards, Behance, Dribbble for current trends.

Use findings to select a design direction that is:
- Specific to the client's industry (wedding ≠ tech ≠ events ≠ restaurant)
- Different from Josef's other projects (no defaulting to black+gold or dark blue)
- Backed by what's actually winning and converting in 2026

**Present 3 distinct direction options to Josef before building.** Let him pick.

---

## Step 8 — Mockup Offer

After delivering the report and research, ask:

> "Want me to design a mockup? I'll build a full HTML version — you could screenshot it and show it alongside this report as part of your pitch."

If yes: use the `frontend-design` skill to build a redesigned homepage based on:
- The chosen design direction from Step 7 research
- The client's industry palette (NOT Josef's other projects)
- Fixing the top design/UX issues found in the audit
- Convert to PDF using Chrome headless for delivery

---

## Edge Cases

- **Site is down:** Note it, stop, tell user the site isn't reachable.
- **Lighthouse fails:** Fall back to manual analysis only — note "Lighthouse unavailable" and score based on manual review alone.
- **Paywalled content:** Audit what's publicly visible, note any login walls.
- **Very high score (85+):** Be honest — tell Josef the site is already decent, small tune-up is all that's needed, quote accordingly.
