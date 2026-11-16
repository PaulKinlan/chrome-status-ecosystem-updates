# Add javascriptURLs option to SanitizerConfig and Sanitizer

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

### Motivation

Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-10-19; footprint 215 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`javascriptURLs\` option regularizes how the HTML Sanitizer API handles \`javascript:\` navigation links across both safe (\`setHTML()\`) and unsafe (\`setHTMLUnsafe()\`) methods. Standardized in a WHATWG HTML specification pull request and enabled by default in Chrome 159, it converts what was previously an implicit side-effect into an explicit configuration flag defaulting to safe URL stripping. Browser vendors view this feature as a necessary refinement to ensure consistent Cross-Site Scripting (XSS) defenses across all sanitization workflows.

### Recommendations
- Actionable Advice: Development teams should rely on the secure default behavior (\`javascriptURLs: false\`) when defining \`SanitizerConfig\` objects to block executable navigation links automatically. While browser support rolls out, teams adopting custom Sanitizer configurations should pair native API calls with established fallbacks like DOMPurify or server-side sanitization.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed]

## 📰 Ecosystem Blogs & Articles

- [frederikbraun.de](https://frederikbraun.de/composable-sanitizers.html) *(frederikbraun.de)*
  > Previously in the HTML Sanitizer API, removing navigation \`javascript:\` URLs (such as \`javascript:alert(1)\` in \`href\` or \`action\` attributes) occurred implicitly as a side effect when invoking "safe" sanitization methods (such as \`Element.setHTML()\`)...
- [netlify.app](https://mdn2.netlify.app/en-us/docs/web/api/sanitizer/sanitizer) *(mdn2.netlify.app)*
  > \*\*Key Takeaway:\*\* MDN updated its \`SanitizerConfig\` dictionary specification to include \`javascriptURLs\` alongside existing boolean flags such as \`allowComments\` and \`allowCustomElements\` The documentation emphasizes that keeping \`javascriptURLs: fal...
- [wpt.fyi](https://wpt.fyi/results/sanitizer-api/sanitizer-javascript-url.html) *(wpt.fyi)*
  > \*\*Searchlight Cyber (\*Bypasses for Browser Sanitizers\*) & WPT Dashboard\*\* The standardization of \`javascriptURLs\` in WHATWG HTML PR #12898 came with dedicated Web Platform Tests (\`sanitizer-javascript-url.html\`)
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 2026 09:12:00...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' via blink-d...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 Oct 2026 0...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17939.html) *(mail-archive.com)*
  > Thanks all! The WebKit standards position request can be found here, https://github.com/WebKit/standards-positions/issues/738, and was swiftly answered &lt;https://github.com/WebKit/standards-positions/issues/738#issuecomment-6638188575&gt; . I&#x27;...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17813.html) *(mail-archive.com)*
  > It&#x27;s the highest priority request about this API that we hear from teams at MSFT, and lack of this in the Worker and Service Worker context is a constant bundle bloater. Currently workers don&#x27;t support anything related to the HTML parser. e...
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-05T00:00:00)*
  > &lt;strong&gt;The Sanitizer API now provides the javascriptURLs configuration option and the setJavascriptURLs() method&lt;/strong&gt;, to control whether javascript: URLs that are used for navigation, such as in the href attribute of an &lt;a&gt; element, are r...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17814.html) *(mail-archive.com)*
  > LGTM1 % getting a WebKit standards position filed. On 10/21/26 11:14 a.m., Alex Russell wrote: · As for Worker parsing, yes, we&#x27;re all aware. Still needs progress = ) On Monday, October 19, 2026 at 11:28:39 AM UTC-7 Noam Rosenthal wrote: On Mon,...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17778.html) *(mail-archive.com)*
  > Agree with Mike that we should not extrapolate and should, instead, file requests to get them on the record. Even strong opposition won&#x27;t block us shipping, so there&#x27;s no risk here of filing · As for the specific API, it&#x27;s good to see,...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17782.html) *(mail-archive.com)*
  > Mozilla is already shipping this so we can change Gecko chrome status to &quot;shipping&quot;. &gt; As for the specific API, it&#x27;s good to see, but I can&#x27;t help wonder when this &gt; will be available from Workers. It&#x27;s the highest prio...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 202...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' v...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > (1 by mozfreddyb) https://gith... - 12904 (by zcorpan) https://github.com/whatwg/html/pull/12904 - 12899 (by Ms2ger) https://github.com/whatwg/html/pull/12899 - 12898 (by noamr) https://&lt;strong&gt;github.com/whatwg/html/pull/12898&lt;/strong&gt; 16 ...
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > 2068934 - Sanitizer API: javascript URL handling should be part of the config Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Rep...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > shannonbooth) https://github.c... that moved document while hiding a popover stack (1 by jakearchibald) https://github.com/whatwg/html/pull/13045 \[needs tests\] - #12898 Sanitizer: &lt;strong&gt;add javascriptURLs option to SanitizerConfig and San...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [SanitizerConfig - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/SanitizerConfig) *(developer.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)*
- [Document Sanitizer javascriptURLs and setJavascriptURLs() by pepelsbey · Pull Request #46111 · mdn/content · GitHub](https://github.com/mdn/content/pull/46111) *(github.com)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*
- [Fx158: Sanitizer javascriptURLs option and setJavascriptURLs() by pepelsbey · Pull Request #46110 · mdn/content · GitHub](https://github.com/mdn/content/pull/46110) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 50 result(s) found across 11 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5169798320357376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/whatwg/html/pull/12898" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" API` — *Core feature API query* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR ":-urls" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Sanitizer API" "javascriptURLs" OR "SanitizerConfig"` — *Find developer blogs, tutorials, and guides explaining the javascriptURLs option in the HTML Sanitizer API.* (8 returned)
  - `"SanitizerConfig" "javascriptURLs"` — *Discover code snippets, API syntax, and WebIDL usages of the javascriptURLs option in SanitizerConfig.* (8 returned)
  - `"javascriptURLs" "Sanitizer" chrome OR firefox OR safari OR webkit` — *Track browser vendor implementation progress, Intent to Ship threads, and browser support updates.* (8 returned)
  - `site:github.com/whatwg/html "javascriptURLs" OR "12898" OR "12686"` — *Locate WHATWG HTML specification issue discussions and PR debates regarding configurable javascript: URL sanitization.* (1 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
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
