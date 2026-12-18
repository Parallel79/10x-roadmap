# 10xRoadmap: instructions for Claude Code

You are building a Claude plugin. The skill and its reference files are the product. This repo is public: client names and client data go only in `dev/` (private).

## Read first
Build files live in the private repo Parallel79/10x-roadmap-plugin-dev, cloned into `dev/` (git-ignored). If missing: `git clone https://github.com/Parallel79/10x-roadmap-plugin-dev.git dev`.
- `dev/docs/decisions.md`: what is decided.
- `dev/evals/results.md`: every test run, failures included, and what it taught.

## Where we are (18 Dec 2026)
- v0.3.1 is public and installable (`/plugin install 10x-roadmap --marketplace Parallel79/10x-roadmap`). Not yet submitted to the Claude directory.
- Since v0.2: the briefing scans every function and researches the web (v0.2.0); the view filters use cases and the knowledge base by function (v0.3.0); use cases follow a fixed five-part format (v0.3.1).
- Thoroughness test: all five scenarios pass at v0.3.1 (`dev/evals/results.md`). Not yet re-checked in Cowork.
- Build order steps 1 to 8 done. Open: Shahed plays the audit-firm scenario before that client sees it.
- Library expansion runs in its own repo, Parallel79/10x-usecases (plan: `dev/docs/10x-usecases-plan.md`).

Next: Shahed re-checks v0.1.2 to v0.3.1 in Cowork; pull in the expanded library when 10x-usecases exports it; directory submission.

Open decisions (Shahed): when to submit; final icon (taken once, at the first portal save), license and data handling answers; "knowledge base" or "memory bank"; whether one sign-off yes confirms every item.

## Hard rules (decided, do not reopen)
- The interviewer is opinionated: it opens with a draft and a recommendation, asks one yes, no or pick-one question at a time, and never asks open questions like "what are your pain points".
- Every draft item carries a label: `peer pattern`, `guess about this firm`, `confirmed` or `revised`. A peer pattern needs a real source: a library entry, or a page found today that was opened, names the firm and gives a quote. Never invent one.
- Nothing about the client is ever sent to Parallel79. Web searches use general terms only, never the client's name or anything they said.
- Only the librarian writes to the client's 10x Wiki: plan first, a yes, confirmed items only, safe to repeat.
- Client-facing text uses plain words. Say "knowledge base" until decided.
- The plugin never depends on 10xUsecases. It must give a good draft from the bundled library plus web search alone.

## Layout
- Only `plugin/` ships. Everything the plugin reads must sit inside it.
- The four agents are reference files in `plugin/skills/10x-roadmap/references/`, not `agents/`: claude.ai chat ignores plugin agents, and three of the four talk to the client.
- Before every commit that touches `plugin/`: `claude plugin validate . && claude plugin validate plugin --strict`, and bump `version` in `plugin/.claude-plugin/plugin.json`. Installed copies, Cowork included, only update when it changes.
- Commit build files (results, scenarios, decisions) from inside `dev/`.
- The full pre-public history is in the private repo Parallel79/10x-roadmap-plugin (remote `archive`). Never push old-history branches to `origin`.

## How to work
- Test by running, not by reading. Every change gets a scenario run before it is done; record it in `dev/evals/results.md`.
- Never use made-up company data in examples; use the scenario files in `dev/evals/scenarios/`.
- Keep prompts short and concrete. A weaker model must be able to follow them.
- Small commits, one change per commit.

### Test harness
- Run headless from a fresh temp folder per scenario:
  `claude -p --strict-mcp-config --mcp-config '<json>' --permission-mode bypassPermissions --plugin-dir <repo>/plugin --output-format stream-json --verbose "/10x-roadmap <message>" < /dev/null`
  Continue with `-r <session_id>`. Read tool calls and text from the stream.
- Test one reference alone with `--append-system-prompt "$(cat <file>)"` plus the skill folder path.
- Stand-in servers in `dev/evals/harness/mock-10x-wiki/`: `server.mjs` (10x Wiki) and `artifact-server.mjs` (an artifact panel; `claude -p` has none).
- View check: the HTML outside the `blueprint-data` JSON must equal the template; no internal IDs (AC-, SA-, EC-, PO-).
- Thoroughness test: after any persona change, run the five profiles in `dev/evals/runs/thoroughness/` (`run.sh`) and grade with `python3 -I dev/evals/harness/grade_thoroughness.py dev/evals/runs/thoroughness plugin/skills/10x-roadmap/peer-patterns`. Read the briefings too; the grader checks form, not judgment.
- Cowork can't run headless, and driving the desktop app takes over the user's screen. Ask Shahed to run it, then read the window through the accessibility tree.

## Prompt lessons
- Ordering rules get skipped unless explicit and placed where the model is at that moment ("before any tool call, send this").
- Caps need hard wording plus a self-check ("never more than five; the rest go to Also considered").
- A peer pattern drifts beyond its source unless told where the extra goes (its basis, marked as a guess).
- Ask for a fixed format, not a list of things to mention: prose requirements get half-followed.
- Given file tools, a model may save its output to a file. Say "return it in your reply, do not write files".

## Style
Plain language. No filler. Direct.
