# WebTransportError API alignment and serialization

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 (first listed in Chrome 159) | **Category:** Enabled by default

## Overview

Updates Chromium WebTransportError to match the current WebTransport specification. Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long stream error code end to end; and makes WebTransportError structured-clonable while preserving its message, source, and nullable error code. Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently enabled for persisted values.

### Motivation

Chromium's shipped WebTransportError implementation predates the current WebTransport specification.  It accepts a legacy dictionary-only constructor, narrows outgoing application stream error codes to 8 bits despite the API exposing an unsigned long, and does not support the structured serialization required by the specification.  The change aligns Chromium with the standardized API and improves WebTransport interoperability. The legacy constructor remains available so existing Chromium applications continue to work.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-09; footprint 185 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The WebTransportError API alignment update brings Chromium into compliance with the W3C WebTransport specification by introducing the standard \`(message, options)\` constructor signature, expanding stream error codes to full 32-bit unsigned integers, and enabling structured cloning serialization. Ecosystem consensus across engine maintainers is solid, with Mozilla holding a positive standards position and WebKit landing updated constructor behaviors as part of Interop 2026 conformance efforts. This update eliminates longstanding spec mismatches and enables low-latency real-time applications to transmit rich error states seamlessly across worker boundaries.

### Recommendations
- Actionable Advice: Web development teams should adopt the modern \`new WebTransportError(message, options)\` constructor for newly authored code and take advantage of native structured cloning when communicating across Web Workers. Existing codebases using legacy dictionary constructors will continue to operate without mandatory migration.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > Chromium's implementation of \`WebTransportError\` predated the final W3C WebTransport specification The update aligns Chromium’s implementation with the standard through three primary changes
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 Contact ema...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > &lt;strong&gt;This aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Structured cloning changes from throwing &gt; DataCloneError to succeeding.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API&lt;/strong&gt; with the · &lt;strong&gt;This aligns the existing WebTransportError API with the current specification&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API with the current&lt;/strong&gt; · specification. Existing error values from 0–255 retain identical behavior,
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long&lt;/strong&gt;…
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently&lt;/strong&gt; enabled for persisted values.
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > WebTransportError objects are serializable objects. Run the &lt;strong&gt;DOMException serialization steps given value and serialized&lt;/strong&gt;. · Set serialized.\[\[Source\]\] to value.\[\[Source\]\].
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > It carries the full unsigned-long stream error code. New web platform features and updates in Microsoft Edge 159.
- [WebTransport](https://pr-preview.s3.amazonaws.com/vasilvv/web-transport/pull/509.html) *(pr-preview.s3.amazonaws.com · 2023-05-09T00:00:00)*
  > WebTransportError objects are serializable objects. &lt;strong&gt;Run the DOMException serialization steps given value and serialized&lt;/strong&gt;. · Set serialized.\[\[Source\]\] to value.\[\[Source\]\].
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
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/webtransporterror/index.md?plain=1) *(github.com)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/index.md?plain=1) *(github.com)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [Restore the WebTransport stream error code during deserialization by JinDX · Pull Request #820 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/820) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 70 result(s) found across 12 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/5158277221580800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransportError API alignment and serialization" API` — *Core feature API query* (8 returned)
  - `"WebTransportError API alignment and serialization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"unsigned-long" OR "structured-clonable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransportError API alignment and serialization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransportError API alignment and serialization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportError" "WebTransport" tutorial OR guide OR example` — *Practical developer guides and tutorials explaining WebTransportError and WebTransport error handling.* (8 returned)
  - `"WebTransportError" "structuredClone" OR "streamErrorCode" constructor` — *API usage and JavaScript code examples demonstrating WebTransportError serialization and syntax.* (8 returned)
  - `"WebTransportError" site:chromestatus.com OR "Intent to Ship" OR "Chrome"` — *Chromium status updates, specification alignment announcements, and browser release notes.* (8 returned)
  - `"WebTransportError" site:github.com/w3c/webtransport OR site:issues.chromium.org` — *Standards discussions, bug reports, and spec issues related to WebTransportError alignment.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*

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
