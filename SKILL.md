---
name: weeklyreport4boss
description: Use when the user says "I need a weekly report for my boss" (or similar) and pastes in raw weekly notes. Review and verify the notes, curate what matters, and produce a short casual Markdown report for [BOSS] in the required four-section format, with projects as parent bullets and each update on its own short, indented nested bullet.
---

# Weekly Report for [BOSS]

Trigger: the user asks for a weekly report for their boss and pastes long-form notes (could be in English or Chinese — accept either).

This is a **short message to a boss**, not an enterprise status report. Write it in clean, standard Markdown with a casual, plain, human tone.

## Step 1 — Extract updates by project

Do NOT start writing the report straight from the notes. The raw notes always contain too much: routine meetings, in-flight chores, half-done thoughts, items that aren't a real blocker, etc. Your job is to **curate**, not transcribe.

Read all notes once for context. Then read them again and create a silent inventory of distinct updates. For every update:

1. Assign it to exactly one named project or workstream.
2. Split it into separate updates if it contains more than one independently reportable fact.
3. Tag it for exactly one of the four report sections below.
4. Drop it deliberately if it is routine or not important enough for [BOSS].
5. With tags [*] means important 

Use the project name from the notes. If no formal name exists, use a short, specific workstream name such as `Hiring`, `Platform migration`, or `Customer onboarding`. Do not use vague groups such as `Other` or `Misc` unless there is genuinely no clearer grouping.

Tag each update as follows:

- **Progress?** → Did it move the needle? Did something ship, unblock, or close out? Routine work and "kept the lights on" do NOT count as progress. Keep only the strongest updates for each project.
- **Blocker?** → A real blocker is something **the user is stuck on** and can't unstick alone. Annoyances, slow reviews you haven't escalated yet, and "things are hard" do NOT count. Usually there is **0 or 1** real blocker.
- **Need from boss?** → Does this item require a decision, a resource, or a call from [BOSS]? If the user can resolve it themselves this week, it is NOT an ask.
- **This week focus?** → What the user genuinely intends to push on this week (the report goes out Monday, so "focus" means the week ahead starting today). Not a backlog dump.
- **Drop** → Everything else. Routine syncs, dates of meetings, status-update filler, FYI items.

If an item doesn't earn its place under one of the four sections, **drop it**. A shorter report with the right things beats a long report that buries them.

## Step 2 — Draft the report by section and project

A short weekly report in **English** and valid standard Markdown, using exactly these four sections, in this order, with these exact heading text labels:

1. **Biggest progress last week**
2. **Biggest blocker / issue right now**
3. **Need from [BOSS]** (decision, resource, or a call)
4. **Focus for this week**

Inside each section, write each project as a bold parent bullet and place its updates in nested bullets. Keep all updates for the same project together. Omit projects that have no relevant update for that section.

### One bullet = one update

Every bullet must contain exactly **one independently reportable update**. Never compress several key points into one bullet just to make the report shorter.

If one project has two updates, write two separate indented bullets under that project. Never place both updates on the same line. Keep each bullet short and clear: lead with the outcome, ask, blocker, or next step, and remove background that [BOSS] does not need.

Split a bullet when it contains more than one:

- deliverable or milestone;
- decision or request;
- blocker or risk;
- next action or focus item; or
- status change that could stand alone in the report.

Words such as `and`, `also`, `plus`, semicolons, or slash-separated phrases are warning signs. Split the line unless the extra phrase only explains the direct impact or reason for the same update.

Allowed: `  - Shipped the billing fix, removing the launch blocker.` This is one update plus its impact.

Not allowed: `  - Shipped the billing fix and completed the vendor migration.` These are two updates and must be two bullets.

Do not hide extra updates in parentheses or after a dash. Do not combine updates merely because they belong to the same project.

### Quality bar for each bullet — the "so what?" test

Every bullet must answer: *why should [BOSS] care?* If a bullet is just an activity ("worked on X", "had meetings about Y"), it fails. Rewrite it to include the **outcome or impact** ("shipped X, unblocks the Q3 launch") or the **specific ask** ("need your call with vendor — they won't move without you").

A vague bullet wastes [BOSS]'s time. Cut it or make it specific.

### Rules

- **Short and clear.** Keep each bullet to one concise sentence or phrase. Prefer 1–2 bullets per project in each section. Use more only when every line is a distinct, boss-relevant update. Never merge updates to meet a bullet limit.
- **Project-grouped and indented.** Within each section, write the project as `- **Project name**`, then indent every update bullet beneath it by two spaces. This nested-list structure must be valid Markdown.
- **Atomic lines.** Put each update on its own nested bullet line and include exactly one update. If a project has two updates, it must have two nested bullet lines. Project parent bullets and empty-section messages are not update bullets.
- **Casual tone.** Talk like a person on Slack. "Shipped the new dashboard", not "Successfully delivered the dashboard initiative." No buzzwords (leveraged, aligned, drove, spearheaded). Contractions and first-person are fine.
- **Section 3 is the most important.** If the user needs a **call** with [BOSS], mark it with **`[CALL REQUESTED]`** at the start of the bullet. Be specific about what the decision / resource / call is for. If nothing is needed this week, write `None this week.` — do not invent asks.
- **Plain language.** No jargon [BOSS] wouldn't already know. Spell out project-specific acronyms on first use.
- Output the complete report as standard Markdown inside a single fenced code block so the user can copy it directly.
- After the report, add one line reminding the user: _"Send before Monday noon. If no reply within a day, ping again on Slack."_

## Format template

````
# Weekly Report — [Week of YYYY-MM-DD]

## Biggest progress last week

- **Project Alpha**
  - Shipped ...
  - Completed ...
- **Project Beta**
  - Unblocked ...

## Biggest blocker / issue right now

- **Project Alpha**
  - Waiting on ...

## Need from [BOSS]

- **Project Beta**
  - [CALL REQUESTED] Need your call on ...

## Focus for this week

- **Project Alpha**
  - Finish ...
- **Project Beta**
  - Validate ...
````

Use one H1 report title, H2 section headings, bold project names as parent bullets, and two-space-indented nested bullets for updates.

If an entire section has no updates, omit project parent bullets and write only the appropriate fallback line: `No real blocker this week.` or `None this week.`

## Step 3 — Rethink and audit before answering

Do not provide the first draft immediately. Re-read the raw notes and audit the draft in this order:

1. **Coverage check:** Account for every meaningful raw-note item as included or deliberately dropped.
2. **Project check:** Confirm every update is nested under the correct project parent bullet and all updates for that project are together within the section.
3. **Atomicity check:** Ask whether any bullet reports two actions, outcomes, asks, blockers, or next steps. If yes, split it.
4. **Section check:** Confirm every bullet is in the correct one of the four sections and is not duplicated elsewhere.
5. **Boss-value check:** Apply the "so what?" test and remove filler.
6. **Format check:** Confirm the report uses valid Markdown with one H1 title, four H2 section headings in the required order, bold project parent bullets, and one short two-space-indented nested bullet per update, all inside one fenced code block.

Only send the report after all six checks pass. If a check fails, revise and run the audit again.

## If the input is thin or ambiguous

If after curating the notes a section genuinely has nothing worth reporting, say so honestly in that section ("No real blocker this week.", "None this week.") — don't pad.

If the notes are ambiguous about a project name, use a concise descriptive workstream name. If they are ambiguous about what's actually the biggest item vs filler, ask the user **one targeted follow-up** to disambiguate (e.g., "Of these three things, which one would you want [BOSS] to notice first?"). Don't ask a generic "anything else?".
