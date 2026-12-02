# Weekly article release authorization — December 1, 2026

## Authorization and timing

The owner authorized one article per week starting one week after the latest published article (November 20). On December 1, after the date arithmetic was explained, the owner selected: publish the November 27 installment now and schedule the other six weekly. The approved editorial sequence is robotics, reskilling, freelance, working time, coding, healthcare, legal.

Article dates and actual releases are separate. Robotics is assigned November 27 and was actually released and verified December 1. Subsequent installments are scheduled for Fridays at 12:05 p.m. America/New_York, December 4–January 8. No earlier deployment or source check is claimed by the backdated article date.

| Article | Article date | Status at preparation |
| --- | --- | --- |
| [Look past the humanoid demo: where robots are being bought](https://jobs.skynetproxy.com/analysis/robots-beyond-the-humanoid-demo) | 2026-11-27 | Published December 1; verified live |
| [“Just reskill” is not a career-transition plan](https://jobs.skynetproxy.com/analysis/beyond-just-reskill-career-transition-plan) | 2026-12-04 | Scheduled; not yet published |
| [The freelance AI boom can mean more work for less per contract](https://jobs.skynetproxy.com/analysis/freelance-ai-work-volume-and-contract-value) | 2026-12-11 | Scheduled; not yet published |
| [AI promised time back. Why are some users working longer?](https://jobs.skynetproxy.com/analysis/ai-time-savings-longer-workdays) | 2026-12-18 | Scheduled; not yet published |
| [The AI coding productivity debate needs a reset](https://jobs.skynetproxy.com/analysis/ai-coding-productivity-debate-reset) | 2026-12-25 | Scheduled; not yet published |
| [In healthcare, the AI story to watch is the paperwork](https://jobs.skynetproxy.com/analysis/healthcare-ai-paperwork-and-capacity) | 2027-01-01 | Scheduled; not yet published |
| [AI can write the brief. Who gets the savings?](https://jobs.skynetproxy.com/analysis/legal-ai-who-gets-the-savings) | 2027-01-08 | Scheduled; not yet published |

## Sources and quality

The [November 20 preparation record](2026-11-20-seven-article-preparation.md) documents the substantive editorial pass, claim boundaries, counterevidence, source-access limits and cover integrity for all seven. Its original checksum manifest is a historical preparation snapshot; current authorization metadata changes those file hashes. The [weekly release manifest](../editorial/2026-11-05-ai-market-series/weekly-release-2026-12-01.json) records the new metadata and dates.

Robotics primary sources rechecked December 1:

- International Federation of Robotics, *Five Million Robots now Operate in Factories Globally*, published September 24, 2026: https://ifr.org/ifr-press-releases/news/five-million-robots-now-operate-in-factories-globally . The release reports 2025 operational stock of five million, more than 600,000 annual installations, China installations +20%, and Japan −19%. These are distinct stock/flow and regional measures, not employment outcomes.
- IFR, *Global Sales of Professional Service Robots Surge 24%*, published September 30, 2026: https://ifr.org/ifr-press-releases/news/global-sales-of-professional-service-robots-surge-24-percent . The release reports 117,500 transport/logistics units sold in 2025 (+21%), and approximately 7,000 full-size humanoids above 140 cm. Intended commercial use is not proof of autonomous operation or utilization. The association's commercial interests and the article's employment-inference limits remain explicit.

Both original pages were read. The retained article claims match them. No field visit, interview, new staffing outcome, or robot-to-job conversion is claimed. The remaining six retain their November 20 source-review dates; scheduling is not a future research refresh. Healthcare and legal retain their documented access and comparison limitations. Freelance figures remain explicitly hypothetical, and the reskilling scorecard remains a planning framework rather than a validated intervention.

## Publication implementation

The application keeps approved future article payloads and covers outside public assets and client imports. A New York date gate materializes only due articles before development, lint, tests and production builds. The same gate controls covers and both AI discovery guides. The public catalog then drives pages, homepage/analysis features, the career brief, RSS and sitemap. The generator checks approved content and cover hashes; future content is not hidden merely by a browser clock or navigation filter.

The initial robotics page uses Article datePublished November 27 and dateModified / sitemap lastmod December 1, with its actual-release disclosure in source notes. Subsequent article dates are schedule assignments; actual deployment receipts are GitHub Actions runs, not promises that a scheduled job cannot fail. Friday builds stop deploying outside the approved six-installment window; manual/main builds include only installments whose dates have arrived. No recurring research review or guaranteed exact start time is implied; GitHub scheduled runs can start late.

All seven covers retain their existing bytes, alt text and AI-generated illustration disclosures. Published prose keeps source links and semantic, horizontally scrollable tables. No role-risk score, workforce metric or dataset-review date changes.

## Deployment verification

**Robotics published and verified live December 1, 2026.** Application revision `fbf1afda3e9bdd4700efe60becf570a42729768a` deployed successfully in [GitHub Actions](https://github.com/babbabooieq/future-job-insights/actions/runs/46782317985). Direct HTTPS verification completed **2026-12-01 19:53:11 EST** (2026-12-02T00:53:11.236872+00:00).

- Article HTTP 200; all 34 prose/headings/source-note segments checked against approved copy, together with every source link, canonical, November 27 Article datePublished, December 1 dateModified, a single cover, alt text and AI-illustration disclosure.
- Cover HTTP 200; approved WebP SHA-256 matched exactly.
- Homepage, Analysis, career brief, RSS, sitemap and both AI discovery guides returned HTTP 200 and include robotics. RSS has 17 analysis items, the November 27 item date and December 1 recorded feed-change date; sitemap lastmod is December 1.
- All six future article URLs and all six future covers returned HTTP 404. Their titles and slugs are absent from current discovery/feed pages and the fetched entry assets.
- Local and deployed gates passed lint, all 133 tests and build. Local TypeScript passed with zero errors; artifact inspection confirmed six future payloads/covers and the development-only reader excluded from production.
- The deployment workflow is active and includes the Friday trigger and bounded release-window job. Actual future release receipts are those subsequent GitHub Actions runs; this record does not claim six deployments in advance.

The workstation resolver was unavailable; fresh public DNS confirmed the CDN alias. Requests preserved the canonical HTTPS host, TLS SNI and normal certificate validation. No certificate bypass was used.

This is an as-of-December-1 authorization/publication record, not a live CMS status API. The six future research-file flags remain an explicit scheduled snapshot until their release receipts are reconciled; the production date-gated catalog and deployment receipts establish actual availability.
