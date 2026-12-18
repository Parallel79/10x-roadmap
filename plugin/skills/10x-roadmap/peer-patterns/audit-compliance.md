# Peer patterns: audit and compliance firms

What audit, attestation and certification firms already do with AI in their own operations. For the peer persona.

Researched 17 Dec 2026. Every entry was read on the source page by a research agent. Entries marked **re-checked** had their quote matched against the live page a second time.

## How to use this file
- Cite an entry by its ID (e.g. `AC-03`) as the basis for a `peer pattern` item.
- **Fit** says how close the observed firm is to a small SOC 2 / ISO firm: `direct` (SOC 2 / ISO / attestation firm), `adjacent` (small or mid CPA firm, financial audit), `large` (Big Four or national firm, shown for direction only).
- **Strength**: `strong` = named firm, regulator or survey. `weak` = vendor claim or general advice. When you cite a weak entry, say "vendor claim" or "general advice" in the basis.
- If no entry fits, the item is a `guess about this firm`. Never stretch an entry to cover it.
- Blueprint section hints: use cases, people and roles, systems and data, knowledge base, agents (trust ladder), governance.

---

## Onboarding and scoping

### AC-01 Client acceptance and scheduling with AI at a SOC 2 / ISO firm
- Pattern: A SOC 2 and ISO audit firm uses AI for client acceptance, sampling, reviewing reports and scheduling audits that run in parallel. AI makes no findings and does not talk to clients.
- Firm: Linford & Co. LLP (CPA firm; SOC 2, HITRUST, ISO 27001 and 42001). Size not stated.
- Fit: direct. Strength: strong. Trust level: suggests.
- Sections: use cases, agents, governance.
- Source: "AI Made Compliance Cheaper. It Didn't Make Assurance Cheaper", Richard Rieben, Linford & Co. blog, 23 Sep 2026. https://linfordco.com/blog/ai-compliance-vs-assurance/
- Quote: "using AI for client acceptance, sampling of results, reviewing reports, and scheduling concurrent audits" / "there is no AI independently communicating with the client". **re-checked**

### AC-02 AI-built intake form screens prospects
- Pattern: A six-person CPA firm built a web intake form with Claude and Lovable. It screens out poor-fit prospects and sends good ones into the firm's task tool (ClickUp).
- Firm: Agate CPA, 6 people.
- Fit: adjacent. Strength: strong. Trust level: acts alone (screening), people take the call.
- Sections: use cases, systems and data.
- Source: "Real-life ways small firms use AI", Anita Dennis, Journal of Accountancy, 1 Aug 2026. https://www.journalofaccountancy.com/issues/2026/aug/real-life-ways-small-firms-use-ai.html
- Quote: "We spend more time with prospects that are a potential good fit for us". The firm reports about 25% more conversions. **re-checked**

### AC-03 AI drafts and checks engagement letters
- Pattern: A small CPA firm uses AI to generate and review engagement letters instead of checking its template against current standards by hand.
- Firm: Sam Brown, CPA, Inc. (small, Ohio), using Thomson Reuters CoCounsel.
- Fit: adjacent. Strength: strong (named firm, vendor-published). Trust level: drafts.
- Sections: use cases.
- Source: "Small firm, big leverage: Sam Brown CPA Inc...", Thomson Reuters case study, undated. https://tax.thomsonreuters.com/en/insights/case-studies/small-firm-big-leverage-sam-brown-cpa-inc-scales-advisory-and-streamlines-audits-with-ai
- Quote: "With CoCounsel, I'm saving time — at least a half an hour to an hour on the engagement letters"

### AC-04 AI review of a prospect's documents wins the work
- Pattern: A mid-size firm uses AI to review board minutes and contracts, and ran it over a prospect's financials to find mispostings, which won the engagement.
- Firm: Harris, Hardy & Johnstone (mid-size, about 4,500 clients), CoCounsel Audit.
- Fit: adjacent. Strength: strong (named firm, vendor-published). Trust level: drafts.
- Sections: use cases.
- Source: "Scaling your audit practice with AI: 3 real-world CoCounsel Audit case studies", Thomson Reuters, 16 Jun 2026. https://tax.thomsonreuters.com/blog/scaling-your-audit-practice-with-ai-3-real-world-cocounsel-audit-case-studies/
- Quote: "The firm captured new business by using CoCounsel to surface mispostings in a prospect's financials."

## Scheduling and staffing

### AC-05 AI suggests who to staff on each engagement
- Pattern: A firm uses AI resourcing software to suggest staffing by skills, certifications, preferences and availability. People make the choice.
- Firm: Bennett Thrasher (Top 100, 500+ staff), Dayshape.
- Fit: large. Strength: strong (named firm, vendor release, no results reported). Trust level: suggests.
- Sections: use cases, people and roles.
- Source: "Bennett Thrasher Goes Live With Dayshape...", Newswire, 18 Jul 2024. https://www.newswire.com/news/bennett-thrasher-goes-live-with-dayshape-to-unlock-utilization-and-22386638
- Quote: "Dayshape AI will take the heavy lifting from scheduling by surfacing suggestions and opportunities". **re-checked**

### AC-06 AI changes hiring, not headcount
- Pattern: A SOC / ISO firm says AI lets it do more with fewer people; it slowed hiring rather than cutting staff.
- Firm: Schellman (Top 100).
- Fit: direct (but large). Strength: strong. Trust level: not stated.
- Sections: people and roles.
- Source: "At Schellman, AI reshapes a firm's staffing needs", Chris Gaetano, Accounting Today, 25 Apr 2025. https://www.accountingtoday.com/news/at-schellman-ai-reshapes-a-firms-staffing-needs
- Quote: AI is helping the firm "do more things with fewer people."

## Evidence requests and collection

### AC-07 AI matches client evidence to requests, a person confirms
- Pattern: AI suggests which uploaded file answers which audit request, across frameworks, and scores each file high, medium or low. Nothing goes to the auditor until a person confirms.
- Firm: A-LIGN (large SOC 2 / ISO firm), A-SCEND platform.
- Fit: direct. Strength: strong (own site). Trust level: suggests.
- Sections: use cases, agents.
- Source: "Where AI fits in your A-LIGN audit", A-LIGN, undated (2026). https://www.a-lign.com/articles/where-ai-fits-in-your-a-lign-audit
- Quote: "Your team reviews each suggested match, and no file is submitted until a person validates it."

### AC-08 AI pre-checks evidence before the auditor sees it
- Pattern: AI checks client evidence for missing documents and wrong dates or periods before fieldwork.
- Firm: Thoropass (software company with an in-house CPA audit firm). Similar vendor feature: Secureframe AI Evidence Validation (vendor claim, https://secureframe.com/blog/announcing-ai-evidence-validation).
- Fit: direct. Strength: strong. Trust level: suggests.
- Sections: use cases, agents.
- Source: "Thoropass Introduces First Pass AI", Thoropass newsroom, undated (2026). https://thoropass.com/company/newsroom/introducing-first-pass-ai-driven-evidence-verification
- Quote: "missing documents, incorrect time periods or date stamps, and evidence discrepancies". **re-checked**

### AC-09 Audit firm takes evidence straight from the client's compliance tool
- Pattern: An audit firm connects two ways to Vanta and Drata so evidence flows in without re-uploading, then its AI reviews it.
- Firm: Thoropass.
- Fit: direct. Strength: strong. Trust level: suggests.
- Sections: systems and data.
- Source: "Thoropass announces strategic partnerships with Drata and Vanta...", CIO Influence, 18 Nov 2026. https://cioinfluence.com/security/thoropass-announces-strategic-partnerships-with-drata-and-vanta-to-advance-ai-native-cybersecurity-audits/
- Quote: "purpose-built AI that helps review evidence, test controls, surface potential issues earlier and reduce repetitive work"

### AC-10 Plain-English status updates to clients
- Pattern: A firm uses AI to turn technical audit notes into plain-English updates for clients on progress and missing evidence.
- Firm: Armanino (large), Audit Ally for SOC 2.
- Fit: direct (but large). Strength: strong. Trust level: drafts.
- Sections: use cases.
- Source: "Armanino Integrates Generative AI Updates to Audit Ally", CPA Practice Advisor, 29 Jul 2024. https://www.cpapracticeadvisor.com/2024/07/29/armanino-integrates-generative-ai-updates-to-audit-ally/108496/
- Quote: "reduced evidence submission and approval processes by approximately 50%" (firm's own claim)

### AC-11 Phased rollout of request and evidence agents
- Pattern: A national firm's GRC and attestation practice rolled out AI agents for requests and evidence in phases, with review standards unchanged.
- Firm: Weaver (national), Fieldguide.
- Fit: direct (but large). Strength: strong (vendor-published). Trust level: drafts.
- Sections: agents, governance.
- Source: "Weaver scales GRC services with Fieldguide", Fieldguide, 21 Nov 2025. https://www.fieldguide.com/case-studies/weaver-scales-grc-services-with-fieldguide-to-deliver-transparency-and-accelerate-growth
- Quote: "our professionals are still integral to every engagement, reviewing and validating."

## Testing and workpapers

### AC-12 AI pass/fail per control before auditor review
- Pattern: A firm runs its own AI tool over client documents to give a pass/fail per control with feedback; auditors review after.
- Firm: Sensiba LLP (Top 100). Named client: Trinsic, 83 controls, SOC 2 Type I (https://sensiba.com/resources/case-studies/trinsic/).
- Fit: direct. Strength: strong (own marketing). Trust level: drafts.
- Sections: use cases, agents.
- Source: "AI Powered Audits", Sensiba, undated (2026). https://sensiba.com/solutions/governance-risk-and-compliance/ai-powered-audits/
- Quote: "AI-generated scoring provides a clear pass/fail overview backed by practical, detailed feedback." **re-checked**

### AC-13 AI reviews client policies with page citations
- Pattern: AI reviews client policies and procedures and cites page and section so a person can check each point.
- Firm: Coalfire (large assessor).
- Fit: direct. Strength: strong (firm press release). Trust level: suggests.
- Sections: use cases.
- Source: "Coalfire launches Audit AI for Compliance Essentials...", Coalfire, 5 May 2026. https://coalfire.com/insights/news-and-events/press-releases/coalfire-launches-audit-ai-for-compliance-essentials-to-deliver-agentic-compliance-at-enterprise-scale
- Quote: "accurate page and section citations to review directly in app"

### AC-14 AI as first reviewer of workpapers
- Pattern: An 11-person firm uses AI as first reviewer of its own workpapers. No partner or manager reviews a client document until every AI comment is answered. It also checks draft reports for consistency.
- Firm: Wells CPA, 11 people, nonprofit audits.
- Fit: adjacent. Strength: strong. Trust level: suggests.
- Sections: use cases, agents.
- Source: "How CPAs are putting AI to work in audits", Mark Tosczak, Journal of Accountancy, 1 Nov 2026. https://www.journalofaccountancy.com/issues/2026/nov/how-cpas-are-putting-ai-to-work-in-audits/
- Quote: "No client-facing document is reviewed by a partner or manager until the auditor responds to all the AI's comments." **re-checked**

### AC-15 Agent runs the test, staff review exceptions
- Pattern: An agent runs a full test procedure before staff open the workpaper; juniors review exceptions and learn the reasoning that way.
- Firm: LSL, LLP (IPA Top 200), financial audit.
- Fit: adjacent. Strength: strong (vendor-published). Trust level: drafts.
- Sections: agents, people and roles.
- Source: "From Staff to Partner: How Agentic Audits Reshaped Every Role at LSL", Fieldguide, 13 Oct 2026. https://www.fieldguide.com/case-studies/Agentic-Audits-Reshaped-Every-Role-LSL
- Quote: "Now with AI they're reviewing more of the exceptions to build up their audit expertise and professional judgment."

### AC-16 AI matches samples to evidence and documents it
- Pattern: AI matches sampled items to supporting evidence and writes up the match in the workpaper.
- Firm: Thomson Reuters Audit Intelligence Test (named users Oberlander Financial Services, Sensiba).
- Fit: adjacent. Strength: weak (vendor press release). Trust level: drafts.
- Sections: use cases.
- Source: "Thomson Reuters launches agentic AI solutions...", Thomson Reuters, 5 Nov 2025. https://www.thomsonreuters.com/en/press-releases/2025/november/thomson-reuters-launches-agentic-ai-solutions-to-transform-tax-audit-and-accounting-workflows.html
- Quote: "it automates the matching and documenting of samples to supporting evidence"

### AC-17 Big Four direction: agents do routine procedures, auditors decide
- Pattern: Big Four firms run agents for routine procedures, first drafts of memos and documentation, and missing-information checks, with auditors keeping judgment.
- Firms: KPMG Clara (https://kpmg.com/xx/en/media/press-releases/2025/04/kpmg-advances-ai-integration-in-kpmg-clara-smart-audit-platform.html, 22 Apr 2025, **re-checked** URL); Deloitte Omnia (https://www.deloitte.com/us/en/about/press-room/deloitte-expands-AI-capabilities-in-omnia-global-audit-platform.html, 15 Jul 2025); PwC (CFO Dive, 7 Oct 2026, https://www.cfodive.com/news/pwc-exec-ushers-ai-assisted-audits-awaits-bigger-time-savings/832412/, **re-checked** URL).
- Fit: large. Strength: strong (firm releases). Trust level: drafts to acts with approval.
- Sections: agents.
- Quote (KPMG): "our auditors are in control of the decision-making process"

## Reporting

### AC-18 AI checks draft reports for consistency
- See AC-14 (Wells CPA). Deloitte also uses AI to "perform initial reviews of audit documentation and suggest enhancements for clarity and consistency" (AC-17 source).

## Internal knowledge (rules in people's heads)

### AC-19 Memo bot built on the firm's own past memos
- Pattern: A firm loaded its library of past technical memos into an AI that drafts new memos; a person reviews and corrects each one.
- Firm: Eventus Advisory Group (Memphis, size not stated).
- Fit: adjacent. Strength: strong. Trust level: drafts.
- Sections: knowledge base, use cases.
- Source: "Real-life ways accountants are using AI", Andrew Kenney, Journal of Accountancy, 1 Jun 2025. https://www.journalofaccountancy.com/issues/2025/jun/real-life-ways-accountants-are-using-ai/
- Quote: "took the organization's trove of accounting memos and prepared them for analysis by an LLM". **re-checked**

### AC-20 Chatbot answers new staff questions about firm processes
- Pattern: Small firms set up custom chatbots on firm rules and processes for new staff; one loaded all past agreements into an internal GPT.
- Firm: advice from a solo practitioner (Francis Group); second firm unnamed.
- Fit: adjacent. Strength: weak (general advice). Trust level: suggests.
- Sections: knowledge base, people and roles.
- Source: "Building a better firm: How to pick the proper technology", Anita Dennis, Journal of Accountancy, 1 Oct 2025. https://www.journalofaccountancy.com/issues/2025/oct/building-a-better-firm-how-to-pick-the-proper-technology/
- Quote: one firm "imported all its past agreements into an internal GPT." **re-checked**

### AC-21 Agents grounded in the firm's own method, with on-the-job training
- Pattern: Large firms build agents on their own audit methodology that give guidance and short training in the task at hand.
- Firms: Deloitte Omnia "tutor mode" (https://www.deloitte.com/us/en/about/press-room/deloitte-unveils-connected-agentic-intelligence-in-omnia.html, 24 Jun 2026); KPMG Clara intelligence, which also mentions scheduling support (https://kpmg.com/us/en/media/news/kpmg-unveils-next-era-of-ai-enabled-human-assured-audit-with-us-launch-of-kpmg-clara-intelligence.html, 17 Nov 2026); EY Canvas (https://www.ey.com/en_us/newsroom/2026/04/ey-launches-enterprise-scale-agentic-ai-to-redefine-the-audit-experience-for-the-ai-era, 7 Apr 2026).
- Fit: large. Strength: strong. Trust level: suggests.
- Sections: knowledge base, agents.
- Quote (Deloitte): "can provide on-demand micro-training in the context of the work being performed."

## Client advisory

### AC-22 AI drafts security questionnaire answers from a knowledge base
- Pattern: AI drafts questionnaire answers from a company knowledge base; the team reviews and edits.
- Firm: ComplyCube (a Vanta customer, not an audit firm).
- Fit: adjacent at best. Strength: weak (vendor case study). Trust level: drafts.
- Sections: use cases, knowledge base.
- Source: "A better way to complete security questionnaires", Vanta, 18 Oct 2024. https://www.vanta.com/resources/a-better-way-to-complete-security-questionnaires
- Quote: "We tell Vanta AI to draw the answers from our knowledge base, and it creates a very good first draft."

## Governance

### AC-23 Tell clients the AI rules up front
- Pattern: The firm tells clients that auditors don't rely on AI output alone, client data isn't used for training, and its own AI system is ISO 42001 certified.
- Firm: A-LIGN. Source as AC-07.
- Fit: direct. Strength: strong.
- Sections: governance.
- Quote: "Your data is never used to train the model, and the model doesn't retain your files."

### AC-24 No public chatbots for client data; committee vets tools
- Pattern: A small firm bars public chatbots for client data and uses one closed platform; a large firm vets each AI tool through a committee before rollout.
- Firms: Wells CPA (11); PKF O'Connor Davies (about 1,800). Source as AC-14.
- Fit: adjacent. Strength: strong.
- Sections: governance.
- Quote: "he bars his professional staff from using ChatGPT because of concerns regarding confidential client data."

### AC-25 Approved tools only, privacy check, qualified sign-off
- Pattern: Only AI tools with enterprise data protection for confidential prompts; a privacy impact assessment before personal data goes in; qualified staff sign off all work.
- Firm: RSM UK (large).
- Fit: large. Strength: strong.
- Sections: governance.
- Source: "AI: a larger firm's perspective", ICAEW, 12 Sep 2025. https://www.icaew.com/technical/audit-and-assurance/faculty-resources/audit-and-beyond/2025/articles/ai-a-larger-firms-perspective (**re-checked** URL)
- Quote: "Only Gen AI tools with enterprise data protection (EDP) may be used where prompt data is confidential."

### AC-26 Most firms use AI without a written policy
- Pattern: Survey of 206 accounting firms: 63% of AI-using firms have no formal AI policy; 40% are comfortable entering client information into AI tools.
- Source: "AI Use in Accounting Firms Surges 78%...", CPA Practice Advisor, 16 Nov 2026 (Rightworks survey, vendor-run). https://www.cpapracticeadvisor.com/2026/11/16/ai-use-in-accounting-firms-surges-78-with-39-higher-revenue-per-employee/193930/
- Fit: adjacent. Strength: strong (survey).
- Sections: governance.
- Quote: "Adoption has outrun governance as firms fear falling behind their peers". **re-checked**

### AC-27 Regulator and professional body: the auditor stays responsible
- Pattern: Firms limit what data goes into AI tools and keep the person using the tool responsible for its output; AICPA guidance requires supervision and review; client consent may be needed before client data goes into AI.
- Sources: PCAOB staff outreach, reported by CPA Practice Advisor, 23 Jul 2024 (https://www.cpapracticeadvisor.com/2024/07/23/how-auditors-are-currently-using-generative-ai/108316/); AICPA guidance, 13 Oct 2026 (https://www.aicpa-cima.com/news/article/aicpa-releases-guidance-to-help-auditors-address-the-use-of-ai-in-financial-reporting-and-auditing); "Accounting ethics in the age of AI", Journal of Accountancy, 5 Aug 2026 (https://www.journalofaccountancy.com/issues/2026/aug/accounting-ethics-in-the-age-of-ai.html).
- Fit: direct (applies to every CPA firm). Strength: strong.
- Sections: governance.
- Quote (AICPA): "auditors remain responsible for appropriate supervision, review and audit conclusions"

### AC-28 What a firm AI policy covers
- Pattern: Approved-tools list; unapproved tool use treated as a quality management issue; limits on client data; AI never makes client-service decisions.
- Sources: "Drafting an AI policy that actually works", Journal of Accountancy, 1 Jul 2026 (https://www.journalofaccountancy.com/issues/2026/jul/drafting-an-ai-policy-that-actually-works.html); "How to use AI in audit without creating inspection risk", Thomson Reuters, 2 Nov 2026 (https://tax.thomsonreuters.com/blog/how-to-use-ai-in-audit-without-creating-inspection-risk/, general advice).
- Fit: direct. Strength: strong (JofA cites PCPS survey) / weak (TR).
- Sections: governance.
- Quote: "AI should not be used to make, finalize, or support decisions related to client services."

---

## Gaps: no source found (treat as guesses)
- Scoping and proposals at SOC 2 / ISO firms: no named firm. Only engagement letters (AC-03) and intake screening (AC-02).
- Scheduling at small SOC 2 / ISO firms: one line from Linford (AC-01). Nothing on how.
- Writing down auditor rules (scoping rules, scheduling rules) as a knowledge base at a SOC / ISO firm: no named example. Closest: AC-19, AC-20, AC-21.
- AI drafting the SOC 2 report itself (system description, opinion): vendor claims only, not included.
- ISO certification bodies' rules for their auditors using AI: nothing found.
- Small SOC / ISO firms (Johanson, Prescient, Insight Assurance, BARR, KirkpatrickPrice) publish nothing about their own AI use.

Next to add: client engagement notes and call transcripts from Parallel79's own work, with consent.
