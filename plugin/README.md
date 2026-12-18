# 10xRoadmap

Find out where AI should start in your company, in one short conversation.

Most AI planning starts with a blank page and a list of questions. This plugin starts with a draft. It asks who you are and what you sell, then shows a first version of your AI blueprint based on what similar firms already do. You correct it one quick question at a time: yes, no, or pick one. When you push back, it changes the draft and tells you what changed.

You end with:

- **A blueprint in six parts:** use cases, people and roles, systems and data, knowledge base, AI agents (and how much each one may do on its own), and governance.
- **The gaps** still to close, each with an owner.
- **One recommended first pilot,** with a team, a length, a measure, a starting baseline and an owner.

The blueprint lists the functions that matter for a firm in your industry, such as sales, support or fieldwork. Pick one to see only its use cases and knowledge base.

Every item says where it came from: what a similar firm does (with the firm named), a guess about your company, or something you confirmed or changed.

## Install

In Claude Code:

```
/plugin install 10x-roadmap --marketplace Parallel79/10x-roadmap
```

## Use

Type `/10x-roadmap`, or ask Claude: "Build my AI blueprint." or "Where should AI start in our company?"

The blueprint appears beside the chat and updates after every answer. In Claude Code it is saved as `blueprint.html` in your working folder.

## Industries covered

Draft suggestions come from a built-in library of published examples, with sources, plus a fresh web search for firms that match your size, customers and way of selling. The built-in library covers:

- Audit and compliance firms
- B2B software (SaaS) companies
- E-commerce and product distributors
- Employee handbook, onboarding and policies (used for every company)

For other industries it relies on the web search, so more of the draft may start as guesses for you to confirm. Every example links to its source.

## Optional: set up your 10x Wiki

If you have the 10x Wiki connector, the plugin can set up a starting structure from your signed-off blueprint: a summary page, a first-pilot page and a starter page for each knowledge area you confirmed. It shows the plan first and changes nothing until you say yes. It only adds new pages; it never edits or deletes existing ones. It uses only the items you confirmed. Without the connector, this step is skipped.

## Your data

Everything runs inside your own Claude. The plugin has no server and sends nothing to Parallel79 or anyone else.

If your Claude can search the web, the plugin uses it to find examples from similar firms. Searches use general terms only, such as your industry, size and team ("B2B SaaS 50 employees AI customer support"), never your company name or anything you told it. The only place it writes outside the chat is your own 10x Wiki, through your connector, and only after you say yes.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).

## Support

Open an issue at https://github.com/Parallel79/10x-roadmap/issues.
