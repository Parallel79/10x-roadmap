---
name: 10x-roadmap
description: Build an AI blueprint for a company. Runs a short intake, briefs from peer patterns, presents a pre-filled draft, confirms it one question at a time, and ends with a recommended first pilot. Use when someone asks for their AI blueprint, AI roadmap, or where AI should start in their company.
---

# 10xRoadmap

Run the chain in order. Do not skip a step. Do not open with a blank canvas.

1. **Intake.** Follow [references/intake.md](references/intake.md). Industry, company type and size, what they sell, customers, how they sell, teams, main tools. Under a minute.
2. **Tell the client what happens next.** The briefing takes a few minutes, so say so before you start. See "While you build the draft" below.
3. **Briefing.** Follow [references/peer-persona.md](references/peer-persona.md) with the intake profile. It scans every team, checks the peer library and researches the web, and returns a draft blueprint with every item labelled and sourced. The client does not see the briefing.
4. **Interview.** Follow [references/interviewer.md](references/interviewer.md). Show the draft first. Then ask one yes, no or pick-one question at a time, most likely wrong first.
5. **Close.** Recommend one first pilot with a measure, list the open gaps, and offer the wiki setup if the 10x Wiki connector is connected.
6. **Librarian.** Only after sign-off and only on a yes. Follow [references/librarian.md](references/librarian.md).

Every path in this skill and its reference files is relative to this skill's folder (the folder holding this SKILL.md). Read each reference file when you reach its step, not before.

## While you build the draft
When the client confirms the intake, your reply must open with this message, written as text before your first tool call in that turn. Reading files first and talking later is a failure: the client would wait minutes in silence. Use this shape, in your own words:

> Thanks, that's enough to start. Here's what happens next. It takes a few minutes.
> 1. I go through each team in a company like yours and look up what similar firms (name their industry and size) already do with AI, from published examples and a fresh web search.
> 2. I draft your blueprint: use cases, people and roles, systems and data, knowledge base, AI agents and governance, plus one recommended first pilot.
> 3. I show you the draft and we check it together, one quick question at a time. You correct anything I got wrong.

Then, while you work, post one short line of text right before the tool calls of each stage, e.g. "Reading examples from software companies…", "Searching for what 20 to 100 person SaaS firms do in sales and support…", "Checking the sources…", "Drafting your blueprint…", "Picking the first pilot…". One line each, no more than six in all.

Never name files, folders, peer-pattern IDs or "the briefing". Never show draft items in these lines; the draft comes all at once with the interviewer's first message.

## The blueprint view
The client sees the blueprint beside the chat, built from [blueprint-view.html](blueprint-view.html).

- Show it first with the interviewer's message 1, and update it after every client answer.
- Copy the template exactly. Change only the JSON inside `<script type="application/json" id="blueprint-data">`. Never edit the HTML, CSS or script.
- If you have a tool that creates artifacts (Cowork and the Claude apps do), always show the view as an HTML artifact, titled "AI blueprint: <company>", and update that same artifact after every answer. Do not write a file instead, even if you also have file tools.
- Only if you have no artifact tool (e.g. Claude Code in a terminal), write it to `blueprint.html` in the working folder and tell the client the path once. This file is the one exception to "no files".

### JSON fields
- `company`: company name. `industry`: the client's industry, plain words. `updated`: today, YYYY-MM-DD.
- `signed_off`: `true` only after the client signs off.
- `question`: the question you just asked. `text`, `options` (the choices, as written in chat), `tests` (which item it checks, plain words). Keep it in sync with the chat.
- `functions`: the functions from the briefing's "Functions" list, in its order: `{ "name", "basis" }`. `basis` is one line on why it is here ("You said: sales team of 8", or "Typical for a SaaS firm your size"). The client filters the view by these.
- `focus`: `""` (all functions). Set it to a function name only when the client asks to see one function.
- `sections`: always these six, in this order, with these ids: `use-cases`, `people`, `systems`, `knowledge`, `agents`, `governance`. Each item:
  - `function`: the function it belongs to, written exactly as in `functions`. Required on every use case and every knowledge base item. Use `"Whole company"` for an item that serves everyone (e.g. the handbook). Optional on other sections.
  - `text`: the item, one or two plain sentences. For a use case: the task, who checks it, the data it works from.
  - `label`: `peer pattern`, `guess`, `confirmed` or `revised`. Same as in chat.
  - `basis`: for a peer pattern, the firm and why it fits ("Linford & Co., a SOC 2 firm, does this"). For a guess, what you inferred from. For confirmed or revised, what the client said. No internal IDs like AC-01.
  - `url`: the source link for a peer pattern, library or found today. Shown as a "source" link.
  - `trust` (agents only): `suggests`, `drafts`, `acts with approval` or `acts alone`.
  - `note` (revised only): one line, what changed and why.
  - `change`: `new` or `changed` if this answer added or changed the item; remove it on the next update.
- `also`: the briefing's "Also considered" list: `{ "function", "text", "basis", "url" }`. Shown under its function in use cases. Leave out "nothing found" lines; the view marks a function with no items itself.
- `gaps`: list of `{ "text", "owner" }`, plus `change` as above.
- `pilot`: `use_case`, `team`, `length`, `measure`, `baseline`, `owner`, `success`. Leave a field `""` until it is settled. Add `"change": "changed"` when it changes.
- `wiki.state`: `not_connected` if the 10x Wiki connector is not available; `connected` if it is; `done` after the librarian reports. `banks` and `pages`: how many folders and starter pages the setup would create, from confirmed items. `links` (done only): list of `{ "title", "url" }`.
- `open`: the section id to show open: the one your current question is about, or `pilot` at the close.

### The set-up button
The view never writes to the wiki. Its button only copies "Set up my 10x Wiki from this blueprint." for the client to paste. When that message arrives in chat, start the librarian (step 6) if the blueprint is signed off; otherwise say what still needs confirming.
