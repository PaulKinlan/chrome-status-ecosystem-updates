# Compression dictionary transport Updates

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

When fetching rel=compression-dictionary links:  - Use "compression-dictionary" as request destination. - Properly set request's mode, credentials, referrer and referrerpolicy. - Take into account crossorigin and referrer attributes form &lt;link rel="compression-dictionary"&gt;.

### Motivation

Compression Dictionary Transport was shipped in Chromium 130. Recently Mozilla and Igalia worked on some implementation in Firefox and WebKit, quite a bunch of tests have been added and the spec has been updated. This intent to ship is to catch up with the latest changes.

## Ecosystem Status

- **Momentum:** High (+230 points since 2026-11-02; footprint 350 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** Compression Dictionary Transport (standardized under RFC 9842) has rapidly evolved into a major cross-browser web performance standard, with Chrome shipping initial support in version 130 and Firefox enabling it by default in version 161. The Chrome 156 update aligns implementation details for \`&lt;link rel="compression-dictionary"&gt;\` with recent WHATWG HTML and Fetch specification updates, establishing the dedicated \`compression-dictionary\` request destination and honoring element-level CORS, referrer, and credential attributes. Real-world deployments by major web properties demonstrate dramatic payload reductions—often between 23% and 70% on repeat visits—solidifying strong engine and ecosystem consensus.

### Recommendations
- Actionable Advice: Web development teams should implement Compression Dictionary Transport as a progressive enhancement today by serving \`Use-As-Dictionary\` headers on frequently updated, cacheable static bundles. When explicitly pre-fetching dictionaries using \`&lt;link rel="compression-dictionary"&gt;\`, ensure appropriate \`crossorigin\` and \`referrerpolicy\` attributes are set, while relying on automatic content-encoding negotiation to fall back safely to standard Brotli or Zstandard for unsupported browsers.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

- Results of the web-features group `compression-dictionary-transport` on [wpt.fyi](https://wpt.fyi/results?q=feature:compression-dictionary-transport) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.12% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/315))

## 📰 Ecosystem Blogs & Articles

- [Compression Dictionary Transport in Chrome 156: Ship Only the Diff of Your JavaScript \| Trade Assistance LLC](https://trade-assistance.com/blog/compression-dictionary-transport-delta-updates-chrome-156) *(trade-assistance.com)*
  > \*\*Compression Dictionary Transport\*\* (specified in \*\*RFC 9842\*\*) enables HTTP responses to be compressed against designated external dictionaries (such as a previous version of a JavaScript bundle or a shared HTML template dictionary) using algorithm...
- [rfc-editor.org](https://www.rfc-editor.org/info/rfc9842) *(rfc-editor.org)*
  > \*\*Compression Dictionary Transport\*\* (specified in \*\*RFC 9842\*\*) enables HTTP responses to be compressed against designated external dictionaries (such as a previous version of a JavaScript bundle or a shared HTML template dictionary) using algorithm...
- [Improving Google Search with Compression Dictionaries  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/search-compression-dictionaries) *(developer.chrome.com)*
  > \*Overview:\* Details how Google Search and YouTube were early adopters of Compression Dictionary Transport With major performance wins demonstrated by Google Search and YouTube, and with RFC 9842 finalized, developer toolchains and web frameworks are ...
- [chrome.com](https://developer.chrome.com/blog/search-compression-dictionaries?hl=en) *(developer.chrome.com)*
  > \*Overview:\* Details how Google Search and YouTube were early adopters of Compression Dictionary Transport \*Key Insights:\* For Google Search results, an automated pipeline generates a shared Brotli dictionary representing common page code
- [Dictionary Compression is finally here, and it's ridiculously good](https://httptoolkit.com/blog/dictionary-compression-performance-zstd-brotli) *(httptoolkit.com)*
  > \*Overview:\* Details how Google Search and YouTube were early adopters of Compression Dictionary Transport This dropped Google Search HTML payload sizes by nearly \*\*50%\*\*
- [Supercharge compression efficiency with shared dictionaries  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/shared-dictionary-compression) *(developer.chrome.com)*
  > \*Overview:\* A comprehensive tutorial on implementing \`Use-As-Dictionary\`, \`Available-Dictionary\`, and \`Dictionary-ID\` HTTP headers
- [reddit.com](https://www.reddit.com/r/programming/comments/1rcfofi/dictionary_compression_is_finally_here_and_its) *(reddit.com)*
  > \*Overview:\* Explores backend and proxy support for dictionary compression across Node.js, Python, and edge CDNs Highlights how straightforward it is to set up transparent dictionary negotiation without breaking backwards compatibility (browsers witho...
- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:10 -0700 \*Contact emails\* \[emai...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:17:41 -0700 \*&gt; Speci...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 2026 08:09:27 -0700 Can you tick...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17661.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Alex Russell Wed, 07 Oct 2026 08:08:36 -0700 LGTM1 conting...
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > &lt;strong&gt;Uses compression-dictionary as a request destination&lt;/strong&gt;. Compression Dictionary Transport at MDN.
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17602.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Patrick Meenan Wed, 30 Sep 2026 08:22:38 -0700 FWIW, the a...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;Use &quot;compression-dictionary&quot; as request destination&lt;/strong&gt;. · Properly set request&#x27;s mode, credentials, referrer and referrerpolicy.
- [Compression Dictionary Transport: The Future of Web Performance -](https://systron.net/blog/compression-dictionary-transport-the-future-of-web-performance) *(systron.net · 2025-12-18T08:14:53)*
  > Generate Dictionaries: &lt;strong&gt;For static resources, you can pre-compress files using command-line tools&lt;/strong&gt;.
- [Compression Dictionaries: Ship Only the Diff When Your Bundle Changes](https://danholloran.me/posts/compression-dictionaries-ship-only-the-diff-when-your-bundle-changes) *(danholloran.me · 2026-09-27T09:15:39)*
  > …in DevTools on a repeat visit. &lt;strong&gt;The MDN guide to compression dictionary transport&lt;/strong&gt; and the Chrome team&#x27;s write-up cover the remaining…
- [Getting Real (small) With Compression Dictionaries - Web Performance Calendar](https://calendar.perfplanet.com/2024/getting-real-small-with-compression-dictionaries) *(calendar.perfplanet.com · 2024-12-29T00:00:00)*
  > bike stunt extreme October 28th, 2026 &lt;strong&gt;Patrick Meenan’s walkthrough of compression dictionary transport is unusually practical&lt;/strong&gt;, especially…
- [The Ultimate Guide to Shared Compression Dictionaries \| DebugBear](https://www.debugbear.com/blog/shared-compression-dictionaries) *(debugbear.com · 2025-10-19T21:18:48)*
  > The &lt;strong&gt;Compression Dictionary Transport&lt;/strong&gt; IETF draft defines a new link type for shared compression dictionaries: rel=&quot;compression-dictionary&quot;.
- [Compression Dictionaries: Cut JS 80% \| Web Perf Clinic](https://webperfclinic.com/article/compression-dictionaries-transport-cut-javascript-payload-2026) *(webperfclinic.com · 2026-06-02T00:52:10)*
  > &lt;strong&gt;Slash JavaScript payload 80% with Compression Dictionaries Transport (dcb/dcz)&lt;/strong&gt;. Nginx and Cloudflare setup, real numbers, gotchas exposed.
- [Using Compression Dictionaries - The Publishing Project](https://publishing-project.rivendellweb.net/using-compression-dictionaries) *(publishing-project.rivendellweb.net)*
  > This is particularly useful for files that change incrementally, such as &lt;strong&gt;HTML, CSS, WASM and JavaScript files in web applications&lt;/strong&gt;.
- [Shared Dictionaries: compression that keeps up with the agentic web \| Cloudflare Blog](https://blog.cloudflare.com/shared-dictionaries) *(blog.cloudflare.com · 2026-09-23T14:39:24)*
  > After a while it became clear that adoption wasn’t ready, so in 2017 Chrome (the only browser supporting at the time) &lt;strong&gt;unshipped it&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17600.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 30 Sep 2026 08:12:32 -0700 Look...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17632.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Thu, 01 Oct 2026 04:16:49 -0700 Sorry,...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17666.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Wed, 07 Oct 2026 08:18:27 -0700 ...
- [testing/web-platform/tests/fetch/compression-dictionary - mozsearch](https://searchfox.org/firefox-main/source/testing/web-platform/tests/fetch/compression-dictionary) *(searchfox.org)*
  > firefox-main · /testing/web-platform/tests/fetch/&lt;strong&gt;compression-dictionary&lt;/strong&gt; · Navigation · Enable keyboard shortcuts · This page was generated by Searchfox: source code repository…
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17634.html) *(mail-archive.com)*
  > https://wpt.fyi/results/fetch/&lt;strong&gt;compression-dictionary&lt;/strong&gt;/fetch-&lt;strong&gt;destination&lt;/strong&gt;.tentative.https.html… Frédéric Wang Nélar Thu, 01 Oct 2026 05:09:17 -0700

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:10 -0700 \*Contact ema...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:17:41 -070...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 2026 08:09:27 -0700 Ca...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17661.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11620`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Alex Russell Wed, 07 Oct 2026 08:08:36 -0700 LGT...

## 📚 Platform Documentation & Specifications

- [Update documentation for compression dictionary transport · Issue #875 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/875) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary) *(developer.mozilla.org)*
- [Compression Dictionary Transport - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Compression_dictionary_transport) *(developer.mozilla.org)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [content/files/en-us/web/http/guides/compression\_dictionary\_transport/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/guides/compression_dictionary_transport/index.md?plain=1) *(github.com)*
- [GitHub - marco-prontera/compression-dictionary-toolkit · GitHub](https://github.com/marco-prontera/compression-dictionary-toolkit) *(github.com)*
- [compression-dictionary-transport/examples.md at main · WICG/compression-dictionary-transport · GitHub](https://github.com/WICG/compression-dictionary-transport/blob/main/examples.md) *(github.com)*
- [Compression in HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Compression) *(developer.mozilla.org)*
- [Compression Dictionary Transport - Glossary - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Glossary/Compression_dictionary_transport) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **31 verified relevant**
  - `"chromestatus.com/feature/4895435813683200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/whatwg/html/pull/11620" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Compression dictionary transport Updates" API` — *Core feature API query* (8 returned)
  - `"Compression dictionary transport Updates" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"compression-dictionary" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Compression dictionary transport Updates" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Compression dictionary transport Updates" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"compression-dictionary" transport tutorial OR guide` — *Find developer guides and tutorials explaining how to use compression dictionary transport and link prefetching.* (8 returned)
  - `"rel=compression-dictionary" crossorigin OR referrerpolicy OR destination` — *Search for Web API code snippets and HTML markup featuring rel=compression-dictionary attributes and fetch rules.* (8 returned)
  - `"compression-dictionary" Chromium OR Firefox OR WebKit support` — *Track cross-browser adoption, Intent to Ship announcements, and browser vendor status for compression dictionary transport.* (8 returned)
  - `"Compression Dictionary Transport" site:github.com OR site:w3c.github.io` — *Discover specification discussions, standards pull requests, and web performance working group issues.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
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
