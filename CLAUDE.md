# 10xRoadmap: instructions for Claude Code

You are building a Claude plugin, not a web app. The web app is parked. The skill and its reference files are the product.

This repo is public. Never write client names or client data here. They go only in `dev/` (private).

## Read first
Build files (docs and evals) live in the private repo Parallel79/10x-roadmap-plugin-dev, cloned into `dev/` here (git-ignored). If `dev/` is missing: `git clone https://github.com/Parallel79/10x-roadmap-plugin-dev.git dev`.
1. "Where we are" below.
2. `dev/docs/decisions.md` for what is decided, `dev/evals/results.md` for every test run and what it taught.
3. `dev/docs/sources.md` for the roadmap and spec links.

## Where we are (18 Dec 2026)
- **Shipped:** v0.2.1, public at Parallel79/10x-roadmap. Install: `/plugin install 10x-roadmap --marketplace Parallel79/10x-roadmap`. Runs as `/10x-roadmap`. Display name 10xRoadmap. Not yet submitted to the Claude directory.
- **Built:** the skill (`plugin/skills/10x-roadmap/SKILL.md`), four reference files (intake, peer persona, interviewer, librarian), the blueprint view (`blueprint-view.html`), a bundled peer library of 88 sourced entries (audit and compliance, B2B SaaS, e-commerce and distribution, people ops), live web research, and the librarian for the 10x Wiki.
- **Build order:** steps 1 to 8 done (see `dev/docs/build-order.md`). Still open from step 8: Shahed plays the audit-firm practice scenario himself before that client sees it.
- **Tested:** five practice scenarios in `dev/evals/scenarios/` (an audit firm, two B2B SaaS firms, an e-commerce distributor, a property manager with no library file). All pass in Claude Code. The librarian passed on a stand-in server and on a real 10x Wiki.
- **In progress elsewhere:** the library expansion (phase 0 of 10xUsecases) runs in its own private repo, Parallel79/10x-usecases. Plan: `dev/docs/10x-usecases-plan.md`.

### Next
1. Shahed re-checks v0.1.2 to v0.2.1 in Cowork: progress messages, the artifact, the short chat, the deeper research, the new name.
2. A thoroughness test across all scenarios, graded on: every team scanned, close-fit sources, concrete use cases.
3. Pull the expanded library into `peer-patterns/` when 10x-usecases exports it (index plus detail files per team), and update the persona to read indexes first.
4. Directory submission: see open decisions.

### Open decisions (Shahed)
- When to submit to the directory: now, or after 10xUsecases phase 1.
- Before the first portal save: the final icon (it is taken once), the license (AGPL-3.0-only today), the data handling answers.
- "Knowledge base" or "memory bank" in client-facing text.
- At sign-off: does one yes confirm every item, or does the interviewer first walk the unconfirmed sections?
- Briefings run long (about 1,600 words against a 1,500 limit).

## Hard rules (decided, do not reopen)
- The interviewer is opinionated, not exploratory. It opens with a draft and a recommendation. It never starts on a blank canvas and never asks standing questions like "what are your pain points".
- Questions are yes, no or pick-one, one at a time. The interviewer takes challenges and revises out loud.
- Every draft item carries a label: `peer pattern`, `guess about this firm`, `confirmed` or `revised`. A peer pattern needs a real source: an entry in `plugin/skills/10x-roadmap/peer-patterns/`, or a page found today that was opened, names the firm and gives a quote. Never invent one.
- With almost nothing known, fall back to two questions: who you are and what you sell.
- Chain: intake, then tell the client what happens next, then the peer persona's briefing, then the interviewer, then the librarian after sign-off.
- Blueprint has six sections: use cases, people and roles, systems and data, knowledge base, agents on a trust ladder (suggests, drafts, acts with approval, acts alone), governance. Plus gaps, also considered, and one recommended first pilot with a measure, baseline and owner.
- The librarian is the only agent that writes to the client's 10x Wiki. It runs only if the 10x Wiki MCP is connected, shows a plan, waits for a yes, is safe to repeat, creates structure and starter pages only, and acts on confirmed items only.
- The blueprint artifact never writes to the wiki. Its button sends a chat message that starts the librarian.
- Client-facing wording uses plain words. Until decided, say "knowledge base" in anything the client reads.
- Client data stays in the client's own Claude. Nothing is ever sent to Parallel79.
- The peer persona may search the web with general terms only (industry, size, team, task). Never the client's name or anything they said.
- The plugin never depends on 10xUsecases. It must give a good draft from the bundled library plus web search alone. 10xUsecases will be read-only: the plugin fetches one industry's list and matches locally.

## Layout
- The plugin is `plugin/`. Only that folder ships; the directory scans and installs nothing else. Everything the plugin reads must sit inside it. Paths in the skill are relative to the skill folder.
- The four agents are reference files in `plugin/skills/10x-roadmap/references/`, read by the skill in the main conversation. Not `agents/`: claude.ai chat ignores plugin agents, and three of the four talk to the client.
- Root files: `.claude-plugin/marketplace.json` (install from this repo), `README.md` (for developers), this file. The user-facing README is `plugin/README.md`.
- Before every commit that touches `plugin/`: `claude plugin validate . && claude plugin validate plugin --strict`, and bump `version` in `plugin/.claude-plugin/plugin.json`. Installed copies (Cowork included) only update when the version changes.
- Commit build files (results, scenarios, decisions) from inside `dev/`.
- This repo started fresh on 18 Dec 2026 so no client data is in its history. The full old history is in the private repo Parallel79/10x-roadmap-plugin (git remote `archive`). Never push old-history branches to `origin`.

## How to work
- Test by running, not by reading. Every change gets a scenario run before it is called done. Record the result in `dev/evals/results.md`, including failures.
- Real output beats invented content. Never use made-up company data in examples; use scenario files.
- Keep prompts short and concrete. A weaker model must be able to follow them.
- Small commits, one change per commit.

### Test harness
- Run the skill headless from a fresh temp folder per scenario, so runs don't share files:
  `claude -p --strict-mcp-config --mcp-config '<json>' --permission-mode bypassPermissions --plugin-dir <repo>/plugin --output-format stream-json --verbose "/10x-roadmap <first message>" < /dev/null`
  Continue a conversation with `-r <session_id>` (from the last stream-json line). Read tool calls and text from the stream to check order, searches and files.
- To test one reference alone, pass it with `--append-system-prompt "$(cat <file>)"` and give the skill folder path.
- Stand-in servers in `dev/evals/harness/mock-10x-wiki/`: `server.mjs` (10x Wiki, for the librarian) and `artifact-server.mjs` (an artifact panel, since `claude -p` has none). Point `--mcp-config` at them.
- Check the view: the HTML outside the `blueprint-data` JSON must equal the template, and no internal IDs (AC-, SA-, EC-, PO-) may appear. Screenshot with headless Chrome (`--headless=new --screenshot`; minimum width is 500px).
- Write scenario scripts carefully: a scripted "yes" can land on a different question than you meant.
- Cowork can't run headless. Driving the Claude desktop app needs the foreground and takes over the user's screen, so ask first. Better: Shahed installs and runs it, and you read the window through the accessibility tree.

## What we learned
### About the platform
- Directory submissions go through claude.ai/directory/manage (Plugin bundle: GitHub repo plus plugin folder), not a pull request. The repo must be public to publish. The plugin name is permanent. The icon is taken once, at the first portal save.
- A skill whose name matches the plugin runs as `/<plugin-name>`.
- A `CLAUDE.md` at a plugin's root is not loaded. Plugin agents are ignored in claude.ai chat. Files outside the plugin folder don't ship.
- A plugin can bundle a remote MCP server, but in Cowork and claude.ai the user must connect it from the plugin's Connectors page. A remote service means a privacy policy link is required, and everything sent must be disclosed in the README.
- The 10x Wiki MCP can't create memory banks or set roles. The librarian creates folders and starter pages in existing banks, and gives the admin a checklist for the rest.

### About the prompts
- Ordering rules get skipped unless they are explicit and placed where the model is at that moment. "Before any tool call, send this message" in the intake hand-off worked; a general note did not.
- Caps need hard wording and a self-check ("never more than five; the rest go to Also considered").
- A peer pattern drifts beyond its source unless told to split: the covered part is the peer pattern, the extra is a guess.
- A small library shaped by the test scenarios gives thin drafts. Scanning every team, plus web research with an opened-page rule, fixed it.
- When an artifact shows the draft, keep the chat short (under 80 words). Repeating the draft in chat feels heavy.
- Long steps need a "here's what happens next" message and short progress lines, or the client waits in silence.
- A baseline of 0% is useless. The baseline is how the work goes today, without AI.
- If the client named areas, every area gets a use case and the pilot stays in one of them.

## Style
Plain language. No filler. Direct.
