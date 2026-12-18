# 10x-roadmap

Source repo for the **AI Blueprint Builder** Claude plugin. The plugin itself, and its user-facing README, are in [`plugin/`](plugin/).

## Install

```
/plugin install 10x-roadmap --marketplace Parallel79/10x-roadmap
```

## Layout
- `plugin/` the plugin. Only this folder ships.
  - `.claude-plugin/plugin.json` manifest
  - `skills/blueprint/SKILL.md` entry skill: runs the chain end to end
  - `skills/blueprint/references/` intake, peer persona, interviewer, librarian
  - `skills/blueprint/peer-patterns/` what firms in an industry already do, with sources
  - `skills/blueprint/blueprint-view.html` the blueprint view template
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
