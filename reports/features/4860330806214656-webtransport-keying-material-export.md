# WebTransport keying material export

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds WebTransport.exportKeyingMaterial(), which allows an application to derive cryptographic keying material bound to an established WebTransport session.  The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;. Chromium supports label and context values up to 255 bytes and output lengths from 1 through 4096 bytes.  For WebTransport over HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlying HTTP/3 connection.

### Motivation

Applications sometimes need cryptographic keying material bound to an authenticated transport session, for example to bind an application protocol, authentication exchange, or application-level encryption context to a WebTransport session without performing an additional key exchange.  TLS exporters derive application-specific secret material without exposing the TLS traffic keys.  WebTransport.exportKeyingMaterial()  exposes this mechanism through application-provided binary label and context values and an explicit output length.  Multiple WebTransport sessions can share one HTTP/3 connection. Chromium therefore includes the WebTransport CONNECT stream ID in the exporter context, ensuring that different sessions derive different keying material even when callers use identical application labels and contexts.

## Ecosystem Status

- **Momentum:** Moderate (+140 points since 2026-11-02; footprint 340 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** WebTransport.exportKeyingMaterial() exposes TLS keying material exporter functionality to web applications, allowing developers to derive cryptographically secure, session-bound secrets for channel binding and custom protocol security without extra network roundtrips. Enabled by default in Chrome 159, Chromium's implementation automatically incorporates the HTTP/3 CONNECT stream ID into the TLS exporter context to ensure session isolation even when sharing underlying connections. While specified in the W3C WebTransport Candidate Recommendation, engine alignment is ongoing as Firefox and WebKit update their implementations to match the standardized three-argument signature.

### Recommendations
- Actionable Advice: Teams building high-security or real-time WebTransport applications should feature-detect \`WebTransport.prototype.exportKeyingMaterial\` as a progressive enhancement. For broad cross-engine support, applications should maintain application-layer key exchange fallbacks while browser vendors complete alignment on the three-argument API signature.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 56.4% · Edge 56.4% · Firefox 75.2% · Safari 39.6%; experimental: Chrome 83.2% · Edge 83.2% · Firefox 83.2% · Safari 69.8%
- **Chrome usage:** 0.00029% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/webtransport-keying-material-export) *(chrome-platform-showcase.com)*
  > \`WebTransport.exportKeyingMaterial()\` exposes the underlying TLS Keying Material Exporter (RFC 8446 §7.5 / RFC 9001) to web applications It allows developers to derive cryptographically secure, session-bound secrets from an established WebTransport c...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > Chromium injects the WebTransport \*\*CONNECT stream ID\*\* into the TLS exporter context \*\*Underlying Network Implementation:\*\* Chromium commit documentation details how the API validates inputs at both the Blink IDL boundary and the network service lay...
- [gendn.dev](https://gendn.dev/v159/webtransport-keying-material-export) *(gendn.dev)*
  > \*\*Overview & Usage:\*\* MDN provides technical API documentation covering the 3-argument signature (\`label\`, \`context\`, \`outputLength\`) \*\*Integration with WebCrypto:\*\* Practical guides on MDN demonstrate taking the returned \`Uint8Array\` bytes and passi...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6aa97628.f13237a8.13ec.001a.GAE%40google.com) *(groups.google.com)*
  > \*\*Origins (Issue #411):\*\* Initially proposed on the W3C WebTransport GitHub repository to address developer needs for a session-unique byte generator derived directly from TLS exporters
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Yes https://wpt.fyi/results/webtransport/export-keying-material.https.any.html?label=experimental&amp;label=master&amp;aligned, https://wpt.fyi/results/webtransport/idlharness.https.sub.any.html?label=experimental&amp;label=master&amp;aligned Flag na...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > &lt;strong&gt;The exportKeyingMaterial() method takes binary label and context values that you provide, and the length of the output that you want&lt;/strong&gt;. It returns a promise that resolves with a Uint8Array.
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17873.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Security\* &gt;&gt; This API exposes secret-derived material to script and therefore requires &gt;&gt; careful domain separation and lifecycle handling. It does not expose TLS &gt;&gt; traffic keys or allow callers to decrypt WebTra...
- [\[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17860.html) *(mail-archive.com)*
  > &gt; &gt; \*Security\* &gt; This API exposes secret-derived material to script and therefore requires &gt; careful domain separation and lifecycle handling. It does not expose TLS &gt; traffic keys or allow callers to decrypt WebTransport traffic. Chro...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17467.html) *(mail-archive.com)*
  > For WebTransport over &gt; HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS &gt; exporter context. This ensures that separate WebTransport sessions derive &gt; different keying material even when they share the same underlying ...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17464.html) *(mail-archive.com)*
  > The method accepts application provided binary label and context &gt; values and a requested output length and returns a Promise&lt;Uint8Array&gt;. &gt; Chromium supports label and context values up to 255 bytes and output &gt; lengths from 1 through...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > For WebTransport over HTTP/3, &lt;strong&gt;Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context&lt;/strong&gt;. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlyin...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > \*Blink component\* Blink&gt;Networ... the TLS traffic keys. WebTransport.exportKeyingMaterial() &lt;strong&gt;exposes this mechanism through application-provided binary label and context values and an explicit output length&lt;/strong&gt;....
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17466.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; Adoption plan &gt;&gt; &lt;strong&gt;Adoption is expected to occur through WebTransport documentation, &gt;&gt; interoperable WPT coverage, and use by protocol implementations that require &gt;&gt; transport-bound keying material&lt;/strong&gt;...
- [WebTransport](https://w3c.github.io/webtransport/index.html) *(w3c.github.io)*
  > Exports keying material from a TLS Keying Material Exporter for the TLS session uniquely associated with this WebTransport’s underlying connection. When exportKeyingMaterial is called, the user agent MUST run the following steps:
- [draft-ietf-webtrans-http2-15](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http2-15) *(datatracker.ietf.org)*
  > If the application requests an exporter for a given WebTransport session with a specified label and context, the resulting exporter SHALL be a TLS exporter as defined in Section 7.5 of \[TLS\] with the label set to &quot;EXPORTER-WebTransport&quot; and...
- [draft-ietf-webtrans-http3-11](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http3-11) *(datatracker.ietf.org · 2024-10-21T00:00:00)*
  > If the user requests an exporter for a given WebTransport session with a specified label and context, the resulting exporter SHALL be a TLS exporter as defined in \[RFC8446\], Section 7.5 with the label set to &quot;EXPORTER-WebTransport&quot; and the ...
- [draft-ietf-webtrans-http3-14](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http3-14) *(datatracker.ietf.org · 2025-10-20T00:00:00)*
  > If the application requests an exporter for a given WebTransport session with a specified label and context, the resulting exporter SHALL be a TLS exporter as defined in Section 7.5 of \[RFC8446\] with the label set to &quot;EXPORTER-WebTransport&quot;...
- [WebTransport over HTTP/3](https://www.ietf.org/archive/id/draft-ietf-webtrans-http3-13.html) *(ietf.org)*
  > If the application requests an exporter for a given WebTransport session with a specified label and context, the resulting exporter SHALL be a TLS exporter as defined in Section 7.5 of \[RFC8446\] with the label set to &quot;EXPORTER-WebTransport&quot;...
- [WebTransport over HTTP/3](https://www.ietf.org/archive/id/draft-ietf-webtrans-http3-12.html) *(ietf.org · 2025-03-03T00:00:00)*
  > If the user requests an exporter for a given WebTransport session with a specified label and context, the resulting exporter SHALL be a TLS exporter as defined in\[RFC8446\], Section 7.5 with the label set to &quot;EXPORTER-WebTransport&quot; and the c...
- [draft-ietf-webtrans-http2-15 - WebTransport over HTTP/2](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http2) *(datatracker.ietf.org)*
  > If the application requests an exporter for a given WebTransport session with a specified label and context, the resulting exporter SHALL be a TLS exporter as defined in Section 7.5 of \[TLS\] with the label set to &quot;EXPORTER-WebTransport&quot; and...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[ema...

## 📚 Platform Documentation & Specifications

- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [github.com](https://github.com/w3c/webtransport/issues/682) *(github.com)*
- [github.com](https://github.com/w3c/webtransport/issues/794) *(github.com)*
- [GitHub - dacely-cloud/rwebtransport: A fully-compatible WebTransport client for Node.js, powered by Cloudflare quiche + BoringSSL via neon. · GitHub](https://github.com/dacely-cloud/rwebtransport) *(github.com)*
- [WebTransport.exportKeyingMaterial(): editorial review fixes by hamishwillee · Pull Request #46336 · mdn/content · GitHub](https://github.com/mdn/content/pull/46336) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2026/CR-webtransport-20260730) *(w3.org)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [2079306 - Support ExportKeyingMaterial for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2079306) *(bugzilla.mozilla.org)*
- [2007200 - Support ExportKeyingMaterial for WebTransport](https://bugzilla.mozilla.org/show_bug.cgi?id=2007200) *(bugzilla.mozilla.org)*
- [Firefox 160 release notes for developers (Stable) - Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/160) *(developer.mozilla.org)*
- [Firefox 155 release notes for developers - Mozilla \| MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/155) *(developer.mozilla.org)*
- [exportKeyingMaterial: IDL marks context required, but the prose treats it as optional (and WebIDL then forces outputLength optional too) · Issue #774 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/774) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 12 planned queries — **28 verified relevant**
  - `"chromestatus.com/feature/4860330806214656" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport keying material export" API` — *Core feature API query* (8 returned)
  - `"WebTransport keying material export" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.exportkeyingmaterial" OR "application-level" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport keying material export" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport keying material export" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" tutorial OR guide` — *Discovers developer blog posts, tutorials, and practical guides explaining WebTransport keying material export.* (8 returned)
  - `"exportKeyingMaterial" WebTransport "Uint8Array"` — *Finds JavaScript code examples, API usage patterns, and WebIDL definitions for WebTransport.exportKeyingMaterial().* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" site:chromestatus.com OR site:developer.chrome.com OR site:webkit.org OR site:mozilla.org` — *Tracks browser vendor adoption, implementation status, and release announcements across Chrome, WebKit, and Mozilla.* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" OR "exporter context" site:github.com/w3c/webtransport OR site:ietf.org` — *Looks up technical discussions, security reviews, and spec decisions around WebTransport session key derivation and CONNECT stream ID contexts.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **2 verified relevant**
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

- [ChromeStatus](https://chromestatus.com/feature/4860330806214656)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4860330806214656)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransport-exportkeyingmaterial)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/556304550)
