# Add javascriptURLs option to SanitizerConfig and Sanitizer

> **Report Week:** 2026-W51 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

### Motivation

Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

## Ecosystem Status

- **Momentum:** Moderate (+30 points since 2026-11-16; footprint 245 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The addition of the javascriptURLs option to SanitizerConfig and Sanitizer formalizes the stripping of navigation-based javascript: URLs into an explicit, developer-configurable boolean rather than an implicit side effect of safe insertion methods. The feature is enabled by default in Chrome 159, Edge 159, and Firefox 158, marking unified Blink and Gecko implementation for this specification update. While the feature represents clear standard consensus, the wider Sanitizer API group remains in Limited Availability pending full Safari adoption.

### Recommendations
- Actionable Advice: Adopt the Sanitizer API progressively by checking for native support before calling setHTML() with explicit configuration, and retain a reliable fallback like DOMPurify for non-supporting browsers. When defining custom Sanitizer configurations or using unsafe methods, leverage javascriptURLs: false (the default) to guarantee navigation vectors like javascript: links are stripped.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed]

## Web-features Group

*group-level data: web-features [`sanitizer`](https://webstatus.dev/features/sanitizer), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `sanitizer` on [wpt.fyi](https://wpt.fyi/results?q=feature:sanitizer) (via webstatus.dev) — stable: Chrome 84% · Edge 84% · Firefox 36% · Safari 4%; experimental: Chrome 84% · Edge 82% · Firefox 44% · Safari 4%

## 📰 Ecosystem Blogs & Articles

- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Previously, stripping \`javascript:\` URLs was an implicit side effect tied to whether a developer invoked a "safe" method (like \`Element.setHTML()\`) or an "unsafe" method (like \`Element.setHTMLUnsafe()\`)
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Source:\*\* \[web.dev Blog\](https://web.dev/blog) \*\*Coverage:\*\* In the monthly platform roundup, Google's web.dev team highlighted the addition of \`javascriptURLs\` alongside ongoing refinements to the Sanitizer API (such as shifting sanitization steps...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/G0z3rgQNCnY/m/avBt8aE6AAAJ) *(groups.google.com)*
  > \[Chrome Platform Status / Blink-dev Intent to Ship\](https://chromestatus.com/feature/5135041071906816) \*\*Coverage:\*\* Chromium issued an \*Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer\* targeting Chrome and Edge 159
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > \[Microsoft Edge 159 Web Platform Release Notes\](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) \*\*Coverage:\*\* Chromium issued an \*Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer\* targeting C...
- [appspot.com](https://img968-dot-cr-status.appspot.com/feature/5169798320357376) *(img968-dot-cr-status.appspot.com)*
  > \*\*Source:\*\* \[WHATWG HTML Repository\](https://github.com/whatwg/html/pull/12898)
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 2026 09:12:00...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 Oct 2026 0...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' via blink-d...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17782.html) *(mail-archive.com)*
  > Mozilla is already &lt;strong&gt;shipping&lt;/strong&gt; this so we can change Gecko chrome status to &quot;shipping&quot;. &gt; As for the specific API, it&#x27;s good to see, but I can&#x27;t help wonder when this &gt; will be available from…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17813.html) *(mail-archive.com)*
  > Ok, so let&#x27;s update the bits in the Intent. As for Worker parsing, yes, we&#x27;re all aware. Still needs progress = ) · On Monday, October 19, 2026 at 11:28:39 AM UTC-7 Noam Rosenthal wrote…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17814.html) *(mail-archive.com)*
  > LGTM1 % getting a WebKit standards position filed. On 10/21/26 11:14 a.m., Alex Russell wrote: · As for Worker parsing, yes, we&#x27;re all aware.
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17939.html) *(mail-archive.com)*
  > Thanks all! The WebKit standards position request can be found here, &lt;strong&gt;https://github.com/WebKit/standards-positions/issues/738, and was swiftly&lt;/strong&gt; answered…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17817.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: Add &lt;strong&gt;javascriptURLs option to SanitizerConfig and Sanitizer&lt;/strong&gt; · Chris Harrelson Wed, 21 Oct 2026 08:20:23 -0700 · LGTM2…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17768.html) *(mail-archive.com)*
  > &gt; On 10/14/26 12:11 p.m., Chromestatus ...i?id=2068934#c9 - can you update &gt; the chromestatus entry? &gt; Done. &gt; \*&lt;strong&gt;WebKit&lt;/strong&gt;\*: No signal &gt; &gt; Can we request a signal please? &gt; Are you sure…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17778.html) *(mail-archive.com)*
  > Best, Alex On Friday, October 16, ... - can you update &gt;&gt; the chromestatus entry? &gt;&gt; &gt; &gt; Done. &gt; &gt; &gt;&gt; \*&lt;strong&gt;WebKit&lt;/strong&gt;\*: No signal &gt;&gt; &gt;&gt; Can we request a signal please? &gt;&gt; &gt; &gt; Are you sure...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 202...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 ...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' v...
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > &lt;strong&gt;When javascriptURLs is set to false, unsafe methods will remove javascript URLs from the input&lt;/strong&gt;. In Safe methods javascript URLs always be removed regardless of config.

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158) *(developer.mozilla.org)*
- [wpt/sanitizer-api/sanitizer-javascript-url.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/sanitizer-api/sanitizer-javascript-url.html) *(github.com)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*
- [Document Sanitizer javascriptURLs and setJavascriptURLs() by pepelsbey · Pull Request #46111 · mdn/content · GitHub](https://github.com/mdn/content/pull/46111) *(github.com)*
- [Sanitizer: Document the \`javascriptURL\` option · Issue #862 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/862) *(github.com)*
- [Fx158: Sanitizer javascriptURLs option and setJavascriptURLs() by pepelsbey · Pull Request #46110 · mdn/content · GitHub](https://github.com/mdn/content/pull/46110) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 11 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/5169798320357376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/whatwg/html/pull/12898" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" API` — *Core feature API query* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR ":-urls" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SanitizerConfig" "javascriptURLs" OR "Sanitizer" "javascriptURLs"` — *Finds specific code implementations and WebIDL definitions using the javascriptURLs option in SanitizerConfig.* (8 returned)
  - `"Sanitizer API" ("javascriptURLs" OR "javascript: URLs") (tutorial OR guide OR example)` — *Searches for practical developer guides and tutorial articles explaining how to handle javascript: URLs with the Sanitizer API.* (8 returned)
  - `"whatwg/html" ("12898" OR "12686") OR "javascriptURLs" Sanitizer` — *Surfaces standard discussions, issue threads, and PR comments regarding the normalization of the javascriptURLs option.* (8 returned)
  - `"Sanitizer" "javascriptURLs" ("Intent to" OR Blink OR WebKit OR Chrome)` — *Tracks browser vendor intent-to-ship/prototype announcements, release notes, and ecosystem adoption across major rendering engines.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "sanitizer", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "sanitizer": Chrome 84% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5169798320357376)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5169798320357376)
- [Specification](https://github.com/whatwg/html/pull/12898)
