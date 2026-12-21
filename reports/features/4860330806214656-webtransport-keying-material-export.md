# WebTransport keying material export

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds WebTransport.exportKeyingMaterial(), which allows an application to derive cryptographic keying material bound to an established WebTransport session.  The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;. Chromium supports label and context values up to 255 bytes and output lengths from 1 through 4096 bytes.  For WebTransport over HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlying HTTP/3 connection.

### Motivation

Applications sometimes need cryptographic keying material bound to an authenticated transport session, for example to bind an application protocol, authentication exchange, or application-level encryption context to a WebTransport session without performing an additional key exchange.  TLS exporters derive application-specific secret material without exposing the TLS traffic keys.  WebTransport.exportKeyingMaterial()  exposes this mechanism through application-provided binary label and context values and an explicit output length.  Multiple WebTransport sessions can share one HTTP/3 connection. Chromium therefore includes the WebTransport CONNECT stream ID in the exporter context, ensuring that different sessions derive different keying material even when callers use identical application labels and contexts.

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-16; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport.exportKeyingMaterial() standardizes session-bound cryptographic key derivation from underlying TLS sessions, eliminating the overhead of redundant application-level key exchanges for authentication and encryption contexts. Shipping enabled by default in Chromium 159 and Microsoft Edge 159, with landing patches targeting Firefox 160, the feature has achieved rapid cross-engine consensus. Its HTTP/3 CONNECT stream ID binding specifically ensures cryptographic isolation even when multiple WebTransport sessions multiplex over a single connection.

### Recommendations
- Actionable Advice: Teams building custom framing, token binding, or end-to-end payload encryption over WebTransport should feature-detect \`'exportKeyingMaterial' in WebTransport.prototype\` and adopt the standardized three-argument signature. Ensure server-side HTTP/3 terminating proxies correctly incorporate the WebTransport CONNECT stream ID into the exporter context to maintain parity with client derivations.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 77.8% · Firefox 75.8% · Safari 68%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00044% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/4860330806214656/activity) *(chromestatus.com)*
  > \*\*Primary Focus\*\*: Platform status, implementation tracking, and enterprise/security review \*\*Enterprise Impact\*\*: Rated as zero enterprise risk because it is an opt-in, additive API operating on existing sessions without modifying underlying network...
- [wpt.fyi](https://wpt.fyi/results/webtransport/export-keying-material.https.any.html) *(wpt.fyi)*
  > Firefox and Chromium collaborated to align test suites upstream in Web Platform Tests (WPT), ensuring consistent cross-browser behavior for label, context, and stream-ID handling \*\*Cross-Browser Status\*\*: Web Platform Tests (\`wpt.fyi\`) track conforma...
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17467.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Jeffrey Yasskin Tue, 15 Sep 2026 15:16:24 -0700 And that also answ...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 -0700 LGTM2 On 10/27/26 7:00 p...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Security This &lt;strong&gt;API exposes&lt;/strong&gt; secret-derived &lt;strong&gt;material&lt;/strong&gt; to script and therefore requires careful domain separation and lifecycle handling.
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17464.html) *(mail-archive.com)*
  > For WebTransport over HTTP/3, Chromium &gt; &lt;strong&gt;includes the WebTransport CONNECT stream ID in the TLS exporter context&lt;/strong&gt;.
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > The exportKeyingMaterial() method takes &lt;strong&gt;binary label and context values that you provide, and the length of the output that you want&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com · 2026-12-08T00:00:00)*
  > The method accepts &lt;strong&gt;application&lt;/strong&gt; provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;.
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17466.html) *(mail-archive.com)*
  > Adoption is &lt;strong&gt;expected to occur through WebTransport documentation&lt;/strong&gt;, · interoperable WPT coverage, and use by protocol implementations that require
- [\[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17860.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected to occur through WebTransport documentation&lt;/strong&gt;, · interoperable WPT coverage, and use by protocol implementations that

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17467.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export Jeffrey Yasskin Tue, 15 Sep 2026 15:16:24 -0700 And that...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 -0700 LGTM2 On 10/27...

## 📚 Platform Documentation & Specifications

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [WebTransport/Meetings - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings) *(w3.org)*
- [WebTransport.exportKeyingMaterial(): editorial review fixes by hamishwillee · Pull Request #46336 · mdn/content · GitHub](https://github.com/mdn/content/pull/46336) *(github.com)*
- [exportKeyingMaterial: IDL marks context required, but the prose treats it as optional (and WebIDL then forces outputLength optional too) · Issue #774 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/774) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [2079306 - Support ExportKeyingMaterial for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2079306) *(bugzilla.mozilla.org)*
- [2007200 - Support ExportKeyingMaterial for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2007200) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 53 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/4860330806214656" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport keying material export" API` — *Core feature API query* (8 returned)
  - `"WebTransport keying material export" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.exportkeyingmaterial" OR "application-level" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport keying material export" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport keying material export" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" tutorial OR guide` — *Search for developer blogs, tutorials, and practical guides on using WebTransport.exportKeyingMaterial.* (8 returned)
  - `"WebTransport.exportKeyingMaterial" Uint8Array example OR WebIDL` — *Look up real-world JavaScript code examples, parameter usage, and WebIDL signatures for exportKeyingMaterial.* (8 returned)
  - `"exportKeyingMaterial" "WebTransport" chromestatus OR "intent to ship" OR W3C` — *Track browser vendor implementation progress, Intent to Ship announcements, and standardization updates.* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" TLS exporter context OR CONNECT stream ID github OR standards` — *Find W3C GitHub issue discussions, developer feedback, and security design context regarding keying material export.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **3 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*
- **Sources cited by the AI synthesis:** 8 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4860330806214656)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4860330806214656)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransport-exportkeyingmaterial)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/556304550)
