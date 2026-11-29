# Generated Reports & Schema v2 Output Reference

## Generated Artifacts

Every successful run writes:
- **`reports/index.html`** — Standalone responsive HTML dashboard with instant search, filter pills (Milestone, Status, Momentum, Consensus), and expandable feature drawers.
- **`reports/weekly/YYYY-Wxx.md`** — Full weekly executive rollup in GitHub-flavored Markdown.
- **`reports/summary.md`** — Header and Executive Snapshot (~1 KB), displayed in GitHub Actions job summaries (which fail above `1 MiB`).
- **`reports/features/<id>-<slug>.md`** — Dedicated deep-dive Markdown page per feature. When a feature renames on ChromeStatus, the old `<id>-<old-slug>.md` file is replaced with a redirect notice pointing to the new filename; pages of features outside the current report are left untouched.
- **`reports/latest.json`** & **`reports/weekly/YYYY-Wxx.json`** — Byte-identical compact JSON (`"schemaVersion": 2`) for downstream webhooks and dashboards.
- **`reports/feed.xml`** — RSS 2.0 / Atom syndication feed.
- **`data/history.json`** & **`data/history/YYYY-Wxx.json`** — Week-over-week snapshot history (`"schemaVersion": 2`), pruned to the newest `26` weekly copies.

## Schema v2 Output Changes

Files written by earlier releases have no `schemaVersion` (v1) and remain valid input; [`src/report-schema.js`](../src/report-schema.js) reads both v1 and v2.

### Report JSON Shape (Breaking)

- **Deduplicated `articles` table.** In v2, the top-level `articles` object stores each unique article record once (`{ "a1": { "url": …, "title": … }, "a2": … }`), while `ecosystem.articles`, `ecosystem.blogs`, `ecosystem.docs`, `ecosystem.reverseLinks`, `delta.newArticles`, and `analysis.groundedSources` store **IDs** referencing `report.articles`. Rehydrate v1 lists with `ids.map(id => report.articles[id])`.
- **Compact JSON.** `latest.json`, `weekly/YYYY-Wxx.json`, `data/history.json`, and `data/history/*.json` are serialized without indentation (use `jq .` to inspect diffs).
- **Resilient history fallback.** If `data/history.json` cannot be read, the pipeline falls back to the newest readable archive in `data/history/`, or rebuilds baseline state from the newest readable weekly report (either schema version).

### Momentum & "New This Week" Fields (Changed)

- **`momentumLevel` reflects 4-week change.** Keeps its name and four values (`High`, `Moderate`, `Emerging`, `Quiet`), now assigned by relative change percentiles rather than raw footprint score.
- **`analysis` fields.** Retains `analysis.momentumScore` alongside `analysis.footprint`, and adds `momentumChange` (`number | null`), `momentumBaseline` (`{ week, date, footprint } | null`), and `momentumBasis` (`"change" | "no baseline" | "footprint rank" | "footprint level"`). Heuristic `analysis.executiveSummary` reads `"Verified ecosystem footprint is N points …"`.
- **`telemetry.momentum`.** `{ basis, baselineDays, withBaseline, total, tiers: { High, Moderate, Emerging, Quiet } }`.
- **Feature ordering.** Reports sort features by momentum tier → change (unbaselined last within tier) → footprint → name.
- **No cross-basis momentum shifts.** `delta.momentumChanged` stays `false` (`delta.previousMomentum: null`) whenever the prior run used a different `momentumBasis` or AI/non-AI mode.
- **Smaller `delta.new*` lists.** `delta.newArticles`, `delta.newDiscussions`, and `delta.newStandards` reflect the 30-day + `seen` rule.
- **History v2 (`data/history.json`).** Tracks `"schemaVersion": 2`, per-feature `seen` (canonical URL → last-seen date, pruned after 365 days, max 500 entries), `metrics` (last 13 weeks), `lastMomentumBasis`, and `lastAi`, while still writing `knownUrls` for backward compatibility. Unknown `schemaVersion` values trigger the damaged-history safety check.
- **`inspect` output.** Prints footprint and absolute footprint level (since single-feature `inspect` does not load multi-feature cohort rankings).

### Telemetry, WPT, Baseline & X Token Fields

- **Crawl & deadline telemetry.** `telemetry.partial` (`boolean`), `telemetry.crawl` (`{ deadlineMinutes, elapsedMinutes, reached, notReached: [{ id, name }] }`), plus *Partial run* indicators on partial runs.
- **LLM, grounding, web-features & guardrails telemetry.** Adds `telemetry.llm`, `telemetry.aiCoverage`, `telemetry.grounding`, `telemetry.webFeatures`, `telemetry.providers`, and `telemetry.guardrails`.
- **WPT (Breaking).** Removes `ecosystem.wpt.testCount`, `queryUsed`, `sampleTests`, and `ecosystem.metrics.wptTestCount`. `ecosystem.wpt` is now `{ source, type, scope: 'group', webFeatureId, url, passRates: { stable, experimental } | null }` (or `null`).
- **Baseline & `webFeature`.** `ecosystem.baseline` adds `scope: 'group'` and `matchedOn` (`'web-features mapping' | 'spec URL' | 'exact name' | 'name containment'`). Adds `ecosystem.webFeature` (`{ id, scope: 'group', groupSize, url, wptUrl, positions, usage } | null`) and `web_features` / `wpt` audit trail entries.
- **X / Twitter audit status wording.** Audit entries under `ecosystem.auditTrail.searchesExecuted` for `twitter` now reference both `TWITTER_BEARER_TOKEN` and `X_BEARER_TOKEN`.
- **Workflow job IDs (Breaking).** `.github/workflows/weekly-report.yml` splits `report` into `crawl` and `publish` (with `deploy-pages` depending on `publish`).
