# Sources

[December 17 implementation evidence](data-notes/2026-12-17-landscape-refresh.md) supersedes the December 16 baseline where an implemented correction is explicitly recorded. Application publication remains separate.

This file tracks public source families used or planned for Skynet Jobs research. Entries should be expanded over time with specific documents, URLs, publication dates, access dates, and notes.

## December 2026 accuracy review

The [December 16 audit](audits/2026-12-16/README.md) records current source checks and interpretation limits. Its [fact register](audits/2026-12-16/verified-facts.json) includes Challenger's November 2026 release, IFR's 2026 industrial report, BLS occupational projections and November employment release, McKinsey's 2025/2026 surveys, original productivity studies, Klarna's workload claim, Microsoft's annual report, FICO's October filing and OpenAI's Sora discontinuation notice. [The wage ledger](audits/2026-12-16/transition-wages.csv) records 13 exact May 2025 BLS subgroup medians.

Separate manifests document workforce, tool and learning-source access. An accessed landing page is not proof of an employment outcome, completed layoff, current enrollment price or independently validated score. The proposed corrections are research findings; no application metric changed in this audit.

## November 2026 editorial research packet

The [November 5 source register](references/2026-11-05-ai-market-series-sources.md) documents 21 sources supporting [ten unpublished article briefs](editorial/2026-11-05-ai-market-series/README.md). It adds specific BEA and Federal Reserve research, Stanford/ADP indicators, Indeed vacancies, Ramp–Revelio spending research, METR productivity studies, healthcare trials, legal-sector reports, a Barclays disclosure, IFR robotics statistics, Upwork marketplace research, ActivTrak work-pattern findings, and McKinsey transition scenarios.

The register records publication dates separately from observation periods, identifies abstract-only access and commercial interests, and links a claim-check ledger. The [November 7 supplement](references/2026-11-07-ai-market-series-draft-refresh.md) adds sources S22–S24 and records a source replacement for the [ten completed full drafts](editorial/2026-11-05-ai-market-series/drafts/README.md). Inclusion is an editorial research update, not a change to the site's scoring model or layoff tracker.

## Labor and employment data

### U.S. Bureau of Labor Statistics (BLS)

Used for labor-market context, occupational categories, employment patterns, and baseline workforce data.

Recommended source notes to add:

- Occupational Employment and Wage Statistics (OEWS)
- Employment Projections
- Occupational Outlook Handbook
- Layoff and separation-related public datasets where applicable

Caveat: BLS data is authoritative for U.S. labor statistics, but it does not directly measure AI-attributable displacement for most occupations.

### O*NET

Used for occupation-level task context, work activities, skills, and role descriptions.

Recommended source notes to add:

- O*NET Online occupation summaries
- O*NET work activities and detailed work activities
- O*NET skills, knowledge, and abilities where task interpretation requires more detail

Caveat: O*NET task descriptions help interpret what work happens inside an occupation, but they do not directly measure generative AI exposure or displacement.

## Automation and job exposure research

### Frey and Osborne

Used historically as a reference point for occupation-level automation exposure research.

Caveat: early automation-risk studies should not be treated as direct forecasts of current generative AI displacement. Use as historical context, not final truth.

### McKinsey Global Institute

Used for scenario analysis around automation, labor demand, skills transitions, and workplace adoption.

Caveat: McKinsey outputs often present scenarios and estimates, not precise predictions.

### Goldman Sachs Research

Used for macro-level estimates around generative AI exposure, productivity, and potential labor-market impact.

Caveat: high-level exposure estimates should be interpreted separately from actual displacement.

### OECD AI and work research

Used for task-level exposure framing, AI and labor-market context, policy-oriented interpretation, and the distinction between exposure, adoption, and outcomes.

Caveat: OECD research should be treated as exposure and policy context unless a specific observed employment outcome is being cited.

### Microsoft Research

Used for occupation-level generative AI applicability research and task-level interpretation of where AI systems may be useful in real work.

Caveat: research on applicability is not the same as proof of displacement. It should be used to interpret where AI can affect work activities, not to claim deterministic job loss.

### Anthropic Economic Index

Used for evidence about observed AI usage patterns across tasks and occupations, especially where people are using AI for augmentation, automation-like workflows, writing, analysis, coding, and other knowledge-work activities.

Caveat: usage data reflects activity on Anthropic systems and should not be generalized to the whole labor market without qualification.

## Robotics and physical automation

### International Federation of Robotics (IFR)

Used for industrial robot installation and adoption trends.

Caveat: robot installation counts are useful for automation adoption trends but do not map directly to job loss without sector and geography context.

## Workforce outlook and skills

### World Economic Forum (WEF)

Used for employer survey context, job transformation narratives, skills demand, and future-of-work framing.

Caveat: survey-based forecasts reflect employer expectations and should be labeled separately from observed outcomes.

### Microsoft Work Trend Index

Used for company-produced survey and workplace trend context around AI adoption, AI agents, productivity expectations, and changing work practices.

Caveat: Work Trend Index is company-produced research. Treat it as survey and market-context evidence, not an official labor statistic.

### Stanford AI Index

Used for broad AI ecosystem context, including investment, adoption, infrastructure, benchmarks, policy, and economy/labor-market signals.

Caveat: AI Index is a high-level synthesis. Use it to contextualize trends, and cite more specific primary sources when making narrow occupation-level claims.

## AI adoption and productivity studies

Source families to track:

- academic studies on generative AI productivity effects;
- field experiments in software, customer support, writing, legal, and knowledge work;
- industry reports on enterprise AI adoption;
- reputable survey data on AI tool usage.

Caveat: productivity gains vary heavily by task, worker skill level, workflow design, and measurement period.

## Company layoff and restructuring signals

Used for the Skynet Jobs layoff tracker and editorial analysis when companies publicly cite AI, automation, productivity, restructuring, AI-native org design, or reallocation toward AI infrastructure.

Preferred source order:

1. Company filings, investor disclosures, official blogs, and executive memos.
2. Primary reporting from Reuters, AP, Bloomberg, WSJ, The Verge, TechCrunch, Business Insider, Fast Company, and comparable publishers.
3. Secondary summaries only when they point back to primary reporting or filings.

Important: a layoff can be AI-linked without being direct AI replacement. Tracker entries should distinguish direct company-stated AI substitution from broader AI-era restructuring or analyst attribution.

Current source clusters added in the July 2026 update:

- Microsoft 2026 layoffs and company transformation language.
- Meta 2026 layoffs, AI-focused transfers, AI-native org design, and later caveats about agent progress.
- Oracle, Atlassian, Snap, Block, Cisco, Intuit, Coinbase, WiseTech Global, Wix, Angi, GM, Groupon, and GitLab AI-linked layoff/restructuring reports.

## AI tools and workflow automation products

Used for the AI Tool Tracker, sector notes, and role-level threat narratives.

Preferred source order:

1. Official product pages and deployment announcements.
2. Customer case studies from identifiable enterprise users.
3. Reputable reporting about production deployment, funding, adoption, or layoffs connected to tool usage.
4. Public benchmarks only when they map to real workflows.

Current tool categories requiring regular review:

- Enterprise agents: Salesforce Agentforce, ServiceNow AI Agents, Sierra, Zendesk AI agents, UiPath agentic automation.
- Coding agents: GitHub Copilot, Cursor, OpenAI Codex, Claude Code, Devin.
- Legal agents: Harvey, CoCounsel, Legora, Spellbook.
- Healthcare documentation: Abridge, DAX/Copilot ambient clinical documentation.
- Finance and procurement agents: Ramp agents, Intuit/QuickBooks AI, Bloomberg Terminal AI/ASKB.
- Autonomy and robotics: Waymo, Aurora, Gatik, Kodiak, Figure AI, Agility Digit, Amazon warehouse robotics.
- Creative generation: Sora, Runway, Google Veo, Adobe Firefly, Midjourney, Suno, Udio, ElevenLabs.

## Responsible AI and safety references

### OpenAI safety and platform guidance

Used for general safety framing around responsible AI use, privacy boundaries, evaluation, human review, and deployment caution where relevant.

Caveat: provider documentation is not independent labor-market research. Use it for tool-use and safety framing, not as evidence of employment effects.

### Anthropic Claude documentation

Used for prompt engineering and model-use guidance, especially where analysis discusses instruction quality, role boundaries, review practices, or safe operational use.

Caveat: provider documentation should be labeled as provider guidance and not treated as independent evidence of labor-market impact.

## Source quality notes

Prefer primary sources, peer-reviewed research, official statistics, and original publisher data. Secondary analysis may be useful, but it should be labeled as interpretation.
