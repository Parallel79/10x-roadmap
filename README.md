# 10x-roadmap

Source repo for the **10xRoadmap** Claude plugin. The plugin itself, and its user-facing README, are in [`plugin/`](plugin/).

## Install

```
/plugin install 10x-roadmap --marketplace Parallel79/10x-roadmap
```

## Layout
- `plugin/` the plugin. Only this folder ships.
  - `.claude-plugin/plugin.json` manifest
  - `skills/10x-roadmap/SKILL.md` entry skill: runs the chain end to end
  - `skills/10x-roadmap/references/` intake, peer persona (research), interviewer, librarian
  - `skills/10x-roadmap/peer-patterns/` what firms in an industry already do, with sources
  - `skills/10x-roadmap/research-view.html` the research view template (pick use cases)
  - `skills/10x-roadmap/blueprint-view.html` the blueprint view template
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
