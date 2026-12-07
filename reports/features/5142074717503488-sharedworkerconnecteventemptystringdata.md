# SharedWorkerConnectEventEmptyStringData

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec.

### Motivation

The HTML spec requires the data attribute of the SharedWorker connect event to be initialized to the empty string, but Chromium did not initialize it that way, so its behavior differed from the spec and from Firefox and Safari.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 190 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** With Chrome 160, Chromium aligns with the WHATWG HTML Standard by initializing the data attribute of the SharedWorker connect event to an empty string ("") instead of null. This resolves a long-standing browser discrepancy, bringing Chromium into complete interop parity with existing behaviors in Firefox and Safari. The update eliminates unexpected runtime branching across engines when managing shared worker connections.

### Recommendations
- Actionable Advice: Development teams should audit SharedWorker onconnect event handlers and replace strict e.data === null assertions with generic falsy checks (!e.data) or explicit e.data === "" checks. Furthermore, update synthetic test fakes using new MessageEvent("connect") to explicitly specify { data: "" } to ensure test utility parity with native browser events.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata) *(chrome-platform-showcase.com)*
  > When a page connects to a \`SharedWorker\`, the browser dispatches a \`connect\` event (\`MessageEvent\`) inside the worker thread \*\*The Problem:\*\* According to the WHATWG HTML Standard, the \`data\` attribute of the \`connect\` event must be initialized to an...
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > \*\*The Problem:\*\* According to the WHATWG HTML Standard, the \`data\` attribute of the \`connect\` event must be initialized to an empty string (\`""\`) \*\*The Change:\*\* Shipped in \*\*Chrome 160\*\*, Chromium aligned with the spec by initializing \`e.data\` on th...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*The Change:\*\* Shipped in \*\*Chrome 160\*\*, Chromium aligned with the spec by initializing \`e.data\` on the \`connect\` event to \`""\` \*\*Source:\*\* \*developer.chrome.com / chromestatus.com\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/conformance) *(chrome-platform-showcase.com)*
  > \*\*Source:\*\* \*Chrome Platform Showcase / Chrome Developer Tools & Probes\*
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact emails \[e...
- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > The change is guarded by the &lt;strong&gt;SharedWorkerConnectEventEmptyStringData runtime enabled&lt;/strong&gt; feature as a kill switch.
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > SharedWorkerConnectEventEmptyStringData &lt;strong&gt;The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec&lt;/strong&gt;.
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > Starter v160 Chrome for Testing 153 (legacy null branch verified); not verified in Chrome 160 Connect event inspector v160/&lt;strong&gt;sharedworkerconnecteventemptystringdata&lt;/strong&gt;/connect-event-inspector…
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Web-Facing Change &lt;strong&gt;PSA: SharedWorkerConnectEventEmptyStringData&lt;/strong&gt; · Intent to Experiment: User Agent Image Replacement API
- [SharedWorkerGlobalScope.onconnect](https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/SharedWorkerGlobalScope/onconnect.html) *(contest-server.cs.uchicago.edu)*
  > Note: &lt;strong&gt;The data property of the event object used to be null in Firefox&lt;/strong&gt;. As of version 65 it is now initialized to an empty string, as per spec (bug 1508824).
- [SharedWorkerGlobalScope.onconnect - Web APIs](https://udn.realityripple.com/docs/Web/API/SharedWorkerGlobalScope/onconnect) *(udn.realityripple.com)*
  > &lt;strong&gt;As of version 65 it is now initialized to an empty string&lt;/strong&gt;, as per spec (bug 1508824). The compatibility table in this page is generated from structured data.
- [SharedWorkerGlobalScope.onconnect - Web APIs - W3cubDocs](https://docs.w3cub.com/dom/sharedworkerglobalscope/onconnect.html) *(docs.w3cub.com)*
  > Note: The data property of the event object used to be null in Firefox. &lt;strong&gt;As of version 65 it is now initialized to an empty string&lt;/strong&gt;, as per spec (bug 1508824).
- [Synthetic connect fidelity — SharedWorkerConnectEventEmptyStringData — Chrome 160](https://chrome-platform-showcase.com/v160/sharedworkerconnecteventemptystringdata/synthetic-connect-fidelity) *(chrome-platform-showcase.com)*
  > Synthetic connect fidelity — SharedWorkerConnectEventEmptyStringData — Chrome 160 v160 · dom · workers · tooling + advanced Synthetic connect fidelity Unit tests for shared-worker code usually fake the handshake with new MessageEvent("connect", init)...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/web-platform-tests/wpt/issues/29928) *(github.com)*
- [SharedWorkerGlobalScope: connect event - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorkerGlobalScope/connect_event) *(developer.mozilla.org)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*
- [Shared web workers · Issue #4536 · wasm-bindgen/wasm-bindgen · GitHub](https://github.com/wasm-bindgen/wasm-bindgen/issues/4536) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 10 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5142074717503488" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/workers.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" API` — *Core feature API query* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SharedWorker" "onconnect" "event.data" OR "data"` — *Search for tutorials and developer guides covering SharedWorker connect event handling and message data initialization.* (8 returned)
  - `"SharedWorkerGlobalScope" "onconnect" "MessageEvent" "data"` — *Search for code examples and spec references showing SharedWorker connect event data syntax and attribute types.* (8 returned)
  - `"SharedWorker" "connect event" "empty string" OR "null" "data"` — *Find browser release notes, intent to ship discussions, and spec compliance changes regarding SharedWorker connect event data initialization.* (8 returned)
  - `"SharedWorker" "onconnect" "data" "empty string" site:github.com OR site:stackoverflow.com` — *Discover developer discussions, issues, and bug reports about SharedWorker connect event data returning empty string instead of null.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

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
