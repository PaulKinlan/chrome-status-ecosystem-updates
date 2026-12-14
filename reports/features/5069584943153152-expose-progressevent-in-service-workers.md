# Expose ProgressEvent in service workers

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

ProgressEvent is available in service workers, allowing developers to construct progress events with lengthComputable, loaded, and total attributes. This aligns service workers with other worker contexts and the XMLHttpRequest Standard.

### Motivation

Blink exposes ProgressEvent in Window, DedicatedWorker, and SharedWorker contexts, but not in service workers. Exposing it in service workers closes this gap with the XMLHttpRequest Standard and allows code that constructs progress events to be reused across worker contexts. The change reuses the existing implementation without exposing XMLHttpRequest or adding automatic fetch progress events.  Draft implementation:  https://chromium-review.googlesource.com/c/chromium/src/+/8425503

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-16; footprint 100 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Shipping enabled by default in Chrome 157, exposing ProgressEvent within ServiceWorkerGlobalScope resolves a long-standing omission in Blink to match the WHATWG XMLHttpRequest Standard. The update does not bring XMLHttpRequest or automated fetch progress events to service workers; rather, it allows manual instantiation of standardized progress events with loaded, total, and lengthComputable attributes. Cross-engine consensus is strong, closing an interoperability discrepancy where other modern engines already exposed the interface to all worker types.

### Recommendations
- Actionable Advice: Teams maintaining isomorphic libraries or worker-based streaming pipelines can safely leverage ProgressEvent in service workers, but should gate constructor calls behind a simple typeof ProgressEvent === 'function' feature check to accommodate older Chromium baselines. Remember that fetch progress tracking still requires manual stream chunk accounting, as this exposure does not introduce automatic network progress hooks.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`xhr`](https://webstatus.dev/features/xhr), shared with 6 other ChromeStatus features*

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.7% · Firefox 96.6% · Safari 94.6%; experimental: Chrome 95.7% · Edge 95.5% · Firefox 96.6% · Safari 96.6%

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5069584943153152/activity) *(chromestatus.com)*
  > The Web Platform feature \*\*"Expose ProgressEvent in service workers"\*\* brings the standard \`ProgressEvent\` interface to \`ServiceWorkerGlobalScope\` Addresses a missing interface binding in Blink's \`ServiceWorkerGlobalScope\`
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/QBlgC3Iy-Z4/m/BxeYraAVCQAJ) *(groups.google.com)*
  > Exposing it closes an interoperability gap with the \*\*XMLHttpRequest Living Standard\*\* Instead, it enables isomorphic libraries and custom event pipelines to construct and dispatch standardized progress events uniformly across all worker environments
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > The XMLHttpRequest Standard already &gt; &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the &gt; existing exposure requirement in service workers.
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17670.html) *(mail-archive.com)*
  > None anticipated for this change. The XMLHttpRequest Standard already · &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the
- [\[blink-dev\] Intent to Prototype: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17546.html) *(mail-archive.com)*
  > Specification https://xhr.spec... Summary &lt;strong&gt;ProgressEvent&lt;/strong&gt; is available in &lt;strong&gt;service workers&lt;/strong&gt;, allowing developers to construct progress events with lengthComputable, loaded, and total…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to r...

## 📚 Platform Documentation & Specifications

- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*
- [\[Blink\] Expose ProgressEvent in service workers by chromium-wpt-export-bot · Pull Request #63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63586) *(github.com)*
- [Release merge\_pr\_63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63586) *(github.com)*
- [\[Chromium\] Chromium Feature · Issue #50 · Yelihi/daily-ops · GitHub](https://github.com/Yelihi/daily-ops/issues/50) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 11 planned queries — **8 verified relevant**
  - `"chromestatus.com/feature/5069584943153152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"xhr.spec.whatwg.org" -site:xhr.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Expose ProgressEvent in service workers" API` — *Core feature API query* (8 returned)
  - `"Expose ProgressEvent in service workers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"review.googlesource" OR "chromium-review" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Expose ProgressEvent in service workers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Expose ProgressEvent in service workers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"new ProgressEvent" ("service worker" OR "ServiceWorkerGlobalScope") loaded total` — *Finds real-world code snippets demonstrating the instantiation and constructor usage of ProgressEvent within service worker scopes.* (4 returned)
  - `"ProgressEvent" "service worker" site:chromestatus.com OR "Intent to Ship" OR "Intent to Prototype"` — *Surfaces official browser vendor intentions, release notes, and status updates regarding exposing ProgressEvent in service workers.* (2 returned)
  - `"ProgressEvent" ("service worker" OR "ServiceWorker") (tutorial OR guide OR blog) progress tracking` — *Discovers developer tutorials, practical guides, and walkthroughs for handling and dispatching custom progress events in service worker pipelines.* (0 returned)
  - `"ProgressEvent" "ServiceWorkerGlobalScope" site:github.com/whatwg OR site:github.com/w3c` — *Tracks standards discussions, consensus building, and specification issues regarding worker context alignment across WHATWG and W3C repositories.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xhr", shared with 6 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xhr": Chrome 95.7% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 4 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5069584943153152)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5069584943153152)
- [Specification](https://xhr.spec.whatwg.org/#interface-progressevent)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/332663431)
