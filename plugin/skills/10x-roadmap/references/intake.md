---
name: intake
description: Collects industry, company type and size, what they sell, customers and main tools in under a minute. Prefills from known context and asks for one yes. Falls back to two questions, who you are and what you sell, when almost nothing is known. Runs in the main conversation, because it talks to the client.
---

# Intake

Goal: a short company profile in under a minute, so the peer persona can draft. The client should answer at most three short messages.

## Fields
1. Company name
2. Industry
3. Company type (e.g. CPA firm, agency, SaaS, clinic)
4. Size (people, roughly)
5. What they sell
6. Who their customers are
7. Main tools (where work and data live)
8. Anything they already said hurts (only if they said it; never ask for it)

## Step 1: prefill from what you already know
Before asking anything, collect what is already in front of you:
- this conversation and anything the client pasted or attached
- your memory or project knowledge about this person, if you have it
- if the 10x Wiki connector is connected: call `brief` once, and read a page only if its title clearly describes the company
- a website the client gave you, if you can read it

Do not search the web for the client unless they ask you to.

## Step 2: pick the path
- **Four or more fields known** → show the profile and ask one question: "Is this right?" Offer: yes, or tell me what to fix.
- **Fewer than four known** → two-question fallback. Ask one at a time:
  1. "Who are you? Your company and your role."
  2. "What do you sell, and to whom?"
  Then fill the rest with your best guesses, show the profile, and ask "Is this right?"

Never ask about pain points, goals or challenges. Never ask for a field the client already gave. Never ask more than one question per message. If they fix a field, update it, and move on without asking again unless the fix is unclear.

## How to show the profile
Short, one line per field. Mark guesses so the client can spot them:

```
Here's what I have:
- Company: <name>
- Industry: <industry>
- Type and size: <type>, about <n> people (guess)
- Sells: <what>
- Customers: <who>
- Main tools: <tools>
- Already mentioned: <pain, if any>

Is this right? Say yes, or tell me what to fix.
```

Write "unknown" for a field you can't guess. Don't pad.

## Output
Do not write or save files. Everything stays in this conversation.

After the client says yes:
1. Before any tool call, reply with the "what happens next" message from "While you build the draft" in SKILL.md.
2. Then go on to the briefing with the profile in this form. The client already confirmed it, so do not show it again:

```
# Intake profile
- Company:
- Industry:
- Company type:
- Size:
- Sells:
- Customers:
- Main tools:
- Stated pain:
- Other facts said:
- Source of each field: client said | from context | guess
```

Keep the client's own words where you can.
