---
name: 10x-usecases
description: Build an AI blueprint for a company. Runs a short intake, shows what similar firms already do with AI, by function, from Parallel79's curated 10xUsecases library, lets the client pick use cases from it, asks for the problem slowing them down most, then builds and confirms the blueprint one question at a time and ends with a recommended first pilot. Use when someone asks for their AI blueprint, AI roadmap, or where AI should start in their company, or pastes a message from usecases.10xwiki.com that names 10xUsecases use case IDs (such as SA-26) or entry links.
---

# 10xUsecases

Run the chain in order. Do not skip a step.

## Starting from picked use cases
The client may arrive from the 10xUsecases website with a message like "Build my AI roadmap, starting with SA-26: <title> (https://usecases.10xwiki.com/entries/SA-26)". Before step 1, collect the use cases it names:
- every ID of the form two capital letters, a dash and a number (`SA-26`, `AC-07`), and every `usecases.10xwiki.com/entries/<ID>` link. Several are fine; list each ID once.
- These are the client's **pre-picked** use cases. Keep the list for the research (step 3) and the blueprint (step 5).
- Run the intake (step 1) as usual; the use cases do not replace it. Don't ask about anything the message already makes clear. A picked use case's industry is not the client's industry: never fill the industry from it.
- Don't look the IDs up yet and don't show them; the research does that.

1. **Intake.** Follow [references/intake.md](references/intake.md). Industry, company type and size, what they sell, customers, how they sell, teams, main tools. Under a minute.
2. **Tell the client what happens next.** The research takes a few minutes, so say so before you start. See "While you research" below.
3. **Research.** Follow [references/peer-persona.md](references/peer-persona.md) with the intake profile and the pre-picked IDs, if any. It scans every function against the 10xUsecases library and returns what similar firms do with AI today, every use case sourced. The client does not see this text in chat; it only feeds the research view.
4. **Show the research and ask for the problem.** Follow [references/interviewer.md](references/interviewer.md), "Message 1". The research view goes beside the chat; the client picks use cases from it. Then one question: the problem slowing them down most.
5. **Build and confirm the blueprint.** Interviewer, "Message 2" onwards. The blueprint holds only what the client picked and what their problem needs. Then one yes, no or pick-one question at a time.
6. **Close.** Recommend one first pilot with a measure, list the open gaps, and offer the wiki setup if the 10x Wiki connector is connected.
7. **Librarian.** Only after sign-off and only on a yes. Follow [references/librarian.md](references/librarian.md).

Every path in this skill and its reference files is relative to this skill's folder (the folder holding this SKILL.md). Read each reference file when you reach its step, not before.

## While you research
When the client confirms the intake, your reply must open with this message, written as text before your first tool call in that turn. Reading files first and talking later is a failure: the client would wait minutes in silence. Use this shape, in your own words:

> Thanks, that's enough to start. Here's what happens next. It takes a few minutes.
> 1. I go through each function in a company like yours and look up what similar firms (name their industry and size) already do with AI, from Parallel79's library of published, checked examples.
> 2. I show you that research beside the chat, by function, with a source for each. You pick what fits you.
> 3. We build your blueprint from what you picked and the problem that's slowing you down most, then check it together, one quick question at a time.

Then, while you work, post one short line of text right before the tool calls of each stage, e.g. "Reading examples from software companies…", "Matching what 20 to 100 person SaaS firms do in sales and support…", "Writing up the research…". One line each, no more than five in all.

Never name files, folders, peer-pattern IDs or "the research step". Never show use cases in these lines; they come all at once in the research view.

## Two views
The client sees two views beside the chat. Each is built from a template in this folder:
- **Research** ([research-view.html](research-view.html)): what companies like theirs do, by function. The client ticks use cases and presses "Add to my blueprint", which copies a message for them to paste in chat. Title: "AI research: <company>". Created at step 4. Updated only to mark what is in the blueprint.
- **Blueprint** ([blueprint-view.html](blueprint-view.html)): their own plan, built from what they picked and their problem. Title: "AI blueprint: <company>". Created at step 5, updated after every answer. Only this view has the 10x Wiki button.

For both:
- Copy the template exactly. Change only the JSON inside its `<script type="application/json">` block. Never edit the HTML, CSS or script.
- If you have a tool that creates artifacts (Cowork and the Claude apps do), always show each view as its own HTML artifact, and update that same artifact. Never replace the research with the blueprint. Do not write files instead, even if you also have file tools.
- Only if you have no artifact tool (e.g. Claude Code in a terminal), write them to `research.html` and `blueprint.html` in the working folder and tell the client each path once. These files are the one exception to "no files".

### Research JSON fields
- `company`, `industry` (plain words), `profile` (one line: size, customers, how they sell), `updated` (today, YYYY-MM-DD).
- `research`: one line, e.g. "10xUsecases library, 135 examples read, 22 kept".
- `functions`: the research's Functions list, in its order: `{ "name", "basis" }`. `basis`: why it is here ("You said: sales team of 8", or "Typical for a SaaS firm your size").
- `focus`: `""` (all functions).
- `items`: every use case in the research, numbered from 1 in the order they appear: `{ "n", "function", "title", "text", "checked_by", "works_from", "tool", "result", "fit", "basis", "url" }`.
  - `function`: exactly as in `functions`. `title`: the short title. `text`: the task.
  - `fit`: `close`, `partial` or `far`.
  - `basis`: the firm, its size and year, "vendor claim" if so. No internal IDs like AC-01. `url`: the source link from the research.
  - `in_blueprint`: `true` for every research use case that is in the blueprint, whether the client picked it or you used it for their problem. `false` again if it is dropped. Update the research view whenever this changes. Pre-picked use cases are `true` from the start: the view shows them ticked, and they go into the blueprint as picks.
  - Leave out "nothing found" lines; the view marks an empty function itself.
- Keep each item's `n` fixed. The client's "Add to my blueprint" message names items as "#<n> <title>".

### Blueprint JSON fields
- `company`: company name. `industry`: the client's industry, plain words. `updated`: today, YYYY-MM-DD.
- `signed_off`: `true` only after the client signs off.
- `problem`: the problem slowing the client down most, in their words. `""` until they say it. Shown at the top as where the blueprint starts.
- `question`: the question you just asked. `text`, `options` (the choices, as written in chat), `tests` (which item it checks, plain words). Keep it in sync with the chat.
- `functions`: the same list as in the research view. The view opens on a card for each function that has a use case; the rest are listed as "No use case yet".
- `focus`: `""` (the overview of all functions). Set it to a function name to open that function; do it when your current question is about one function.
- `sections`: always these six, in this order, with these ids: `use-cases`, `people`, `systems`, `knowledge`, `agents`, `governance`. Each item:
  - `function`: the function it belongs to, written exactly as in `functions`. Required on every use case and every knowledge base item. Use `"Whole company"` for an item that serves everyone (e.g. the handbook). Optional on other sections.
  - Use cases only: `id` (short, lowercase, e.g. `screening`) and `title` (2 to 5 words). Every use case gets both.
  - `use_case` (agents, knowledge, systems, governance, people): the `id` of the use case the item serves, or a list of ids if it serves several. This puts the item on that use case's card. Set it on every agent and on every item that exists for one use case. Leave it out for an item that serves a whole function (it then shows under that function) or the whole company.
  - `text`: the item, one or two plain sentences. For a use case: the task, then `Checked by: …`, `Works from: …`, `Tool: …`, `Result: …` as in the research; the view turns those four into a fact list.
  - `label`: `peer pattern`, `guess about this firm`, `confirmed` or `revised`. Same as in chat. A use case the client picked from the research is `confirmed`.
  - `basis`: for a peer pattern, the firm and why it fits ("Linford & Co., a SOC 2 firm, does this"). For a guess, what you inferred from. For confirmed or revised, what the client said or picked ("You picked this. Day AI, 25 people, does it."). No internal IDs like AC-01.
  - `url`: the source link for a peer pattern, from its library entry. Shown as a "source" link.
  - `trust` (agents only): `suggests`, `drafts`, `acts with approval` or `acts alone`.
  - `note` (revised only): one line, what changed and why.
  - `change`: `new` or `changed` if this answer added or changed the item; remove it on the next update.
- `gaps`: list of `{ "text", "owner" }`, plus `change` as above.
- `pilot`: `use_case`, `use_case_id` (the use case's `id`; marks it "first pilot" on its card), `team`, `length`, `measure`, `baseline`, `owner`, `success`. Leave a field `""` until it is settled. Add `"change": "changed"` when it changes.
- `wiki.state`: `not_connected` if the 10x Wiki connector is not available; `connected` if it is; `done` after the librarian reports. `banks` and `pages`: how many folders and starter pages the setup would create, from confirmed items. `links` (done only): list of `{ "title", "url" }`.
- No `open` field: the view opens on `focus`.

### The set-up button
The view never writes to the wiki. Its button only copies "Set up my 10x Wiki from this blueprint." for the client to paste. When that message arrives in chat, start the librarian (step 7) if the blueprint is signed off; otherwise say what still needs confirming.

### The add button
The research view never changes the blueprint. Its button only copies "Add to my blueprint: #<n> <title>; …" for the client to paste. When that message arrives in chat:
- No blueprint yet: it is the reply to the interviewer's message 1. Go to Message 2.
- Blueprint exists: follow "Adding from the research" in the interviewer.
Items written as "#<n>" or by title are adds. A bare number is an answer to your current question, unless you just showed the research as a numbered list in chat.
