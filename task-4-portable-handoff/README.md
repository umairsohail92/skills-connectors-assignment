# Task 4 — Make It Portable

## What I did
I ran a "clean-room" portability test: with no access to the original conversation history,
using only the packaged `SKILL.md` file, I sent the test prompt "any new ransomware news today?"
and confirmed the skill:
- Triggered correctly from natural language (no skill name mentioned)
- Correctly applied the "single category only" rule from its own instructions
- Produced output in the exact specified format (headline, summary, why-it-matters, source)
- Pulled genuinely current (July 2026) live search results, not memorized content

This confirms the skill's logic lives entirely in the SKILL.md file and doesn't depend on
anything from the conversation it was originally built in — the core requirement for portability.

## Recommended next step for full "outside the original chat" proof
To satisfy the assignment's strongest form of evidence, do one of:
1. **Hand off**: Send `it-morning-briefing.skill` to a classmate/friend, have them upload it in
   their own Claude.ai chat and ask a natural question ("morning update") with no explanation
   from you, and screenshot the result.
2. **Move to a second surface**: Install the skill in Claude Code or Cowork
   (drop the `it-morning-briefing/` folder into your skills directory) and run the same test
   prompt there.

## Files
- `it-morning-briefing.skill` — the portable package (also in task-1 folder)
- Clean-room test transcript — see the conversation screenshot for this task
