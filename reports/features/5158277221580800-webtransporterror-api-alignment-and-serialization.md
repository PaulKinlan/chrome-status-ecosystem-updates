# WebTransportError API alignment and serialization

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 (first listed in Chrome 159) | **Category:** Enabled by default

## Overview

Updates Chromium WebTransportError to match the current WebTransport specification. Adds the standard (message, options) constructor while preserving the shipped dictionary constructor for compatibility; carries the full unsigned-long stream error code end to end; and makes WebTransportError structured-clonable while preserving its message, source, and nullable error code. Serialization is enabled by default behind a writer-side runtime kill switch, while decoding remains permanently enabled for persisted values.

### Motivation

Chromium's shipped WebTransportError implementation predates the current WebTransport specification.  It accepts a legacy dictionary-only constructor, narrows outgoing application stream error codes to 8 bits despite the API exposing an unsigned long, and does not support the structured serialization required by the specification.  The change aligns Chromium with the standardized API and improves WebTransport interoperability. The legacy constructor remains available so existing Chromium applications continue to work.

## Ecosystem Status

- **Momentum:** Moderate (+100 points since 2026-11-09; footprint 245 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium's update to the WebTransportError API aligns its implementation with the W3C WebTransport specification by expanding streamErrorCode to a 32-bit unsigned long, supporting the standard (message, options) constructor, and enabling structured serialization. This patch eliminates historical friction where passing error instances across web workers via postMessage() triggered a DataCloneError or truncated error codes to an 8-bit octet. Supported by Mozilla and WebKit as part of broader Interop 2026 targets, the feature achieves strong cross-engine consensus.

### Recommendations
- Actionable Advice: Development teams using WebTransport should adopt the standard \`new WebTransportError(message, options)\` constructor and rely on direct \`postMessage()\` transfer of error instances across worker boundaries. While Chromium retains backward compatibility for the legacy dictionary overload, adopting the standardized signature ensures clean cross-browser interoperability across Firefox, Safari, and Chromium.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%
- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/webtransporterror-api-alignment-and-serialization/worker-error-relay) *(chrome-platform-showcase.com)*
  > Previously, Chromium used a legacy dictionary-based constructor, clamped stream error codes to 8 bits (0–255), and threw a \`DataCloneError\` when trying to pass error instances via structured clone algorithms (such as \`postMessage()\` or IndexedDB stor...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/webtransporterror-api-alignment-and-serialization/persisted-error-log) *(chrome-platform-showcase.com)*
  > Previously, Chromium used a legacy dictionary-based constructor, clamped stream error codes to 8 bits (0–255), and threw a \`DataCloneError\` when trying to pass error instances via structured clone algorithms (such as \`postMessage()\` or IndexedDB stor...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v159/webtransporterror-api-alignment-and-serialization/stream-error-code-range) *(chrome-platform-showcase.com)*
  > Previously, Chromium clamped \`streamErrorCode\` values to an 8-bit octet (0–255) \*\*Stream Error Code Range Inspector:\*\* An interactive tool contrasting the legacy 8-bit clamped numbers against full 32-bit \`unsigned long\` error codes, mapping JavaScrip...
- [chromestatus.com](https://chromestatus.com/feature/5158277221580800?gate=6109543305183232) *(chromestatus.com)*
  > This update is positioned as a critical compatibility and interoperability patch targeted for Chrome 159 as part of the broader \*\*Interop 2026 WebTransport\*\* effort across Chromium, WebKit, and Gecko
- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 Contact ema...
- [\[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17934.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, &gt; the legacy constructor remains supported, and ordinary creation, throwing, &gt; and ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17951.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, the legacy constructor remains supported, and ordinary creation, throwing, and catching are un...
- [Re: \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17929.html) *(mail-archive.com)*
  > This &lt;strong&gt;aligns the existing WebTransportError API with the current &gt; specification&lt;/strong&gt;. Existing error values from 0–255 retain identical behavior, &gt; the legacy constructor remains supported, and ordinary creation, throwing, &gt; and ...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Adds the standard (message, options) ... preserving its message, source, and nullable error code. &lt;strong&gt;Serialization is enabled by default behind a writer-side runtime kill switch&lt;/strong&gt;, while decoding remains permanently enabled for persisted ...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;Serialization is enabled by default behind a writer-side runtime kill switch&lt;/strong&gt;, while decoding remains permanently enabled for persisted values. # This feature was specified in this Spec. ... Docs: https://developer.mozilla.org/en-US/d...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Let error be a newly created WebTransportError whose source is &quot;stream&quot; and streamErrorCode is code.
- [WebTransport](https://pr-preview.s3.amazonaws.com/vasilvv/web-transport/pull/509.html) *(pr-preview.s3.amazonaws.com · 2023-05-09T00:00:00)*
  > WebTransportError objects are serializable objects.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17937.html) *(mail-archive.com)*
  > Applications using &gt;&gt; workers, postMessage(), structuredClone(), or persistent structured-clone &gt;&gt; storage can propagate WebTransportError values without custom conversion. &gt;&gt; No migration is required for existing users &gt;&gt; &gt...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > It carries the full unsigned-long stream error code. It&#x27;s structured-clonable, so you can pass it to other contexts, such as by using postMessage(). &lt;strong&gt;The cloned error preserves its message, source, and nullable streamErrorCode&lt;/strong&gt;...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization](http://www.mail-archive.com/blink-dev@chromium.org/msg17922.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransportError API alignment and serialization Chromestatus Tue, 03 Nov 2026 14:21:14 -0800 C...
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com · 2026-11-02T08:06:38)* *(Cites: `https://chromestatus.com/feature/5158277221580800`)*
  > WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload t...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/webtransporterror/index.md?plain=1) *(github.com)*
- [github.com](https://github.com/mdn/content/blob/main/files/en-us/web/api/webtransporterror/index.md?plain=1) *(github.com)*
- [WebTransportError API alignment and serialization · Issue #49 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/49) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20231220) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Restore the WebTransport stream error code during deserialization by JinDX · Pull Request #820 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/pull/820) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 71 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/5158277221580800" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransportError API alignment and serialization" API` — *Core feature API query* (8 returned)
  - `"WebTransportError API alignment and serialization" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"unsigned-long" OR "structured-clonable" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransportError API alignment and serialization" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransportError API alignment and serialization" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransportError" OR "WebTransport error handling" tutorial guide OR example` — *Find developer guides and blog posts explaining WebTransport error handling and WebTransportError constructor usage.* (8 returned)
  - `"WebTransportError" "structuredClone" OR "postMessage" OR "streamErrorCode"` — *Search for JavaScript code snippets and WebIDL definitions showing WebTransportError serialization and error code usage.* (8 returned)
  - `"WebTransportError" site:chromestatus.com OR site:bugs.chromium.org OR site:issues.chromium.org` — *Track Chrome/Chromium implementation status and bug updates regarding WebTransportError spec alignment.* (8 returned)
  - `"WebTransportError" site:github.com/w3c/webtransport OR site:github.com/whatwg` — *Locate W3C specification discussions, issues, and PRs concerning WebTransportError constructor and serialization.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 56.4% passing (stable)*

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
