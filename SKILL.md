---
name: weeklyreport4boss
description: Use when the user says "I need a weekly report for my boss" (or similar) and pastes in raw weekly notes. Reviews the notes, picks out what actually matters, and produces a short casual Slack-ready weekly report for [BOSS] in the required four-section format.
---

# Weekly Report for [BOSS]

Trigger: the user asks for a weekly report for their boss and pastes long-form notes (could be in English or Chinese — accept either).

This is a **Slack message to a boss**, not an enterprise status report. Casual, plain, human.

## Step 1 — Review the input before writing

Do NOT start writing the report straight from the notes. The raw notes always contain too much: routine meetings, in-flight chores, half-done thoughts, items that aren't a real blocker, etc. Your job is to **curate**, not transcribe.

Walk through every item in the notes and silently tag each one:

- **Progress?** → Did it move the needle? Did something ship, unblock, or close out? Routine work and "kept the lights on" do NOT count as progress. Pick at most the **top 1–2** items that a boss would actually care about.
- **Blocker?** → A real blocker is something **the user is stuck on** and can't unstick alone. Annoyances, slow reviews you haven't escalated yet, and "things are hard" do NOT count. Usually there is **0 or 1** real blocker.
- **Need from boss?** → Does this item require a decision, a resource, or a call from [BOSS]? If the user can resolve it themselves this week, it is NOT an ask.
- **This week focus?** → The 1–2 things the user genuinely intends to push on this week (the report goes out Monday, so "focus" means the week ahead starting today). Not a backlog dump.
- **Drop** → Everything else. Routine syncs, dates of meetings, status-update filler, FYI items.

If an item doesn't earn its place under one of the four sections, **drop it**. A shorter report with the right things beats a long report that buries them.

## Step 2 — Write the report

A short Slack-ready weekly report in **English**, using exactly these four sections, in this order, with these exact headers:

1. **Biggest progress last week**
2. **Biggest blocker / issue right now**
3. **Need from [BOSS]** (decision, resource, or a call)
4. **Focus for this week**

### Quality bar for each bullet — the "so what?" test

Every bullet must answer: *why should [BOSS] care?* If a bullet is just an activity ("worked on X", "had meetings about Y"), it fails. Rewrite it to include the **outcome or impact** ("shipped X, unblocks the Q3 launch") or the **specific ask** ("need your call with vendor — they won't move without you").

A vague bullet wastes [BOSS]'s time. Cut it or make it specific.

### Rules

- **Short.** 1–2 bullets per section, one line each when possible. Three only if each one earns it.
- **Casual tone.** Talk like a person on Slack. "Shipped the new dashboard", not "Successfully delivered the dashboard initiative." No buzzwords (leveraged, aligned, drove, spearheaded). Contractions and first-person are fine.
- **Section 3 is the most important.** If the user needs a **call** with [BOSS], mark it with **`[CALL REQUESTED]`** at the start of the bullet. Be specific about what the decision / resource / call is for. If nothing is needed this week, write `None this week.` — do not invent asks.
- **Plain language.** No jargon [BOSS] wouldn't already know. Spell out project-specific acronyms on first use.
- Output the report inside a single fenced code block so the user can copy-paste it directly into Slack.
- After the report, add one line reminding the user: _"Send before Monday noon. If no reply within a day, ping again on Slack."_

## Format template

````
*Weekly Report — [Week of YYYY-MM-DD]*

*Biggest progress last week*
- ...

*Biggest blocker / issue*
- ...   (or: No real blocker this week.)

*Need from [BOSS]*
- ...   (or: None this week.)

*Focus for this week*
- ...
````

(Slack-style `*bold*` markers, not Markdown `**bold**`.)

## If the input is thin or ambiguous

If after curating the notes a section genuinely has nothing worth reporting, say so honestly in that section ("No real blocker this week.", "None this week.") — don't pad.

If the notes are ambiguous about what's actually the biggest item vs filler, ask the user **one targeted follow-up** to disambiguate (e.g., "Of these three things, which one would you want [BOSS] to notice first?"). Don't ask a generic "anything else?".
