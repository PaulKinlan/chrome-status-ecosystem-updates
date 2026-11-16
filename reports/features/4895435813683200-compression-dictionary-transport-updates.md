# Compression dictionary transport Updates

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

When fetching rel=compression-dictionary links:  - Use "compression-dictionary" as request destination. - Properly set request's mode, credentials, referrer and referrerpolicy. - Take into account crossorigin and referrer attributes form &lt;link rel="compression-dictionary"&gt;.

### Motivation

Compression Dictionary Transport was shipped in Chromium 130. Recently Mozilla and Igalia worked on some implementation in Firefox and WebKit, quite a bunch of tests have been added and the spec has been updated. This intent to ship is to catch up with the latest changes.

## Ecosystem Status

- **Momentum:** High (+220 points since 2026-10-19; footprint 350 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** Compression Dictionary Transport enables browsers to reuse cached assets or dedicated dictionary files as custom compression dictionaries, reducing differential JavaScript, CSS, and HTML payload sizes by 60% to 90% via Brotli (\`dcb\`) and Zstandard (\`dcz\`) encodings. Chrome 156 updates its implementation to align with refined WHATWG HTML and Fetch standards created in collaboration with Mozilla and Igalia, standardizing the \`compression-dictionary\` request destination and link attribute handling. Ecosystem support is strong, with cross-vendor consensus and growing backend tooling making it one of the most impactful modern web performance features.

### Recommendations
- Actionable Advice: Web engineering teams should adopt Compression Dictionary Transport today via progressive enhancement, as non-supporting clients automatically fall back to standard Brotli, Zstandard, or Gzip compression. Teams managing large web applications should start serving \`Use-As-Dictionary\` headers or \`&lt;link rel="compression-dictionary"&gt;\` tags on main bundles to deliver instant bandwidth savings to Chromium users while Gecko and WebKit complete their implementations.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`compression-dictionary-transport`](https://webstatus.dev/features/compression-dictionary-transport), shared with 3 other ChromeStatus features*

- Results of the web-features group `compression-dictionary-transport` on [wpt.fyi](https://wpt.fyi/results?q=feature:compression-dictionary-transport) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.13% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/315))

## 📰 Ecosystem Blogs & Articles

- [Compression Dictionary Transport in Chrome 156: Ship Only the Diff of Your JavaScript \| Trade Assistance LLC](https://trade-assistance.com/blog/compression-dictionary-transport-delta-updates-chrome-156) *(trade-assistance.com)*
  > By using Brotli (\`dcb\`) or Zstandard (\`dcz\`) dictionary encodings, servers can send only the incremental diff of updated JavaScript, CSS, or HTML bundles rather than re-downloading entire files \*\*"Compression Dictionary Transport: Ship Only the Diff ...
- [Dictionary Compression is finally here, and it's ridiculously good](https://httptoolkit.com/blog/dictionary-compression-performance-zstd-brotli) *(httptoolkit.com)*
  > By using Brotli (\`dcb\`) or Zstandard (\`dcz\`) dictionary encodings, servers can send only the incremental diff of updated JavaScript, CSS, or HTML bundles rather than re-downloading entire files Following initial shipping in Chromium 130, this update ...
- [Chrome Platform Status](https://chromestatus.com/feature/4895435813683200?gate=6512785272995840) *(chromestatus.com)*
  > Chrome Platform Status
- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:10 -0700 \*Contact emails\* \[emai...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 2026 08:09:27 -0700 Can you tick...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:17:41 -0700 \*&gt; Speci...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17661.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Alex Russell Wed, 07 Oct 2026 08:08:36 -0700 LGTM1 conting...
- [Microsoft Edge 156 web platform release notes (Oct. 22, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/156) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > Compression Dictionary Transport at MDN. &lt;strong&gt;rel=&quot;compression-dictionary&quot; HTML attribute value at MDN&lt;/strong&gt;. For new data stores, Microsoft Edge now uses SQLite instead of the IndexedDB API, as the underlying storage engine on the ba...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;Use &quot;compression-dictionary&quot; as request destination&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17602.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Patrick Meenan Wed, 30 Sep 2026 08:22:38 -0700 FWIW, the a...
- [The Ultimate Guide to Shared Compression Dictionaries \| DebugBear](https://www.debugbear.com/blog/shared-compression-dictionaries) *(debugbear.com · 2025-10-19T21:18:48)*
  > As communication between the browser ... IETF draft defines a new link type for shared compression dictionaries: &lt;strong&gt;rel=&quot;compression-dictionary&quot;.&lt;/strong&gt;...
- [Compression Dictionaries: Cut JS 80% \| Web Perf Clinic](https://webperfclinic.com/article/compression-dictionaries-transport-cut-javascript-payload-2026) *(webperfclinic.com · 2026-06-02T00:52:10)*
  > Compression Dictionaries Transport &lt;strong&gt;lets the browser nominate a previously-fetched resource as a dictionary for future requests&lt;/strong&gt;. Subsequent responses are then compressed as deltas against that dictionary.
- [Compression Dictionaries: Ship Only the Diff When Your Bundle Changes - DEV Community](https://dev.to/grimicorn/compression-dictionaries-ship-only-the-diff-when-your-bundle-changes-2dmf) *(dev.to · 2026-09-28T10:12:46)*
  > &lt;strong&gt;Start with your largest versioned JavaScript bundle, precompress one delta per release, and measure transfer size in DevTools on a repeat visit&lt;/strong&gt;. The MDN guide to compression dictionary transport and the Chrome team&#x27;s write-up co...
- [Using Compression Dictionaries - The Publishing Project](https://publishing-project.rivendellweb.net/using-compression-dictionaries) *(publishing-project.rivendellweb.net)*
  > We will look at how compression dictionaries work in the context of web application static assets, such as HTML, CSS, JavaScript, and WASM files using a compression dictionary for jQuery both on Netlify and the Apache HTTP server.
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17600.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 30 Sep 2026 08:12:32 -0700 Look...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17632.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Thu, 01 Oct 2026 04:16:49 -0700 Sorry,...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17666.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; - Regarding the &quot;compression-dictionary&quot; string, typical way of &gt;&gt;&gt; triggering a dictionary load is via the link element / header and the &gt;&gt;&gt; destination string is only set when the fetch request ...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17662.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; - Regarding the &quot;compression-dictionary&quot; string, typical way of &gt;&gt; triggering a dictionary load is via the link element / header and the &gt;&gt; destination string is only set when the fetch request is created, with...
- [RFC 9842: Compression Dictionary Transport](https://www.rfc-editor.org/rfc/rfc9842.html) *(rfc-editor.org)*
  > The &quot;compression-dictionary&quot; link relation type &lt;strong&gt;indicates that fetching and caching the specified resource is likely to be beneficial for future requests&lt;/strong&gt;.
- [- Pike Programming Language](http://pike.lysator.liu.se/docs/ietf/rfc/98/rfc9842.xml) *(pike.lysator.liu.se)*
  > IANA has added the following entry to the &quot;Link Relation Types&quot; registry maintained at &lt;https://www.iana.org/assignments/link- relations/&gt;: Relation Name: compression-dictionary Description: Refers to a compression dictionary used for...
- [RFC 9842 Compression Dictionary Transport Abstract](https://www.rfc-editor.org/rfc/rfc9842.pdf) *(rfc-editor.org)*
  > has a dictionary available to use for compression. The &quot;Available-Dictionary&quot; request header is a Structured Field ... Let DEST be the value of &quot;match-dest&quot; for the given dictionary. &lt;strong&gt;Let REQUEST\_DEST be the value of the de...
- [RFC 9842 - Compression Dictionary Transport](https://datatracker.ietf.org/doc/rfc9842) *(datatracker.ietf.org)*
  > The &quot;compression-dictionary&quot; link relation type &lt;strong&gt;indicates that fetching and caching the specified resource is likely to be beneficial for future requests&lt;/strong&gt;. The response to some of those future requests likely have the abilit...
- [draft-ietf-httpbis-compression-dictionary-10](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-compression-dictionary-10) *(datatracker.ietf.org · 2024-08-14T00:00:00)*
  > The &#x27;compression-dictionary&#x27; link relation type &lt;strong&gt;indicates that fetching and caching the specified resource is likely to be beneficial for future requests&lt;/strong&gt;.
- [draft-ietf-httpbis-compression-dictionary-13](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-compression-dictionary-13) *(datatracker.ietf.org)*
  > The &#x27;compression-dictionary&#x27; link relation type &lt;strong&gt;indicates that fetching and caching the specified resource is likely to be beneficial for future requests&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17634.html) *(mail-archive.com)*
  > Note that these WPT tests are for compression dictionary transport in general. This has been implemented in Firefox (https://bugzilla.mozilla.org/show\_bug.cgi?id=1882979) and WebKit (https://bugs.webkit.org/show\_bug.cgi?id=295249) recently, after RFC...
- [Intent to Ship: Compression dictionary transport with Shared Brotli and Shared Zstandard](https://groups.google.com/a/chromium.org/g/blink-dev/c/MuaRf28nExk) *(groups.google.com)*
  > This feature &lt;strong&gt;adds support for using designated previous responses, as an external dictionary for Brotli- or Zstandard-compressing HTTP responses&lt;/strong&gt;. Enterprises might experience potential compatibility issues with enterprise network inf...
- [Intent to Experiment: Compression dictionary transport with Shared Brotli](https://groups.google.com/a/chromium.org/g/blink-dev/c/NgH-BeYO72E) *(groups.google.com)*
  > This feature adds support for using designated previous responses, as an external dictionary for Brotli-compressing HTTP responses · Interoperability and Compatibility risk are low. &lt;strong&gt;This feature introduces a new compression method for transpo...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17496.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Compression dictionary transport Updates Frédéric Wang Nélar Fri, 18 Sep 2026 10:16:10 -0700 \*Contact ema...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17528.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Yoav Weiss (@Shopify) Wed, 23 Sep 2026 08:09:27 -0700 Ca...
- [\[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17502.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4895435813683200`)*
  > \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates 'Dan Clark' via blink-dev Mon, 21 Sep 2026 11:17:41 -070...
- [Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates](http://www.mail-archive.com/blink-dev@chromium.org/msg17661.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11620`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Compression dictionary transport Updates Alex Russell Wed, 07 Oct 2026 08:08:36 -0700 LGT...

## 📚 Platform Documentation & Specifications

- [rel="compression-dictionary" - HTML - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary) *(developer.mozilla.org)*
- [edge-developer/microsoft-edge/web-platform/release-notes/156.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/156.md) *(github.com)*
- [content/files/en-us/web/http/guides/compression\_dictionary\_transport/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/guides/compression_dictionary_transport/index.md?plain=1) *(github.com)*
- [content/files/en-us/web/html/reference/attributes/rel/compression-dictionary/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/html/reference/attributes/rel/compression-dictionary/index.md?plain=1) *(github.com)*
- [1882979 - \[meta\] Compression Dictionary Transport](https://bugzilla.mozilla.org/show_bug.cgi?id=1882979) *(bugzilla.mozilla.org)*
- [2003541 - Ship Compression Dictionaries to release](https://bugzilla.mozilla.org/show_bug.cgi?id=2003541) *(bugzilla.mozilla.org)*
- [2010739 - Disable Compression Dictionaries in 147+](https://bugzilla.mozilla.org/show_bug.cgi?id=2010739) *(bugzilla.mozilla.org)*
- [Compression Dictionary Transport](https://developer.mozilla.org/en-US/docs/Glossary/Compression_dictionary_transport) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 11 planned queries — **33 verified relevant**
  - `"chromestatus.com/feature/4895435813683200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/whatwg/html/pull/11620" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Compression dictionary transport Updates" API` — *Core feature API query* (8 returned)
  - `"Compression dictionary transport Updates" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"compression-dictionary" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Compression dictionary transport Updates" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Compression dictionary transport Updates" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"compression-dictionary" "rel=compression-dictionary" tutorial OR guide OR web.dev` — *Discovers developer tutorials, practical guides, and web.dev articles covering shared compression dictionary transport.* (8 returned)
  - `"compression-dictionary" "request destination" OR "<link rel=\"compression-dictionary\">"` — *Finds code snippets, HTML element usage, and spec-compliant fetch request handling for compression dictionaries.* (8 returned)
  - `"Compression Dictionary Transport" "Intent to Ship" OR Firefox OR WebKit OR Chromium` — *Tracks cross-browser implementation announcements and adoption updates across Chromium, Firefox, and WebKit.* (8 returned)
  - `"compression-dictionary" site:github.com/whatwg/html OR site:bugs.chromium.org OR site:bugzilla.mozilla.org` — *Searches for web standard discussions, browser engine bug trackers, and spec PR reviews regarding compression dictionary updates.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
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
