# Methodology

[December 17 implementation evidence](data-notes/2026-12-17-landscape-refresh.md) supersedes the December 16 baseline where an implemented correction is explicitly recorded. Application publication remains separate.

Skynet Jobs is an AI job-risk tracker. The goal is not to claim perfect forecasts. The goal is to make automation exposure, AI adoption, productivity uplift, and workforce displacement signals easier to inspect and discuss.

## Research posture

Skynet Jobs should distinguish between:

- observed data;
- source-reported estimates;
- modeled exposure;
- analyst interpretation;
- forecasts or scenarios.

These categories should not be blended into a single claim without labeling.

## Current data posture

Current audit: [December 16, 2026](audits/2026-12-16/README.md). This note describes interpretation and counting rules; it does not establish that every existing number has adequate provenance. Unsupported occupational figures and missing score derivations remain open findings in that review.

The production website currently uses curated static data. That keeps the public site fast, low-cost, and resilient. Research inputs and methodology notes can evolve independently from runtime infrastructure.

Planned v2 architecture may introduce nightly research workflows that produce reviewed static snapshots. The production site should still prefer static published artifacts over direct runtime database reads for public metrics.

## Role risk model

Role risk should be treated as a composite index, not a direct probability that a job disappears.

Candidate model dimensions include the following. These are proposed inputs, not a documented calculation of the site's existing 60 scores:

- task automation exposure;
- share of work tasks affected by AI;
- current AI capability fit;
- adoption speed in the occupation or sector;
- regulatory and safety constraints;
- physical-world requirements;
- human trust and accountability requirements;
- wage/cost pressure;
- evidence of current displacement or hiring slowdown;
- evidence of productivity uplift without displacement.

## Suggested scoring bands

- 0-24: Low exposure
- 25-49: Moderate exposure
- 50-74: High exposure
- 75-100: Critical exposure

These are communication bands, not mathematically precise categories.

## Layoff attribution model

The current workforce tracker uses distinct event types, quantities, source-review status and categorical attribution. The numerical AI-link score described in early July notes is historical and is not the current aggregation rule.

Attribution categories distinguish company-stated AI rationale, contextual links, analyst attribution, no established link and unverified attribution. A company-stated rationale can describe investment reallocation or organizational change; it does not independently identify worker-level substitution or causation.

Keep announced reduction plans, completed layoffs, contractor reductions, attrition, hiring avoidance, headcount change and workload equivalents distinct. Preserve source dates, status at disclosure, effective periods, geography, units, percentage denominators, uncertainty bounds and overlapping event scope.

Only source-reviewed, explicitly eligible records with cleared overlap enter matching event-type/unit figures. The current aggregation admits reviewed layoff plans and completed layoffs in people, positions or FTE, subject to quantity/bounds checks. Other signals remain individually visible outside these figures. Never calculate a single mixed AI-job-loss total.

Unknown quantities remain unknown. Open upper bounds are not eligible for the combined lower-bound figures; strict lower bounds retain their operator. Do not turn percentages into exact cuts using old workforce baselines or combine related announcement tranches without reconciliation.

Source interpretation review verifies what a dated disclosure supports. It is not proof of completed separations, comprehensive event coverage or current AI causation. Update completion only from subsequent evidence about that same event, not an elapsed deadline. See [attribution and counting rules](methodology/ai-layoff-attribution.md).

## Change discipline

When a metric changes, record:

- date of change;
- source or reason;
- affected metric or role;
- old value;
- new value;
- confidence level;
- reviewer notes.

## Human review

AI-assisted research can help discover, summarize, and compare sources, but public-facing claims should be reviewed before publication. AI-generated summaries should preserve source attribution and uncertainty.
