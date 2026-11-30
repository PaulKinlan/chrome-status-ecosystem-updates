# SharedWorkerConnectEventEmptyStringData

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec.

### Motivation

The HTML spec requires the data attribute of the SharedWorker connect event to be initialized to the empty string, but Chromium did not initialize it that way, so its behavior differed from the spec and from Firefox and Safari.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 140 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The \`SharedWorkerConnectEventEmptyStringData\` feature aligns Chromium with the WHATWG HTML Standard by initializing the \`SharedWorker\` \`connect\` event's \`data\` property to an empty string (\`""\`) rather than \`null\`. Enabled by default in Chrome 160, this change resolves a long-standing cross-browser discrepancy, bringing Chrome into full parity with Firefox and Safari. Because standard \`SharedWorker\` implementations rely on \`event.ports\` rather than reading payload data from the \`connect\` event, the overall ecosystem risk is minimal.

### Recommendations
- Actionable Advice: Development teams should review unit tests that inspect or fake \`SharedWorker\` \`connect\` events to update legacy assertions from \`null\` to \`""\`. Teams can also test legacy behavior toggles in Chrome using runtime flags (\`--disable-blink-features=SharedWorkerConnectEventEmptyStringData\`) if unexpected test regressions occur.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/connection-hub) *(chrome-platform-showcase.com)*
  > This change aligns Chrome's implementation with the WHATWG HTML Standard, matching existing behavior in Firefox and WebKit (Safari) \*\*Kill-switch/Testing Flag:\*\* Developers can temporarily revert to legacy behavior during testing using the flag \`--di...
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > This change aligns Chrome's implementation with the WHATWG HTML Standard, matching existing behavior in Firefox and WebKit (Safari) \*\*Source:\*\* \*Chrome Platform Status / Chrome 160 Release Notes\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/synthetic-connect-fidelity) *(chrome-platform-showcase.com)*
  > \*\*Source:\*\* \*Chrome Developer Showcase Article on Testing & Worker Tooling\* Explores how unit tests fake \`SharedWorker\` handshakes using \`new MessageEvent("connect", init)\`
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact emails \[e...
- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > Initialize SharedWorker connect event data attribute to the empty string Dispatch the SharedWorker connect event with the data attribute set to the empty string, matching the spec \[1\]. The change is guarded by the SharedWorkerConnectEventEmptyStringD...
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData · Contact emails bl...@igalia.com Specification https://html.spec.whatwg.org/multipage/workers.html#run- Nov 9 ·  · Kevin Babbitt · Nov 6 · Intent to Prototype: Custom Highlight API Exte...
- [SharedWorkerGlobalScope.onconnect](https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/SharedWorkerGlobalScope/onconnect.html) *(contest-server.cs.uchicago.edu)*
  > onconnect = function(e) { var port ... Note: The data property of the event object used to be null in Firefox. &lt;strong&gt;As of version 65 it is now initialized to an empty string, as per spec (bug 1508824)&lt;/strong&gt;....
- [SharedWorkerGlobalScope.onconnect - Web APIs - W3cubDocs](https://docs.w3cub.com/dom/sharedworkerglobalscope/onconnect.html) *(docs.w3cub.com)*
  > Note: The data property of the event object used to be null in Firefox. As of version 65 it is now initialized to an empty string, as per spec (bug 1508824). ... © 2005–2021 MDN contributors. Licensed under the Creative Commons Attribution-ShareAlike...
- [SharedWorkerGlobalScope.onconnect - Web APIs](https://udn.realityripple.com/docs/Web/API/SharedWorkerGlobalScope/onconnect) *(udn.realityripple.com)*
  > onconnect = function(e) { var port ... Note: The data property of the event object used to be null in Firefox. &lt;strong&gt;As of version 65 it is now initialized to an empty string, as per spec (bug 1508824)&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact...

## 📚 Platform Documentation & Specifications

- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*
- [translated-content/files/fr/web/api/sharedworkerglobalscope/connect\_event/index.md at main · mdn/translated-content · GitHub](https://github.com/mdn/translated-content/blob/main/files/fr/web/api/sharedworkerglobalscope/connect_event/index.md?plain=1) *(github.com)*
- [Shared web workers · Issue #4536 · wasm-bindgen/wasm-bindgen · GitHub](https://github.com/wasm-bindgen/wasm-bindgen/issues/4536) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 10 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5142074717503488" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/workers.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" API` — *Core feature API query* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SharedWorker" "onconnect" event data "empty string" OR null` — *Search for blog posts and developer guides covering SharedWorker connect event handling and data attribute behavior.* (8 returned)
  - `"SharedWorker" connect event data "" WebIDL OR JavaScript` — *Find JavaScript code examples and API usage for handling the connect event data property on SharedWorker.* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" OR (Chromium "SharedWorker" connect event data empty string)` — *Discover browser release notes, Intent to Ship announcements, and feature tracking for the SharedWorker connect event data spec alignment.* (8 returned)
  - `SharedWorker "connect" event data null OR "" site:github.com OR site:bugs.chromium.org` — *Locate bug reports, specification discussions, and developer feedback regarding SharedWorker connect event data initialization changes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 4 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5142074717503488)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5142074717503488)
- [Specification](https://html.spec.whatwg.org/multipage/workers.html#run-a-worker)
- [Chromium Tracking Bug](https://crbug.com/583449815)
