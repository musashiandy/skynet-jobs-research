# Site accuracy and freshness review — December 16, 2026

**Finding: the site cannot currently receive a blanket accuracy or freshness clearance.** Its strongest recent articles and career-comparison wages are substantially better supported than the older role, tool, sector and rotating-headline catalogs. Some important problems identified in October remain in those catalogs.

This is an AI-assisted research review, not a human editorial sign-off. It inventories the local content collections, tests the existing workforce arithmetic, checks original-source access and verifies selected material claims against primary sources. It does **not** certify that every historical statement, employment outcome, provider price or subsequent company filing has been independently reverified. Every unresolved area is identified below and in the row-level files.

## Baseline and coverage

Review date: **2026-12-16, America/New_York**. Application baseline: `358f52d979915749c77d938e921e880f8f17b605`. Research baseline: `f234601`. The [inventory](inventory.json) records source-file hashes and collection counts so this review cannot silently become a certification of later changes.

| Surface | Coverage | Decision |
|---|---:|---|
| Role profiles and their use in cards, ticker, rankings and suggestions | 60 roles; 240 wage/employment/YoY/productivity values | Rebuild measurement provenance; withdraw unsupported figures |
| Role exposure indices | 60 | Editorial estimates; a per-role derivation and review trail are missing |
| Headline cards and chart rows | 19 | Verified corrections recorded; older historical points require source-vintage reconciliation |
| Tool tracker | 26 products and maturity scores | Correct availability/claims; numerical maturity is unsupported precision |
| Sector profiles | 14 | Rewrite deterministic predictions with bounded evidence |
| Rotating archive headlines | 20 | All lack original publication dates and direct source URLs in the record |
| Workforce tracker | 48 events; 54 cited sources | Counting structure reproduces; historical disclosure review is not current completion verification |
| Career-comparison wages | 13 profiles across 12 BLS pages | All 13 amounts match the current May 2025 profile figures |
| Articles | 17 materialized entries plus 6 other authorized installments | Individual decisions recorded; no blanket fresh fact-check clearance |
| Main learning catalog | 22 entries | Provider/destination checks recorded; enrollment and costs need bounded wording |
| Other structured guidance | 204 records | Cataloged as editorial guidance/self-assessment; not empirical outcome data |

The 204-record guidance file is a structural disposition, not 204 newly validated empirical studies. It includes pivots, transferable skills, task labels, quiz questions, personal reflections, project ideas and preparation suggestions. Their useful purpose does not establish predictive validity.

Public pages checked included the homepage, analysis, workforce tracker, sectors, tools, career comparison and the reskilling article. The browsing service returned differently aged crawls for different pages. Direct shell retrieval failed DNS resolution. These constraints prevent a reliable claim that every current deployed page, sitemap or scheduled release was checked live. An inaccessible source is not automatically a broken URL or a false claim.

## First corrections

### 1. Remove unsupported occupational measurement claims

Each role supplies a median wage, employment count, annual employment change and AI productivity percentage without record-level source URLs, occupation codes or measurement provenance. The annual-change field is described as **2023→2024** in its data definition while reader-facing cards and ticker omit that period. Calling these figures static snapshots does not establish their accuracy.

The productivity values have a deeper problem: no study establishes these precise occupation-wide effects. They must not be repaired by changing the review date or substituting another plausible percentage. Remove them until an actual study, population, task, outcome and measurement period support a narrower claim. Treat the YoY series the same way unless its comparable endpoints can be recovered.

For wages and employment, map each role to a named official occupation and dataset. Some titles combine multiple occupations or include self-employed/gig workers; an approximate mapping must be explicit. BLS OEWS wage-and-salary employment and the National Employment Matrix have different coverage and cannot be silently mixed. Actor/musician hourly wage reporting also requires care; annualizing it can misrepresent actual annual earnings.

The 60 exposure indices are already labeled as indices rather than probabilities, which should be preserved. However, the candidate dimensions in the methodology do not provide a reproducible derivation for each number. Sector averages and quiz comparisons inherit that limitation. Do not assign replacement scores from headlines.

### 2. Correct availability and replacement claims

- **Sora:** the active-tool listing is obsolete. [OpenAI's discontinuation notice](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation) specifies April 26, 2026 for web/app and September 24, 2026 for the API. Archive the listing and remove active recommendations.
- **Klarna:** the tool tracker and a risk explanation say roughly 700 agents were replaced. [Klarna's February 2024 release](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/) reports a **workload equivalent**, not a verified 700-person layoff. The structured workforce record already makes this distinction; reuse it consistently.
- **QuickBooks/bookkeeping:** the 80%/80%+ automation assertions lack a defined study, task set and denominator. Withdraw them pending evidence.
- **Maturity:** all 26 product scores lack a documented scoring rubric and per-entry review date. Prefer a sourced deployment description, operational scope and reviewed date. Vendor capability or adoption claims cannot establish occupational replacement.
- **Capability language:** remove unsupported claims such as near-zero extraction errors, wholesale composer replacement, general translation elimination and nearly solved highway driving. A task that works in one defined environment does not establish occupation-wide reliability.

[Tool-by-tool decisions](tool-review.csv) include current official destinations, redirects and access limits. Udio and the redirected John Deere page did not expose enough readable content to clear their detailed claims. Aurora's current site describes driverless customer freight, while Kodiak lists a December 14 highway-service announcement; those developments warrant dated deployment notes, not arbitrary maturity increases.

### 3. Refresh headline statistics without changing their meaning

| Existing presentation | Verified correction or treatment | Evidence |
|---|---|---|
| 121,401 AI-cited announcements through October 2026; 617,189 all announced cuts | Through **November**: **142,393 AI-cited**, **692,510 all announced**. November alone: 20,992 and 75,321 respectively. | [Challenger November report](https://www.challengergray.com/wp-content/uploads/2026/12/Challenger-Report-November-2026.pdf), released December 3 |
| 4,663,698 industrial robots, IFR 2025 | **5,079,078** operating at year-end **2025**, reported in 2026. Annual 2025 installations: **603,307**. | [IFR executive summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2026_-_Industrial_Robots.pdf), physical page 4 |
| Adoption chart ends at 78% under 2025 | The November 2025 survey reports **88%**, compared with 78% in the prior wave. Resolve whether the axis represents fieldwork or publication before relabeling the older points. A 2026 report now exists. | [McKinsey 2025](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2025), [2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) |
| 300 million full-time jobs exposed | Retain only as a **2023 modeled equivalent amount of work potentially exposed**, not identified workers or an observed/current job-loss total. | [Original Goldman Sachs account](https://www.goldmansachs.com/insights/articles/generative-ai-could-raise-global-gdp-by-7-percent) |
| 25% consulting speed improvement | A bounded historical task-study result. Supply study date, tested tasks and capability boundary; do not imply economy-wide uplift. | [HBS study account](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/) |

Challenger covers U.S.-based employer announcements and employer-stated reasons. Keep it separate from the curated global company records and from verified completed separations. Its AI subset must not be stacked as additional cuts on top of its all-reasons total.

The productivity chart combines task time, issues resolved per hour and task volume. These are different endpoints, not a common percentage of labor saved. Preserve source-specific metrics and include contrary evidence. [METR's February 2026 update](https://metr.org/blog/2026-02-24-uplift-update/) specifically cautions against treating its later experiment as a reliable current uplift estimate. Historical positive experiments likewise cannot supply the missing 60 occupational productivity values.

The [19-row chart/card ledger](chart-review.csv) also identifies the seven older robotics series points and the older survey-wave labels. Their historical values were not individually revalidated from one consistent report vintage in this review. Adding the latest observation does not clear the entire historical series.

The [verified fact register](verified-facts.json) records the source, publication/observation dates, values and interpretation limits for 15 material checks. It supplies proposed corrections; those corrections have not yet been applied to the application.

### 4. Update stale projections and temper sector predictions

The claim that wind turbine technician is the fastest-growing U.S. occupation is outdated. [BLS's 2025–35 table](https://www.bls.gov/emp/tables/fastest-growing-occupations.htm) ranks nurse practitioners first, with projected decade growth of 41.0%. Wind turbine service technicians are at 29.5%. Neither is observed annual growth.

All 14 sector profiles need closer sourcing and more measured language. Examples include “paralegals collapse,” “the back office disappears,” wages outpacing inflation in most metros, tutoring outperforming most human tutors, and claims that particular careers are safe. These are not established by an exposure index or by a product launch. The [sector ledger](sector-review.csv) gives an action for every sector.

Every archived headline is missing an original date and direct source URL. The archive-rotation disclosure is helpful but does not validate individual numbers or paraphrased quotations. Hold specific unsupported assertions until their original reporting can be recovered. In particular, distinguish IBM's conditional 2023 hiring forecast, Duolingo contractors, BLS decade projections and FDA marketing authorizations. See [all 20 decisions](headline-review.csv).

## Workforce tracker: reliable structure, incomplete currency

The shared validator accepts the existing 48 records and 54 source records. Recomputing the summary matches the checked-in generated metrics exactly:

- 48 historically source-reviewed records; latest disclosure September 3, 2026;
- 16 eligible records and 32 excluded records;
- 15 people-denominated announced-plan records: a combined strict lower bound of more than about 29,241, plus three unquantified records;
- one separate approximately 2,000-position plan;
- no eligible quantified completed-layoff group.

These are reproducible catalog figures, not a new independently established AI job-loss total. Preserve unit separation, strict bounds, overlap exclusions, unknown counts and explicit contrary AI evidence. An empty completed-layoff group is an evidence gap, not zero real-world layoffs.

All **54 original source URLs** received an access attempt: **38 returned readable material; 16 were access-limited**. Reopening a source does not verify that its announced plan has now finished. Several plans had expected completion windows that have since passed; elapsed time cannot change their event type or establish actual exits. The [48-event ledger](workforce-review.csv) deliberately records current completion as unverified, and the [source-access manifest](source-access.json) preserves the limitations.

The September disclosure endpoint also leaves a coverage gap. [FICO's October 6 filing](https://www.sec.gov/Archives/edgar/data/814547/000119312526415732/d127042d8k.htm) is one concrete candidate: an approximately 15% positions-reduction plan with multiple stated mechanisms, including AI-driven product development, and expected substantial completion in fiscal Q3 2027. Its absolute count is undisclosed here. Do not convert it from an old workforce baseline or add it to totals without event/overlap review. This is an example of missing coverage, not an exhaustive late-2026 event search.

## Career, learning and analytical content

### Career comparison: preserve the supported snapshot

All **13 career-comparison median wages** match the current BLS occupational profiles. [The wage ledger](transition-wages.csv) records exact occupational scope and URLs. Keep May 2025, national median and subgroup labels. These values do not validate the older role cards, establish entry salaries, predict a personal pay increase or prove that a proposed transition is achievable. Preserve the existing credential, experience and local-demand caveats.

The 10 comparison paths and other pivot/task suggestions are editorial. Do not advertise their ranking as measured transition success or AI safety. Personal readiness scores, quiz weights, task labels and checked planning steps are self-assessment aids, not labor statistics or validated credentials.

### Learning catalog: update destinations and qualify outcomes

Provider/destination checks covered all **22** main catalog entries: 16 returned readable content, five returned insufficient content, and one was access-limited. [The learning ledger](learning-review.csv) records each entry; [the access manifest](learning-sources.json) records redirects and their limits. [Eight destinations in the four career tracks](career-track-source-access.json) received separate access checks, including incomplete-access results.

Update moved OpenAI Cookbook and Anthropic documentation addresses, Google Skills destinations and the renamed Azure learning path. The previous Llama overview now redirects to a broader Meta developer page, which does not by itself validate the old course description. Keep learning content separate from paid certificates, labs, exams, subscriptions and API/cloud usage. A landing page saying “join free” does not establish free certification. Claims of employer recognition and employability remain editorial suggestions unless supported by actual hiring or placement evidence.

### Articles: keep historical reporting dated and repair thin sourcing

The [article ledger](article-review.csv) gives a decision for all 17 materialized articles and six other authorized installments. Material checks include:

- Robotics: the original IFR releases support the article's bounded 2025 industrial, logistics and humanoid figures, including regional divergence. It is more current than the older homepage robotics card.
- Hiring: Indeed's original July report supports **71% of the increase** in software postings coming from senior roles over May 2025–May 2026. This is neither 71% of all jobs nor completed hires.
- Banking: preserve the planned-FTE, consultation and H2-footnote boundaries in Barclays' disclosure. A plan is not a verified AI replacement count.
- Microsoft buyouts: the annual report supports **$133.749bn GAAP net income** and **223,000 full-time employees at June 30**. Replace the AlphaQuery revenue-path reference with the original annual report. Eligibility, the dated denominator and actual departures remain different measures.
- September employment: the archived October 2 release supports the original **29,000** payroll estimate and **4.2%** unemployment rate. Replace the rolling BLS link, reconcile the remaining household/revision details, and avoid turning sector alignment into AI causation.
- Chronology: the July 2 Microsoft article's 4,800-role claim needs reconciliation with the matching July 6 company disclosure, including any intentional backdating and actual release date.
- The older Microsoft and Meta essays lack direct URLs, and the two earliest essays have no source URLs in their bodies. General source-family lists are insufficient for specific corporate or career claims.

Preserve a dated article's original observation window and report corrections transparently. A new monthly release does not make the original vintage false. For a current labor-market summary, the November release, issued December 4, is now available; it is not a measurement of AI's contribution.

### Scheduled content and public evidence links

Three installments are due by December 16 under the existing authorization; four are still future-dated. The local generated catalog contains only the first weekly payload, while the browsing service retrieves the December 4 reskilling page. The December 11 freelance page could not be confirmed through this tool. This mixed evidence warrants a separate deployment/output check; it does not prove a failed release. Do not run preparation/build hooks, expose future payloads or change authorized hashes as a side effect of this audit.

Two literal public research-note targets in application content are absent from the synced research tree:

- `data-notes/2026-10-14-remaining-workforce-source-audit.md`
- `data-notes/2026-11-18-ai-jobs-numbers.md`

The companion October audit document also refers to per-company October reference notes that are absent here. Restore an honestly dated evidence record or change references to a real replacement. Do not fabricate a historical review or deployment verification. The root research methodology, dictionary and limitations have been updated with this audit to stop describing the removed numerical AI-link score as current practice.

## Implementation order and acceptance

1. Correct Sora availability and Klarna equivalence everywhere; withdraw unsupported occupational productivity/YoY figures and unbounded numerical capability claims.
2. Refresh sourced headline figures, observation periods and chart definitions together. Add structured provenance; use an explicit unavailable state where verification is missing.
3. Rebuild role wages/employment from documented occupational mappings. Retain interpretive indices only with transparent evidence/rubric limits.
4. Reconcile the workforce evidence trail and subsequent disclosures, then review additions individually. Do not mark all 48 current by changing one timestamp.
5. Rewrite tool/sector/headline copy; repair article references, chronology, moved course links and publication-output checks.
6. Validate each changed value against its evidence record and render the actual UI/discovery output. Run the application's required checks for implementation, respecting its scheduled-content gates. Publish companion research before application links to it; deployment requires the separate publication authorization specified by the app.

Acceptance requires source URLs, observation periods, definitions, units, geography, review scope and visible limitations to travel with the relevant claim. Arithmetic and working links are necessary; neither establishes causal attribution or truth by itself.

## Verification performed

Catalog counts, hashes, unique IDs, JSON/CSV validity, local Markdown links and the 13 wage/source mappings were checked. The application's existing workforce validator and aggregator ran directly without its preparation/build hooks and reproduced the generated summary. The application working tree was checked for changes. No application implementation, score, public statistic or deployment was changed by this research review.

## Files

- [Inventory and hashes](inventory.json)
- [15 material primary-source checks](verified-facts.json)
- [19 chart/card rows](chart-review.csv)
- [60 roles](role-review.csv), [26 tools](tool-review.csv), [14 sectors](sector-review.csv), [20 headlines](headline-review.csv)
- [48 workforce events](workforce-review.csv), [54 source access checks](source-access.json)
- [13 supported wage figures](transition-wages.csv)
- [23 article/catalog entries](article-review.csv)
- [22 learning entries](learning-review.csv), [provider access checks](learning-sources.json), [product sources](tool-sources.json)
- [Eight career-track learning destinations](career-track-source-access.json)
- [204 other guidance records](guidance-review.csv)
