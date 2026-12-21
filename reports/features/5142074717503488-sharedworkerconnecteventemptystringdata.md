# SharedWorkerConnectEventEmptyStringData

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec.

### Motivation

The HTML spec requires the data attribute of the SharedWorker connect event to be initialized to the empty string, but Chromium did not initialize it that way, so its behavior differed from the spec and from Firefox and Safari.

## Ecosystem Status

- **Momentum:** Moderate (+30 points since 2026-11-30; footprint 170 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The SharedWorkerConnectEventEmptyStringData change resolves a long-standing spec non-conformance where Chromium initialized the SharedWorker \`connect\` event's \`data\` property to \`null\` instead of an empty string. Shipping enabled by default in Chrome 160, this brings Chromium into full alignment with the WHATWG HTML standard and harmonizes behavior across all major browser engines. Developer perception is largely passive, as this addresses an edge-case inconsistency with minimal web compatibility risk.

### Recommendations
- Actionable Advice: Teams utilizing SharedWorkers should audit connection event handlers to ensure code does not strictly assert \`event.data === null\`, opting instead to rely purely on \`event.ports\[0\]\` for port negotiation. No polyfills or branching logic are needed, as all modern engines now treat initial connection data consistently.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > \*\*SharedWorkerConnectEventEmptyStringData\*\* is a web-platform conformance fix in the Chromium engine that aligns the initialization of the \`connect\` event in Shared Workers with the WHATWG HTML standard When a script connects to a Shared Worker, a \`c...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*SharedWorkerConnectEventEmptyStringData\*\* is a web-platform conformance fix in the Chromium engine that aligns the initialization of the \`connect\` event in Shared Workers with the WHATWG HTML standard However, Chromium had historically dispatched t...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > The internal runtime-enabled feature flag and kill switch for this update was named \`SharedWorkerConnectEventEmptyStringData\`
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488/activity) *(cr-status.appspot.com)*
  > It notes no activation risk or deprecation concerns, as it resolves a long-standing cross-browser delta to match existing Safari and Firefox implementations Because checking \`e.data === null\` on initial connection was rare, the ecosystem impact has b...
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact emails \[e...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null&lt;/strong&gt;, as per the HTML spec. # This feature was specified in this Spec.
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > SharedWorkerConnectEventEmptyStringData &lt;strong&gt;The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec&lt;/strong&gt;.
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > In a shared worker, the &lt;strong&gt;data property of the connect event is now an empty string, instead of null&lt;/strong&gt;.
- [SharedWorkerGlobalScope.onconnect - Web APIs](https://udn.realityripple.com/docs/Web/API/SharedWorkerGlobalScope/onconnect) *(udn.realityripple.com)*
  > Note: The data property of the event object used to be null in Firefox. As of version 65 &lt;strong&gt;it is now initialized to an empty string&lt;/strong&gt;, as per spec (bug 1508824).
- [SharedWorkerGlobalScope.onconnect](https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/SharedWorkerGlobalScope/onconnect.html) *(contest-server.cs.uchicago.edu)*
  > Note: The data property of the event object used to be null in Firefox. As of version 65 &lt;strong&gt;it is now initialized to an empty string&lt;/strong&gt;, as per spec (bug 1508824).
- [SharedWorkerGlobalScope.onconnect - Web APIs - W3cubDocs](https://docs.w3cub.com/dom/sharedworkerglobalscope/onconnect.html) *(docs.w3cub.com)*
  > Note: &lt;strong&gt;The data property of the event object used to be null&lt;/strong&gt; in Firefox. As of version 65 it is now initialized to an empty string, as per spec (bug 1508824).
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > Chrome Platform Status

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact...

## 📚 Platform Documentation & Specifications

- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*
- [Remove shared workers? · Issue #315 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/315) *(github.com)*
- [BUG-867 — событие \`connect\` у \`SharedWorkerGlobalScope\` не \`MessageEvent\` и не несёт \`data === ''\` · Issue #49 · LearnJava/lumen-browser](https://github.com/LearnJava/lumen-browser/issues/49) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 10 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/5142074717503488" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/workers.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" API` — *Core feature API query* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" OR ("SharedWorker" "connect" event data "empty string")` — *Find Chromium platform status announcements, bug tracking updates, and intent to ship notices for this spec alignment.* (8 returned)
  - `"onconnect" ("event.data" OR "e.data") "SharedWorker" ("" OR null)` — *Locate real-world JavaScript SharedWorker implementations inspecting or handling the initial connect event data payload.* (8 returned)
  - `"SharedWorker" connect event data "empty string" (site:issues.chromium.org OR site:github.com/whatwg/html)` — *Discover standard discussions, browser compatibility debates, and web developer feedback on the connect event data property.* (8 returned)
  - `"SharedWorkerGlobalScope" onconnect "event.data" tutorial OR guide` — *Identify developer tutorials and blog posts explaining how to properly initialize and consume the SharedWorker connect event.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5142074717503488)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5142074717503488)
- [Specification](https://html.spec.whatwg.org/multipage/workers.html#run-a-worker)
- [Chromium Tracking Bug](https://crbug.com/583449815)
