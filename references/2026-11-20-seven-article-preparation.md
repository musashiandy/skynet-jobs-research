# November 20 source refresh: seven prepared articles

Checked **2026-11-20, America/New_York**. Applies to full drafts **04–10**, not the historical November 5 briefs. This is an editorial preparation record, not a publication or deployment receipt. The articles remain `status: draft`, `published: false`; `editorial_status: publication_ready` records this preparation pass, not owner authorization to publish.

The [original register](2026-11-05-ai-market-series-sources.md) and [November 7 supplement](2026-11-07-ai-market-series-draft-refresh.md) retain their historical dates. This note supersedes their pending refresh instructions for the claims actually retained below. It does not claim exhaustive coverage of all new research, independent replication, full-text access to every paper, or human editorial approval.

## New sources

### S25 — Shifting Work Patterns with Generative AI

- Authors: Eleanor Wiske Dillon, Sonia Jaffe, Nicole Immorlica, Christopher T. Stanton. Three Microsoft Research affiliations; vendor involvement disclosed in article 04.
- Inspected artifact: [arXiv version 4 PDF](https://arxiv.org/pdf/2504.11436v4), abstract, introduction and Table 1. [Version record](https://arxiv.org/abs/2504.11436v4) says revised November 13, 2025; PDF cover says November 17, 2025. Do not silently resolve this discrepancy by inventing a date. The unversioned HTML retrieved during this review displayed an August 2026 date; the article deliberately uses the pinned v4 PDF.
- Design: randomized Microsoft 365 Copilot access, 7,137 workers in 66 firms, six-month experiment. The approximately two-hour weekly email saving is a user-effect estimate, not the intent-to-treat effect of offering a license. Table 1 distinguishes those estimands.
- Limits: selected firms, vendor application telemetry, incomplete visibility of total work. An email reduction is not an equivalent reduction in total weekly hours. Working paper; not described as peer reviewed.
- Used in 04 as evidence against an inevitable extension of the workday.

### S26 — The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers

- Authors: Kevin Zheyuan Cui, Mert Demirer, Sonia Jaffe, Leon Musolff, Sida Peng, Tobias Salz.
- Inspected artifact: [June 2025 author manuscript](https://www.mertdemirer.com/Papers/Demirer_AI_productivity.pdf), abstract, introduction, experiment and outcome definitions. A later journal record exists (DOI 10.1287/mnsc.2025.00535); no claim of identity with that version is made.
- Randomized corporate access experiments in 2022–2023, Microsoft, Accenture and an unnamed Fortune 100 company. Pooled analysis sample 4,867; preferred instrumental-variable estimate for induced users: 26.08% more completed tasks, standard error 10.3 percentage points. Gross experiment enrollment and final pooled analysis sample must not be conflated.
- Limits: noisy separate experiments, imperfect adoption, older autocomplete-style Copilot, pull-request outcome boundary. Not a current-agent trial or a complete lifecycle-value measure. Two Microsoft-affiliated authors; company-supplied data.
- Used in 05 as positive measured evidence, explicitly contrasted with METR's different setting.

### S27 — Benefits that Last: Long-Term Impact and Cost-Benefit Findings for Year Up

- Authors: David Fein and Samuel Dastrup, Abt Associates, for HHS/ACF/OPRE. OPRE Report 2022-77, **March 2022 on the cover**; April in the filename is not substituted for the cover date.
- Inspected artifact: [full report on evaluator's website](https://www.abtglobal.com/files/insights/reports/2022/year%20up%20long-term%20impact%20report_apr2022.pdf), executive summary, program description, Exhibit 2-1. The [ACF-hosted copy](https://acf.gov/sites/default/files/documents/opre/year%20up%20long-term%20impact%20report_apr2022.pdf) returned 403 during this check; the evaluator's copy was accessible.
- Random assignment of 2,544 eligible applicants in 2013–2014, ages 18–24, program package including instruction, internships, stipends and support. Confirmatory quarterly earnings effect in follow-up quarters 23–24: +$1,895, rounded 28% versus comparison mean. This is approximately six years after assignment; seven-year follow-up coverage does not make the confirmatory result a year-seven endpoint.
- Limits: historical young-applicant program, not retraining after AI displacement. Package evaluation cannot identify the effect of individual components or guarantee another population's return.
- Used in 10 as an evaluated example of a supported route into work.

### S28 — AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure

- Publisher: METR. Published November 20, 2026.
- Inspected artifact: [research update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), reached through the [METR research index](https://metr.org/research/) after direct retrieval failed. Overview and discussion of verifiable versus judgment-heavy tasks reviewed.
- Supports adding current capability evidence and a reason to retest old tools and assumptions. Does not measure software-team productivity, business returns or staffing effects. No frontier-model score or trend extrapolation is imported into the article.
- Used in 05; publication date retained separately from the older workplace experiments.

## Retained sources: what was checked and what the copy permits

| Source | Inspected artifact and retained claim | Boundary or editorial decision |
| --- | --- | --- |
| S19 ActivTrak, October 29, 2026 | [Issuer release](https://www.prnewswire.com/news-releases/activtrak-productivity-lab-ai-users-have-workdays-up-to-90-minutes-longer-than-non-users-302923731.html): 9,140 workers, 467 enterprises, April 1–September 25; AI-user spans 8.4–9.1 versus 7.6 hours | Observational vendor sample; span includes non-work intervals. No causal 90-minute penalty. |
| S07 METR, February 24, 2026 | [Experiment redesign](https://metr.org/blog/2026-02-24-uplift-update/): earlier 19% slowdown and follow-up selection problems | Earlier result retains its population and period; later uncertainty does not establish a universal reversal. |
| S08 METR, May 11, 2026 | [Technical-worker survey](https://metr.org/blog/2026-05-11-ai-usage-survey/): 349 respondents, February–April collection, perceived speed versus value | Convenience/self-report evidence; no national productivity estimate. |
| S09 Lukac et al., November 26, 2025 | [PMC manuscript](https://pmc.ncbi.nlm.nih.gov/articles/PMC12768499/): 238 physicians, November 2024–January 2025. Nabla relative change −9.5% (95% CI −17.2 to −1.8); DAX −1.7% (CI −9.4 to +5.9), not statistically significant | **Methods: time-in-note excludes AI-draft editing within the vendor platform.** Added beside result. Full manuscript was accessible on initial inspection; subsequent fetches intermittently returned a browser challenge. No total-effort or safety guarantee. |
| S10 Chowdhury et al., May 2026 issue | [Duke institutional abstract](https://scholars.duke.edu/publication/1706148), exact title in original register: 160 clinicians, 136 survey respondents, product differences | Resolves prior incomplete direct PubMed access for the limited abstract-level claims. No unverified field dates or full-text claim. Two-product crossover is not a no-AI experiment. |
| S11 Nguyen et al., October 19, 2026 | [Indexed primary PubMed abstract](https://pubmed.ncbi.nlm.nih.gov/42897388/), exact title in original register: 20 patient interviews, communication/comfort themes | Direct page sometimes returns only footer. Indexed primary record reviewed, not secondary news or full manuscript. No population satisfaction or clinical-safety estimate. |
| S22 BLS, November 6, 2026 | [October employment release](https://www.bls.gov/news.release/archives/empsit_11062026.htm): healthcare +42,000 | Sector payroll estimate is not a documentation-role or causal AI measure; revisable. |
| S12 Clio, October 26, 2026 | [2026 Legal Trends announcement](https://www.clio.com/about/press/2026-legal-trends-report/), exact release title in original register | Own-product/customer comparisons, U.S. survey streams separate from operating data. Full-report matching detail unavailable: precise adopter revenue premiums omitted. 42% billable share for 2026 is a **projection**, 39% for 2025 is comparator. Staffing evidence is respondent attribution. |
| S13 Thomson Reuters, 2026 edition | [Legal report page](https://www.thomsonreuters.com/en/institute/future-of-professionals-2026/report-legal): 71% expectations versus 28% reported pricing actions | March–April, 736 law-firm responses in 46 countries (421 U.S.), 203 corporate-legal responses globally. Separate questions and denominators; no actual fee-saving estimate. Exact page publication day not displayed. |
| S15 IFR, September 24, 2026 | [Five Million Robots now Operate in Factories Globally](https://ifr.org/ifr-press-releases/news/five-million-robots-now-operate-in-factories-globally): 2025 stock/flow, China +20% and Japan −19% installations | Trade association estimates; geography differences are not explanations of causes or employment effects. |
| S16 IFR, September 30, 2026 | [Global Sales of Professional Service Robots Surge 24%](https://ifr.org/ifr-press-releases/news/global-sales-of-professional-service-robots-surge-24-percent): 2025 logistics 117,500 (+21%), roughly 7,000 full-size humanoids | Full-size >140 cm; intended commercial/professional use does not prove autonomous operation or utilization. No summing dissimilar categories or robot-to-job conversion. |
| S17 Upwork, July 14, 2026 | [Future Workforce Index 2026 release](https://investors.upwork.com/news-releases/news-release-details/upworks-future-workforce-index-2026-how-ai-redefining-value-work): creative/generative contract starts +90%, per-contract earnings −13%; AI-augmented professional-services volume +72%, earnings +22% | Positive category now engaged. Release says **volume**, not expressly contract starts, for professional services; copy preserves that wording. Unqualified “earnings” cannot become hourly or per-contract pay. Survey 2,400 U.S. skilled workers, March–April, separate from platform data; exact YoY endpoints undisclosed. |
| S24 Demirci, Hannane and Zhu | [Management Science publisher record](https://pubsonline.informs.org/doi/abs/10.1287/mnsc.2024.05420): historical early-post-ChatGPT postings and complexity/pay mix | Abstract-level findings only. Not individual earnings or a 2026 market series. S18 remains excluded. |
| S20 MGI, September 29, 2026 | [Workforce in motion: Skills and pathways to future jobs in the United States](https://www.mckinsey.com/mgi/our-research/workforce-in-motion-skills-and-pathways-to-future-jobs-in-the-united-states): ~11 million, range 6–16 million U.S. transitions over next decade | Multiple structural drivers and modeled scenarios; no observed AI-layoff count or guaranteed vacancies. |
| S06 Indeed, July 8, 2026 | [AI and Job Postings: From Destruction to Creation?](https://hiringlab.indeed.com/2026/07/08/ai-and-job-postings-from-destruction-to-creation/), also refreshed for article 02's release today | Seniority composition, not hires or current training-placement odds. Related link now points to published article 02. |

## Scope of the editorial judgment

All seven have an opening argument, a specific empirical case, limitations, engaged counterevidence or a plausible alternative explanation, worker and employer implications, monitoring questions and a conclusion. These elements were read in context; no heading-name test substitutes for editorial review. There are no invented interviews, facility visits, client matters or measured earnings examples. Recommendations are the articles' analysis, not claimed interventions from the cited studies.

The freelance arithmetic remains hypothetical: 300/(4+2)=50; 240/(2+2)=60; 240/(2+4)=40, gross dollars per project-hour. It excludes taxes, expenses and gaps between projects. The career scorecard is a planning aid, not a validated outcome instrument. Covers remain labeled AI-generated conceptual illustrations.

Publication dates and a release sequence remain unassigned. Recheck time-sensitive evidence if publication is deferred materially. An access limitation is not a reason to invent a finding: claims beyond the inspected abstract/announcement would require additional source review.
