# Safety Checks, Security Safeguards & CI Operations

An unattended weekly job should fail loudly rather than quietly publish a degraded report, and must isolate untrusted web content from repository write credentials.

## Pre-Publication Checks That Stop a Run

| Check | Trips when | What happens |
| :--- | :--- | :--- |
| **ChromeStatus returned nothing** | `0` features for the milestone window (or no milestones resolved) | Run stops before crawling; nothing is written. |
| **ChromeStatus returned far less than last time** | Fewer than `50%` of `telemetry.featuresAvailable` in the published `latest.json` (comparing the same number of milestones, at least half shared, same status filter, baseline `>= 10`) | Run stops before crawling; published reports and history stay untouched. |
| **Most of the crawl failed, or ran out of time** | More than `50%` of at least `10` features either failed or were never started past `CRAWL_DEADLINE_MINUTES` | Run stops before any report or history is written. |
| **Damaged history snapshot** | `data/history.json` exists but is unreadable (or names an unsupported `schemaVersion`), and no earlier snapshot in `data/history/` or published weekly report can stand in | Run stops before crawling or writing (never restarts silently from empty history). |

- A `--feature` run is exempt from the first two checks.
- Using `--force` (or `FORCE_REPORT=1`, or GitHub Actions' **force** input) overrides refusals when deliberate (e.g., narrowing the milestone window), recording the override in `telemetry.qualityOverrides`, the report header, a dashboard badge, and a GitHub Actions warning annotation.
- On GitHub Actions, a refused run writes nothing, fails `crawl`, skips `publish` and `deploy-pages`, and renders a *"The crawl stopped with an error"* summary section instead of last week's report.

## Crawl Deadline & Partial Runs (`CRAWL_DEADLINE_MINUTES`)

Because `publish` receives nothing if the `crawl` step is killed at its 50-minute CI timeout, [`src/crawl-budget.js`](../src/crawl-budget.js) enforces a soft deadline (`0` by default; `40` minutes in CI, leaving ~10 minutes margin for ~95–100 features at ~0.32–0.42 min/feature):

- **Soft deadline.** Measured from the start of the run (including milestone resolution). Once exceeded, no new feature is started while in-flight features finish cleanly. There is no CLI flag for it.
- **Unreached features are omitted, not copied.** Missing features are neither copied from last week's report nor updated in history.
- **Stalest-first ordering.** When a deadline is set, features are crawled in order of when each was last investigated (never-investigated first, then oldest `lastSeen`), preventing the same tail features from starving week after week.
- **Explicit partial-run telemetry.** Sets `telemetry.partial: true` and `telemetry.crawl: { deadlineMinutes, elapsedMinutes, reached, notReached: [{ id, name }] }`, adds a *Partial run* header line, dashboard warning badge, log warning, and GitHub Actions annotation (*Crawl stopped at its deadline*).
- **Refusal bound.** If more than `50%` of at least `10` features are unreached/failed, the run is refused unless forced; if the deadline passed before the first feature started, it is refused even with `--force`. Repeatedly hitting refusals requires lowering `MAX_FEATURES` / `SCHEDULED_MAX_FEATURES` (or raising both `CRAWL_DEADLINE_MINUTES` and step `timeout-minutes` together).

## AI Synthesis Monitoring & Gemini Overload Handling

Every LLM call is instrumented by stage and model in [`src/llm-stats.js`](../src/llm-stats.js) without gating publication:

- First failure of each kind logs `[LLM] gemini/synthesis failed (...)`, followed by a per-stage/per-model summary even on refused runs.
- Telemetry records `telemetry.llm` (`{ attempts, ok, failed, byStage, byModel }`) and `telemetry.aiCoverage` (`{ configured, withAi, total, ratio }`), shown in Markdown and HTML headers as *AI synthesis X of Y*.
- When an AI key is configured and `< 90%` of at least `5` features received synthesis, CI emits a warning annotation while still publishing.
- **Credential masking.** API keys are redacted from all logs, error details, LLM failure reasons, and query strings in URLs (e.g., Google Custom Search logs `…/customsearch/v1?key=[redacted]&cx=…`).

### Gemini Model Fallback Chain

1. **Chain:** Tries `GEMINI_MODEL` (`gemini-3.8-flash`), then `gemini-3.5-flash`, then `gemini-flash-lite-latest`.
2. **Per-run health memory:** Two consecutive transient failures (`timeout`, network, `429`, `5xx`) bench a model for 1 minute, then probe it one request at a time with exponential backoff up to 5 minutes; a `404` retired-model error skips it for 10 minutes with a warning naming `GEMINI_MODEL`.
3. **Unusable outputs:** Invalid JSON, empty verdicts, or malformed shapes count as failures and advance the chain.
4. **Second pass & output budget:** If every model fails with at least one transient error, the chain retries once after a pause. Output budget is `8,192` tokens (accounting for model thinking); cut-off replies count as `truncated` rather than bad JSON.

## Network Safeguards & Prompt Injection Defenses

- **Timeouts & size caps:** Every outbound request enforces an end-to-end deadline including body streaming. Size caps: `10 MB` for LLM responses, `1 MB` for article pages, `256 KB` for explainers.
- **SSRF guard ([`src/safe-fetch.js`](../src/safe-fetch.js)):** Third-party URLs (articles, explainers, grounded redirects) must resolve strictly to public `http(s)` IPs across every redirect hop within a single deadline. *(Residual limitation: a DNS-rebinding race between lookup and socket connect remains possible because built-in `fetch` cannot pin resolved IPs.)*
- **Linear-time HTML stripping & safe GitHub URL parsing:** Fetched pages reduce to text in linear time; GitHub issue URLs are parsed strictly as URLs (`github.com/<owner>/<repo>/issues/<n>`), preventing look-alike host SSRF.
- **Untrusted text in AI prompts ([`src/analyzer/ai.js`](../src/analyzer/ai.js)):** Third-party text is wrapped per category in randomized delimiters (`BEGIN UNTRUSTED <KIND> DATA <token>` … `END UNTRUSTED <KIND> DATA <token>`), sanitized by `sanitizeForPrompt` (stripping control, zero-width, and bidi chars, defusing code fences), truncated, and list-capped (`10` items, `6` articles). Model replies pass through `sanitizeAiAnalysis` (fixed schemas/vocabularies), and any prose link not matching an input evidence URL is replaced with `[link removed]`.

## Sources Cited by Gemini (`vertexaisearch.cloud.google.com`)

Gemini search grounding returns expiring `vertexaisearch.cloud.google.com` redirect links with site-name-only titles. [`src/search/gemini-grounding.js`](../src/search/gemini-grounding.js) (`resolveGroundedSources`) resolves them once during the crawl (`4` concurrent, `4s` timeout, 1 retry) via `resolveRedirect` in [`src/safe-fetch.js`](../src/safe-fetch.js) with no credentials:

- Unresolvable links drop cleanly and are tracked by reason (`expired`, `no_redirect`, `unsafe`, `timeout`, `network`, `invalid`).
- Resolved pages fetch their real `<title>` (ignoring placeholders like `"Just a moment… | Cloudflare"`) and build up to `300`-char snippets from `groundingSupports`.
- Up to `8` newly discovered, non-tweet, non-self links per feature are read and relevance-checked on their own page text ([`src/analyzer/grounded.js`](../src/analyzer/grounded.js)) before calculating the footprint. Unreadable pages (`unread`) are not added.
- Totals appear in `gemini_synthesis_sources`, `[Grounding summary]`, and `telemetry.grounding`. If all followed links fail or `> 50%` of `>= 4` fail for non-expiry reasons, CI emits a warning annotation (*Gemini grounding links could not be followed*).

## `web-features` Mapping Monitoring

[`src/web-features-stats.js`](../src/web-features-stats.js) monitors `chrome-status.json` and `webstatus.dev` lookups with size-capped, schema-checked downloads (`telemetry.webFeatures` and `[Web-features summary]` logs). If the mapping is unavailable, CI warns (*web-features mapping could not be loaded*), Baseline falls back to confident name matching, and WPT/positions/usage are omitted without blocking publication.

## Report Guardrails (Warnings, Never Gates)

After crawling, [`src/guardrails.js`](../src/guardrails.js) checks five post-run quality thresholds (`GUARDRAIL_LIMITS`) and logs warnings + GitHub Actions *Report guardrail* annotations (`telemetry.guardrails`, `telemetry.providers` via [`src/provider-stats.js`](../src/provider-stats.js)):

| Guardrail | Warns when | Minimum sample |
| :--- | :--- | :--- |
| **Gemini redirect links** | `> 0` `vertexaisearch.cloud.google.com` URLs anywhere in features | Every feature |
| **High momentum** | `> 50%` of features are *High* | `>= 10` features |
| **Old *new* articles** | `> 20%` of dated *new* articles published `> 30` days ago | `>= 10` dated new articles |
| **A provider refusing requests** | `> 2%` of responses from X (`api.twitter.com`, `api.x.com`), Brave (`api.search.brave.com`), Google (`www.googleapis.com`), or GitHub (`api.github.com`) are `4xx` excluding `404`/`410` | `>= 20` responses from that provider |
| **Size of the JSON report** | Written schema v2 JSON `> 15 MB` (`15,000,000` bytes) | Written file size |

## GitHub Actions Workflow Security Split

[`.github/workflows/weekly-report.yml`](../.github/workflows/weekly-report.yml) runs every Monday at `09:00 UTC` (`0 9 * * 1`) or manually via `workflow_dispatch` (pull requests run `test` only):

1. **`test`** — Runs `npm test` on Node 22 and 24 (`contents: read`).
2. **`crawl`** — Holds API secrets (`contents: read`, `persist-credentials: false`, `CRAWL_DEADLINE_MINUTES=40`, `timeout-minutes: 50`, `SCHEDULED_MAX_FEATURES=150`). Uploads only `reports/` and `data/` as the `crawl-output` artifact (3-day retention).
3. **`publish`** — Holds `contents: write` and sees no secrets. Validates that `reports/latest.json` and `data/history.json` exist, are non-empty, and contain zero symlinks before replacing `reports/` and `data/`, recreating `reports/.nojekyll`, posting `reports/summary.md` to `$GITHUB_STEP_SUMMARY`, uploading the Pages artifact, and committing/pushing to `main` (up to 3 rebase retries).
4. **`deploy-pages`** — Deploys the Pages artifact (`pages: write`, `id-token: write`).

> [!NOTE]
> The job split narrows what a prompt-injected or compromised crawl can do (it cannot push code, modify workflows, or steal write tokens), though `publish` still commits and deploys the `reports/` and `data/` bytes produced by `crawl`.

### Future Plan: Moving Generated Files off `main`

`reports/` (~82 MiB raw, `data/` ~2 MiB, packed to ~13 MiB in Git; growing ~6 MiB/week under v2) can be migrated to an orphan `data` branch once `reports/` approaches ~500 MiB (well ahead of GitHub Pages' 1 GB limit):
1. Create orphan branch `data` holding `reports/` and `data/`.
2. Checkout `ref: data` into a subdirectory in `crawl` and `publish` via `REPORTS_DIR` and `DATA_DIR`.
3. Update `.github/workflows/weekly-report.yml` `push` paths and `test/workflow.test.js`.
4. Remove `reports/` and `data/` from `main` after verifying stability.
5. Optionally compact historical v1 weekly JSON files using `normaliseReport` in [`src/report-schema.js`](../src/report-schema.js) (shrinks W37–W41 from 61 MB to ~23 MB in memory).
