# Add javascriptURLs option to SanitizerConfig and Sanitizer

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

### Motivation

Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

## Ecosystem Status

- **Momentum:** Emerging (+10 points since 2026-11-09; footprint 265 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The addition of the \`javascriptURLs\` option to \`SanitizerConfig\` and \`Sanitizer\` regularizes how navigation \`javascript:\` URLs are sanitized by replacing implicit method side-effects with explicit configuration. Standardized in the WHATWG HTML standard, the option defaults to \`false\` to preserve XSS-safe security baseline defaults while giving developers explicit control over unsafe rendering flows. Browser vendors share strong consensus on this API refinement, consolidating the platform's native HTML sanitization capabilities.

### Recommendations
- Actionable Advice: Development teams should embrace native \`setHTML()\` methods while relying on the default secure configuration (\`javascriptURLs: false\`) for untrusted HTML insertion. When working with custom Sanitizer instances or \`setHTMLUnsafe()\`, teams should explicitly set \`javascriptURLs\` and maintain feature-detection or DOMPurify fallback policies for legacy browser engines.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed]

## 📰 Ecosystem Blogs & Articles

- [alfy.blog](https://alfy.blog/2026/05/07/html-sanitizer-api.html) *(alfy.blog)*
  > Conversely, "unsafe" methods (like \`setHTMLUnsafe()\`) omitted this check entirely \*\*Articles:\*\* \*Two Bypasses for Chrome's Sanitizer API (Searchlight Cyber)\* & \*The HTML Sanitizer API (Ahmad Alfy)\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157/add-javascripturls-option-to-sanitizerconfig-and-sanitizer/conformance) *(chrome-platform-showcase.com)*
  > Defaults to \`false\` (disallowing \`javascript:\` URLs by default to ensure XSS safety) Added mutation methods like \`Sanitizer.prototype.setJavascriptURLs()\` to the API instance
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/sanitize-untrusted-html) *(developer.chrome.com)*
  > \*\*Article / Entry:\*\* \*Add javascriptURLs option to SanitizerConfig and Sanitizer\* & \*Sanitizing Untrusted HTML (Modern Web Guidance)\* Chrome’s \*Modern Web Guidance\* articles emphasize how developers can construct custom \`Sanitizer\` configurations to ...
- [slcyber.io](https://www.slcyber.io/research/two-bypasses-for-chromes-sanitizer-api) *(slcyber.io)*
  > \*\*Articles:\*\* \*Two Bypasses for Chrome's Sanitizer API (Searchlight Cyber)\* & \*The HTML Sanitizer API (Ahmad Alfy)\* \*\*Discussion:\*\* Web security researchers and developer blogs highlight why explicit URL control in the Sanitizer API is critical
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 2026 09:12:00...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 Oct 2026 0...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' via blink-d...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17813.html) *(mail-archive.com)*
  > Alex Russell Wed, 21 Oct 2026 08:15:15 -0700 Ok, so let&#x27;s update the bits in the Intent. As for Worker parsing, yes, we&#x27;re all aware. Still needs progress = )
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17939.html) *(mail-archive.com)*
  > Thanks all! The WebKit standards position request can be found here, &lt;strong&gt;https://github.com/WebKit/standards-positions/issues/738, and was swiftly&lt;/strong&gt; answered…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17814.html) *(mail-archive.com)*
  > …shipping, so there&#x27;s no risk here of filing &lt;strong&gt;Mozilla is already shipping this so we can change Gecko chrome status&lt;/strong&gt; to &quot;shipping&quot;.
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17778.html) *(mail-archive.com)*
  > …Can we request a signal please? Are you sure? &lt;strong&gt;WebKit has not implemented the underlying feature&lt;/strong&gt; (Sanitizer API, position here &lt;https://github.com/WebKit/standards-positions/issues/86&gt;)…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17782.html) *(mail-archive.com)*
  > &lt;strong&gt;Mozilla is already shipping this so we can change Gecko chrome status&lt;/strong&gt; to &quot;shipping&quot;. As for the specific API, it&#x27;s good to see, but I can&#x27;t help wonder when this will be available from…
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17766.html) *(mail-archive.com)*
  > Finch feature name /No information provided/ Is this just omitted? SanitizerJavascriptURLs &lt;strong&gt;All items are also updated directly in Chromestatus&lt;/strong&gt;.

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

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/SanitizerConfig) *(developer.mozilla.org)*
- [Sanitizer: Document the \`javascriptURL\` option · Issue #862 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/862) *(github.com)*
- [Sanitizer: Sanitizer() constructor - Web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Sanitizer/Sanitizer) *(developer.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)*
- [Document Sanitizer javascriptURLs and setJavascriptURLs() by pepelsbey · Pull Request #46111 · mdn/content · GitHub](https://github.com/mdn/content/pull/46111) *(github.com)*
- [wpt/sanitizer-api/sanitizer-javascript-url.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/sanitizer-api/sanitizer-javascript-url.html) *(github.com)*
- [Fx158: Sanitizer javascriptURLs option and setJavascriptURLs() by pepelsbey · Pull Request #46110 · mdn/content · GitHub](https://github.com/mdn/content/pull/46110) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 49 result(s) found across 11 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/5169798320357376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"github.com/whatwg/html/pull/12898" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" API` — *Core feature API query* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR ":-urls" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SanitizerConfig" "javascriptURLs" OR "Sanitizer" "javascriptURLs"` — *Find developer guides and blog posts explaining how to configure the javascriptURLs option in the HTML Sanitizer API.* (8 returned)
  - `"javascriptURLs" "SanitizerConfig" OR "Sanitizer"` — *Locate JavaScript code examples and WebIDL definitions using javascriptURLs in Sanitizer API configuration.* (8 returned)
  - `site:github.com/whatwg/html "javascriptURLs" OR "SanitizerConfig"` — *Discover WHATWG spec discussions, issues, and pull requests regarding javascript: URL sanitization options.* (3 returned)
  - `"javascriptURLs" "Sanitizer" Chrome OR Firefox OR Safari OR "Intent to Ship"` — *Track browser vendor implementation status, intent-to-ship announcements, and release notes for this Sanitizer API update.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5169798320357376)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5169798320357376)
- [Specification](https://github.com/whatwg/html/pull/12898)
