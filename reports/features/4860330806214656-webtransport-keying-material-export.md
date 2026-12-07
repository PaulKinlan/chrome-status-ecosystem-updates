# WebTransport keying material export

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds WebTransport.exportKeyingMaterial(), which allows an application to derive cryptographic keying material bound to an established WebTransport session.  The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;. Chromium supports label and context values up to 255 bytes and output lengths from 1 through 4096 bytes.  For WebTransport over HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlying HTTP/3 connection.

### Motivation

Applications sometimes need cryptographic keying material bound to an authenticated transport session, for example to bind an application protocol, authentication exchange, or application-level encryption context to a WebTransport session without performing an additional key exchange.  TLS exporters derive application-specific secret material without exposing the TLS traffic keys.  WebTransport.exportKeyingMaterial()  exposes this mechanism through application-provided binary label and context values and an explicit output length.  Multiple WebTransport sessions can share one HTTP/3 connection. Chromium therefore includes the WebTransport CONNECT stream ID in the exporter context, ensuring that different sessions derive different keying material even when callers use identical application labels and contexts.

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-09; footprint 240 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport.exportKeyingMaterial() is a security enhancement enabled by default in Chrome 159 that exposes session-bound TLS keying material exporters based on RFC 5705. By incorporating the HTTP/3 CONNECT stream ID into context derivation, the API ensures cryptographic session isolation even across multiplexed HTTP/3 connections. Ecosystem consensus across major browser vendors is solid as the feature matures through Interop 2026 tracking and W3C Candidate Recommendation updates.

### Recommendations
- Actionable Advice: Web teams should adopt feature detection via \`'exportKeyingMaterial' in WebTransport.prototype\` and implement progressive enhancement with explicit fallback key exchanges for legacy clients. Server-side HTTP/3 terminating infrastructure must also be configured to incorporate the WebTransport CONNECT stream ID into exporter contexts to guarantee matching secret derivation.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [ietf.org](https://www.ietf.org/proceedings/93/rfc/rfc5705.txt) *(ietf.org)*
  > \`WebTransport.exportKeyingMaterial(label, context, outputLength)\` exposes a TLS Keying Material Exporter (based on RFC 5705) for the TLS session underlying a WebTransport connection
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/4860330806214656) *(img968-dot-cr-status.appspot.com)*
  > \*\*What it does:\*\* It allows applications to derive cryptographically secure, session-bound secrets (\`Uint8Array\`) This eliminates the need to perform a separate key exchange when binding application-level encryption contexts, tokens, or authenticatio...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > \*\*Signature & Constraints:\*\* Requires three arguments: a binary \`label\`, a binary \`context\`, and an explicit \`outputLength\` Missing or out-of-range parameters trigger \`TypeError\` or \`RangeError\`
- [chromestatus.com](https://chromestatus.com/feature/4860330806214656/activity) *(chromestatus.com)*
  > Missing or out-of-range parameters trigger \`TypeError\` or \`RangeError\` \*\*Key Details:\*\* The page specifies the asynchronous \`Promise&lt;Uint8Array&gt;\` return type and error-handling conditions (e.g., \`InvalidStateError\` when invoked on closed or failed co...
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Security This &lt;strong&gt;API exposes&lt;/strong&gt; secret-derived &lt;strong&gt;material&lt;/strong&gt; to script and therefore requires careful domain separation and lifecycle handling.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17873.html) *(mail-archive.com)*
  > NetLog provides additional &lt;strong&gt;WebTransport&lt;/strong&gt; version, QUIC &gt;&gt; lifecycle, and stream diagnostics. Neither CDP nor NetLog records &lt;strong&gt;exporter&lt;/strong&gt; &gt;&gt; invocations, exported bytes, or compares the…
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > &lt;strong&gt;The exportKeyingMaterial() method takes binary label and context values that you provide, and the length of the output that you want&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17860.html) *(mail-archive.com)*
  > …domain separation and lifecycle handling. &lt;strong&gt;It does not expose TLS &gt; traffic keys or allow callers to decrypt WebTransport traffic&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17464.html) *(mail-archive.com)*
  > For WebTransport over HTTP/3, Chromium &gt; &lt;strong&gt;includes the WebTransport CONNECT stream ID in the TLS exporter context&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17466.html) *(mail-archive.com)*
  > For WebTransport over HTTP/3, Chromium &gt;&gt; &lt;strong&gt;includes the WebTransport CONNECT stream ID in the TLS exporter context&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > The method accepts &lt;strong&gt;application&lt;/strong&gt; provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > &lt;strong&gt;WebTransport&lt;/strong&gt; has an umbrella TAG ... feature-&lt;strong&gt;level&lt;/strong&gt; review is not currently planned. \*TAG review status\* Not applicable \*Goals for experimentation\* None \*Risks\* \*Interoperability and…
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Conformance: Let transport be this. · &lt;strong&gt;Let labelLength be label.byte length&lt;/strong&gt;. · If labelLength is more than 255, return a promise rejected with a RangeError.
- [Chrome 159 Beta: New Features & How to Test It (2026)](https://swrice.com/chrome-159-beta) *(swrice.com · 2026-11-18T14:54:22)*
  > Keying material export: &lt;strong&gt;exportKeyingMaterial() derives keys bound to the session&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[ema...

## 📚 Platform Documentation & Specifications

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2007200) *(bugzilla.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport/Meetings2023 - W3C Wiki](https://www.w3.org/wiki/WebTransport/Meetings2023) *(w3.org)*
- [GitHub - Lillious-Networks/webtransport: W3C WebTransport for Bun, backed by a Rust QUIC/HTTP-3 stack. Client and server, datagrams and streams. · GitHub](https://github.com/Lillious-Networks/webtransport) *(github.com)*
- [exportKeyingMaterial: IDL marks context required, but the prose treats it as optional (and WebIDL then forces outputLength optional too) · Issue #774 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/774) *(github.com)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [Link "TLS Keying Material Exporter" · Issue #794 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/794) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/4860330806214656" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport keying material export" API` — *Core feature API query* (8 returned)
  - `"WebTransport keying material export" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.exportkeyingmaterial" OR "application-level" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport keying material export" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport keying material export" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"exportKeyingMaterial" WebTransport tutorial OR guide OR blog` — *Find blog posts, articles, and developer guides covering WebTransport keying material export.* (8 returned)
  - `WebTransport "exportKeyingMaterial" example OR code OR Uint8Array` — *Discover code snippets and API usage examples for WebTransport.exportKeyingMaterial().* (8 returned)
  - `"exportKeyingMaterial" WebTransport site:chromestatus.com OR "intent to ship" OR "intent to prototype"` — *Track browser implementation status, Chrome intents, and WebTransport keying material adoption.* (1 returned)
  - `"exportKeyingMaterial" WebTransport site:github.com/w3c/webtransport OR site:news.ycombinator.com` — *Explore GitHub issues, W3C specification discussions, and developer feedback around WebTransport keying material export.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*
- **Sources cited by the AI synthesis:** 4 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4860330806214656)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4860330806214656)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransport-exportkeyingmaterial)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/556304550)
