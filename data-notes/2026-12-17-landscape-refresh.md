# AI jobs landscape refresh — December 17, 2026

Status: the owner-authorized application revision is merged into `main`, deployed, and verified live. See the [release verification record](2026-12-17-landscape-release.md). This remains an AI-assisted primary-source review, not independent human sign-off or blanket accuracy certification.

The [December 16 audit](../audits/2026-12-16/README.md) is the baseline. The [machine-readable evidence packet](../refreshes/2026-12-17/README.md) records the replacement data, sources, limits, and article corrections. Historical audit findings are preserved rather than rewritten as if corrections already existed.

## Occupational facts

All 60 stable role IDs now have a mapping record. Fifty-eight use named BLS occupations; robotics engineer and rideshare driver have no comparable estimate supplied. Mapping a generic title to a broader category is explicitly labeled, not presented as an exact statistical match. See [the complete factual register](../refreshes/2026-12-17/occupational-facts.csv).

Source: [BLS Table 1.2](https://www.bls.gov/emp/tables/occupational-projections-and-characteristics.htm), checked December 17. Employment describes 2025 National Employment Matrix coverage, including self-employment. Median wages describe May 2025 wage-and-salary workers, excluding self-employment. Projections describe 2025–35 changes, not observed annual hiring or an AI effect. Actors and musicians retain hourly medians from their linked OOH profiles; no annual conversion is inferred. National medians are not starting pay, personal forecasts or local vacancies.

The revision withdraws all 60 unsupported occupation-wide productivity percentages and all 60 unsupported annual-change percentages. It replaces wages and employment with the mapped, dated source observations. Overlapping mappings are not summed into sector employment; occupation medians are not averaged and mislabeled a sector median. Career-comparison subgroup wages remain a separate 13-profile snapshot; their values were rechecked December 16 and retained.

Legacy /100 role indices are preserved for stable comparisons and personal saved state, but their missing per-role derivation and calibration dates are prominently disclosed. They were **not recalibrated** from this refresh, from BLS growth, or from layoff headlines. Existing index bands and score-based rankings remain editorial rather than validated forecasts. A complete new scoring model would require a separate documented calibration project.

## Dashboard: use the right population and period

| Indicator | Retained observation | Definition and limit |
| --- | --- | --- |
| [BLS November release](https://www.bls.gov/news.release/archives/empsit_12042026.pdf), December 4 | Payroll change −6,000; unemployment 4.0% | Revisable U.S. monthly estimates; no AI attribution. |
| [Challenger November report](https://www.challengergray.com/wp-content/uploads/2026/12/Challenger-Report-November-2026.pdf), December 3 | 142,393 AI-cited announcements within 692,510 total, January–November | U.S.-based employer announcements and stated reasons, not completed or proven AI-caused separations. AI is a subset, never added to the total. |
| [IFR 2026 executive summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2026_-_Industrial_Robots.pdf), September 24 | 5,079,078 industrial robots in operation; 603,307 installed in 2025 | Global industrial stock and annual flow are separate. No humanoid census or worker-equivalence inference. |
| [IFR 2025 executive summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Industrial_Robots.pdf) | 542,076 industrial installations in 2024 | Observed prior-year point for the installation chart; forecast points removed. |
| [McKinsey 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai), August 25 | 44% reporting enterprise scaling; May 4–June 8 fieldwork, 1,719 respondents in 97 countries | Different question from 88% regular use in a function in its [2025 report](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2025). Not a connected comparable time series or firm census. |

Productivity studies now have separate evidence cards. The 2023 Copilot experiment’s 55.8% task-time result, the HBS/BCG consulting task result, and the published 2025 support study’s 15% issues-resolved-per-hour estimate have different tasks and denominators. [METR’s February 2026 design update](https://metr.org/blog/2026-02-24-uplift-update/) supplies counterevidence and explains why its early-2025 slowdown and later unreliable results cannot establish universal current uplift. No common positive bar chart or occupation-wide productivity estimate is inferred.

A new dated source selection also links [Anthropic’s December 15 internal agent study](https://www.anthropic.com/institute/scaling-agents): about 43,000 concurrent agents on its most-used platform in October versus about 5,300 employees. These are company observations; software concurrency is not workers replaced, and activity volume is not a productivity measure. The site does not extrapolate a frontier lab’s staffing pattern to the economy.

## Workforce additions and unit decisions

Five additions extend the source-reviewed catalog from 48 to 53. The original 48 retain their October 14 source-interpretation dates and status at disclosure. This is selected coverage, not an exhaustive list of events through December 17.

| Disclosure | Decision |
| --- | --- |
| [FICO October 6 8-K](https://www.sec.gov/Archives/edgar/data/814547/000119312526415732/d127042d8k.htm) | Approximately 15% of positions, plan committed October 1, expected substantial completion fiscal Q3 2027. Eligible plan, absolute count unknown. AI-driven development is one of several mechanisms. |
| [DNB October 6 release](https://www.ir.dnb.no/press-and-reports/press-releases/dnb-making-organisational-changes-technology-services-2485833) | About 400 full-time equivalents in Technology & Services; Q4 expected downsizing. Eligible FTE plan; not 400 verified people or completed separations. |
| [Barclays October 22 presentation](https://home.barclays/content/dam/home-barclays/documents/investor-relations/ResultAnnouncements/Q32026Results/Q326-Results-Presentation.pdf), slide 10 | c.5,000 expected full-time employee reductions from FY26 structural cost actions, subject to consultation. Source writes FTE but footnote defines **full-time employees**, so normalized to people, not DNB-style full-time equivalents. c.60% support-functions wording applies to H2 actions. |
| [Vanta December 16 company note](https://www.vanta.com/resources/changes-to-vantas-team) | About 16% of its team. Eligible announced plan with unknown absolute people count. Organizational overlap and changed software development are described; AI attribution is contextual, not a measured direct-replacement finding. Do not multiply an external headcount by 16%. Official page says December 16 despite earlier U.S. reporting date. |
| [P&G November 19 Investor Day](https://www.pginvestor.com/events-and-presentations/event-details/2026/PG-Investor-Day-2026/default.aspx), [presentation](https://s204.q4cdn.com/332108499/files/content_files/PG-Investor-Day-2026-web.pdf), slide 64 | 20–30% product-supply workforce reduction commitment, **including contractors**, by 2030. Source-reviewed but excluded from layoff aggregates: mixed population, prospective target, no comparable absolute employee count. Range retained in text rather than forced into a single-value percentage field. |

The P&G PDF was retrieved directly and text-extracted after browser extraction failed; the event page establishes its date. No private source capture is committed to this public repository.

The unchanged shared aggregation rules produce 20 eligible plan records and 33 exclusions. Separate figures: about 400 FTE (one record); more than about 34,241 people plus four unquantified records (17 records); about 2,000 positions plus one unquantified record (two records). No eligible completed-layoff group exists in this curated subset. This does not establish zero real-world layoffs. Do not add these unit groups or combine them with Challenger.

## Products, sectors, career and learning guidance

Thirty product entries now carry dated first-party URLs, narrow descriptions, access status, and limits. Unsupported numerical maturity scores are withdrawn. Sora is archived as discontinued (app/web April 26; API September 24, 2026), and access-limited entries are excluded from role recommendations. Four current vendor-documented additions are Agentforce, Codex, Claude Code and Abridge. See the [complete catalog source register](../refreshes/2026-12-17/tool-sources.json).

All 14 sector narratives remove deterministic winners/losers, unsupported employment effects and blanket deployment claims. All 60 role task explanations and 30 pivot rationales are bounded editorial interpretations, not measured outcomes. Training, licensing, local demand, and transition costs still matter. The 10 task families remain editorial examples rather than measured exposure shares; universal legal/medical review claims were narrowed. No browser-storage schema or personal plan data changed.

Learning destinations were checked in the audit; known redirects were updated in the main catalog and applicable career tracks. Access-limited or broad portals are not certified curricula. Free access does not establish free certification, labs or usage, and provider familiarity does not establish employer recognition.

## Historical analysis and corrections

Seven items have explicit December 17 correction/source notes, with original dates retained; [the correction register](../refreshes/2026-12-17/article-corrections.json) gives each decision. September’s release is now an archived BLS vintage, rather than evidence that monthly sector movements validate AI indices. Microsoft’s buyout article cites its annual report for $133.749bn fiscal-year net income and its dated June 30 headcount denominator; eligibility, acceptance and departures remain separate. Unsupported market-cap comparisons, exit scenarios and universal legal disclosure assertions were withdrawn.

The Microsoft catalog date of July 2 predates the July 6 statement it discusses. The inconsistency is explicitly disclosed in its correction note; no invented original release date repairs the history. The Meta analysis removes the combined layoffs-and-transfers headline and uses dated primary investor remarks. Two conceptual primers now identify their editorial status, add evidence and distinguish task hypotheses from measured job losses. The November numbers piece has a repaired companion link.

Other historical articles retain their original observation windows and carry a link to current indicators. This refresh is not a fresh verification of every sentence of every historical article. Approved weekly article payloads and cover hashes remain unchanged; normal date gating materializes the three installments already due on December 17 and keeps four future installments outside the client and discovery files. No deployment is inferred from a local build.

## Missing historical references and publication boundary

The local research checkout did not contain the previously advertised October 14 workforce audit note or November 18 numbers note. This new dated ledger is the honest replacement destination. It does not claim those missing notes were published in the past or fabricate 42 retroactive company memos. The preserved source catalog and December audit record what was actually available to this review.

The public research repository contains evidence, not the private application source or deployment infrastructure. Publishing this packet establishes repository availability only. The application’s lint, tests, build and review history are recorded separately in its implementation report. Owner authorization, the successful production release and live checks are now documented in the release verification record linked above.
