# WebTransportError API alignment and serialization

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 (first listed in Chrome 159) | **Category:** Enabled by default

## Overview

Updates Chromium WebTransportError to match the current WebTransport specification. Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long stream error code end to end; and makes WebTransportError structured-clonable while preserving its message, source, and nullable error code. Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently enabled for persisted values.

### Motivation

Chromium's shipped WebTransportError implementation predates the current WebTransport specification.  It accepts a legacy dictionary-only constructor, narrows outgoing application stream error codes to 8 bits despite the API exposing an unsigned long, and does not support the structured serialization required by the specification.  The change aligns Chromium with the standardized API and improves WebTransport interoperability. The legacy constructor remains available so existing Chromium applications continue to work.

## Ecosystem Status

- **Momentum:** Quiet (-40 points since 2026-11-16; footprint 165 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium's alignment of WebTransportError resolves lingering technical debt by implementing the standard two-argument constructor, enabling full 32-bit stream error codes, and adding structured clone support. This update brings Chromium in line with the W3C WebTransport specification while preserving backward compatibility for existing applications through legacy constructor fallback. Cross-engine consensus is strong, driven by collective alignment through the Interop initiative.

### Recommendations
- Actionable Advice: Teams should adopt the standard new WebTransportError(message, options) constructor syntax and leverage direct postMessage transfers across workers without manual error serialization wrappers. If supporting legacy browser baselines that still throw DataCloneError, wrap cross-thread error dispatch in a light try/catch fallback that extracts message and streamErrorCode into a plain object.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > The \*\*"WebTransportError API alignment and serialization"\*\* update aligns Chromium’s implementation of \`WebTransportError\` with the modern W3C WebTransport specification \*\*Full-Width (32-bit) Stream Error Codes:\*\* Previously, Chromium truncated strea...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > Specifically highlights that \`WebTransportError\` now matches the modern WebTransport spec, emphasizing that developers can safely move errors between execution contexts using \`postMessage()\` without losing typed stream error codes
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 Contact ema...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > &lt;strong&gt;This aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Structured cloning changes from throwing &gt; DataCloneError to succeeding.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > ordinary creation, throwing, and catching are unchanged. This &lt;strong&gt;aligns&lt;/strong&gt; the existing &lt;strong&gt;WebTransportError API&lt;/strong&gt; with the current specification.
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API with the current&lt;/strong&gt; · specification. Existing error values from 0–255 retain identical behavior,
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Updates &lt;strong&gt;Chromium WebTransportError&lt;/strong&gt; to match the current WebTransport specification.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17937.html) *(mail-archive.com)*
  > Existing WebTransport applications benefit automatically from the · &lt;strong&gt;corrected constructor and full-width stream error codes&lt;/strong&gt;. Applications using

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 C...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...

## 📚 Platform Documentation & Specifications

- [The structured clone algorithm - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/web_workers_api/structured_clone_algorithm/index.md?plain=1) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/streamErrorCode) *(developer.mozilla.org)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [Weekly hardening: close the coverage gap — build all 7 uncovered features (v157 GPC, 5× v159, v141 ::interest-button) by PaulKinlan · Pull Request #27 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/27) *(github.com)*
- [Restore the WebTransport stream error code during deserialization by JinDX · Pull Request #820 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/820) *(github.com)*
- [WebTransportError: WebTransportError() constructor](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/WebTransportError) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 12 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5158277221580800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransportError API alignment and serialization" API` — *Core feature API query* (8 returned)
  - `"WebTransportError API alignment and serialization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"unsigned-long" OR "structured-clonable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransportError API alignment and serialization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransportError API alignment and serialization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportError" ("structuredClone" OR "postMessage") constructor` — *Finds code snippets and syntax examples using the standard WebTransportError constructor and structured serialization.* (8 returned)
  - `"WebTransportError" ("stream error code" OR "WebTransport") tutorial OR guide OR "error handling"` — *Discovers developer tutorials and articles explaining WebTransport error handling and stream error codes.* (8 returned)
  - `site:groups.google.com/a/chromium.org/g/blink-dev "WebTransportError"` — *Tracks Chrome Intent to Ship and Blink developer discussions regarding WebTransportError alignment.* (0 returned)
  - `site:github.com/w3c/webtransport "WebTransportError" ("serialization" OR "clone" OR "constructor")` — *Surfaces specification discussions, PRs, and standards debate regarding WebTransportError serialization and API compatibility.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5158277221580800)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5158277221580800)
- [Specification](https://www.w3.org/TR/webtransport/#web-transport-error-interface)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/577073049)
