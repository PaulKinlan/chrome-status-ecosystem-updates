# Methodology & Known Limitations

What the labels in a ChromeStatus Ecosystem report mean, where they come from, and where their limits lie.

## Coverage & Feature Selection

- **Which features are covered.** Every feature ChromeStatus lists for the milestone window whose stage is in `FEATURE_STATUSES`. A feature listed under several milestones is reported once, at its most advanced stage (see [Known Limitations](#known-limitations)). `MAX_FEATURES` then keeps the newest milestones first.

## Momentum & Footprint Scoring

- **Momentum** (*High* / *Moderate* / *Emerging* / *Quiet*) is **how much a feature's footprint has grown over about four weeks**, ranked against the other features.
- **Footprint.** The **footprint** is what this tool used to call momentum: a score added up from the evidence found this run:
  - Hacker News points × `1.5` and comments × `2`
  - Tweet likes × `0.5` (at most `20`) and replies (at most `15`)
  - `10` per verified article
  - `15` per standards position
  - `10` per npm package
  - `+20` for a polyfill and `+15` for demos
  It measures how much verified evidence exists about a feature, saturates for well-covered features, and does not say whether attention is growing (80 of the 87 features of one real report were *High* on it). It remains in the report as `analysis.footprint` and `analysis.momentumScore`.
- **Baseline & 4-week delta.** Every run saves each feature's footprint and underlying counts (`metrics` in `data/history.json`, one entry per week, the newest 13; a second run in the same week replaces the week's entry unless the first was measured with AI synthesis and the second was not). A feature's **change** is its footprint now minus the saved number nearest to `28` days old, no younger than `21` and no older than `35` days, so a skipped week does not break comparison. A number measured without AI synthesis is never compared with one measured with it, because synthesis adds sources and points.
- **Percentile tiers.** Tiers are percentiles of the change:
  - Top `15%` of features → *High*
  - Next `35%` → *Moderate*
  - Remaining features that grew → *Emerging*
  - Features whose footprint did not grow → *Quiet*
  - Growth of less than `10` points (one more verified article) is never *High* or *Moderate*. Features that tie at a boundary are all placed below it.
- **Momentum before there are numbers to compare.** Every report states what its tiers rest on in the *Momentum* line under the title, `telemetry.momentum.basis`, and each feature's momentum line:
  - `change over four weeks`: Used when at least `10` features, and at least half of the features in the report, have a comparable earlier baseline (~28 days old, same AI/non-AI engine). A feature without one is *Emerging* (*no baseline*) and takes no place among the others.
  - `footprint rank (warm-up)`: Used otherwise (a first run, the first weeks after upgrading from a history without numbers before the fourth weekly run, or a week where AI synthesis failed for most features). Ranks this week's footprint against other features with the same percentiles, capped by the absolute footprint scale (`80` or more is *High*, `35` *Moderate*, `10` *Emerging*).
  - `footprint level`: Used when a run has fewer than `10` features (too small to rank), using the absolute scale directly.
  - The counts in the *Momentum* line (*N of M features have an earlier number*) refer to the features listed in the report. A run that does not say `change over four weeks` has not measured four weeks of anything; read its tiers as a size ranking.

## Consensus & Evidence Verification

- **Consensus.** Derived from Firefox and Safari positions recorded by ChromeStatus and the labels on linked standards-position issues (`WebKit/standards-positions`, `mozilla/standards-positions`, `w3ctag/design-reviews`):
  - Both engines engaged (shipped, in development, or positive) → *Multi-Engine Consensus*
  - Either engine opposed, or an oppose/negative label → *Contested / Concerns Raised*
  - One engine engaged → *Partial Multi-Engine Interest*
  - Otherwise → *Chromium-Led*
- **Verified.** An article, discussion, or package counts only after a relevance check ([`src/search/verifier.js`](../src/search/verifier.js)). When an AI key is configured and responds, an LLM decides relevance; otherwise a keyword match against the feature's name, summary, and API names decides. Vendor positions linked directly by ChromeStatus are trusted without the check. Pages cited by AI synthesis are fetched, read on their own page text, and passed through the check before computing the footprint; unreadable pages are not counted.
- **One page, one article.** Pages are deduplicated by `canonicalUrl` ([`src/search/urls.js`](../src/search/urls.js)): `http://` and `https://`, with or without `www.`, trailing slashes or dots, `#fragment`s, campaign/click-tracking parameters (`utm_*`, `fbclid`, `gclid`, …), and query parameter ordering are normalized away. The displayed link is the first spelling encountered, stripped of tracking parameters. A feature's own spec, explainer, documentation, and sample links are excluded from its article list regardless of URL spelling.
- **New this week.** Each feature records every page it has shown with the date it last appeared (`seen` in `data/history.json`: capped at `500` pages per feature, and a page unseen for a year — `365` days — is forgotten). An article, discussion, or standards entry is marked new only if the feature has **never shown it** and it was **published in the last 30 days or does not say when** (undated pages are new once, then remembered). New features are evaluated the same way so old pages are not surfaced as news, and ephemeral redirect links are never remembered or marked new. (In a real baseline report, the older rule that treated any URL absent from the previous snapshot as new caused `84%` of dated *new* articles to be over 30 days old.)
- **Tweets.** Only a status permalink on `x.com` or `twitter.com` (or a subdomain of either) matching `/<handle>/status/<id>` counts as a tweet. Other pages on those hosts (help pages, developer blog posts) remain ordinary article candidates.

## Group-Level Baseline, WPT & Usage Data

- **Baseline, test results, positions, and usage are group-level.** None of these are discovered by searching the feature's name. [web-features-mappings](https://github.com/web-platform-dx/web-features-mappings) joins a ChromeStatus ID to a *web-features group*, and the group is how Baseline, [webstatus.dev](https://webstatus.dev), and wpt.fyi are organized ([`src/search/web-features.js`](../src/search/web-features.js), [`src/search/webstatus.js`](../src/search/webstatus.js)).
- Because a group often contains multiple ChromeStatus features (for example, a sub-feature like `WebTransportReceiveStream` shares `webtransport` with its parent), Baseline status, pass rates, and Chrome use counters describe the whole group and are labeled as such (*group-level data*, *shared with N other ChromeStatus features*).
- **Pass rates** come from webstatus.dev as the percentage of the group's tests passing per browser (`chrome`, `edge`, `firefox`, `safari`) on `stable` and `experimental` channels.
- **Group positions and use counters** from the same mapping are displayed and passed to the LLM as evidence, but do not feed into the *Consensus* label or the footprint score.
- Features absent from the mapping are queried in webstatus.dev by name and accepted only on a confident match (matching spec URL, exact name, or clear name containment of at least 8 characters); otherwise they report no Baseline status or test results. (The older count of wpt.fyi test *paths containing a word of the feature's name* was removed because it frequently matched generic words without indicating pass rates.)

## Known Limitations

- **Multi-milestone features.** A feature listed by ChromeStatus under several milestones in the window is reported once at its **most advanced** stage (`rollout` ranks above trials and below `enabled`; within the same stage, the earliest milestone is kept so it does not creep forward as the window slides). Reports note the earliest milestone ("first listed in Chrome 152"). Upgrading from older versions that picked the *earliest* listing produces a one-time catch-up of status transitions in *What happened this week*.
- **Partial runs overwrite `latest.json`.** A partial run (`--limit`, `--feature`) still replaces `reports/latest.json` and the history snapshot; publish from full runs. A crawl stopped at `CRAWL_DEADLINE_MINUTES` is also a partial run and is published by the workflow with explicit partial-run indicators.
- **Grounded-source history migration.** The first run after enabling grounded-source resolution lists pages Gemini cited as *new articles* under their real addresses if published within 30 days (or undated), and canonical `http`/`https`/`www` unification can reduce a feature's article count slightly. Ephemeral redirect URLs remaining in older snapshots are ignored on comparison.
- **Grounded-source footprint variance.** Pages cited by Gemini that pass relevance verification count as articles in the footprint (`10` points each). Because grounded search citations vary between runs, this introduces some run-to-run footprint noise.
- **Momentum is a relative, noisy indicator.** Rebuilding footprints weekly from live search results causes natural variance: across checked-in weekly reports (`2026-W37` to `W41`), median week-over-week footprint movement was `90`–`110` points (`200`–`300` at p90, up to `400`–`500`), well above the `10`-point tier floor. Additionally, tiers are capped proportionally (at most ~`15%` *High* and `35%` *Moderate* regardless of overall ecosystem activity). Use tiers for triage prioritization rather than absolute measurement. Adoption/usage counters intentionally do not feed momentum because they are group-level.
- **History file growth.** `seen` tracks up to `500` pages per feature (pruned after `365` days unseen) because ~two-thirds of search results in real reports lack publication dates and must be remembered to avoid repeated "new" alerts. Across five weeks of development, features added ~6 pages/week, meaning `data/history.json` and each of the `26` archives under `data/history/` grow from a few hundred KB to a few MB over a year.
- **Canonical URL evolution.** Pages are keyed by `canonicalUrl` under current rules. Adding a new stripped tracking parameter in a future release may cause previously undated pages stored under the old spelling to appear new once. Rules are verified idempotent in [`test/urls.test.js`](../test/urls.test.js).
- **Ephemeral URL detection.** Ephemeral user-content links such as `lh3.googleusercontent.com` are detected by hostname only (a URL merely mentioning `googleusercontent.com` in its path/query is treated as a normal page).
- **Unmapped features.** A significant share of features each week fall outside `web-features-mappings` (in an 87-feature report, `49` matched by ChromeStatus ID and `7` by name search), leaving unmapped features without WPT test results.
