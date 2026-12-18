# Peer patterns: B2B SaaS companies

What B2B SaaS companies already do with AI in their own operations: product development, sales enablement, customer success. For the peer persona.

Researched 18 Dec 2026. Every entry was read on its source page by a research agent. Entries marked **re-checked** had their quote matched against the live page again. Most named-company examples are vendor-published case studies: the company is real, the numbers are self-reported.

## How to use this file
- Cite an entry by its ID (e.g. `SA-03`) as the basis for a `peer pattern` item.
- **Fit**: `direct` (B2B SaaS, 20 to 300 people), `adjacent` (B2B software of another size, or size not stated), `large` (direction only).
- **Strength**: `strong` = named company or survey. `weak` = vendor claim. Say "vendor claim" in the basis for weak entries.
- If no entry fits, the item is a `guess about this firm`.

---

## Product development

### SA-01 Classifier files feedback into bugs and feature requests
- Pattern: An AI classifier watches customer channels, separates bugs from feature requests, and attaches each to an existing issue or opens a new one. People decide what to build.
- Firm: Day AI, 25 people. Fit: direct. Strength: strong (vendor-published). Trust level: acts alone (filing only).
- Source: "Day AI" customer story, Linear, undated. https://linear.app/customers/day-ai
- Quote: "LLM classifier to identify feedback and distinguish between bugs and feature requests". **re-checked**

### SA-02 AI suggests triage for incoming bugs, team accepts or rejects
- Pattern: AI suggests team, priority, labels and duplicates for incoming bug reports; the team accepts or rejects each suggestion.
- Firm: Clay (grew from 50 to 200 people). Fit: direct. Strength: strong (vendor-published). Trust level: suggests.
- Source: "Clay" customer story, Linear, undated. https://linear.app/customers/clay
- Quote: "accepted nearly 300 suggestions from Triage Intelligence". **re-checked**

### SA-03 Feedback to issues, themes and draft PRDs
- Pattern: Customer emails and chat feedback become scoped issues; a PM asks the agent for themes across requests and for draft PRDs; engineers ask it why past decisions were made.
- Firm: Linear (size not stated). Fit: direct (size unconfirmed). Strength: strong. Trust level: drafts.
- Source: "How we use Linear Agent at Linear", Linear blog, 10 Apr 2026. https://linear.app/blog/how-we-use-linear-agent-at-linear
- Quote: "write a PRD from scratch for a new project"

### SA-04 AI drafts the spec from usage data and feedback
- Pattern: For a new feature, AI pulls usage numbers and relevant customer feedback and drafts against the team's PRD template; the PM decides.
- Firm: Anthropic. Fit: large. Strength: strong. Trust level: drafts.
- Source: "How Anthropic teams use Cowork", Claude, 2026. https://claude.com/resources/guides/deploying-claude-across-your-organization/how-anthropic-teams-use-cowork
- Quote: "pulls the usage numbers, surfaces the relevant customer feedback, and drafts against the team's PRD structure"

### SA-05 Feedback themes summarized for product teams
- Pattern: Support feedback is clustered into themes and AI writes a readable summary of each theme for product teams.
- Firm: GitHub. Fit: large. Strength: strong. Trust level: suggests.
- Source: "How GitHub harnesses AI to transform customer feedback into action", GitHub Blog, 30 Jul 2024. https://blog.github.com/ai-and-ml/machine-learning/how-github-harnesses-ai-to-transform-customer-feedback-into-action/
- Quote: "GPT-4 is particularly effective at summarizing topic clusters"

### SA-06 AI drafts release notes, team reviews
- Pattern: An AI agent drafts release notes from product updates; the team reviews and publishes.
- Firm: Zapier. Fit: adjacent. Strength: strong. Trust level: drafts.
- Source: "AI at Zapier: How we use artificial intelligence to streamline work", Zapier blog, updated 19 Jan 2026. https://www.zapier.com/blog/how-zapier-uses-ai
- Quote: "Then we review and publish them inside our release notes."

### SA-07 Product teams summarize with AI but keep prioritizing
- Pattern: About half of product teams use AI to summarize feedback (47%); few let it prioritize (14%).
- Firm: survey of 244 product professionals (Mixpanel, vendor-run). Fit: adjacent. Strength: strong (survey).
- Source: "What 244 product professionals say about AI and the prioritization call", Mixpanel, 10 Dec 2026. https://mixpanel.com/blog/ai-for-product-leaders-report
- Quote: "a bigger impact on decision velocity than decision authority". **re-checked**

## Sales enablement

### SA-08 Daily brief before each meeting, experts review samples weekly
- Pattern: Reps get a daily pre-meeting brief (account history, call notes, CRM activity) and sourced answers to product questions; product experts review samples every week.
- Firm: OpenAI. Fit: large. Strength: strong. Trust level: drafts.
- Source: "OpenAI GTM Assistant", OpenAI, 29 Sep 2025. https://openai.com/index/openai-gtm-assistant
- Quote: "product experts review samples, patch gaps, and push updates back into the system". **re-checked**

### SA-09 AI fills CRM from calls, rep confirms with one click
- Pattern: AI reads call transcripts and fills CRM fields; each rep confirms with one click in Slack.
- Firm: Owner.com (restaurant software, nearly $100M ARR). Fit: adjacent. Strength: strong (vendor-published). Trust level: acts with approval.
- Source: "Owner" customer story, Salesforce, undated. https://www.salesforce.com/customer-stories/owner/
- Quote: "Reps just click a button in Slack, and their updates are done."

### SA-10 CRM updates earn their way from approval to automatic
- Pattern: A rep's AI skill updates CRM opportunities after calls. He checked every update at first and dropped the check once reviews showed it was right. The clearest public example of moving up the trust ladder.
- Firm: Anthropic. Fit: large. Strength: strong. Trust level: acts with approval, then acts alone.
- Source: as SA-04.
- Quote: "He started with a validation step on every update." **re-checked**

### SA-11 Call summaries filed to the right CRM lead automatically
- Pattern: Sales calls are recorded, AI writes a summary, and it is filed against the right lead in the CRM.
- Firm: Zapier. Fit: adjacent. Strength: strong. Trust level: acts alone.
- Source: as SA-06.
- Quote: "adds that information automatically to the right lead in HubSpot". **re-checked**

### SA-12 Competitive intel answers with links to sources
- Pattern: A competitive-intel assistant pushes deal tips and answers competitor questions on calls, linking to sources.
- Firm: Gainsight. Fit: adjacent. Strength: strong (vendor-published). Trust level: suggests.
- Source: "How Gainsight uses Klue's Compete Agent to win competitive deals", Klue, 2026. https://klue.com/case-study/how-gainsight-uses-klues-compete-agent-to-win-competitive-deals
- Quote: "links to the original sources so I can drill down and confirm what the AI has surfaced."

### SA-13 Security questionnaires drafted from past answers
- Pattern: AI drafts security questionnaire answers from a library of past answers; staff review and refine.
- Firm: ComplyCube, 20+ people. Fit: direct. Strength: strong (vendor-published). Trust level: drafts.
- Source: "ComplyCube" case study, Vanta, undated. https://www.vanta.com/customers/complycube
- Quote: "it creates a very good first draft. We then review and refine it."

### SA-14 RFP responses drafted from a content library
- Pattern: AI drafts RFP responses from an existing content library; the bid team tailors each.
- Firm: Perk (500 to 5,000 people). Fit: adjacent. Strength: strong (vendor-published). Trust level: drafts.
- Source: "Perk increases close ratio on 2x the responses", AutoRFP.ai, 2026. https://autorfp.ai/customer-stories/how-perk-more-than-doubled-rfp-volume-with-autorfp-ai
- Quote: "The bids are a lot more tailored, and a lot more focused on the prospect"

### SA-15 Sellers use agents to onboard reps and quote deals
- Pattern: Sales teams report using AI agents to onboard reps, quote complex deals and personalize outreach.
- Firm: Salesforce, with a survey of 4,050 sales professionals. Fit: large. Strength: strong.
- Source: "State of Sales" announcement, Salesforce, 3 Feb 2026. https://salesforce.com/news/stories/state-of-sales-report-announcement-2026
- Quote: "They help us onboard reps and quote complex deals faster and personalize outreach with better intel."

## Customer success

### SA-16 AI takes first reply; help center rewritten for people and AI
- Pattern: An AI agent takes the first support reply; the team rewrote the help center for both people and AI and kept a clear "talk to a human" option.
- Firm: Pupil Progress (education software). Fit: adjacent. Strength: strong (vendor community post). Trust level: acts alone, with a human option.
- Source: "How Pupil Progress went from 55% to 75% Fin Resolution Rate in 2 Months", Intercom Community, 29 Nov 2025. https://community.intercom.com/customer-success-stories-104/how-pupil-progress-went-from-55-to-75-fin-resolution-rate-in-2-months-13311
- Quote: "lifted Fin's resolution rate from ~55% to ~75% in about two months"

### SA-17 Someone coaches the support AI like a new hire
- Pattern: An AI agent handles front-line chat with designed handoffs, and a named person coaches it like an employee.
- Firm: Vanta. Fit: adjacent. Strength: strong (vendor-published). Trust level: acts alone, supervised.
- Source: "Vanta case study", Fin.ai, undated. https://fin.ai/customers/vanta
- Quote: "coaching Fin in the same level and regularity that we would an employee within the team". **re-checked**

### SA-18 Account reviews run from AI-generated reports
- Pattern: Monthly executive account reviews run from AI reports that pull health scores, ARR, recent tickets and status.
- Firm: Together AI (201 to 500 people). Fit: adjacent. Strength: strong (vendor-published). Trust level: drafts.
- Source: "Together AI" case study, Pylon, undated. https://usepylon.com/case-study/together-ai
- Quote: "executive reviews now run entirely from AI-generated reports". **re-checked**

### SA-19 AI drafts account pulse updates; CSMs send most unedited
- Pattern: AI writes regular customer pulse updates per account; CSMs send 97% unedited.
- Firm: Triptease (hospitality software). Fit: adjacent. Strength: strong (vendor-published). Trust level: drafts.
- Source: "Triptease" case study, Vitally, undated. https://www.vitally.io/case-study/triptease
- Quote: "97% of Vitally AI-Generated Customer Pulse Updates Used Unedited". **re-checked**

### SA-20 Incident messages drafted for approval
- Pattern: During incidents AI drafts the status-page message and posts it in Slack for approval.
- Firm: Zapier. Fit: adjacent. Strength: strong. Trust level: acts with approval.
- Source: as SA-06.
- Quote: "AI will create a status page message and send it to Slack for approval." **re-checked**

### SA-21 Support roles are changing
- Pattern: 60% of support teams say roles are evolving because of AI.
- Firm: survey of 2,000+ customer service professionals (Intercom, vendor-run). Fit: adjacent. Strength: strong (survey).
- Source: "Customer service trends as we know them are dead", Intercom, 28 Jan 2025. https://www.intercom.com/blog/customer-service-transformation-report-2025/
- Quote: "60% saying customer service roles on their team are evolving because of the technology"

## Governance and internal knowledge

### SA-22 Never send a reply written entirely by AI; one approved tool for customer data
- Pattern: Support staff never send replies written entirely by AI; customer data goes only into one approved tool, everything else gets anonymized inputs.
- Firm: GitLab. Fit: adjacent. Strength: strong. Trust level: drafts at most.
- Source: "Using AI in Support", GitLab Handbook, modified 30 Oct 2026. https://handbook.gitlab.com/handbook/support/ai/using-ai-in-support/
- Quote: "Never send a response generated entirely by an LLM". **re-checked**

### SA-23 Software companies search their own documents with AI
- Pattern: Software companies' common internal AI uses: coding assistants (77%), content generation (65%), documentation search (57%).
- Firm: ICONIQ survey of 300 software executives, Apr 2025. Fit: adjacent. Strength: strong (survey).
- Source: "2025 State of AI Report: The Builder's Playbook", ICONIQ. https://www.iconiq.com/growth/reports/2025-state-of-ai
- Quote: "documentation search (57%)"

### SA-24 Most PMs use unapproved AI tools
- Pattern: 62% of product managers say their company provides approved AI tools, but 66% also use unapproved ones.
- Firm: General Assembly survey of 117 product managers, Oct 2025. Fit: adjacent. Strength: strong (survey).
- Source: "AI and product management survey", General Assembly, 6 Nov 2025. https://resource-center.generalassemb.ly/blog/ai-and-product-management-survey
- Quote: "two-thirds (66%) admit to using unapproved options"

---

## Gaps: no source found (treat as guesses)
- Rep onboarding with AI at a 20 to 300 person SaaS company: no verified example.
- QBR or renewal-risk prep at a small SaaS company: only Together AI (201 to 500).
- Call coaching with a named small SaaS customer: none verified.
- Help-center writing at small firms: only Pupil Progress.
