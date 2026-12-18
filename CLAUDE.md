# 10x-roadmap: instructions for Claude Code

You are building a Claude plugin, not a web app. The web app is parked. Skills and agents are the product.

## Read first
Build files (docs and evals) live in the private repo Parallel79/10x-roadmap-plugin-dev, cloned into `dev/` here (git-ignored). If `dev/` is missing: `git clone https://github.com/Parallel79/10x-roadmap-plugin-dev.git dev`.
1. `dev/docs/sources.md` for the roadmap and spec links, and `dev/docs/decisions.md` for what is already decided.
2. `dev/docs/build-order.md` for what to build next. Work top to bottom. Do not skip ahead.

## Hard rules (decided, do not reopen)
- The interviewer is opinionated, not exploratory. It opens with a draft and a recommendation. It never starts on a blank canvas and never asks standing questions like "what are your pain points".
- Questions are yes, no or pick-one, one at a time. The interviewer takes challenges and revises out loud.
- Every draft item carries a label: `peer pattern`, `guess about this firm`, `confirmed` or `revised`. A peer pattern needs a real source in `plugin/skills/10x-roadmap/peer-patterns/`. Never invent one.
- With almost nothing known, fall back to two questions: who you are and what you sell.
- Agent chain: intake, peer persona, briefing, interviewer, then librarian after sign-off.
- Blueprint has six sections: use cases, people and roles, systems and data, knowledge base, agents on a trust ladder (suggests, drafts, acts with approval, acts alone), governance. Plus gaps and one recommended first pilot with a measure.
- The librarian is the only agent that writes to the client's 10x Wiki. It runs only if the 10x Wiki MCP is connected, shows a plan, waits for a yes, is safe to repeat, creates structure and starter pages only, and acts on confirmed items only.
- The blueprint artifact never writes to the wiki. Its button sends a chat message that starts the librarian.
- Client-facing wording uses plain words. Open question: "knowledge base" or "memory bank". Until the owner decides, use "knowledge base" in anything the client reads.
- Client data stays in the client's own Claude. Nothing is sent to Parallel79.
- The plugin never depends on 10xUsecases (planned, see `dev/docs/10x-usecases-plan.md`). It must give a good draft from the bundled library plus web search alone. Build and test without the service.
- The peer persona may search the web for peer examples, with general terms only (industry, size, team, task). Never the client's name or anything they said. A found example counts only if the page was opened and names the firm.

## Layout
- The plugin is `plugin/`. Only that folder ships; the directory scans and installs nothing else. Everything the plugin reads must sit inside it.
- The agents (intake, peer persona, interviewer, librarian) are reference files in `plugin/skills/10x-roadmap/references/`, read by the skill in the main conversation. Not `agents/`: claude.ai chat ignores plugin agents, and three of the four talk to the client.
- This repo is public. Client names and client data go only in `dev/` (private), never in this repo. Commit build files from inside `dev/`.
- Check with `claude plugin validate . && claude plugin validate plugin --strict` before every commit that touches `plugin/`.

## How to work
- Test by running, not by reading. Each agent gets a scenario in `dev/evals/scenarios/` and you run it before calling it done.
- Real output beats invented content. Never use made-up company data in examples; use scenario files.
- Keep prompts short and concrete. A weaker model must be able to follow them.
- Small commits, one agent or skill per commit.

## Style
Plain language. No filler. Direct.
