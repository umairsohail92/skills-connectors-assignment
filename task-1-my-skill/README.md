# Task 1 — IT Morning Briefing Skill

## What it does
A daily-life Skill that delivers a morning news briefing across 7 categories I personally need to track:
IT News, GRC, Audit, Risk, Ransomware/Cyber Threats, New Technologies, and AI Tools/Coding Agents
(Claude, OpenCode, etc.).

## Why I built this
As someone working in IT/security, I was manually checking 5-6 different sites every morning to stay
current on threats, compliance changes, and new tooling. This Skill consolidates that into one request.

## How it triggers
Natural phrases like "morning update," "IT news today," "catch me up," or "any ransomware news" —
no special command needed. It also supports asking about just one category.

## Prompts used
1. Initial: "I need an update on every morning on all IT related news, GRC, Audit, risk,
   ransomware, new technologies, claude opencode etc"
2. Refinement answers given during interview:
   - Organization: grouped by category
   - Detail level: full summary + source link + "why it matters"
   - Trigger: both natural language and explicit request

## Output format
Grouped by category, each item has: a rewritten headline, a 2-3 sentence summary, a "Why it matters"
line, and a source name + link.

## How I tested it
Ran the skill in-chat with live web searches across 3 sample categories (IT News, Ransomware, AI Tools)
and confirmed the output matched the format spec and pulled genuinely current (July 2026) stories.
See screenshot in this folder.

## Files
- `SKILL.md` — the finished skill
- `screenshot-trigger-test.png` — (add your own screenshot of it running in a fresh chat)
