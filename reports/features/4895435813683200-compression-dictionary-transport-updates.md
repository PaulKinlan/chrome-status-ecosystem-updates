# Compression dictionary transport Updates

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

When fetching rel=compression-dictionary links:  - Use "compression-dictionary" as request destination. - Properly set request's mode, credentials, referrer and referrerpolicy. - Take into account crossorigin and referrer attributes form &lt;link rel="compression-dictionary"&gt;.

### Motivation

Compression Dictionary Transport was shipped in Chromium 130. Recently Mozilla and Igalia worked on some implementation in Firefox and WebKit, quite a bunch of tests have been added and the spec has been updated. This intent to ship is to catch up with the latest changes.

## Ecosystem Status

- **Momentum:** Moderate (+84 points since 2026-11-02; footprint 204 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** Compression Dictionary Transport updates in Chrome 156 refine the fetching behavior of declarative dictionary links, following multi-stakeholder standard improvements led alongside Mozilla and Igalia. With Firefox recently implementing support and multi-browser consensus solidifying, the feature has transitioned from its initial Chrome 130 rollout into a broadly aligned web optimization tool.

### Recommendations
- Actionable Advice: Web teams can safely leverage compression dictionary transport as a progressive enhancement to shrink payload sizes on repeat visits, while testing network behaviors carefully across updated modern browsers.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Firefox 161 shipped Compression Dictionary Transport on November 24: a response marked "Use-As-Dictionary" becomes the b" (0 points, 1 comments).

## Web-features Group

*group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

- Results of the web-features group `compression-dictionary-transport` on [wpt.fyi](https://wpt.fyi/results?q=feature:compression-dictionary-transport) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.13% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/315))

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Firefox 161 shipped Compression Dictionary Transport on November 24: a response marked "Use-As-Dictionary" becomes the b](https://twitter.com/phenixx/status/2127336334763098303) — *by @phenixx, 0 likes/RTs, 1 replies*
- 🐦 **Twitter / X:** [@FirefoxWebDevs CSS random() will be fun for subtle UI variation without JS. Compression Dictionary Transport is the sle](https://twitter.com/itsmeandresito/status/2125533319454765160) — *by @itsmeandresito, 2 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Firefox 161 is also a feature release. Mozilla's notes for developers list CSS random(), nested functions inside var(), ](https://twitter.com/Session_Replay/status/2125522986199392723) — *by @Session\_Replay, 0 likes/RTs, 1 replies*
- 🐦 **Twitter / X:** [Firefox 161 has landed, and it includes some great web platform features:  🎉 CSS random() 🎉 CSS Typed OM 🎉 Compressio](https://twitter.com/FirefoxWebDevs/status/2125231749659586788) — *by @FirefoxWebDevs, 114 likes/RTs, 2 replies*
- 🐦 **Twitter / X:** [Новинки Firefox 161 для разработчиков. CSS-функция random(), вложенные функции в var(), attr() и env(), Compression Dict](https://twitter.com/webstandards_ru/status/2125182752525795355) — *by @webstandards\_ru, 1 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [Firefox 161 release notes for developers. CSS random(), nested functions in var(), attr(), and env(), Compression Dictio](https://twitter.com/webstandardsdev/status/2125182643931115765) — *by @webstandardsdev, 9 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [Compression Dictionary Transport in Chrome 156: Ship Only the Diff of Your JavaScript \| Trade Assistance LLC](https://trade-assistance.com/blog/compression-dictionary-transport-delta-updates-chrome-156) *(trade-assistance.com)*
  > Instead of re-downloading entire assets on every deployment or page view, servers can send only the compressed "diff While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla (s...
- [chromestatus.com](https://chromestatus.com/feature/4895435813683200?gate=6512785272995840) *(chromestatus.com)*
  > While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\* While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla
- [httpwg.org](https://httpwg.org/http-extensions/draft-ietf-httpbis-compression-dictionary.html) *(httpwg.org)*
  > While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla (shipped in Chrome 156 and aligned across Firefox and WebKit) brought standardized behavior when fetching declarative d...
- [chrome.com](https://developer.chrome.com/blog/search-compression-dictionaries?hl=en) *(developer.chrome.com)*
  > While Compression Dictionary Transport originally shipped in \*\*Chrome 130\*\*, recent standard refinements led by Igalia and Mozilla (shipped in Chrome 156 and aligned across Firefox and WebKit) brought standardized behavior when fetching declarative d...
- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:10 -0700 \*Contact emails\* \[emai...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:17:41 -0700 \*&gt; Speci...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 2026 08:09:27 -0700 Can you tick...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17666.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Wed, 07 Oct 2026 08:18:27 -0700 ...
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > Compression Dictionary Transport at MDN. &lt;strong&gt;rel=&quot;compression-dictionary&quot; HTML attribute value at MDN&lt;/strong&gt;. For new data stores, Microsoft Edge now uses SQLite instead of the IndexedDB API, as the underlying storage engine on the ba...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17602.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Patrick Meenan Wed, 30 Sep 2026 08:22:38 -0700 FWIW, the a...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;Use &quot;compression-dictionary&quot; as request destination&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17600.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 30 Sep 2026 08:12:32 -0700 Look...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17632.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Thu, 01 Oct 2026 04:16:49 -0700 Sorry,...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17564.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Mon, 28 Sep 2026 07:40:10 -0700 Le 21/...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17634.html) *(mail-archive.com)*
  > Note that these WPT tests are for compression dictionary transport in general. This has been implemented in Firefox (https://bugzilla.mozilla.org/show\_bug.cgi?id=1882979) and WebKit (https://bugs.webkit.org/show\_bug.cgi?id=295249) recently, after RFC...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:10 -0700 \*Contact ema...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:17:41 -070...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 2026 08:09:27 -0700 Ca...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17666.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11620`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Wed, 07 Oct 2026 08:18...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/mdn/issues/875) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [Add support for compression dictionary transport by pmeenan · Pull Request #1854 · whatwg/fetch · GitHub](https://github.com/whatwg/fetch/pull/1854) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 47 result(s) found across 11 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/4895435813683200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/whatwg/html/pull/11620" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Compression dictionary transport Updates" API` — *Core feature API query* (8 returned)
  - `"Compression dictionary transport Updates" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"compression-dictionary" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Compression dictionary transport Updates" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Compression dictionary transport Updates" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"Compression Dictionary Transport" OR "compression-dictionary" guide OR tutorial` — *Finds developer guides and blog posts explaining how to use compression dictionary transport and rel=compression-dictionary.* (8 returned)
  - `"rel=compression-dictionary" OR ("request destination" "compression-dictionary")` — *Discovers technical documentation and specification examples for fetching compression dictionaries with proper request destination and attributes.* (8 returned)
  - `"Compression Dictionary Transport" "Intent to Ship" OR Chromium OR Firefox OR WebKit` — *Tracks cross-browser implementation status and Intent to Ship threads across Chromium, Firefox, and WebKit.* (8 returned)
  - `"compression-dictionary" site:github.com/whatwg OR site:github.com/WICG OR site:chromestatus.com` — *Searches for spec discussions, pull requests, and standard discussions regarding compression dictionary transport updates.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 16 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 7 tweet(s)*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "compression-dictionary-transport", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "compression-dictionary-transport": no stable pass rate for Chrome yet*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4895435813683200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4895435813683200)
- [Specification](https://github.com/whatwg/html/pull/11620)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40255884)
