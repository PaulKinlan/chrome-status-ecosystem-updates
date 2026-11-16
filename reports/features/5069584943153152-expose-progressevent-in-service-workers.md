# Expose ProgressEvent in service workers

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

ProgressEvent is available in service workers, allowing developers to construct progress events with lengthComputable, loaded, and total attributes. This aligns service workers with other worker contexts and the XMLHttpRequest Standard.

### Motivation

Blink exposes ProgressEvent in Window, DedicatedWorker, and SharedWorker contexts, but not in service workers. Exposing it in service workers closes this gap with the XMLHttpRequest Standard and allows code that constructs progress events to be reused across worker contexts. The change reuses the existing implementation without exposing XMLHttpRequest or adding automatic fetch progress events.  Draft implementation:  https://chromium-review.googlesource.com/c/chromium/src/+/8425503

## Ecosystem Status

- **Momentum:** Emerging (+50 points since 2026-10-19; footprint 150 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Exposing ProgressEvent in service workers resolves a long-standing specification alignment gap in Chromium, making the constructor available across all Web Worker contexts. WebKit and Gecko already expose the interface in worker globals per the WHATWG XMLHttpRequest specification, and Chromium's rollout completes full cross-engine interoperability. The update carries minimal compatibility risk while enabling developers to write context-agnostic progress-tracking code across dedicated, shared, and service worker threads.

### Recommendations
- Actionable Advice: Development teams can begin using \`new ProgressEvent()\` inside service worker scripts today, implementing lightweight feature detection (\`typeof ProgressEvent !== 'undefined'\`) to fall back to plain object payloads on older Chromium releases. Teams should structure progress messaging around postMessage or BroadcastChannel channels, avoiding any reliance on legacy XMLHttpRequest patterns.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`xhr`](https://webstatus.dev/features/xhr), shared with 6 other ChromeStatus features*

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.7% · Firefox 97% · Safari 95.7%; experimental: Chrome 95.7% · Edge 95.5% · Firefox 97% · Safari 98%

## 📰 Ecosystem Blogs & Articles

- [web.dev](https://web.dev/articles/two-way-communication-guide) *(web.dev)*
  > Service workers handling complex background tasks—such as chunked file downloads, custom asset pre-caching, or IndexedDB data processing—can now construct standard \`ProgressEvent\` objects and stream or dispatch them back to client tabs using \`postMes...
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... the API in a non-backward-compatible way). &gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt; exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the...
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17670.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... API in a non-backward-compatible way). &gt;&gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt;&gt; exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements...
- [\[blink-dev\] Intent to Prototype: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17546.html) *(mail-archive.com)*
  > Specification https://xhr.spec.whatwg.org/#interface-progressevent Summary ProgressEvent is available in service workers, &lt;strong&gt;allowing developers to construct progress events with lengthComputable, loaded, and total attributes&lt;/strong&gt;. This alig...
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17671.html) *(mail-archive.com)*
  > The expanded WPT is included in the CL: &gt;&gt;&gt; https://chromium-review.googlesource.com/c/chromium/src/+/8425503 &gt;&gt;&gt; &gt;&gt;&gt; \*Flag name on about://flags\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*Finch feat...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > \[1\] https://github.com/w3c/css... ProgressEvent is available in service workers, &lt;strong&gt;allowing developers to construct progress events with lengthComputable, loaded, and total attributes&lt;/strong&gt;....
- [進捗イベントとは？Service WorkerでProgressEventを生成](https://techinnovateit.com/service-worker-progressevent) *(techinnovateit.com)*
  > 進捗イベントとは？Service WorkerでProgressEventを生成 本文へ移動 Tech Innovate IT 記事を検索 ゲーム 記事を検索 Menu AI・セキュリティ・Web開発の最新テック情報をわかりやすく解説するブログ。トレンド技術の仕組みから実務活用まで、エンジニア目線で徹底的に調べた記事を無料で公開しています。 コピーURL OK Err Web開発・DevTools 進捗イベントとは？Service WorkerでProgressEventを生成 AD 2026年...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to r...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent/ProgressEvent) *(developer.mozilla.org)*
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*
- [Release merge\_pr\_63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63586) *(github.com)*
- [\[Blink\] Expose ProgressEvent in service workers by chromium-wpt-export-bot · Pull Request #63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63586) *(github.com)*
- [\[Chromium\] Chromium Feature · Issue #50 · Yelihi/daily-ops · GitHub](https://github.com/Yelihi/daily-ops/issues/50) *(github.com)*
- [\[chromium\] intent to ship 과정 1차 정리 · Issue #42 · Yelihi/daily-ops · GitHub](https://github.com/Yelihi/daily-ops/issues/42) *(github.com)*
- [2081092 - \[wpt-sync\] Sync PR 63586 - \[Blink\] Expose ProgressEvent in service workers](https://bugzilla.mozilla.org/show_bug.cgi?id=2081092) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5069584943153152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"xhr.spec.whatwg.org" -site:xhr.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Expose ProgressEvent in service workers" API` — *Core feature API query* (8 returned)
  - `"Expose ProgressEvent in service workers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"review.googlesource" OR "chromium-review" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Expose ProgressEvent in service workers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Expose ProgressEvent in service workers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"ProgressEvent" "service worker" OR "ServiceWorker" tutorial OR guide OR example` — *Finds developer tutorials, guides, and practical examples demonstrating how to use ProgressEvent within service worker scripts.* (8 returned)
  - `new ProgressEvent "ServiceWorkerGlobalScope" OR "service worker" lengthComputable loaded total` — *Searches for API usage patterns and JavaScript code snippets instantiating ProgressEvent inside service worker contexts.* (8 returned)
  - `"ProgressEvent" "service worker" site:chromestatus.com OR "intent to ship" OR "chromium-review"` — *Tracks browser vendor intent to ship, platform tracking entries, and Chromium code review patches exposing ProgressEvent in service workers.* (2 returned)
  - `"ProgressEvent" "service worker" site:github.com/whatwg OR site:github.com/w3c OR site:github.com/chromium` — *Discovers web standard discussions, spec issues, and bug reports regarding exposing ProgressEvent in service worker global scopes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xhr", shared with 6 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xhr": Chrome 95.7% passing (stable)*
- **Sources cited by the AI synthesis:** 2 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5069584943153152)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5069584943153152)
- [Specification](https://xhr.spec.whatwg.org/#interface-progressevent)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/332663431)
