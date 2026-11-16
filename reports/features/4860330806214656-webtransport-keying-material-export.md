# WebTransport keying material export

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds WebTransport.exportKeyingMaterial(), which allows an application to derive cryptographic keying material bound to an established WebTransport session.  The method accepts application provided binary label and context values and a requested output length and returns a Promise&lt;Uint8Array&gt;. Chromium supports label and context values up to 255 bytes and output lengths from 1 through 4096 bytes.  For WebTransport over HTTP/3, Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlying HTTP/3 connection.

### Motivation

Applications sometimes need cryptographic keying material bound to an authenticated transport session, for example to bind an application protocol, authentication exchange, or application-level encryption context to a WebTransport session without performing an additional key exchange.  TLS exporters derive application-specific secret material without exposing the TLS traffic keys.  WebTransport.exportKeyingMaterial()  exposes this mechanism through application-provided binary label and context values and an explicit output length.  Multiple WebTransport sessions can share one HTTP/3 connection. Chromium therefore includes the WebTransport CONNECT stream ID in the exporter context, ensuring that different sessions derive different keying material even when callers use identical application labels and contexts.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-10-26; footprint 260 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport keying material export allows applications to derive cryptographic secrets bound to an established session directly from the underlying TLS connection without exposing traffic keys. Engine consensus is strong, with Chromium enabling \`exportKeyingMaterial()\` in Chrome 159 and Gecko updating its implementation in Firefox 160 to match the updated W3C Candidate Recommendation. WebKit maintains a supportive standards stance and has active implementation efforts.

### Recommendations
- Actionable Advice: Web development teams should implement progressive feature detection (\`if ('exportKeyingMaterial' in WebTransport.prototype)\`) before executing session key exports. Teams must ensure all three parameters (\`label\`, \`context\`, and \`outputLength\`) are explicitly provided to maintain cross-browser interoperability and avoid \`TypeError\` rejections in modern browser releases.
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

- [appspot.com](https://cr-status.appspot.com/feature/4860330806214656) *(cr-status.appspot.com)*
  > It allows web applications to derive session-bound, cryptographic secrets directly from the underlying TLS session of an established WebTransport connection without exposing the master TLS traffic keys
- [youtube.com](https://www.youtube.com/watch?v=gSBkxyckHbw) *(youtube.com)*
  > Previously, Firefox defaulted to an implicit 32-byte return payload \*\*Spec Alignment Vigilance:\*\* Developers updating WebTransport implementations must supply all three parameters (\`label\`, \`context\`, \`outputLength\`) to maintain cross-browser compati...
- [chromium.org](https://issues.chromium.org/556304550) *(issues.chromium.org)*
  > \*\*Resources:\*\* \*Chrome Platform Status: WebTransport keying material export\* & \*Blink Network Issue Tracker\* \*\*Overview:\*\* Documents Chromium's feature ship under \*\*Interop 2026\*\* efforts for WebTransport standardization
- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[email&#160;pr...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17873.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Chris Harrelson Tue, 27 Oct 2026 22:19:26 -0700 LGTM3 On Tue, Oct 27...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 -0700 LGTM2 On 10/27/26 7:00 p...
- [\[blink-dev\] Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17838.html) *(mail-archive.com)*
  > Security This API exposes secret-derived material to script and therefore requires careful domain separation and lifecycle handling. It does not expose TLS traffic keys or allow callers to decrypt WebTransport traffic. Chromium uses the fixed TLS exp...
- [\[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17860.html) *(mail-archive.com)*
  > &gt; &gt; \*Security\* &gt; This API exposes secret-derived material to script and therefore requires &gt; careful domain separation and lifecycle handling. It does not expose TLS &gt; traffic keys or allow callers to decrypt WebTransport traffic. Chro...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17464.html) *(mail-archive.com)*
  > The method accepts application provided binary label and context &gt; values and a requested output length and returns a Promise&lt;Uint8Array&gt;. &gt; Chromium supports label and context values up to 255 bytes and output &gt; lengths from 1 through...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17466.html) *(mail-archive.com)*
  > On Wed, Sep 16, 2026 at 7:34 AM ... &gt;&gt; Summary &gt;&gt; Adds WebTransport.exportKeyingMaterial(), which &lt;strong&gt;allows an application to &gt;&gt; derive cryptographic keying material bound to an established WebTransport &gt;&gt; session&lt;/strong...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > For WebTransport over HTTP/3, &lt;strong&gt;Chromium includes the WebTransport CONNECT stream ID in the TLS exporter context&lt;/strong&gt;. This ensures that separate WebTransport sessions derive different keying material even when they share the same underlyin...
- [Re: \[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17467.html) *(mail-archive.com)*
  > &gt; &gt; &gt; &gt; Thanks, &gt; &gt; Jeffrey &gt; &gt; ... &gt; the TLS traffic keys. WebTransport.exportKeyingMaterial() &lt;strong&gt;exposes this &gt; mechanism through application-provided binary label and context values and &gt; an explicit output le...
- [WebTransport interface - WebIDLpedia](https://dontcallmedom.github.io/webidlpedia/names/WebTransport.html) *(dontcallmedom.github.io)*
  > \[Exposed=(Window,Worker), SecureContext\] interface WebTransport { constructor(USVString url, optional WebTransportOptions options = {}); Promise&lt;WebTransportConnectionStats&gt; getStats(); \[NewObject\] Promise&lt;Uint8Array&gt; exportKeyingMaterial...
- [WebTransport](https://triple-underscore.github.io/webtransport-ja.html) *(triple-underscore.github.io · 2026-04-01T00:00:00)*
  > \[\`Exposed$=(Window,Worker), \`SecureContext$\] interface \`WebTransport@I { \`constructor＠#dom-webtransport-webtransport$(\`USVString$ %url, optional \`WebTransportOptions$I %options = {}); \`Promise$&lt;\`WebTransportConnectionStats$I&gt; \`getStats$mT(); \[\`...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17462.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > \[blink-dev\] Intent to Prototype: WebTransport keying material export Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: WebTransport keying material export Chromestatus Tue, 15 Sep 2026 11:24:55 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17873.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4860330806214656`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Chris Harrelson Tue, 27 Oct 2026 22:19:26 -0700 LGTM3 On T...
- [Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export](http://www.mail-archive.com/blink-dev@chromium.org/msg17869.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebTransport keying material export Mike Taylor Tue, 27 Oct 2026 16:37:53 -0700 LGTM2 On 10/27...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/de/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [WebTransport: exportKeyingMaterial() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/exportKeyingMaterial) *(developer.mozilla.org)*
- [Firefox 160 release notes for developers (Stable) - Mozilla \| MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/160) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/155) *(developer.mozilla.org)*
- [Link "TLS Keying Material Exporter" · Issue #794 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/794) *(github.com)*
- [github.com](https://github.com/w3c/webtransport/issues/682) *(github.com)*
- [exportKeyingMaterial: IDL marks context required, but the prose treats it as optional (and WebIDL then forces outputLength optional too) · Issue #774 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/774) *(github.com)*
- [expose a TLS Keying Material Exporter / unique value for the TLS session · Issue #411 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/411) *(github.com)*
- [WebTransport.exportKeyingMaterial(): editorial review fixes by hamishwillee · Pull Request #46336 · mdn/content · GitHub](https://github.com/mdn/content/pull/46336) *(github.com)*
- [FF155 WebTransport.exportKeyingMaterial() by hamishwillee · Pull Request #45411 · mdn/content · GitHub](https://github.com/mdn/content/pull/45411) *(github.com)*
- [\[HTTP\] Support ExportKeyingMaterial for WebTransport · Issue #46281 · mdn/content · GitHub](https://github.com/mdn/content/issues/46281) *(github.com)*
- [\[WebAPI\] Support ExportKeyingMaterial for WebTransport · Issue #45216 · mdn/content · GitHub](https://github.com/mdn/content/issues/45216) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/4860330806214656" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport keying material export" API` — *Core feature API query* (8 returned)
  - `"WebTransport keying material export" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.exportkeyingmaterial" OR "application-level" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport keying material export" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport keying material export" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"exportKeyingMaterial" OR "WebTransport.exportKeyingMaterial" tutorial OR guide` — *Find developer guides, blog posts, and tutorials explaining how to use WebTransport exportKeyingMaterial.* (8 returned)
  - `"WebTransport" "exportKeyingMaterial" Uint8Array OR WebIDL OR example` — *Search for WebIDL spec details, code snippets, and JavaScript usage examples of WebTransport.exportKeyingMaterial.* (8 returned)
  - `"exportKeyingMaterial" site:chromestatus.com OR site:caniuse.com OR "Chromium"` — *Track browser implementation status, Chrome intent to ship, and browser support for WebTransport keying material export.* (8 returned)
  - `"exportKeyingMaterial" WebTransport site:github.com OR site:news.ycombinator.com OR site:reddit.com` — *Discover developer discussions, GitHub spec issues, and community feedback regarding WebTransport key derivation.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **3 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 50.4% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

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
