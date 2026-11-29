# ChromeStatus Ecosystem Updates

Automated weekly Web Platform ecosystem intelligence tracker for features on [chromestatus.com](https://chromestatus.com) and [chromestatuslite.com](https://chromestatuslite.com). Zero runtime dependencies on **Node.js 22+** and works out of the box with zero API keys.

> [!IMPORTANT]
> **Security & Unattended Run Boundaries:** Third-party URLs pass an SSRF guard (`src/safe-fetch.js`), untrusted article/discussion excerpts are isolated with per-prompt randomized delimiters and link-verified (`src/analyzer/ai.js`), and the CI workflow splits `crawl` (`contents: read`, API secrets) from `publish` (`contents: write`, no secrets, symlink check). Pre-publication checks refuse partial or collapsed runs unless `--force` is passed.

## Web Platform Observatory

Part of the Web Platform Observatory ecosystem:
- **[ChromeStatusLite](https://chromestatuslite.com)** — Fast, zero-JS reader over Chrome Platform Status & `webstatus.dev`
- **[Time to Stable](https://timetostable.com)** — Empirical cross-browser convergence timelines & Kaplan–Meier survival stats
- **[iwanttouse.com](https://iwanttouse.com)** — Feature picker, Baseline status & real-world browser audience share
- **[gendn.dev](https://gendn.dev)** — Generated API reference docs for Chrome features not yet on MDN

## Quick Start

```bash
git clone https://github.com/PaulKinlan/chrome-status-ecosystem-updates.git
cd chrome-status-ecosystem-updates
node bin/cli.js run --last 5 --limit 10 --serve  # Crawl 10 features & open http://127.0.0.1:3000
node bin/cli.js inspect 5183481574850560          # Inspect one feature in your terminal
npm test                                          # Hermetic unit & pipeline suite (no network/keys)
```

## How It Works

```mermaid
flowchart LR
  CS["ChromeStatus & web-features"] --> RUN["Runner & Crawl Budget"]
  RUN --> SRC["Search Providers (HN, Standards, NPM, Web)"]
  SRC --> VER["Verifier & SSRF Safe Fetch"]
  VER --> ANA["Heuristic / Gemini / OpenAI Analyzer"]
  ANA --> HIST["Delta & Seen History (data/history.json)"]
  HIST --> REP["Reporters (HTML, MD, JSON v2, RSS)"]
```

## What It Tracks & Documentation Index

Investigates **Standards Consensus** (`WebKit`, `Mozilla`, `W3C TAG`), **Community Sentiment** (Hacker News, X/Twitter), **NPM Polyfills**, **Pluggable Web Search** (Gemini Search Grounding, Brave, Google Custom Search), **Group-Level Baseline & WPT Pass Rates** (`web-features-mappings` & `webstatus.dev`), **Week-over-Week Deltas**, and **Heuristic / LLM Synthesis**.

| Document | Contents |
| :--- | :--- |
| [Methodology & Known Limitations](docs/methodology.md) | Momentum percentiles, footprint scoring, consensus, `canonicalUrl` deduplication, 30-day "new" rule, group-level Baseline/WPT data, and noise caveats |
| [CLI, Configuration & Testing](docs/configuration.md) | `run` / `inspect` / `channels` / `serve` CLI flags, search providers, AI fallback chain, `.env` guide, and hermetic `node:test` harness |
| [Safety Checks & CI Operations](docs/safety-and-operations.md) | Pre-publication gates, `CRAWL_DEADLINE_MINUTES` partial runs, Gemini overload memory, SSRF & prompt-injection defenses, guardrails, and GitHub Actions split |
| [Reports & Schema v2 Reference](docs/reports-and-schemas.md) | Generated artifacts (`reports/index.html`, `summary.md`, `latest.json`, `feed.xml`), article table deduplication, and `schemaVersion: 2` changes (retaining newest 26 archives) |

## Methodology & Guardrail Contracts

Key invariants verified by [`test/docs.test.js`](test/docs.test.js) (full rationale in [docs/methodology.md](docs/methodology.md) and [docs/safety-and-operations.md](docs/safety-and-operations.md)):

- **Momentum** (*High* / *Moderate* / *Emerging* / *Quiet*) measures four-week footprint change (`metrics` in `data/history.json`, one entry per week, the newest 13; nearest to 28 days old, no younger than 21 and no older than 35 days). Percentiles: the top 15% of the features are *High*, the next 35% *Moderate*, and growth of less than 10 points is never *High* or *Moderate*.
- **Momentum before there are numbers to compare.** Basis is `change over four weeks` when at least 10 features, and at least half of the features in the report, have a baseline; otherwise `footprint rank (warm-up)`, capped at the absolute scale (80 or more is *High*, 35 *Moderate*, 10 *Emerging*). A run of fewer than 10 features is too small to rank (`footprint level`).
- **Momentum is a relative, noisy indicator.** At most 15% of the features can be *High* and 35% *Moderate* beyond the 10 points a tier needs; use tiers for prioritization rather than absolute measurement.
- **New this week.** Tracks `seen` in `data/history.json` (at most 500 pages per feature, and a page that has not turned up for a year is forgotten); a link is new only if never shown and published in the last 30 days or does not say when. On the first run after upgrading, grounded citations published in the last 30 days or do not say when appear as new once under their real addresses.
- **The history grows.** Because undated links must be remembered (at most 500 pages per feature, and a page that has not turned up for a year is forgotten), `data/history.json` and each of the 26 archives under `data/history/` grow over time.

| Guardrail | Warns when | Judged from |
| :--- | :--- | :--- |
| **Gemini redirect links** | more than 0 different addresses on `vertexaisearch.cloud.google.com` | every feature |
| **High momentum** | more than 50 % of the features are *High* | at least 10 features |
| **Old *new* articles** | more than 20 % of the *new* articles that say when they were published were published more than 30 days ago | at least 10 such articles |
| **A provider refusing requests** | more than 2 % of what the X, Brave Search, Google Custom Search or GitHub API answered: any 4xx except 404 and 410 | at least 20 answers from that provider |
| **Size of the JSON report** | more than 15 MB (15,000,000 bytes) written | the file as written |

- **Provider answers are counted where they arrive.** Counts responses from `api.twitter.com`, `api.x.com`, `api.search.brave.com`, `www.googleapis.com`, and `api.github.com`. Below 20 answers from a provider the counts are recorded and not judged.
- **The size is that of the file as written.** At 2026-W41 densities, the workflow cap (`SCHEDULED_MAX_FEATURES`, 150 features) would take about 7.4 MB at the same size per feature — giving about twice the largest report headroom under 15 MB.
- **CI workflow hand-off & timeouts.** [`.github/workflows/weekly-report.yml`](.github/workflows/weekly-report.yml) sets `CRAWL_DEADLINE_MINUTES` to 40 and the step's timeout to 50 (the workflow gives the crawl step 50 minutes before it kills it), then passes `reports/` and `data/` in `crawl-output` (kept for 3 days and deleted after 3 days) to the `publish` job.

---

## ⚙️ Configuration (.env)

Copy [`.env.example`](.env.example) to `.env` (optional — runs free public endpoints and heuristics with zero keys; `AI_PROVIDER` is advisory only, as Gemini takes priority over OpenAI and heuristics).

| Environment Variable | Description | Default |
| :--- | :--- | :--- |
| `TARGET_MILESTONES` | Milestones (`last-5`, `auto`, `150-154`, `150,151,152`) | `last-5` |
| `FEATURE_STATUSES` | Filter (`enabled`, `origin-trial`, `flagged`, `deprecated`, `rollout`, `removed`) | `enabled,origin-trial,flagged,deprecated,rollout` |
| `MAX_FEATURES` | Cap features per run (newest milestones first) | (unlimited) |
| `CONCURRENCY` | Features investigated in parallel (1–16) | `4` |
| `CRAWL_DEADLINE_MINUTES` | Soft deadline in minutes (0–1440). The workflow sets `40` | `0` (no deadline) |
| `GITHUB_TOKEN` | GitHub PAT (raises API limit 60 → 5000/hr) | *(optional)* |
| `SEARCH_PROVIDER` | Web search (`auto`, `gemini`, `brave`, `google`) | `auto` |
| `GEMINI_API_KEY` | Gemini API key (Search Grounding & synthesis) | *(optional)* |
| `GEMINI_MODEL` | Primary Gemini model (fallback: `gemini-3.5-flash`, `gemini-flash-lite-latest`) | `gemini-3.8-flash` |
| `BRAVE_SEARCH_API_KEY` | Brave Search API key | *(optional)* |
| `GOOGLE_SEARCH_API_KEY` | Google Custom Search key (needs `GOOGLE_SEARCH_CX`) | *(optional)* |
| `GOOGLE_SEARCH_CX` | Google Custom Search Engine ID | *(optional)* |
| `TWITTER_BEARER_TOKEN` | Twitter/X v2 Bearer Token (`X_BEARER_TOKEN` alias supported) | *(optional)* |
| `AI_PROVIDER` | Advisory only (Gemini → OpenAI → Heuristic) | `gemini` |
| `OPENAI_API_KEY` | OpenAI API key fallback | *(optional)* |
| `REPORTS_DIR` | Output directory for reports | `./reports` |
| `DATA_DIR` | History snapshots directory | `./data` |
| `FORCE_REPORT` | `1`/`true` overrides safety refusals (`run --force`) | *(off)* |
| `PORT` | Local preview server port | `3000` |
| `HOST` | Local preview server bind interface | `127.0.0.1` |
| `CHROMESTATUS_API_URL` | ChromeStatus API base URL | `https://chromestatus.com` |
| `CHROMESTATUSLITE_URL` | ChromeStatusLite base URL | `https://chromestatuslite.com` |
| `DEBUG` | Prints full stack trace on CLI errors | *(off)* |

---

## 🏗️ Project Architecture

```
chrome-status-ecosystem-updates/
├── .github/workflows/weekly-report.yml  # Weekly cron: test → crawl → publish → Pages
├── bin/
│   └── cli.js                           # CLI executable entrypoint
├── src/
│   ├── index.js                         # Core module exports
│   ├── config.js                        # Environment & options loader
│   ├── logger.js                        # Structured CLI logging
│   ├── chromestatus.js                  # ChromeStatus & ChromeStatusLite client
│   ├── search/
│   │   ├── index.js                     # Unified search coordinator & deduplicator
│   │   ├── query-planner.js             # LLM-planned search queries
│   │   ├── blogs.js                     # dev.to community article search
│   │   ├── hackernews.js                # Hacker News Algolia search
│   │   ├── standards.js                 # WebKit, Mozilla & W3C TAG positions
│   │   ├── bugzilla.js                  # Mozilla & WebKit Bugzilla trackers
│   │   ├── baseline.js                  # Group-level Baseline status
│   │   ├── mdn.js                       # MDN Web Docs search
│   │   ├── twitter.js                   # Twitter / X discussion search
│   │   ├── npm.js                       # NPM registry polyfill search
│   │   ├── wpt.js                       # Group-level WPT pass rates
│   │   ├── verifier.js                  # LLM & keyword relevance verifier
│   │   ├── web.js                       # Multi-engine web search
│   │   ├── urls.js                      # canonicalUrl & redirect detection
│   │   ├── articles.js                  # Blog/doc split & page titles
│   │   ├── web-features.js              # web-features-mappings loader
│   │   ├── webstatus.js                 # webstatus.dev API client
│   │   ├── gemini-grounding.js          # Gemini requests & cited source resolution
│   │   ├── gemini-models.js             # Fallback model health tracking
│   │   ├── openai.js                    # Instrumented OpenAI JSON requests
│   │   └── content-fetcher.js           # SSRF-guarded excerpt fetcher
│   ├── analyzer/
│   │   ├── index.js                     # Analyzer coordinator
│   │   ├── heuristic.js                 # Rule-based footprint & consensus scoring
│   │   ├── sentiment.js                 # Canonical sentiment vocabulary
│   │   ├── grounded.js                  # Cited source verification
│   │   └── ai.js                        # Gemini & OpenAI synthesis
│   ├── storage/
│   │   ├── cache.js                     # Snapshot history & delta tracker
│   │   ├── seen.js                      # Bounded per-feature seen URL store
│   │   └── atomic.js                    # Crash-safe atomic writes
│   ├── reporters/
│   │   ├── escape.js                    # HTML/Markdown/XML output escaping
│   │   ├── viewmodel.js                 # Shared feature presentation model
│   │   ├── markdown.js                  # Weekly rollup & feature Markdown
│   │   ├── html.js                      # Dashboard renderer entry
│   │   ├── html/
│   │   │   ├── index.js                 # Page shell & filters
│   │   │   ├── styles.js                # Inlined CSS
│   │   │   ├── client.js                # Inlined dashboard script
│   │   │   └── templates/
│   │   │       └── card.js              # Feature card template
│   │   ├── json.js                      # Schema v2 JSON exporter
│   │   └── rss.js                       # RSS 2.0 / Atom feed generator
│   ├── http.js                          # Deadlines, retries & size caps
│   ├── safe-fetch.js                    # SSRF guard for third-party URLs
│   ├── quality.js                       # Pre-publication & AI coverage checks
│   ├── crawl-budget.js                  # Deadline clock & stalest-first ordering
│   ├── momentum.js                      # Footprint & 4-week percentile tiers
│   ├── github-actions.js                # Actions annotations & job summaries
│   ├── report-schema.js                 # Schema v2 normalizer
│   ├── llm-stats.js                     # Per-run LLM counters
│   ├── grounding-stats.js               # Grounded-source counters
│   ├── web-features-stats.js            # Mapping & webstatus counters
│   ├── provider-stats.js                # Provider HTTP status counters
│   ├── guardrails.js                    # Post-run quality warnings
│   ├── text.js                          # Prompt & title sanitization
│   ├── runner.js                        # Pipeline orchestrator
│   └── server.js                        # Local preview HTTP server
├── data/history/                        # History snapshots (newest 26 weekly copies)
├── reports/                             # Generated HTML, Markdown, JSON v2 & RSS
└── test/                                # Hermetic node:test suite
```

## License

Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
