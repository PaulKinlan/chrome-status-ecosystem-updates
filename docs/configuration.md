# CLI Reference, Configuration & Testing

## Requirements

- **Node.js 22.0.0+** (ESM native, zero external runtime dependencies — no `npm install` needed).

## CLI Commands & Flags

Entrypoint: `node bin/cli.js <command> [options]` (or `npm start`, `npm run report`, `npm run report:feature`, `npm run serve`).

| Command | Purpose |
| :--- | :--- |
| `run` | Run the weekly ecosystem crawler and generate reports (default command) |
| `inspect <featureId>` | Fetch and analyze a single ChromeStatus feature in your terminal (e.g. `node bin/cli.js inspect 5183481574850560`) |
| `channels` | Print current Chrome release channels (`Stable`, `Beta`, `Dev`) |
| `serve` | Start the local preview HTTP server for generated reports |
| `help` | Display CLI help |

### Options for `run`

| Flag | Short | Description | Default |
| :--- | :--- | :--- | :--- |
| `--milestone` | `-m` | Milestone number, range, or list (`154`, `150-154`, `150,151,152`, `last-5`) | `last-5` |
| `--last` | | Inspect the last N Chrome milestones (e.g. `--last 5`) | `5` |
| `--limit` | `-l` | Cap number of features processed, newest milestones first | (unlimited) |
| `--feature` | `-f` | Inspect a specific ChromeStatus feature ID only | |
| `--status` | `-s` | Comma-separated status filters (`enabled,origin-trial,flagged,deprecated,rollout`; `removed` also accepted) | `enabled,origin-trial,flagged,deprecated,rollout` |
| `--concurrency` | `-c` | Features investigated in parallel (`1`–`16`) | `4` |
| `--force` | | Publish even if a safety check refuses (same as `FORCE_REPORT=1`) | `false` |
| `--serve` | | Automatically start the local preview server after generating reports | `false` |
| `--port` | `-p` | Local preview server port | `3000` |
| `--host` | | Local preview server bind interface (`127.0.0.1` by default; pass `0.0.0.0` only deliberately) | `127.0.0.1` |
| `--verbose` | `-v` | Enable detailed logging of search queries, API calls & verifications | `false` |
| `--help` | `-h` | Show help | |
| `--version` | `-V` | Print CLI version | |

### Examples

```bash
# Default crawl across the last 5 Chrome releases
node bin/cli.js run

# Target specific milestones or cap features for a quick test
node bin/cli.js run --milestone 150-154
node bin/cli.js run --last 5 --limit 10 --concurrency 8

# Inspect a single feature and view release channels
node bin/cli.js inspect 5183481574850560
node bin/cli.js channels

# Serve the generated HTML dashboard locally
node bin/cli.js serve --port 3000
node bin/cli.js serve --host 0.0.0.0  # Exposes unauthenticated server on network
```

## Configuration (`.env`)

Copy [`.env.example`](../.env.example) to `.env` to configure milestones, search providers, tokens, or LLM synthesis. Real environment variables always override `.env`.

### Search Providers

- **Zero API keys required:** Without search or AI keys, the tool runs completely on free public ecosystem endpoints (Hacker News Algolia API, GitHub Standards Positions, NPM registry, `web-features-mappings` with `webstatus.dev`, ChromeStatus) plus the built-in heuristic analyzer.
- **`SEARCH_PROVIDER`:** Accepts `auto` (default — runs every configured provider concurrently), `gemini` (Google Gemini Live Search Grounding via `GEMINI_API_KEY`), `brave` (Brave Search API via `BRAVE_SEARCH_API_KEY`, paired with LLM query planning when configured), or `google` (Google Custom Search JSON API requiring both `GOOGLE_SEARCH_API_KEY` and `GOOGLE_SEARCH_CX`). Naming a provider whose credentials are missing disables web search.
- **`TWITTER_BEARER_TOKEN` / `X_BEARER_TOKEN`:** Treated as a single setting for Twitter/X API v2 app-only search. A blank value is ignored, and `TWITTER_BEARER_TOKEN` takes precedence if both are set.
- **`GITHUB_TOKEN`:** Optional GitHub Personal Access Token raising GitHub API limits from `60` to `5000` req/hr for standards-positions lookups.

### AI Synthesis Selection

- `AI_PROVIDER` is advisory only (recorded in telemetry; does not select the engine).
- The analyzer always tries **Gemini** when `GEMINI_API_KEY` is set (starting at `GEMINI_MODEL`, defaulting to `gemini-3.8-flash`, with automatic fallback to `gemini-3.5-flash` and `gemini-flash-lite-latest`).
- When Gemini is unconfigured or produces no usable answer, it falls back to **OpenAI** if `OPENAI_API_KEY` is set, and otherwise to the local **Heuristic Analyzer**. Leave both API keys blank to force heuristics.

### Target Milestones, Crawl Budget & Directories

- **`TARGET_MILESTONES`:** `last-5` (default), `auto`/`single`/`beta` (current beta only), a specific milestone (`154`), a range (`150-154`), or a list (`150,151,152`). Note: a bare number `<= 20` is interpreted as "last N releases".
- **`FEATURE_STATUSES`:** `enabled,origin-trial,flagged,deprecated,rollout` (`removed` is also accepted).
- **`CRAWL_DEADLINE_MINUTES`:** `0` (no deadline, default) up to `1440`. GitHub Actions sets `40` minutes.
- **`REPORTS_DIR` / `DATA_DIR`:** Default to `./reports` and `./data`. Point `DATA_DIR` to a disposable directory during trial runs to avoid mutating real week-over-week history.
- **`CHROMESTATUS_API_URL` / `CHROMESTATUSLITE_URL`:** Override defaults (`https://chromestatus.com`, `https://chromestatuslite.com`) only for mirrors or test servers.
- **`DEBUG`:** Any non-empty value prints full error stack traces on CLI failures.

## Hermetic Test Suite

```bash
npm test                  # Hermetic: no network, no credentials, nothing written to reports/ or data/
npm run test:coverage     # With Node built-in test coverage summary
npm run test:integration  # Lifts the network guard (INTEGRATION=1) for live-service tests
```

Every test file begins with `import './_support/setup.js'`, which:
1. Blanks API keys held by `config` so a local `.env` cannot trigger billable external requests.
2. Redirects report and history output to a temporary directory.
3. Answers DNS lookups from a stub and fails loudly on any non-loopback network request.

Tests needing HTTP use `installFetchMock` ([`test/_support/fetch-mock.js`](../test/_support/fetch-mock.js)) or a local server on `127.0.0.1`. `test/hermetic.test.js` fails if any test omits the setup import, and [`test/pipeline.test.js`](../test/pipeline.test.js) executes the full crawl → analyze → report pipeline against mocked upstreams. Timeouts are enforced (`30s` default, `120s` for `test:integration`).
