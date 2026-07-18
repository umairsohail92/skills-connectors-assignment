# Task 3 — Wire Skill + Connector Together

## The sentence used
"Check my inbox for anything IT/security related and add it to my morning briefing."

## What happened
1. The Gmail connector (Task 2) searched my inbox and pulled a real, live thread —
   two Google security alerts confirming the Gmail/Drive connector authorizations.
2. The IT Morning Briefing skill (Task 1) triggered automatically and formatted that
   live inbox data as a new "Your Inbox Alerts" category, using the exact same format
   (headline, summary, "why it matters," source) as its web-sourced categories.
3. It combined this with a live web search for the GRC category, producing a single
   briefing with content from two different live sources.

## Verification
Spot-checked the "Your Inbox Alerts" item against the actual fetched email thread
(subject: "Security alert," sender no-reply@accounts.google.com) — content matched
exactly (two alerts: Gmail access + Drive access, both same day).

## What worked
- The skill triggered without being named, purely from the natural-language request.
- The connector's live Gmail data was formatted with the same rules as web-sourced
  content (category grouping, "why it matters" line, source attribution).

## What I'd improve
- Right now the skill treats inbox data as its own category ("Your Inbox Alerts").
  A future version could instead scan the inbox for items that belong in the existing
  7 categories (e.g. a vendor security bulletin gets filed under "Ransomware / Cyber
  Threats" instead of a separate bucket).
