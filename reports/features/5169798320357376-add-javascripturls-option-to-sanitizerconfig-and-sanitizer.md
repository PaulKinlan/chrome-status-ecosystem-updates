# Add javascriptURLs option to SanitizerConfig and Sanitizer

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

### Motivation

Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

## Ecosystem Status

- **Momentum:** High (+110 points since 2026-11-16; footprint 325 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The addition of the javascriptURLs option to SanitizerConfig and Sanitizer regularizes javascript:-URL removal as an explicit, developer-configurable boolean rather than an implicit side-effect of 'safe' Sanitizer methods. Standardized in WHATWG HTML PR #12898, the option defaults to false to disallow execution-bearing URLs, aligning its ergonomics with existing configuration flags like comments and dataAttributes. Implementations have arrived in Firefox 158 and Chrome 159, marking strong two-engine alignment while broader Sanitizer API rollout across all major browsers continues.

### Recommendations
- Actionable Advice: Teams utilizing or prototyping the HTML Sanitizer API should adopt the declarative javascriptURLs configuration property where custom navigation policies are needed. However, because overall Sanitizer API support remains in Limited Availability across the baseline ecosystem—with Safari still finalizing implementation—production web applications should gate usage behind feature detection and maintain established sanitization libraries like DOMPurify as fallbacks.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed]

## Web-features Group

*group-level data: web-features [`sanitizer`](https://webstatus.dev/features/sanitizer), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `sanitizer` on [wpt.fyi](https://wpt.fyi/results?q=feature:sanitizer) (via webstatus.dev) — stable: Chrome 84.3% · Edge 84.3% · Firefox 36% · Safari 3.9%; experimental: Chrome 84.3% · Edge 84.3% · Firefox 100% · Safari 3.9%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/G0z3rgQNCnY/m/avBt8aE6AAAJ) *(groups.google.com)*
  > Recent updates across web standards, browser releases, and developer documentation highlight the addition of the \*\*\`javascriptURLs\`\*\* option to the HTML Sanitizer API via \*\*WHATWG HTML PR #12898\*\* \*\*Intent to Ship & Release:\*\* Chrome Platform Status ...
- [bahashwan.dev](https://bahashwan.dev/en/blog/sanitizer-api-javascript-urls) *(bahashwan.dev)*
  > Previously in the Sanitizer API specification, sanitizing \`javascript:\` navigation URLs (such as \`&lt;a href="javascript:..."&gt;\`) was an implicit side effect tied strictly to the method used \*\*"Safe" methods\*\* (e.g., \`Element.setHTML()\`) stripped \`javasc...
- [searchfox.org](https://searchfox.org/firefox-main/source/dom/webidl/Sanitizer.webidl) *(searchfox.org)*
  > \*\*\`SanitizerConfig.javascriptURLs\`\*\* (dictionary option) Moving it to a first-class configuration property aligned it with the existing \`comments\` and \`dataAttributes\` configuration toggles
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*October & November Updates:\*\* web.dev covered the arrival of the \`javascriptURLs\` option as it advanced across engine releases The digests highlighted Firefox 158 introducing \`SanitizerConfig.javascriptURLs\` alongside \`Sanitizer.setJavascriptURLs()...
- [web.dev](https://web.dev/blog/web-platform-11-2026) *(web.dev)*
  > \*\*October & November Updates:\*\* web.dev covered the arrival of the \`javascriptURLs\` option as it advanced across engine releases The digests highlighted Firefox 158 introducing \`SanitizerConfig.javascriptURLs\` alongside \`Sanitizer.setJavascriptURLs()...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > \*\*Intent to Ship & Release:\*\* Chrome Platform Status published the Intent to Ship for \`Add javascriptURLs option to SanitizerConfig and Sanitizer\`, noting the feature landed enabled by default in \*\*Chrome 159\*\*
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*Intent to Ship & Release:\*\* Chrome Platform Status published the Intent to Ship for \`Add javascriptURLs option to SanitizerConfig and Sanitizer\`, noting the feature landed enabled by default in \*\*Chrome 159\*\* \*\*Rapid Cross-Browser Consensus:\*\* Fire...
- [chromestatus.com](https://chromestatus.com/feature/5169798320357376/activity) *(chromestatus.com)*
  > \*\*Rapid Cross-Browser Consensus:\*\* Firefox (v158) and Chromium (v159) implemented the change almost concurrently once WHATWG PR #12898 landed, demonstrating rapid alignment on the updated HTML Sanitizer API
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 2026 09:12:00...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 Oct 2026 0...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' via blink-d...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > Now, &lt;strong&gt;removing javascript: URLs&lt;/strong&gt; is an explicit part of the sanitizer configuration, which you can use with any method.
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17939.html) *(mail-archive.com)*
  > Thanks all! The WebKit standards position request can be found here, &lt;strong&gt;https://github.com/WebKit/standards-positions/issues/738, and was swiftly&lt;/strong&gt; answered…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17778.html) *(mail-archive.com)*
  > Agree with Mike that we should not extrapolate and should, instead, file requests to get them on the record.
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17814.html) *(mail-archive.com)*
  > LGTM1 % getting a WebKit standards position filed. On 10/21/26 11:14 a.m., Alex Russell wrote: · As for Worker parsing, yes, we&#x27;re all aware.
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17817.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: Add &lt;strong&gt;javascriptURLs option to SanitizerConfig and Sanitizer&lt;/strong&gt; · Chris Harrelson Wed, 21 Oct 2026 08:20:23 -0700 · LGTM2…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17782.html) *(mail-archive.com)*
  > Mozilla is already &lt;strong&gt;shipping&lt;/strong&gt; this so we can change Gecko chrome status to &quot;shipping&quot;. &gt; As for the specific API, it&#x27;s good to see, but I can&#x27;t help wonder when this &gt; will be available from…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17766.html) *(mail-archive.com)*
  > Finch feature name /No information provided/ Is this just omitted? SanitizerJavascriptURLs &lt;strong&gt;All items are also updated directly in Chromestatus&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17768.html) *(mail-archive.com)*
  > &lt;strong&gt;WebKit&lt;/strong&gt; has not implemented the underlying feature (&lt;strong&gt;Sanitizer&lt;/strong&gt; API, position here &lt;https://github.com/WebKit/standards-positions/issues/86&gt;), so they&#x27;re unlikely to have strong opinions…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 202...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 ...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' v...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > (1 by mozfreddyb) https://gith... - 12904 (by zcorpan) https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/12904 - 12899 (by Ms2ger) https://github.com/whatwg/html/pull/12899 - 12898 (by noamr)…
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > &lt;strong&gt;When javascriptURLs is set to false, unsafe methods will remove javascript URLs from the input&lt;/strong&gt;. In Safe methods javascript URLs always be removed regardless of config.
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > &lt;strong&gt;https://github.com/whatwg/html/pull/12898&lt;/strong&gt; #12758 Add streaming HTML insertion methods (10 by annevk, noamr, zcorpan)
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-19 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > ipting mode (4 by noamr, zcorpan) ... select\] - #12922 Validate integrity metadata in module map (1 by camillelamy) https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/12922 - #12898 Sanitizer: add…

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-19 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0002.html) *(lists.w3.org)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*
- [Document Sanitizer javascriptURLs and setJavascriptURLs() by pepelsbey · Pull Request #46111 · mdn/content · GitHub](https://github.com/mdn/content/pull/46111) *(github.com)*
- [Sanitizer: Document the \`javascriptURL\` option · Issue #862 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/862) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [Fx158: Sanitizer javascriptURLs option and setJavascriptURLs() by pepelsbey · Pull Request #46110 · mdn/content · GitHub](https://github.com/mdn/content/pull/46110) *(github.com)*
- [wpt/sanitizer-api/sanitizer-javascript-url.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/sanitizer-api/sanitizer-javascript-url.html) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5169798320357376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/whatwg/html/pull/12898" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" API` — *Core feature API query* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR ":-urls" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SanitizerConfig" "javascriptURLs"` — *Discovers JavaScript code snippets, WebIDL definitions, and implementation usage of the javascriptURLs option in SanitizerConfig.* (8 returned)
  - `"Sanitizer API" "javascriptURLs" (tutorial OR guide OR example)` — *Finds developer tutorials, practical guides, and web security blog posts explaining how to configure javascript URL sanitization.* (8 returned)
  - `"Sanitizer" "javascriptURLs" ("Intent to Ship" OR "Chrome Platform Status" OR "Chromium" OR "WebKit")` — *Identifies browser implementation intent, release notes, and tracking status across Chromium, WebKit, and Firefox.* (8 returned)
  - `site:github.com/whatwg/html ("12898" OR "12686" OR "javascriptURLs")` — *Surfaces standard body discussions, spec changes, and design debates around standardizing javascriptURLs in the HTML Sanitizer API.* (1 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "sanitizer", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "sanitizer": Chrome 84.3% passing (stable)*
- **Sources cited by the AI synthesis:** 3 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5169798320357376)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5169798320357376)
- [Specification](https://github.com/whatwg/html/pull/12898)
