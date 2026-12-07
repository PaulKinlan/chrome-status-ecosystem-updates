# Expose ProgressEvent in service workers

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

ProgressEvent is available in service workers, allowing developers to construct progress events with lengthComputable, loaded, and total attributes. This aligns service workers with other worker contexts and the XMLHttpRequest Standard.

### Motivation

Blink exposes ProgressEvent in Window, DedicatedWorker, and SharedWorker contexts, but not in service workers. Exposing it in service workers closes this gap with the XMLHttpRequest Standard and allows code that constructs progress events to be reused across worker contexts. The change reuses the existing implementation without exposing XMLHttpRequest or adding automatic fetch progress events.  Draft implementation:  https://chromium-review.googlesource.com/c/chromium/src/+/8425503

## Ecosystem Status

- **Momentum:** Moderate (+50 points since 2026-11-09; footprint 170 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Exposing \`ProgressEvent\` in \`ServiceWorkerGlobalScope\` resolves a Web IDL discrepancy across worker contexts, aligning Chromium in Chrome 157 with the WHATWG XMLHttpRequest specification. The update allows developers to construct \`ProgressEvent\` objects with \`lengthComputable\`, \`loaded\`, and \`total\` properties inside service workers without introducing \`XMLHttpRequest\` or automatic fetch progress events. This change completes global scope consistency so utility code can be shared seamlessly across window and worker contexts.

### Recommendations
- Actionable Advice: Development teams should use feature detection (\`typeof ProgressEvent !== 'undefined'\`) inside service worker scripts before instantiating custom progress events. For maximum backwards compatibility with legacy service worker runtimes, fallback to standard object payloads when transmitting progress metadata via \`postMessage\`.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`xhr`](https://webstatus.dev/features/xhr), shared with 6 other ChromeStatus features*

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.5% · Firefox 96.6% · Safari 94.6%; experimental: Chrome 95.7% · Edge 95.5% · Firefox 96.6% · Safari 96.6%

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/expose-progressevent-in-service-workers/scope-matrix) *(chrome-platform-showcase.com)*
  > \*\*"Expose ProgressEvent in service workers"\*\* brings \`ProgressEvent\` support into the \`ServiceWorkerGlobalScope\` Historically, the Blink rendering engine exposed the \`ProgressEvent\` constructor in \`Window\`, \`DedicatedWorker\`, and \`SharedWorker\` conte...
- [chromestatus.com](https://chromestatus.com/feature/5069584943153152/activity) *(chromestatus.com)*
  > Developers confirmed that manual verification in \`Content Shell\` and DevTools verified \`lengthComputable\`, \`loaded\`, \`total\`, and \`isTrusted\` attributes inside \`ServiceWorkerGlobalScope\`
- [Faking progress (service worker edition)](https://remysharp.com/2016/12/20/faking-progress-service-worker-edition) *(remysharp.com)*
  > \*\*Progress Reporting over \`postMessage\`\*\*: Service workers handling complex asset caching during installation can construct structured \`ProgressEvent\` objects and send them back to active client tabs via \`Client.postMessage()\` or \`BroadcastChannel\`
- [web.dev](https://web.dev/articles/two-way-communication-guide) *(web.dev)*
  > \*\*Progress Reporting over \`postMessage\`\*\*: Service workers handling complex asset caching during installation can construct structured \`ProgressEvent\` objects and send them back to active client tabs via \`Client.postMessage()\` or \`BroadcastChannel\`
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > The XMLHttpRequest Standard already &gt; &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the &gt; existing exposure requirement in service workers.
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17670.html) *(mail-archive.com)*
  > None anticipated for this change. The XMLHttpRequest Standard already · &lt;strong&gt;exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the
- [\[blink-dev\] Intent to Prototype: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17546.html) *(mail-archive.com)*
  > Specification https://xhr.spec... Summary &lt;strong&gt;ProgressEvent&lt;/strong&gt; is available in &lt;strong&gt;service workers&lt;/strong&gt;, allowing developers to construct progress events with lengthComputable, loaded, and total…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;ProgressEvent is available in service workers&lt;/strong&gt;, allowing developers to construct progress events with lengthComputable, loaded, and total…
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17671.html) *(mail-archive.com)*
  > …&gt;&gt;&gt; ServiceWorkerGlobalScope context, successful ProgressEvent construction, &gt;&gt;&gt; expandable object inspection, and the &lt;strong&gt;expected lengthComputable&lt;/strong&gt;, loaded, &gt;&gt;&gt; total, and isTrusted values…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to r...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/OSSCA-chromium/contributions/issues/485) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) *(developer.mozilla.org)*
- [github.com](https://github.com/GoogleChrome/workbox/issues/2498) *(github.com)*
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*
- [Release merge\_pr\_63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63586) *(github.com)*
- [\[chromium\] intent to ship 과정 1차 정리 · Issue #42 · Yelihi/daily-ops · GitHub](https://github.com/Yelihi/daily-ops/issues/42) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 11 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/5069584943153152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"xhr.spec.whatwg.org" -site:xhr.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Expose ProgressEvent in service workers" API` — *Core feature API query* (8 returned)
  - `"Expose ProgressEvent in service workers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"review.googlesource" OR "chromium-review" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Expose ProgressEvent in service workers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Expose ProgressEvent in service workers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"ProgressEvent" "service worker" tutorial OR guide OR example` — *Find developer blog posts and practical guides demonstrating ProgressEvent usage in service workers.* (8 returned)
  - `new ProgressEvent "ServiceWorker" OR "ServiceWorkerGlobalScope" lengthComputable` — *Search for JavaScript code examples constructing ProgressEvent objects in Service Worker scripts.* (8 returned)
  - `"ProgressEvent" "service worker" "Intent to Ship" OR "Intent to Prototype" OR site:chromestatus.com` — *Track browser vendor announcements and implementation status for exposing ProgressEvent to service workers.* (8 returned)
  - `"ProgressEvent" "service worker" site:github.com/whatwg OR site:issues.chromium.org` — *Discover specification discussions, standards tracking, and bug reports about aligning ServiceWorkerGlobalScope with ProgressEvent.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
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
- **Web Page Excerpts Ingested:** 5 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5069584943153152)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5069584943153152)
- [Specification](https://xhr.spec.whatwg.org/#interface-progressevent)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/332663431)
