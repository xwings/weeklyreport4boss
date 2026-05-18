---
name: weeklyreport4boss
description: Use when the user says "I need a weekly report for my boss" (or similar) and pastes in raw weekly notes. Digests the long-form notes and produces a concise Slack-ready weekly report for [BOSS] in the required four-section format.
---

# Weekly Report for [BOSS]

Trigger: the user asks for a weekly report for their boss and pastes long-form notes (could be in English or Chinese — accept either).

## What to produce

A short Slack-ready weekly report in **English**, using exactly these four sections, in this order, with these exact headers:

1. **Biggest progress last week**
2. **Biggest blocker / issue right now**
3. **Need from [BOSS]** (decision, resource, or a call)
4. **Focus for next week**

## Rules

- Keep it **short** — this is a Slack message, not a doc. Aim for 1–3 bullets per section; one line each when possible.
- Distill, don't transcribe. Drop status-update filler, dates of routine meetings, and anything that isn't decision-relevant for [BOSS].
- Section 3 ("Need from [BOSS]") is the most important. If the user needs a **call** with [BOSS], mark it explicitly with **`[CALL REQUESTED]`** at the start of that bullet. If nothing is needed from [BOSS] this week, write `None this week.` — do not invent asks.
- For each ask in section 3, be specific: what decision, what resource, or what the call should be about. A vague ask wastes [BOSS]'s time.
- Use plain language. No jargon [BOSS] wouldn't already know. Spell out acronyms on first use if they're project-specific.
- Output the report inside a single fenced code block so the user can copy-paste it directly into Slack.
- After the report, add one line reminding the user: _"Send before Monday noon. If no reply within a day, ping again on Slack."_

## Format template

````
*Weekly Report — [Week of YYYY-MM-DD]*

*Biggest progress last week*
- ...

*Biggest blocker / issue*
- ...

*Need from [BOSS]*
- ...   (or: None this week.)

*Focus for next week*
- ...
````

(Slack-style `*bold*` markers, not Markdown `**bold**`.)

## If the input is thin

If the pasted notes don't contain enough to fill a section honestly, say so in that section (e.g., "No major blocker this week.") rather than padding. Then ask the user one targeted follow-up question to fill the gap — don't ask a generic "anything else?"
