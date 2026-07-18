---
name: it-morning-briefing
description: Delivers a daily morning news briefing covering IT news, GRC (Governance, Risk & Compliance), Audit, Risk Management, Ransomware/cyber threats, new/emerging technologies, and AI coding tools (Claude, OpenCode, Claude Code, etc.). Use this skill whenever the user asks for a "morning update," "morning briefing," "IT news today," "what's happening in security/GRC/audit," "news update," "daily briefing," "catch me up," or any similar request for current news across these domains — even if they don't name the skill directly. Always search the web fresh for each category rather than relying on memory, since this is a news briefing and staleness defeats the purpose.
---

# IT Morning Briefing

A daily news briefing skill covering seven categories relevant to IT, security, and governance professionals. Always pulls live, current information via web search — never answers from memory, since news changes daily.

## When to trigger

Trigger on requests like:
- "morning update" / "morning briefing"
- "IT news today" / "what's new in IT"
- "GRC / audit / risk news"
- "any new ransomware news"
- "catch me up on tech" / "new technologies"
- "what's new with Claude / OpenCode / AI coding tools"
- Explicit: "run my news briefing"

## Categories (always cover all seven, in this order)

1. **IT News** — general enterprise IT, infrastructure, major vendor news
2. **GRC** — governance, risk & compliance frameworks, regulatory updates (e.g. NIST, ISO 27001, SOC 2, GDPR, DORA)
3. **Audit** — internal/external audit practices, standards updates, notable audit findings
4. **Risk** — enterprise risk management, third-party/vendor risk, emerging risk topics
5. **Ransomware / Cyber Threats** — new ransomware groups, notable breaches, active exploited CVEs
6. **New Technologies** — emerging tech broadly (not just AI) — chips, cloud, quantum, etc.
7. **AI Tools & Coding Agents** — Claude, Claude Code, OpenCode, Copilot, Cursor, and similar agentic/dev AI tools

If the user only asks about one category (e.g. "any ransomware news today?"), just cover that one category in the same format — don't force all seven.

## Process

1. Run a **separate, targeted web search per category** (do not combine categories into one query — combined queries return shallow results for each). Use recency-focused queries, e.g. "ransomware attack news today", "GRC compliance news this week", "Claude Code OpenCode update".
2. From each category's results, pick the **2–4 most significant, most recent, most reputable-sourced** stories. Skip marketing fluff, listicles, and low-quality aggregators. Prefer original sources (vendor blogs, official advisories, established outlets like Reuters, Krebs on Security, Dark Reading, The Register, official regulator sites) over SEO content farms.
3. If a category genuinely has no notable news that day, say so briefly ("No major GRC news today") rather than padding with filler.

## Output format

Group strictly by category, using this structure for every item:

```
## [Category Name]

### [Headline, rewritten in your own words — not the source's exact title]
[2-3 sentence summary of what happened, in plain language]
**Why it matters:** [one sentence — the practical implication for an IT/security/GRC professional]
**Source:** [Publication name] — [link]

(repeat for each item in the category)
```

Order categories exactly as listed above (IT News → GRC → Audit → Risk → Ransomware → New Technologies → AI Tools).

Keep the whole briefing scannable — a busy professional should be able to read it in 3-5 minutes. Do not add extra preamble ("Here's your briefing!") or a closing summary paragraph; start directly with the first category header.

## Copyright note

Never quote source articles verbatim beyond a short phrase (under 15 words) and never more than one quote per source — always summarize headlines and content in your own words per standard citation rules.
