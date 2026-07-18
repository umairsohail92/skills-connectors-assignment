# Task 2 — Connect One App, Read-Only (Gmail)

## App connected
Gmail (via Claude's Gmail connector)

## What I did
1. Opted in to connector discovery and connected Gmail through Claude.
2. Asked Claude to find and summarize a recent email thread from my inbox.
3. Claude searched my inbox (`Gmail:search_threads`), picked a real recent thread
   ("Your Pro subscription is confirmed" from Anthropic), then fetched the full thread
   (`Gmail:get_thread`) to summarize it.

## Verification
I compared Claude's summary against the actual email body (fetched in full, not just the
search snippet) and confirmed it matched: payment charged, next renewal date Aug 18, 2026,
billing settings link included.

## Permission granted (one sentence)
I granted Claude read-only access to search and view my Gmail inbox (subject, sender, body) —
no send, delete, or modify permissions — and I would only need write access if I wanted Claude
to draft or send replies on my behalf, which I don't need for this workflow.

## Screenshot
(Add a screenshot of the connector authorization + the summarized thread, with the email
address/personal content blurred, before uploading to GitHub.)
