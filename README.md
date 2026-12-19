# 10x-usecases-plugin

Source repo for the **10xUsecases** Claude plugin. The plugin itself, and its user-facing README, are in [`plugin/`](plugin/).

## Install

```
/plugin install 10x-usecases --marketplace Parallel79/10x-usecases-plugin
```

## Start from a use case

Browse https://usecases.10xwiki.com, press **Add to my AI Roadmap** on a use case, and paste the message into a new chat with Claude. The plugin starts with that use case picked (it takes use case IDs such as `SA-26` and entry links).

## Your data

The plugin sends nothing about you or your company to anyone: the optional connector receives only an industry name and a part number. The website keeps anonymous 💡/💩 counts per use case and nothing else: https://usecases.10xwiki.com/privacy

## Layout
- `plugin/` the plugin. Only this folder ships.
  - `.claude-plugin/plugin.json` manifest
  - `skills/10x-usecases/SKILL.md` entry skill: runs the chain end to end
  - `skills/10x-usecases/references/` intake, peer persona (research), interviewer, librarian
  - `skills/10x-usecases/peer-patterns/` what firms in an industry already do, with sources
  - `skills/10x-usecases/research-view.html` the research view template (pick use cases)
  - `skills/10x-usecases/blueprint-view.html` the blueprint view template
- `.claude-plugin/marketplace.json` lets people install from this repo

Build files (build order, decisions, test companies, results) are in a separate private repo.

## Develop
```
claude --plugin-dir plugin
```
Then ask: "Build my AI blueprint."

Before committing changes to `plugin/`:
```
claude plugin validate . && claude plugin validate plugin --strict
```

## Source of truth
Roadmap and spec live in Parallel79's private build docs. Change those first, then this repo.
