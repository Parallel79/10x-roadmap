# 10x-usecases-plugin

Source repo for the **10xUsecases** Claude plugin. The plugin itself, and its user-facing README, are in [`plugin/`](plugin/).

## Install

```
/plugin install 10x-usecases --marketplace Parallel79/10x-usecases-plugin
```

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
