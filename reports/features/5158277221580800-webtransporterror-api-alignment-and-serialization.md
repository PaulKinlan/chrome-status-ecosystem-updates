# WebTransportError API alignment and serialization

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Updates Chromium WebTransportError to match the current WebTransport specification. Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long stream error code end to end; and makes WebTransportError structured-clonable while preserving its message, source, and nullable error code. Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently enabled for persisted values.

### Motivation

Chromium's shipped WebTransportError implementation predates the current WebTransport specification.  It accepts a legacy dictionary-only constructor, narrows outgoing application stream error codes to 8 bits despite the API exposing an unsigned long, and does not support the structured serialization required by the specification.  The change aligns Chromium with the standardized API and improves WebTransport interoperability. The legacy constructor remains available so existing Chromium applications continue to work.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 205 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium is updating its \`WebTransportError\` implementation in Chrome 159 to align with the current W3C WebTransport specification, adopting the standard \`(message, options)\` constructor, full 32-bit \`streamErrorCode\` propagation, and structured cloning support. This update eliminates legacy Chromium-specific behaviors while preserving the dictionary constructor for backward compatibility. Browser consensus is high, with Firefox already shipping aligned structured serialization and WebKit landing constructor and error-code updates.

### Recommendations
- Actionable Advice: Development teams should update codebases to use the standard \`new WebTransportError(message, options)\` constructor and pass error objects directly across worker boundaries using \`structuredClone()\`. Additionally, inspect application error-handling logic to ensure it expects full 32-bit integer error codes rather than assuming 8-bit truncation.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 50.4% · Edge 51.1% · Firefox 68.1% · Safari 41.8%; experimental: Chrome 87.9% · Edge 87.9% · Firefox 79.4% · Safari 73.8%
- **Chrome usage:** 0.00022% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chrome.com](https://developer.chrome.com/blog/structured-clone-messaging) *(developer.chrome.com)*
  > Modernized code examples reflect how error objects captured during \`WebTransport\` session failures or stream aborts can now be inspected or passed to background workers without manual serialization routines
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 Contact ema...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, &gt; the legacy constructor remains supported, and ordinary creation, throwing, &gt; and ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, the legacy constructor remains supported, and ordinary creation, throwing, and catching are un...
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, &gt; the legacy constructor remains supported, and ordinary creation, throwing, &gt; and ...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Adds the standard (message, options) ... preserving its message, source, and nullable error code. &lt;strong&gt;Serialization is enabled by default behind a writer-side runtime kill switch&lt;/strong&gt;, while decoding remains permanently enabled for persisted ...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Let error be a newly created WebTransportError whose source is &quot;stream&quot; and streamErrorCode is code.
- [WebTransport](https://pr-preview.s3.amazonaws.com/vasilvv/web-transport/pull/509.html) *(pr-preview.s3.amazonaws.com · 2023-05-09T00:00:00)*
  > WebTransportError objects are serializable objects.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17937.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Adoption expectation\* &gt;&gt; ... workers, postMessage(), structuredClone(), or persistent structured-clone &gt;&gt; storage &lt;strong&gt;can propagate WebTransportError values without custom conversion&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 C...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/source) *(developer.mozilla.org)*
- [github.com](https://github.com/miaskiewicz/turbo-surf/issues/76) *(github.com)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/webtransporterror/index.md?plain=1) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/streamErrorCode) *(developer.mozilla.org)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2021/WD-webtransport-20211014) *(w3.org)*
- [WebTransportError: WebTransportError() constructor](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/WebTransportError) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5158277221580800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransportError API alignment and serialization" API` — *Core feature API query* (6 returned)
  - `"WebTransportError API alignment and serialization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"unsigned-long" OR "structured-clonable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransportError API alignment and serialization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransportError API alignment and serialization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportError" "structuredClone" OR "postMessage"` — *Finds code examples and documentation demonstrating WebTransportError construction and structured clone serialization across Web Workers.* (8 returned)
  - `"WebTransportError" error handling tutorial OR guide` — *Discovers developer tutorials and practical guides covering WebTransport error handling and stream error codes.* (7 returned)
  - `"WebTransportError" site:chromestatus.com OR "Intent to Ship"` — *Tracks Chrome status, release notes, and intent-to-ship announcements regarding WebTransportError alignment.* (1 returned)
  - `site:github.com/w3c/webtransport "WebTransportError"` — *Searches W3C WebTransport spec issues and PR discussions around WebTransportError standardization and stream error code behavior.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 50.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5158277221580800)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5158277221580800)
- [Specification](https://www.w3.org/TR/webtransport/#web-transport-error-interface)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/577073049)
