# IndexedDB: SQLite backend

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Chromium's IndexedDB implementation is rewritten on top of SQLite, to replace the previous implementation that uses a hybrid of LevelDB and flat files. There is no change to the Web API.  This is expected to improve reliability and, to a lesser extent, performance.  For now this is applied to \*new data stores\*. This is step 2 of a multi-phase rollout. See https://chromestatus.com/feature/5126896685809664 which tracks step 1, the rollout for in-memory i.e. incognito contexts. Step 3 will consist of migrating existing data from LevelDB stores to SQLite stores.  In this step, the first time a user visits a site, or after clearing site data, new IDB data will be stored in a backend that makes use of SQLite, but existing data stored in LevelDB is unimpacted.  See Documentation link below for a list of differences to be aware of.

### Motivation

Chromium's IndexedDB implementation suffers from poor reliability and maintainability because it is highly dependent on a database engine (LevelDB) that is not maintained or supported, or as featureful as a full RDBMS. Many sophisticated web apps report high rates of missing or corrupt data, and bugs in the aging backend are hard to find and fix. SQLite is a more suitable replacement for long-term maintainability as it has an active development team and community, and its features like native support for transactions should yield improved reliability.

## Ecosystem Status

- **Momentum:** Moderate (+50 points since 2026-11-09; footprint 231 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium's internal rewrite of IndexedDB onto a SQLite backend replaces its legacy LevelDB and flat-file architecture to eliminate long-standing reliability and data corruption issues in offline-first web applications. The web-visible IndexedDB JavaScript API remains entirely unchanged while bringing internal behavior into alignment with Firefox and Safari. Chrome 156 enables SQLite by default for newly created data stores, leaving existing LevelDB stores untouched until a future migration phase.

### Recommendations
- Actionable Advice: Application teams do not need to alter their IndexedDB JavaScript code, but they should update automated integration tests to run against clean browser profiles and incognito windows to exercise the new SQLite code path. Testing storage routines in Firefox or Safari provides an ideal benchmark for how the app will behave in Chromium under the new backend.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Chrome IndexedDB: SQLite back end" (4 points, 0 comments).

## Web-features Group

*group-level data: web-features [`indexeddb`](https://webstatus.dev/features/indexeddb), shared with 16 other ChromeStatus features*

- Share of tests passing in the web-features group `indexeddb` on [wpt.fyi](https://wpt.fyi/results?q=feature:indexeddb) (via webstatus.dev) — stable: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 95.8%; experimental: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 99.4%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Chrome IndexedDB: SQLite back end](https://news.ycombinator.com/item?id=48118595) — *4 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [IndexedDB: SQLite backend (in-memory contexts)](https://chromestatus.com/feature/5126896685809664) *(chromestatus.com)*
  > Chromium has rewritten its internal \*\*IndexedDB\*\* engine to use \*\*SQLite\*\* as its storage backend, replacing the legacy implementation built on a hybrid of LevelDB and flat files \*\*Motivation & Reliability:\*\* The primary driver for this architectural...
- [Chrome 156 Moves IndexedDB to SQLite: What Changes for Your Offline-First App \| Trade Assistance LLC](https://trade-assistance.com/blog/indexeddb-sqlite-backend-chrome-156) *(trade-assistance.com)*
  > Chromium has rewritten its internal \*\*IndexedDB\*\* engine to use \*\*SQLite\*\* as its storage backend, replacing the legacy implementation built on a hybrid of LevelDB and flat files \*\*No Web API Changes:\*\* The web-facing IndexedDB JavaScript API (\`index...
- [chromium.org](https://issues.chromium.org/issues/40253999) *(issues.chromium.org)*
  > LevelDB suffered from unmaintained code bases, issues like tombstone accumulation, data corruption, and missing data reports from complex offline-first Web Apps For years, web apps building complex SQLite-over-IndexedDB wrappers faced performance cli...
- [Chrome 156 IndexedDB SQLite Migration: What You Need to Know \| Alexander Burgos](https://alexanderburgos.netlify.app/blog/chrome-156-indexeddb-sqlite-migration) *(alexanderburgos.netlify.app)*
  > Replacing it with SQLite brings ACID compliance, standardized Write-Ahead Logging (WAL), and a more predictable data recovery model \*\*No Web API Changes:\*\* The web-facing IndexedDB JavaScript API (\`indexedDB.open()\`, \`IDBTransaction\`, object stores, ...
- [Web-Facing Change PSA: IndexedDB: SQLite backend](https://groups.google.com/a/chromium.org/g/blink-dev/c/jS0khnC5IWA) *(groups.google.com)*
  > \*\*Browser Convergence:\*\* With Chrome transitioning to SQLite, Chromium aligns with Firefox (Gecko) and Safari (WebKit), both of which already use SQLite as their underlying backend for IndexedDB However, the change resolves a minor standards-complian...
- [windowsforum.com](https://windowsforum.com/news/chrome-156-uses-sqlite-for-new-indexeddb-stores-windows-update-and-testing-guide.449458) *(windowsforum.com)*
  > \*\*"Split-Brain" Rollout Risks:\*\* Technical articles emphasize that because Step 2 only affects \*new\* databases, developers will temporarily operate in a "split-brain" environment where some users are on LevelDB while new users (or fresh profiles) run...
- [powersync.com](https://powersync.com/blog/sqlite-persistence-on-the-web) *(powersync.com)*
  > \*\*Sources:\*\* \*PowerSync\*, \*Hacker News\*, and Web Storage Tooling blogs \*\*Summary & Insights:\*\* The local-first community (PWA sync engines, WASM-SQLite project maintainers, absurd-sql/wa-sqlite ecosystem) reacted positively to the change
- [Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16362.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Daniel Herr Sat, 25 Apr 2026 00:10:41 -0700 So we killed Web SQL because everyone ...
- [\[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16359.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Fri, 24 Apr 2026 12:03:06 -0700 Contact emails \[email&#160;prot...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16371.html) *(mail-archive.com)*
  > Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Mon, 27 Apr 2026 13:02:53...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend (in-memory contexts)](http://www.mail-archive.com/blink-dev@chromium.org/msg15413.html) *(mail-archive.com)*
  > is &lt;strong&gt;no change to the Web API&lt;/strong&gt;. · This is expected to improve reliability and, to a · lesser extent, performance.
- [\[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend (in-memory contexts)](http://www.mail-archive.com/blink-dev@chromium.org/msg15389.html) *(mail-archive.com)*
  > Specification https://www.w3.org/TR/IndexedDB Summary &lt;strong&gt;Chromium&#x27;s IndexedDB implementation is rewritten on top of SQLite&lt;/strong&gt;, to replace the previous implementation that uses a hybrid of…
- [Web-Facing Change PSA: IndexedDB: SQLite backend (in-memory contexts)](https://groups.google.com/a/chromium.org/g/blink-dev/c/jEDGJfRibfM) *(groups.google.com)*
  > &lt;strong&gt;There is no change to the Web API&lt;/strong&gt;. This is expected to improve reliability and, to a lesser extent, performance.
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > …reliability and, to a lesser extent, performance. For now this is applied to new data stores. &lt;strong&gt;This is step 2 of a multi-phase rollout&lt;/strong&gt;.
- [Chrome 156 Moves IndexedDB to SQLite: What Changes](https://www.digitbin.com/chrome-156-indexeddb-sqlite) *(digitbin.com · 2026-10-21T06:44:25)*
  > According to the Chrome Status release notes for version 156, the &lt;strong&gt;backend now runs on SQLite&lt;/strong&gt;, and the web API that developers call stays…
- [Chrome 150 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-150-beta) *(developer.chrome.com · 2026-06-03T00:00:00)*
  > &lt;strong&gt;Chromium&#x27;s IndexedDB implementation is rewritten on top of SQLite&lt;/strong&gt; to replace the previous implementation that uses a hybrid of LevelDB…
- [Chrome 145  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/145?hl=en) *(developer.chrome.com · 2026-02-10T00:00:00)*
  > &lt;strong&gt;Chromium&#x27;s IndexedDB implementation has been rewritten on top of SQLite&lt;/strong&gt;, to replace the previous implementation that uses a hybrid of…
- [Write code to migrate from LevelDB to SQLite \[419264073\] - Chromium](https://issues.chromium.org/issues/419264073) *(issues.chromium.org · 2025-05-21T00:00:00)*
  > And it only fails on a couple browser tests related to &lt;strong&gt;corruption where the migration fails due to the DB being corrupted&lt;/strong&gt;.
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend (in-memory contexts)](http://www.mail-archive.com/blink-dev@chromium.org/msg15409.html) *(mail-archive.com)*
  > &lt;strong&gt;Chromium&#x27;s IndexedDB implementation is rewritten on top of SQLite, to replace&lt;/strong&gt; · the previous implementation that uses a hybrid of LevelDB and flat files.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [IndexedDB: SQLite backend · Issue #38 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/38) *(github.com · 2026-09-28T08:15:45)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > IndexedDB: SQLite backend · Issue #38 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. ...
- [Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Daniel Herr Sat, 25 Apr 2026 00:10:41 -0700 So we killed Web SQL because...
- [\[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16359.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Fri, 24 Apr 2026 12:03:06 -0700 Contact emails \[email...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16371.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Mon, 27 Apr 202...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/MicrosoftEdge/WebView2Feedback/discussions/5754) *(github.com)*
- [IndexedDB: SQLite backend · Issue #38 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/38) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 11 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5161589557821440" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"www.w3.org/TR/IndexedDB" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"IndexedDB: SQLite backend" API` — *Core feature API query* (8 returned)
  - `"IndexedDB: SQLite backend" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromestatus.com" OR "multi-phase" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"IndexedDB: SQLite backend" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"IndexedDB: SQLite backend" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"IndexedDB" "SQLite backend" OR "LevelDB" Chromium` — *Find technical blog posts and architectural deep-dives explaining Chromium's transition from LevelDB to SQLite for IndexedDB.* (8 returned)
  - `"IndexedDB" "SQLite" site:chromestatus.com OR site:developer.chrome.com` — *Discover official Chromium updates, release milestones, and platform status tracking for the multi-phase SQLite rollout.* (8 returned)
  - `"IndexedDB" ("SQLite" OR "LevelDB") (corruption OR reliability OR migration)` — *Uncover developer discussions, bug reports, and feedback regarding database corruption and reliability improvements with SQLite.* (8 returned)
  - `"IndexedDB" "SQLite" "differences" OR "behavioral" Chromium backend` — *Locate documentation and developer notes covering potential behavioral edge cases or differences in the SQLite-backed IndexedDB engine.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **1 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "indexeddb", shared with 16 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "indexeddb": Chrome 99.5% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5161589557821440)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5161589557821440)
- [Specification](https://www.w3.org/TR/IndexedDB)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/498644996)
