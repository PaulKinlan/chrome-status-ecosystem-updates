# IndexedDB: SQLite backend

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Chromium's IndexedDB implementation is rewritten on top of SQLite, to replace the previous implementation that uses a hybrid of LevelDB and flat files. There is no change to the Web API.  This is expected to improve reliability and, to a lesser extent, performance.  For now this is applied to \*new data stores\*. This is step 2 of a multi-phase rollout. See https://chromestatus.com/feature/5126896685809664 which tracks step 1, the rollout for in-memory i.e. incognito contexts. Step 3 will consist of migrating existing data from LevelDB stores to SQLite stores.  In this step, the first time a user visits a site, or after clearing site data, new IDB data will be stored in a backend that makes use of SQLite, but existing data stored in LevelDB is unimpacted.  See Documentation link below for a list of differences to be aware of.

### Motivation

Chromium's IndexedDB implementation suffers from poor reliability and maintainability because it is highly dependent on a database engine (LevelDB) that is not maintained or supported, or as featureful as a full RDBMS. Many sophisticated web apps report high rates of missing or corrupt data, and bugs in the aging backend are hard to find and fix. SQLite is a more suitable replacement for long-term maintainability as it has an active development team and community, and its features like native support for transactions should yield improved reliability.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-10-26; footprint 241 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium is overhauling its internal IndexedDB storage backend by replacing its legacy LevelDB implementation with SQLite, starting in Chrome 156 by default for newly created data stores. Because both Mozilla Gecko (Firefox) and Apple WebKit (Safari) have long used SQLite as their native IndexedDB backend, Chromium's rewrite aligns all major engine architectures without modifying the web-exposed W3C IndexedDB standard. The multi-step transition targets data corruption fixes and maintainability improvements rather than new API capabilities.

### Recommendations
- Actionable Advice: Web developers do not need to rewrite standard IndexedDB JavaScript calls, but teams building offline-first PWAs, Electron, or WebView2 applications should test their storage routines against the \`IdbSqliteOnDiskRollout\` flag. Applications that access browser profile folders directly for disk usage reporting, backup, or cleanup must update their scripts to accommodate SQLite files and \`.wal\` sidecars alongside legacy LevelDB directories.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Chrome IndexedDB: SQLite back end" (4 points, 0 comments).

## Web-features Group

*group-level data: web-features [`indexeddb`](https://webstatus.dev/features/indexeddb), shared with 16 other ChromeStatus features*

- Share of tests passing in the web-features group `indexeddb` on [wpt.fyi](https://wpt.fyi/results?q=feature:indexeddb) (via webstatus.dev) — stable: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 95.8%; experimental: Chrome 99.5% · Edge 99.5% · Firefox 98.9% · Safari 99.5%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Chrome IndexedDB: SQLite back end](https://news.ycombinator.com/item?id=48118595) — *4 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [gendn.dev](http://gendn.dev/v149/indexeddb-sqlite-backend) *(gendn.dev)*
  > Chromium has undertaken a major internal rewrite of its \*\*IndexedDB\*\* engine, replacing the legacy backend—a hybrid of LevelDB and flat files—with \*\*SQLite\*\* LevelDB is unmaintained and suffered from corruption bugs, tombstone performance degradation...
- [Chrome 156 IndexedDB SQLite Migration: What You Need to Know \| Alexander Burgos](https://alexanderburgos.netlify.app/blog/chrome-156-indexeddb-sqlite-migration) *(alexanderburgos.netlify.app)*
  > \*\*No Web API Changes:\*\* Web developers do not need to change their code The W3C IndexedDB API, asynchronous transactions, object stores, and cursors remain identical
- [chromium.org](https://issues.chromium.org/issues/40253999) *(issues.chromium.org)*
  > LevelDB is unmaintained and suffered from corruption bugs, tombstone performance degradation, and complex failure states with large stored objects/blobs
- [chromestatus.com](https://chromestatus.com/feature/5126896685809664) *(chromestatus.com)*
  > \*\*Step 1 (In-Memory / Incognito):\*\* Shipped for in-memory and incognito contexts
- [Chrome 156 Moves IndexedDB to SQLite: What Changes for Your Offline-First App \| Trade Assistance LLC](https://trade-assistance.com/blog/indexeddb-sqlite-backend-chrome-156) *(trade-assistance.com)*
  > \*\*Step 2 (Chrome 156):\*\* Applied to \*\*new data stores\*\* created by users (or when site data is cleared) Existing LevelDB stores remain untouched on disk during this phase
- [reddit.com](https://www.reddit.com/r/Database/comments/1px6hhu/chrome_devtools_extension_to_browse_and_debug) *(reddit.com)*
  > \*\*SQLite-in-WASM vs Native SQLite:\*\* Local-first syncing frameworks (e.g., PowerSync, ElectricSQL, and WASM-SQLite builders) noted the interesting stack architecture where SQLite compiled to WASM often writes to IndexedDB, which is now natively persi...
- [powersync.com](https://powersync.com/blog/sqlite-persistence-on-the-web) *(powersync.com)*
  > \*\*SQLite-in-WASM vs Native SQLite:\*\* Local-first syncing frameworks (e.g., PowerSync, ElectricSQL, and WASM-SQLite builders) noted the interesting stack architecture where SQLite compiled to WASM often writes to IndexedDB, which is now natively persi...
- [Web-Facing Change PSA: IndexedDB: SQLite backend](https://groups.google.com/a/chromium.org/g/blink-dev/c/jS0khnC5IWA) *(groups.google.com · 2026-04-24T00:00:00)*
  > Web-Facing Change PSA: IndexedDB: SQLite backend Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: IndexedDB: SQLite backe...
- [Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16362.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Daniel Herr Sat, 25 Apr 2026 00:10:41 -0700 So we killed Web SQL because everyone ...
- [\[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16359.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Fri, 24 Apr 2026 12:03:06 -0700 Contact emails \[email&#160;prot...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend](http://www.mail-archive.com/blink-dev@chromium.org/msg16371.html) *(mail-archive.com)*
  > Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend Skip to site navigation (Press enter) Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend 'Evan Stade' via blink-dev Mon, 27 Apr 2026 13:02:53...
- [Web-Facing Change PSA: IndexedDB: SQLite backend (in-memory contexts)](https://groups.google.com/a/chromium.org/g/blink-dev/c/jEDGJfRibfM) *(groups.google.com)*
  > There is no change to the Web API. This is expected to improve reliability and, to a lesser extent, performance. For now this is applied only to in-memory contexts such as Incognito mode in Chromium and Google Chrome. This limits the impact of any ne...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Web-Facing Change PSA: IndexedDB: SQLite backend (in-memory contexts)](http://www.mail-archive.com/blink-dev@chromium.org/msg15413.html) *(mail-archive.com)*
  > The later step where persisted ... to SQLite, will have higher associated risks and will have its own PSA. Is there a link to a demo? I wonder if this creates a new Incognito mode oracle. Gecko: No signal WebKit: No signal Web developers: No signals ...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > Chromium&#x27;s IndexedDB implementation is rewritten on top of SQLite, to replace the previous implementation that uses a hybrid of LevelDB and flat files. There is no change to the Web API.
- [Chrome 156 Moves IndexedDB to SQLite: What Changes](https://www.digitbin.com/chrome-156-indexeddb-sqlite) *(digitbin.com · 2026-10-21T06:44:25)*
  > &lt;strong&gt;Chrome 156&lt;/strong&gt; is stable on desktop and rolling out on Android, with new IndexedDB data stored in SQLite, CSS random() and a WebRTC logging tool.
- [Chrome 156 Uses SQLite for New IndexedDB Stores: Windows Update and Testing Guide](https://windowsforum.com/news/chrome-156-uses-sqlite-for-new-indexeddb-stores-windows-update-and-testing-guide.449458) *(windowsforum.com · 2026-10-22T00:02:55)*
  > Chrome 156’s IndexedDB change replaces the storage engine, not the interface websites use: &lt;strong&gt;Chromium now uses SQLite for new stores&lt;/strong&gt;, while existing LevelDB data stays untouched.
- [Chrome 150 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-150-beta) *(developer.chrome.com · 2026-06-03T00:00:00)*
  > Chromium&#x27;s IndexedDB implementation ... flat files. This change doesn&#x27;t affect the Web API. &lt;strong&gt;This rewrite is expected to improve reliability and, to a lesser extent, performance&lt;/strong&gt;....
- [Potential Sandbox Escape via missing SQLite corruption guard in IndexedDB \[513858286\] - Chromium](https://issues.chromium.org/issues/513858286) *(issues.chromium.org)*
  > Overview: A missing corruption check in SQLite&#x27;s accessPayload function allows a compromised renderer to overwrite arbitrary cached b-tree pages in the browser process. This is reachable via the &lt;strong&gt;IndexedDB SQLite&lt;/strong&gt; backend during b...
- [522842bc0684a249c9cdfa42ed47d5d1140b28e1 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/522842bc0684a249c9cdfa42ed47d5d1140b28e1) *(chromium.googlesource.com · 2025-10-30T00:00:00)*
  > They are only logged when on-disk LevelDB is in use, since SQLite is never used so far, meaning logging in both cases would add code complexity with zero functional benefit. Note that there is already logic which checks this for LevelDB, and emits to...
- [Android SelectFileDialog /proc/self/fd/N ClipData bypass leaks browser files \[574508556\] - Chromium](https://issues.chromium.org/issues/574508556) *(issues.chromium.org)*
  > Storage in this build: IndexedDB and Local Storage are SQLite-backed (IndexedDB/&lt;origin&gt;/&lt;id&gt;, -wal; LocalStorage, LocalStorage-wal).

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Web-Facing Change PSA: IndexedDB: SQLite backend](https://groups.google.com/a/chromium.org/g/blink-dev/c/jS0khnC5IWA) *(groups.google.com · 2026-04-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/5161589557821440`)*
  > Web-Facing Change PSA: IndexedDB: SQLite backend Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: IndexedDB: SQ...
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

- **Brave Search:** 70 result(s) found across 11 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5161589557821440" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"www.w3.org/TR/IndexedDB" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"IndexedDB: SQLite backend" API` — *Core feature API query* (8 returned)
  - `"IndexedDB: SQLite backend" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromestatus.com" OR "multi-phase" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"IndexedDB: SQLite backend" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"IndexedDB: SQLite backend" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"IndexedDB" "SQLite backend" Chromium OR Chrome` — *Find official announcements and ecosystem coverage on Chrome migrating the IndexedDB storage engine from LevelDB to SQLite.* (8 returned)
  - `"IndexedDB" "SQLite" LevelDB performance OR reliability site:developer.chrome.com OR site:web.dev` — *Discover Chrome developer articles and technical writeups explaining the motivation, performance, and reliability impacts of SQLite-backed IndexedDB.* (6 returned)
  - `"IndexedDB" "SQLite" site:news.ycombinator.com OR site:reddit.com/r/webdev` — *Track web developer community sentiment, discussions, and feedback regarding Chromium replacing LevelDB with SQLite for IndexedDB.* (8 returned)
  - `"IndexedDB" "SQLite" site:chromium.googlesource.com OR site:issues.chromium.org` — *Find Chromium issue tracker entries, design documents, and technical implementation details for the SQLite IndexedDB backend.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 6 result(s) found — **1 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "indexeddb", shared with 16 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "indexeddb": Chrome 99.5% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5161589557821440)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5161589557821440)
- [Specification](https://www.w3.org/TR/IndexedDB)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/498644996)
