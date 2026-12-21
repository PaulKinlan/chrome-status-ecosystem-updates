# WebTransportError API alignment and serialization

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 (first listed in Chrome 159) | **Category:** Enabled by default

## Overview

Updates Chromium WebTransportError to match the current WebTransport specification. Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long stream error code end to end; and makes WebTransportError structured-clonable while preserving its message, source, and nullable error code. Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently enabled for persisted values.

### Motivation

Chromium's shipped WebTransportError implementation predates the current WebTransport specification.  It accepts a legacy dictionary-only constructor, narrows outgoing application stream error codes to 8 bits despite the API exposing an unsigned long, and does not support the structured serialization required by the specification.  The change aligns Chromium with the standardized API and improves WebTransport interoperability. The legacy constructor remains available so existing Chromium applications continue to work.

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-16; footprint 155 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium's update to WebTransportError in Chrome 160 harmonizes its implementation with the W3C WebTransport specification by adding the standard constructor syntax, enabling structured cloning, and supporting full 32-bit stream error codes. The alignment resolves longstanding edge cases where Chromium truncated error codes to 8 bits and threw DataCloneError during cross-thread serialization. Engine consensus is remarkably uniform, with the changes directly advancing cross-browser compatibility tracked under the Interop 2026 program.

### Recommendations
- Actionable Advice: Teams can safely adopt structured cloning via postMessage() or structuredClone() for WebTransportError instances without custom serialization boilerplate, and expand custom stream error codes up to the full 32-bit unsigned range. However, if supporting legacy browser releases, applications should maintain defensive error wrappers or fallback property checks where structured cloning might still throw DataCloneError.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > The \*\*WebTransportError API alignment and serialization\*\* feature updates Chromium's implementation of the \`WebTransportError\` interface to align with the W3C WebTransport specification Chromium's initial \`WebTransportError\` implementation predated t...
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 Contact ema...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > &lt;strong&gt;This aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Structured cloning changes from throwing &gt; DataCloneError to succeeding.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > ordinary creation, throwing, and catching are unchanged. This &lt;strong&gt;aligns&lt;/strong&gt; the existing &lt;strong&gt;WebTransportError API&lt;/strong&gt; with the current specification.
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > Low risk. &lt;strong&gt;This aligns the existing WebTransportError API with the current&lt;/strong&gt; · specification. Existing error values from 0–255 retain identical behavior,
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Serialization is enabled by default behind a writer-side runtime kill switch&lt;/strong&gt;, while decoding remains permanently enabled for persisted values.
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > &lt;strong&gt;It&#x27;s structured-clonable, so you can pass it to other contexts, such as by using postMessage()&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17937.html) *(mail-archive.com)*
  > &lt;strong&gt;storage can propagate WebTransportError values without custom conversion&lt;/strong&gt;. No migration is required for existing users

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 C...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...

## 📚 Platform Documentation & Specifications

- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [Weekly hardening: close the coverage gap — build all 7 uncovered features (v157 GPC, 5× v159, v141 ::interest-button) by PaulKinlan · Pull Request #27 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/27) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [Restore the WebTransport stream error code during deserialization by JinDX · Pull Request #820 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/820) *(github.com)*
- [WebTransportError: WebTransportError() constructor](https://developer.mozilla.org/en-US/docs/Web/API/WebTransportError/WebTransportError) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 12 planned queries — **12 verified relevant**
  - `"chromestatus.com/feature/5158277221580800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransportError API alignment and serialization" API` — *Core feature API query* (8 returned)
  - `"WebTransportError API alignment and serialization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"unsigned-long" OR "structured-clonable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransportError API alignment and serialization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransportError API alignment and serialization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"new WebTransportError" (structuredClone OR postMessage)` — *Finds real-world code snippets demonstrating modern WebTransportError construction and structured cloning across web workers or frames.* (8 returned)
  - `"WebTransportError" error handling tutorial OR guide WebTransport` — *Discovers practical tutorials and guides on how developers handle session and stream termination errors using WebTransportError.* (8 returned)
  - `"WebTransportError" ("Intent to Ship" OR "Intent to Prototype" OR "Chromium") serialization` — *Tracks platform announcements, standard alignment timelines, and Chromium engine updates for WebTransportError serialization.* (8 returned)
  - `site:github.com/w3c/webtransport "WebTransportError" (constructor OR serialize OR "streamErrorCode")` — *Surfaces W3C working group discussions, spec issues, and developer debates about aligning WebTransportError with the specification.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **1 verified relevant**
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
- **Sources cited by the AI synthesis:** 1 result(s) found — **0 verified relevant**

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
