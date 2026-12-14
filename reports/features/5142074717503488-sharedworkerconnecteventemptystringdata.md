# SharedWorkerConnectEventEmptyStringData

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec.

### Motivation

The HTML spec requires the data attribute of the SharedWorker connect event to be initialized to the empty string, but Chromium did not initialize it that way, so its behavior differed from the spec and from Firefox and Safari.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 140 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Neutral
- **Executive Take:** The SharedWorkerConnectEventEmptyStringData update brings Chromium into strict compliance with the WHATWG HTML specification by initializing the data attribute of the SharedWorker connect event to an empty string instead of null. Both Firefox and Safari have long implemented this behavior, making this change a welcome cross-browser interoperability fix that eliminates engine divergence. The consensus across engine vendors is unanimous, resolving a known discrepancy tracked in Chromium issue trackers without introducing architectural churn.

### Recommendations
- Actionable Advice: Audit existing SharedWorker connect event listeners to verify that logic does not perform strict null checks like event.data === null, using falsy checks or ignoring event.data during initial connection instead. Development teams can safely rely on standardized behavior across modern browsers without polyfills.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*\`SharedWorkerConnectEventEmptyStringData\`\*\* is a Chromium platform compliance update (tracked via Chromium Issue 583449815 \*\*Chrome Release Notes / Chromium Flags:\*\* The feature flag \`SharedWorkerConnectEventEmptyStringData\` is designated as an ali...
- [googleusercontent.com](https://doc-1hn0-4da0-issuetracker.googleusercontent.com/issues/583449815/dependencies) *(doc-1hn0-4da0-issuetracker.googleusercontent.com)*
  > \*\*\`SharedWorkerConnectEventEmptyStringData\`\*\* is a Chromium platform compliance update (tracked via Chromium Issue 583449815
- [appspot.com](https://cr-status.appspot.com/feature/5142074717503488) *(cr-status.appspot.com)*
  > \*\*\`SharedWorkerConnectEventEmptyStringData\`\*\* is a Chromium platform compliance update (tracked via Chromium Issue 583449815 and ChromeStatus Under the \[WHATWG HTML Standard (\`#run-a-worker\`)\](https://html.spec.whatwg.org/multipage/workers.html#run-a...
- [github.io](https://niek.github.io/chrome-features) *(niek.github.io)*
  > Under the \[WHATWG HTML Standard (\`#run-a-worker\`)\](https://html.spec.whatwg.org/multipage/workers.html#run-a-worker), user agents are required to initialize the \`data\` attribute of this initial \`connect\` event to an \*\*empty string (\`""\`)\*\* \*\*Chrome R...
- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact emails \[e...
- [data attribute of the SharedWorker connect event should be empty string. \[583449815\] - Chromium](https://issues.chromium.org/issues/583449815) *(issues.chromium.org)*
  > The change is guarded by the &lt;strong&gt;SharedWorkerConnectEventEmptyStringData runtime enabled&lt;/strong&gt; feature as a kill switch.
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null&lt;/strong&gt;, as per the HTML spec. # This feature was specified in this Spec.
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > SharedWorkerConnectEventEmptyStringData &lt;strong&gt;The data attribute of the SharedWorker connect event is now initialized to the empty string, instead of null, as per the HTML spec&lt;/strong&gt;.
- [SharedWorkerGlobalScope.onconnect - Web APIs](https://udn.realityripple.com/docs/Web/API/SharedWorkerGlobalScope/onconnect) *(udn.realityripple.com)*
  > Note: &lt;strong&gt;The data property of the event object used to be null in Firefox&lt;/strong&gt;. As of version 65 it is now initialized to an empty string, as per spec (bug 1508824).
- [SharedWorkerGlobalScope.onconnect](https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/SharedWorkerGlobalScope/onconnect.html) *(contest-server.cs.uchicago.edu)*
  > Note: &lt;strong&gt;The data property of the event object used to be null in Firefox&lt;/strong&gt;. As of version 65 it is now initialized to an empty string, as per spec (bug 1508824).
- [SharedWorkerGlobalScope.onconnect - Web APIs - W3cubDocs](https://docs.w3cub.com/dom/sharedworkerglobalscope/onconnect.html) *(docs.w3cub.com)*
  > Note: &lt;strong&gt;The data property of the event object used to be null in Firefox&lt;/strong&gt;. As of version 65 it is now initialized to an empty string, as per spec (bug 1508824).

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData](http://www.mail-archive.com/blink-dev@chromium.org/msg17967.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5142074717503488`)*
  > \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: SharedWorkerConnectEventEmptyStringData Chromestatus Mon, 09 Nov 2026 08:14:40 -0800 Contact...

## 📚 Platform Documentation & Specifications

- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [1508824 - SharedWorker.onconnect event should be a MessageEvent with an empty string as data](https://bugzilla.mozilla.org/show_bug.cgi?id=1508824) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 10 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5142074717503488" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"html.spec.whatwg.org/multipage/workers.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" API` — *Core feature API query* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"onconnect" "SharedWorker" (event.data === "" OR event.data === null)` — *Locates real-world JavaScript code snippets and scripts handling the connect event data property in SharedWorkers.* (8 returned)
  - `"SharedWorker" "connect" event data "empty string" OR null Chromium Firefox Safari` — *Finds technical articles, compatibility guides, and developer documentation discussing cross-browser differences in SharedWorker connect event behavior.* (8 returned)
  - `"SharedWorkerConnectEventEmptyStringData" OR ("connect event" "SharedWorker" "empty string" Chrome)` — *Discovers browser engine status updates, Chrome release notes, and feature tracking pages announcing the spec alignment.* (8 returned)
  - `site:github.com/whatwg/html OR site:github.com/web-platform-tests/wpt "SharedWorker" "connect" "empty string"` — *Surfaces standards discussions, pull requests, and web platform test cases debating or validating the SharedWorker connect event data initialization.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **4 verified relevant**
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
