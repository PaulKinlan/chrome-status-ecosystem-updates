# Add javascriptURLs option to SanitizerConfig and Sanitizer

> **Report Week:** 2026-W49 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

https://github.com/whatwg/html/pull/12898  Sanitizer API also sanitizes javascript:-URLs, when they are used for navigation. This was originally done as a side effect of any "safe" method that uses Sanitizer, and omittted for any "unsafe" method. The HTML standard recently regularized this and made this a developer-selectable option, instead of a side-effect of a particular method.  Behaviour when the option is not used remains the same.

### Motivation

Previously, Sanitizer API already supported sanitizing javascript:-URLs, but only for "safe" methods. This was awkward if users wanted to use the "unsafe" methods for some reason, but still wanted javascript:-URLs removed.  Further discussion on: https://github.com/whatwg/html/issues/12686 https://github.com/whatwg/html/pull/12898

## Ecosystem Status

- **Momentum:** Moderate (+140 points since 2026-11-02; footprint 325 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The addition of the explicit \`javascriptURLs\` configuration option to \`SanitizerConfig\` regularizes \`javascript:\` navigation URL handling across both safe and unsafe Sanitizer API methods. Moving from implicit method-level side-effects to a developer-selectable property gives applications fine-grained control without breaking backward compatibility. The updated specification enjoys strong cross-engine consensus and is rolling out across major browser engines.

### Recommendations
- Actionable Advice: Development teams using custom \`Sanitizer\` configurations should explicitly set \`javascriptURLs: false\` when using unsafe methods if script navigation removal is required. For standard HTML insertion, relying on native safe methods like \`Element.setHTML()\` remains the simplest and safest default.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @annevk: "Yeah this is fine. I'm going to duplicate this into our existing Sanitizer API issue as I don't think this needs its own dashboard entry, but I apprec..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Add javascriptURLs option to SanitizerConfig](https://github.com/WebKit/standards-positions/issues/738) [closed]

## 📰 Ecosystem Blogs & Articles

- [microsoft.com](https://learn.microsoft.com/th-th/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com)*
  > \*\*The Problem:\*\* Previously, sanitizing \`javascript:\` navigation URLs (such as \`&lt;a href="javascript:alert(1)"&gt;\`) occurred as an implicit side-effect dependent on whether a developer called a "safe" method (e.g., \`Element.setHTML()\`) or an "unsafe" me...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/security/sanitize-untrusted-html) *(developer.chrome.com)*
  > \*\*Coverage:\*\* Updated developer documentation on \`developer.chrome.com\` \*\*Key Insights:\*\* The guide contrasts safe methods (\`setHTML()\`) and unsafe methods (\`setHTMLUnsafe()\`)
- [alfy.blog](https://alfy.blog/2026/05/07/html-sanitizer-api.html) *(alfy.blog)*
  > It details how \`SanitizerConfig\` options allow fine-grained control for complex web applications (e.g., WYSIWYG editors or markdown preview engines) that need to parse custom markup structures while maintaining strict protections against \`javascript:...
- [wiztechnoz.com](https://wiztechnoz.com/category/web-development-tutorials) *(wiztechnoz.com)*
  > \*\*WizTechnoz Tutorials (\*"HTML Sanitizer javascriptURLs Tutorial"\*):\*\* Explores step-by-step implementations showing how to configure \`SanitizerConfig\` with \`{ javascriptURLs: false }\` to block unsafe links when using higher-performance or streaming ...
- [frederikbraun.de](https://frederikbraun.de/composable-sanitizers.html) *(frederikbraun.de)*
  > \*\*Frederik Braun (\*"Composing Sanitizer configurations"\*):\*\* Analyzes the internal mechanics of the Sanitizer API and \`removeUnsafe()\` The post explains how adding \`javascriptURLs\` to \`SanitizerConfig\` allows sanitizer configurations to be cleanly co...
- [zenn.dev](https://zenn.dev/cybozu_frontend/articles/web_standards_trends_202609) *(zenn.dev)*
  > \*\*Zenn / Web Standards Trends:\*\* Web platform roundups noted that standardizing \`Sanitizer.setJavascriptURLs()\` resolved key spec inconsistencies that previously blocked seamless integration between the Sanitizer API, scoped element registries, and H...
- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 2026 09:12:00...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 Oct 2026 0...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' via blink-d...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17813.html) *(mail-archive.com)*
  > It&#x27;s the highest priority request about this API that we hear from teams at MSFT, and lack of this in the Worker and Service Worker context is a constant bundle bloater. Currently workers don&#x27;t support anything related to the HTML parser. e...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17939.html) *(mail-archive.com)*
  > Thanks all! The WebKit standards position request can be found here, https://github.com/WebKit/standards-positions/issues/738, and was swiftly answered &lt;https://github.com/WebKit/standards-positions/issues/738#issuecomment-6638188575&gt; . I&#x27;...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17778.html) *(mail-archive.com)*
  > Agree with Mike that we should not extrapolate and should, instead, file requests to get them on the record. Even strong opposition won&#x27;t block us shipping, so there&#x27;s no risk here of filing · As for the specific API, it&#x27;s good to see,...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17814.html) *(mail-archive.com)*
  > LGTM1 % getting a WebKit standards position filed. On 10/21/26 11:14 a.m., Alex Russell wrote: · As for Worker parsing, yes, we&#x27;re all aware. Still needs progress = ) On Monday, October 19, 2026 at 11:28:39 AM UTC-7 Noam Rosenthal wrote: On Mon,...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17782.html) *(mail-archive.com)*
  > Mozilla is already shipping this so we can change Gecko chrome status to &quot;shipping&quot;. &gt; As for the specific API, it&#x27;s good to see, but I can&#x27;t help wonder when this &gt; will be available from Workers. It&#x27;s the highest prio...
- [Sanitizer.webidl - mozsearch](https://searchfox.org/firefox-main/source/dom/webidl/Sanitizer.webidl) *(searchfox.org)*
  > boolean javascriptURLs; }; \[Exposed=Window, Pref=&quot;dom.security.sanitizer.enabled&quot;\] interface Sanitizer { \[Throws, UseCounter\] constructor(optional (SanitizerConfig or SanitizerPresets) configuration = &quot;default&quot;); // Query configur...
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > &lt;strong&gt;The Sanitizer API now provides the javascriptURLs configuration option and the setJavascriptURLs() method&lt;/strong&gt;.
- [New to the web platform in October  \|  Blog  \|  web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > Browser Support · x · x · 158 · 18.5 · Source · Firefox 158 adds the javascriptURLs configuration option and Sanitizer.&lt;strong&gt;setJavascriptURLs() to the HTML Sanitizer API&lt;/strong&gt;, controlling whether attributes containing javascript: URLs are remo...
- [Chrome 157 Stable Release Now Available, Enables On-Device Language Detection on Android — BigGo Finance](https://finance.biggo.com/news/c21af77f-b6d9-46f8-9c5b-ab8496f0a1cd) *(finance.biggo.com · 2026-11-04T03:26:11)*
  > When using &quot;anchor-valid&quot; in anchor ... On the security front, &lt;strong&gt;a &quot;javascriptURLs&quot; option has been added to the HTML &quot;Sanitizer API,&quot; allowing developers to control the sanitization of JavaScript URLs&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17726.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Chromestatus Wed, 14 Oct 202...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17747.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Mike Taylor Thu, 15 ...
- [Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer](http://www.mail-archive.com/blink-dev@chromium.org/msg17764.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5169798320357376`)*
  > Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Add javascriptURLs option to SanitizerConfig and Sanitizer 'Daniel Vogelheim' v...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > (1 by mozfreddyb) https://gith... - 12904 (by zcorpan) https://github.com/whatwg/html/pull/12904 - 12899 (by Ms2ger) https://github.com/whatwg/html/pull/12899 - 12898 (by noamr) https://&lt;strong&gt;github.com/whatwg/html/pull/12898&lt;/strong&gt; 16 ...
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > 2068934 - Sanitizer API: javascript URL handling should be part of the config Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Rep...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12898`)*
  > shannonbooth) https://github.c... that moved document while hiding a popover stack (1 by jakearchibald) https://github.com/whatwg/html/pull/13045 \[needs tests\] - #12898 Sanitizer: &lt;strong&gt;add javascriptURLs option to SanitizerConfig and San...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/whatwg/html/issues/12686) *(github.com)*
- [github.com](https://github.com/mdn/content/issues/46132) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158) *(developer.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-07 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0000.html) *(lists.w3.org)*
- [2068934 - Sanitizer API: javascript URL handling should be part of the config](https://bugzilla.mozilla.org/show_bug.cgi?id=2068934) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)*
- [Add javascriptURLs option to SanitizerConfig · Issue #738 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/738) *(github.com)*
- [Document Sanitizer javascriptURLs and setJavascriptURLs() by pepelsbey · Pull Request #46111 · mdn/content · GitHub](https://github.com/mdn/content/pull/46111) *(github.com)*
- [Daily build 2026-11-30: re-verify five features on Chrome 158/159, fix four demo bugs, add two rigs by PaulKinlan · Pull Request #48 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/48) *(github.com)*
- [Weekly hardening: build 6 pending v157/v158 features + fix v149 container-query demos by PaulKinlan · Pull Request #24 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/24) *(github.com)*
- [content/files/en-us/mozilla/firefox/releases/158/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/mozilla/firefox/releases/158/index.md?plain=1) *(github.com)*
- [Sanitizer: Document the \`javascriptURL\` option · Issue #862 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/862) *(github.com)*
- [Fx158: Sanitizer javascriptURLs option and setJavascriptURLs() by pepelsbey · Pull Request #46110 · mdn/content · GitHub](https://github.com/mdn/content/pull/46110) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 11 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5169798320357376" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/whatwg/html/pull/12898" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" API` — *Core feature API query* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"github.com" OR ":-urls" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Add javascriptURLs option to SanitizerConfig and Sanitizer" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"SanitizerConfig" "javascriptURLs" tutorial OR guide` — *Finds developer guides and blog posts explaining how to use the javascriptURLs option in SanitizerConfig.* (8 returned)
  - `"SanitizerConfig" "javascriptURLs" code example OR WebIDL` — *Looks for JavaScript code examples and WebIDL definitions showing how javascriptURLs is configured in the Sanitizer API.* (8 returned)
  - `"javascriptURLs" "Sanitizer" browser support OR implementation` — *Tracks browser adoption and implementation status of the javascriptURLs Sanitizer option.* (8 returned)
  - `"javascriptURLs" "SanitizerConfig" site:github.com/whatwg` — *Retrieves specification discussions, issues, and PRs around javascriptURLs in HTML Sanitizer.* (1 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 3 result(s) found — **1 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5169798320357376)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5169798320357376)
- [Specification](https://github.com/whatwg/html/pull/12898)
