# Expose ProgressEvent in service workers

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

ProgressEvent is available in service workers, allowing developers to construct progress events with lengthComputable, loaded, and total attributes. This aligns service workers with other worker contexts and the XMLHttpRequest Standard.

### Motivation

Blink exposes ProgressEvent in Window, DedicatedWorker, and SharedWorker contexts, but not in service workers. Exposing it in service workers closes this gap with the XMLHttpRequest Standard and allows code that constructs progress events to be reused across worker contexts. The change reuses the existing implementation without exposing XMLHttpRequest or adding automatic fetch progress events.  Draft implementation:  https://chromium-review.googlesource.com/c/chromium/src/+/8425503

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-02; footprint 150 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium 157 enables \`ProgressEvent\` within \`ServiceWorkerGlobalScope\`, bringing Blink into alignment with the WHATWG XMLHttpRequest specification. Both Gecko (Firefox) and WebKit (Safari) had already implemented this exposure, making Chrome's release a catch-up change that achieves full cross-browser interoperability. Developers can now construct native progress events inside service workers using standard attributes like \`lengthComputable\`, \`loaded\`, and \`total\`.

### Recommendations
- Actionable Advice: Web development teams can immediately start instantiating \`ProgressEvent\` within service worker scripts across modern browser versions. Teams should audit existing service worker codebases to remove redundant polyfills or custom global assignments that could conflict with the native browser global.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`xhr`](https://webstatus.dev/features/xhr), shared with 6 other ChromeStatus features*

- Share of tests passing in the web-features group `xhr` on [wpt.fyi](https://wpt.fyi/results?q=feature:xhr) (via webstatus.dev) — stable: Chrome 95.7% · Edge 95.7% · Firefox 97% · Safari 95.9%; experimental: Chrome 95.7% · Edge 95% · Firefox 97% · Safari 98%

## 📰 Ecosystem Blogs & Articles

- [gendn.dev](http://gendn.dev/v157/expose-progressevent-in-service-workers/critique) *(gendn.dev)*
  > The web platform feature \*\*"Expose ProgressEvent in service workers"\*\* brings the standard \[\`ProgressEvent\`\](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) constructor and interface into the \`ServiceWorkerGlobalScope\` \*\*Shipping & Sc...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/expose-progressevent-in-service-workers/scope-probe) *(chrome-platform-showcase.com)*
  > \*\*What it does:\*\* Developers can now directly instantiate and use \`ProgressEvent\` instances inside a Service Worker script It strictly makes the constructor and prototype available in the global scope so developers can manually construct and manage p...
- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email&#160;prot...
- [\[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17669.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... the API in a non-backward-compatible way). &gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt; exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements the...
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17670.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... API in a non-backward-compatible way). &gt;&gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt;&gt; exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change implements...
- [\[blink-dev\] Intent to Prototype: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17546.html) *(mail-archive.com)*
  > Specification https://xhr.spec.whatwg.org/#interface-progressevent Summary ProgressEvent is available in service workers, &lt;strong&gt;allowing developers to construct progress events with lengthComputable, loaded, and total attributes&lt;/strong&gt;. This alig...
- [Re: \[blink-dev\] Re: Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17671.html) *(mail-archive.com)*
  > Please list open issues (e.g. links ... API in a non-backward-compatible way). &gt;&gt;&gt; None anticipated for this change. &lt;strong&gt;The XMLHttpRequest Standard already &gt;&gt;&gt; exposes ProgressEvent to Window and Worker&lt;/strong&gt;. This change im...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17635.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Expose ProgressEvent in service workers Chromestatus Thu, 01 Oct 2026 06:11:26 -0700 Contact emails \[email...
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com · 2026-09-24T13:38:21)* *(Cites: `https://chromestatus.com/feature/5069584943153152`)*
  > Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to r...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent/ProgressEvent) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent) *(developer.mozilla.org)*
- [github.com](https://github.com/GoogleChrome/workbox/issues/2498) *(github.com)*
- [Expose ProgressEvent in service workers · Issue #1511 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1511) *(github.com)*
- [Release merge\_pr\_63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63586) *(github.com)*
- [\[Blink\] Expose ProgressEvent in service workers by chromium-wpt-export-bot · Pull Request #63586 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63586) *(github.com)*
- [\[332663431\] ProgressEvent should expose to Service Worker · Issue #485 · OSSCA-chromium/contributions · GitHub](https://github.com/OSSCA-chromium/contributions/issues/485) *(github.com)*
- [Expose ProgressEvent to ServiceWorker · Issue #305 · whatwg/xhr · GitHub](https://github.com/whatwg/xhr/issues/305) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 11 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/5069584943153152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"xhr.spec.whatwg.org" -site:xhr.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Expose ProgressEvent in service workers" API` — *Core feature API query* (8 returned)
  - `"Expose ProgressEvent in service workers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"review.googlesource" OR "chromium-review" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Expose ProgressEvent in service workers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Expose ProgressEvent in service workers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"ProgressEvent" "ServiceWorkerGlobalScope" OR "service worker" code OR example` — *Finds code examples and API usage of ProgressEvent within Service Worker contexts.* (8 returned)
  - `"ProgressEvent in service workers" OR "Expose ProgressEvent in service workers"` — *Discovers feature announcements, Intent to Ship posts, and tracking status for exposing ProgressEvent in service workers.* (8 returned)
  - `"ProgressEvent" "service worker" tutorial OR guide "loaded" "total"` — *Searches for developer guides and tutorials demonstrating how to construct and use ProgressEvent in Service Workers.* (8 returned)
  - `"ProgressEvent" ("ServiceWorker" OR "service worker") issue OR bug OR feature site:github.com OR site:issues.chromium.org` — *Tracks web standards discussions, browser engine bug reports, and issue threads about ProgressEvent availability in worker contexts.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xhr", shared with 6 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xhr": Chrome 95.7% passing (stable)*
- **Sources cited by the AI synthesis:** 1 result(s) found — **1 verified relevant**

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
