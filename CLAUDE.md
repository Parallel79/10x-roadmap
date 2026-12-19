# 10xUsecases: instructions for Claude Code

You are building a Claude plugin. The skill and its reference files are the product. This repo is public: client names and client data go only in `dev/` (private).

## Read first
Build files live in the private repo Parallel79/10x-usecases-plugin-dev, cloned into `dev/` (git-ignored). If missing: `git clone https://github.com/Parallel79/10x-usecases-plugin-dev.git dev`.
- `dev/docs/decisions.md`: what is decided.
- `dev/evals/results.md`: every test run, failures included, and what it taught.

## Where we are (19 Dec 2026)
- v0.6.0 is released (merged 19 Dec 2026): renamed 10xUsecases, use cases only from the 10xUsecases library (connector or bundled copy), no web search. Install from GitHub tested in a clean config. v0.5.0 added the blueprint view organised by function; v0.3.1 was the last one checked in Cowork. Install: `/plugin install 10x-usecases --marketplace Parallel79/10x-usecases-plugin`. Not yet submitted to the Claude directory.
- Since v0.2: the persona scans every function and researches the web (v0.2.0); the views filter by function (v0.3.0); use cases follow a fixed format (v0.3.1). v0.4.0: the first view is research the client picks from; one open question asks for the problem slowing them down most; the blueprint view holds only their picks and that problem (plan: `dev/docs/research-first-plan.md`). v0.5.0: the blueprint view opens on one card per function; a function opens to its use cases, each with what it needs (agent, knowledge, data, governance, people). Use cases carry `id` and `title`; other items link with `use_case`; the pilot with `use_case_id`.
- Test results for every version are in `dev/evals/results.md`. v0.4.0 and v0.5.0 not yet checked in Cowork.
- Build order steps 1 to 8 done. Open: Shahed plays the audit-firm scenario before that client sees it.
- The library is 10xUsecases (repo Parallel79/10x-usecases, live at https://usecases.10xwiki.com, plan: `dev/docs/10x-usecases-plan.md`). Close fits are rare until its entries fill in who firms sell to and how.

Next: Shahed checks v0.6.0 in Cowork (connect 10xUsecases from the plugin's Connectors page); directory submission.

Open decisions (Shahed): when to submit; final icon (taken once, at the first portal save), license and data handling answers; "knowledge base" or "memory bank"; whether one sign-off yes confirms every item.

## Hard rules (decided, do not reopen)
- Research first, then the client's blueprint (v0.4.0): the first view is research on what similar firms do, and the client picks from it. The blueprint holds only what they picked plus the problem slowing them down most. One open question is allowed, that problem, once; every other question is yes, no or pick-one, one at a time. The interviewer stays opinionated about where to start.
- Every blueprint item carries a label (a use case the client picked from the research is `confirmed`): `peer pattern`, `guess about this firm`, `confirmed` or `revised`. A peer pattern needs a 10xUsecases library entry as its source. Never invent one.
- Nothing about the client is ever sent to Parallel79. The connector receives only an industry name and a part number.
- Library only (v0.6.0, 19 Dec 2026): use cases come only from 10xUsecases, through the connector or the bundled copy in `peer-patterns/` (exactly what the connector returns; refresh it at each release with `npm run export:plugin -- --out <this repo>/plugin/skills/10x-usecases/peer-patterns` in 10x-usecases). No web search, no examples from memory. Fit is rated by the library's `how_to_use` rule.
- Only the librarian writes to the client's 10x Wiki: plan first, a yes, confirmed items only, safe to repeat.
- Client-facing text uses plain words. Say "knowledge base" until decided.
- The plugin never depends on the 10xUsecases service: without the connector it gives the same research from the bundled copy.

## Layout
- Only `plugin/` ships. Everything the plugin reads must sit inside it.
- The four agents are reference files in `plugin/skills/10x-usecases/references/`, not `agents/`: claude.ai chat ignores plugin agents, and three of the four talk to the client.
- Before every commit that touches `plugin/`: `claude plugin validate . && claude plugin validate plugin --strict`, and bump `version` in `plugin/.claude-plugin/plugin.json`. Installed copies, Cowork included, only update when it changes.
- Commit build files (results, scenarios, decisions) from inside `dev/`.
- The full pre-public history is in the private repo Parallel79/10x-usecases-plugin-archive (remote `archive`; was 10x-roadmap-plugin). Never push old-history branches to `origin`.

## How to work
- Test by running, not by reading. Every change gets a scenario run before it is done; record it in `dev/evals/results.md`.
- Never use made-up company data in examples; use the scenario files in `dev/evals/scenarios/`.
- Keep prompts short and concrete. A weaker model must be able to follow them.
- Small commits, one change per commit.

### Test harness
- Run headless from a fresh temp folder per scenario:
  `claude -p --strict-mcp-config --mcp-config '<json>' --permission-mode bypassPermissions --plugin-dir <repo>/plugin --output-format stream-json --verbose "/10x-usecases <message>" < /dev/null`
  Continue with `-r <session_id>`. Read tool calls and text from the stream.
- Test one reference alone with `--append-system-prompt "$(cat <file>)"` plus the skill folder path.
- Stand-in servers in `dev/evals/harness/mock-10x-wiki/`: `server.mjs` (10x Wiki) and `artifact-server.mjs` (an artifact panel; `claude -p` has none).
- View check: `python3 -I dev/evals/harness/check_views.py <artifacts.jsonl>`. For both views, the HTML outside the JSON block must equal its template; no internal IDs (AC-, SA-, EC-, PO-). For the blueprint, every use case has `id` and `title`, every `use_case` link and `pilot.use_case_id` resolves, every agent is linked.
- Render check: `node dev/evals/harness/render_check.cjs <view.html> <out-dir>` (needs playwright on `NODE_PATH`): light and dark, 1100px and 390px, console errors, every function shown, needs per use case, contrast.
- Thoroughness test: after any persona change, run the five profiles in `dev/evals/runs/thoroughness/` (`run5.sh`: with the live connector by default; `MCP='{"mcpServers":{}}' OUT_DIR=<dir>` for the bundled copy) and grade with `python3 -I dev/evals/harness/grade_thoroughness.py dev/evals/runs/thoroughness plugin/skills/10x-usecases/peer-patterns`. Read the research too; the grader checks form, not judgment.
- Cowork can't run headless, and driving the desktop app takes over the user's screen. Ask Shahed to run it, then read the window through the accessibility tree.

## Prompt lessons
- Ordering rules get skipped unless explicit and placed where the model is at that moment ("before any tool call, send this").
- Caps need hard wording plus a self-check ("never more than 25 in all; count them, and drop the farthest fits").
- A peer pattern drifts beyond its source unless told where the extra goes (its basis, marked as a guess).
- Ask for a fixed format, not a list of things to mention: prose requirements get half-followed.
- Given file tools, a model may save its output to a file. Say "return it in your reply, do not write files".

## Style
Plain language. No filler. Direct.
