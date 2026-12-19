# 10xUsecases

Find out where AI should start in your company, in one short conversation.

Most AI planning starts with a long list of ideas. This plugin starts with the problem that is slowing you down most.

1. It asks who you are and what you sell.
2. It shows what similar firms already do with AI, function by function, from the 10xUsecases library, with a source for each example.
3. You tick the examples that fit you and add them to your blueprint, and you tell it the one problem you most want fixed.
4. It builds your blueprint from those, then checks it with you one quick question at a time: yes, no, or pick one. When you push back, it changes the blueprint and tells you what changed.

You end with:

- **A blueprint by function:** each use case with what it needs: people and roles, systems and data, knowledge base, AI agents (and how much each one may do on its own), and governance.
- **The gaps** still to close, each with an owner.
- **One recommended first pilot,** with a team, a length, a measure, a starting baseline and an owner.

The research and the blueprint both list the functions that matter for a firm in your industry, such as sales, support or fieldwork. Pick one to see only its use cases and knowledge base.

Every item says where it came from: what a similar firm does (with the firm named), a guess about your company, or something you confirmed or changed.

## Install

In Claude Code:

```
/plugin install 10x-usecases --marketplace Parallel79/10x-usecases-plugin
```

## Use

Type `/10x-usecases`, or ask Claude: "Build my AI blueprint." or "Where should AI start in our company?"

The research and your blueprint appear beside the chat, and the blueprint updates after every answer. In Claude Code they are saved as `research.html` and `blueprint.html` in your working folder, and you pick from the research by number in the chat.

## Start from a use case

Browse https://usecases.10xwiki.com, open a use case you like, and press **Add to my AI Roadmap**. Copy the message it gives you and paste it into a new chat with Claude. The plugin starts your roadmap with that use case already picked, and you can name more than one.

## Where the examples come from

Every example comes from the 10xUsecases library, Parallel79's curated list of what real firms do with AI: each one names the firm and links to a source page we opened and checked. You can browse it at https://usecases.10xwiki.com. The plugin does not search the web; you can always ask your Claude to do that yourself. Today the library covers:

- Audit and compliance firms
- B2B software (SaaS) companies
- E-commerce and product distributors
- Teams every company has: people, finance, marketing, IT and security, meetings

For other industries the research draws on the shared teams only, so it is thinner. Every example links to its source.

The plugin ships with a copy of the library and also comes with the optional 10xUsecases connector. Connected, it reads the latest version; without it, it reads the copy. Both hold the same kind of list, so the research works the same way.

## Optional: set up your 10x Wiki

If you have the 10x Wiki connector, the plugin can set up a starting structure from your signed-off blueprint: a summary page, a first-pilot page and a starter page for each knowledge area you confirmed. It shows the plan first and changes nothing until you say yes. It only adds new pages; it never edits or deletes existing ones. It uses only the items you confirmed. Without the connector, this step is skipped.

## Your data

Everything runs inside your own Claude. The plugin sends nothing about you or your company to Parallel79 or anyone else.

If the 10xUsecases connector is connected, the plugin fetches one industry's list of examples from it, like opening a public web page: each request carries only an industry name (for example `b2b-saas`) and a page number. The service keeps no logs and sets no cookies. Privacy policy: https://usecases.10xwiki.com/privacy

The website keeps anonymous 💡/💩 counts per use case and nothing else about you: https://usecases.10xwiki.com/privacy

The plugin does no web searches. The only place it writes outside the chat is your own 10x Wiki, through your connector, and only after you say yes.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).

## Support

Open an issue at https://github.com/Parallel79/10x-usecases-plugin/issues.
