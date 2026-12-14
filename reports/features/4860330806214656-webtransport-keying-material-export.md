# WebTransport keying material export

> **Report Week:** 2026-W51 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds WebTransport.exportKeyingMaterial(), which allows an application to derive cryptographic keying material bound to an established WebTransport session.  The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;. Chromium supports label and context values up to 255 bytes and output lengths from 1 through 4096 bytes.  For WebTransport over HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlying HTTP/3 connection.

### Motivation

Applications sometimes need cryptographic keying material bound to an authenticated transport session, for example to bind an application protocol, authentication exchange, or application-level encryption context to a WebTransport session without performing an additional key exchange.  TLS exporters derive application-specific secret material without exposing the TLS traffic keys.  WebTransport.exportKeyingMaterial()  exposes this mechanism through application-provided binary label and context values and an explicit output length.  Multiple WebTransport sessions can share one HTTP/3 connection. Chromium therefore includes the WebTransport CONNECT stream ID in the exporter context, ensuring that different sessions derive different keying material even when callers use identical application labels and contexts.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-16; footprint 240 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The WebTransport.exportKeyingMaterial() API enables web applications to derive session-bound cryptographic keys directly from established TLS sessions without executing redundant in-band key exchanges. Shipped enabled by default in Chrome 159 following Firefox 155, the feature achieves robust specification alignment between the W3C WebTransport specification and IETF transport drafts. Cross-browser baseline status remains partial, however, as Safari and WebKit have yet to implement this specific exporter method.

### Recommendations
- Actionable Advice: Teams building real-time WebTransport applications should guard invocations behind feature detection ('exportKeyingMaterial' in WebTransport.prototype) and maintain legacy authentication or key-exchange fallbacks for WebKit and older browsers. Backend server implementers must ensure their HTTP/3 QUIC stacks accurately bind the session's CONNECT stream ID into the exporter context to mirror client-side derivation correctly.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/Hz7E0xrOoBM/m/SbS4q7T9BAAJ) *(groups.google.com)*
  > The \`WebTransport.exportKeyingMaterial(label, context, outputLength)\` method allows web applications to derive session-bound cryptographic keying material directly from an established WebTransport connection without exposing the underlying TLS traffi...
- [ietf.org](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http2) *(datatracker.ietf.org)*
  > \*\*HTTP Multiplexing Separation:\*\* Because multiple WebTransport sessions can be multiplexed over a single HTTP/3 (or HTTP/2) connection, browser engines include the WebTransport session's \`CONNECT\` stream ID inside the TLS exporter context Coordinate...
- [chromestatus.com](https://chromestatus.com/feature/4860330806214656/activity) *(chromestatus.com)*
  > Details exception handling: throws a \`RangeError\` if \`label\` or \`context\` exceed 255 bytes or if \`outputLength\` is out of bounds; rejects with \`InvalidStateError\` if the session closes or fails Notes that DevTools intentionally does not log or expose...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > \*\*Chromium (Chrome / Edge):\*\* Implementation work (led via Chromium Bug 556304550) integrated the functionality across Blink and QUICHE/network-service boundaries, tied into Interop tracking
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 -0700 LGTM2 On 10/27/26 7:00 p...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Security This &lt;strong&gt;API exposes&lt;/strong&gt; secret-derived &lt;strong&gt;material&lt;/strong&gt; to script and therefore requires careful domain separation and lifecycle handling.
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > &lt;strong&gt;The exportKeyingMaterial() method takes binary label and context values that you provide, and the length of the output that you want&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17464.html) *(mail-archive.com)*
  > For WebTransport over HTTP/3, Chromium &gt; &lt;strong&gt;includes the WebTransport CONNECT stream ID in the TLS exporter context&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com · 2026-12-08T14:17:39)*
  > &lt;strong&gt;The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&lt;/strong&gt;&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17873.html) *(mail-archive.com)*
  > &lt;strong&gt;WebTransport&lt;/strong&gt; has an umbrella TAG ... feature-&lt;strong&gt;level&lt;/strong&gt; review is not currently planned. &gt;&gt; &gt;&gt; \*TAG review status\* &gt;&gt; Not applicable &gt;&gt; &gt;&gt; \*Goals for experimentation\* &gt;&gt; None &gt;&gt; &...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17466.html) *(mail-archive.com)*
  > Adoption is &lt;strong&gt;expected to occur through WebTransport documentation&lt;/strong&gt;, · interoperable WPT coverage, and use by protocol implementations that require
- [\[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17860.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected to occur through WebTransport documentation&lt;/strong&gt;, · interoperable WPT coverage, and use by protocol implementations that
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Exports keying material from a TLS Keying Material Exporter for the TLS session uniquely associated with this &lt;strong&gt;WebTransport&lt;/strong&gt;’s underlying connection.
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com · 2026-11-26T07:01:33)*
  > Chrome 159 beta is out, with stable due December 8. See the new CSS, &lt;strong&gt;WebTransport&lt;/strong&gt; and prerendering features and how to test them.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 -0700 LGTM2 On 10/27...

## 📚 Platform Documentation & Specifications

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [Link "TLS Keying Material Exporter" · Issue #794 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/794) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [WebTransport/Meetings - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings) *(w3.org)*
- [WebTransport.exportKeyingMaterial(): editorial review fixes by hamishwillee · Pull Request #46336 · mdn/content · GitHub](https://github.com/mdn/content/pull/46336) *(github.com)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [exportKeyingMaterial: IDL marks context required, but the prose treats it as optional (and WebIDL then forces outputLength optional too) · Issue #774 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/774) *(github.com)*
- [Keying material exporters · Issue #116 · ietf-wg-webtrans/draft-ietf-webtrans-http3 · GitHub](https://github.com/ietf-wg-webtrans/draft-ietf-webtrans-http3/issues/116) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/4860330806214656" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport keying material export" API` — *Core feature API query* (8 returned)
  - `"WebTransport keying material export" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.exportkeyingmaterial" OR "application-level" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport keying material export" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport keying material export" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" tutorial OR guide` — *Finds technical blog posts, guides, and practical explanations of WebTransport keying material export.* (8 returned)
  - `"exportKeyingMaterial" "WebTransport" Uint8Array code OR example` — *Searches for JavaScript usage examples and code snippets demonstrating WebTransport.exportKeyingMaterial().* (8 returned)
  - `"exportKeyingMaterial" site:chromestatus.com OR "Intent to Ship" OR "Intent to Prototype"` — *Tracks browser vendor signals, Chrome intent threads, and implementation status for the feature.* (1 returned)
  - `site:github.com/w3c/webtransport "exportKeyingMaterial"` — *Discovers standardization discussions, spec issues, and design decisions around keying material export in WebTransport.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4860330806214656)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4860330806214656)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransport-exportkeyingmaterial)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/556304550)
