# Avoid caching module failures

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Currently web developers cannot retry failed module loads, as these failures are being cached (and retries just result in immediate failures). This change to the module loading behavior enables failed module loads to be manually retried (e.g. by calling \`import()\` again), solving real developer (and user) pain when it comes to using modules over unstable networks.

### Motivation

This change enables developers to retry failed module loads (e.g. due to network failures).

## Ecosystem Status

- **Momentum:** High (+150 points since 2026-11-02; footprint 340 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** This web platform change updates the WHATWG HTML standard so that failed module fetches are evicted from the browser's internal module map rather than permanently cached. Driven by strong developer demand, it allows failed dynamic imports to be retried over unstable networks without requiring full page reloads or cache-busting query parameter hacks. The feature achieves broad engine alignment, having shipped in Firefox 155, Chrome/Edge 156, and WebKit Safari Technology Preview.

### Recommendations
- Actionable Advice: Development teams should adopt simple retry wrappers around dynamic \`import()\` calls (or framework helpers like \`React.lazy()\`) to gracefully recover from transient network drops. Teams should complement this with CDN asset retention policies so old build chunks remain available during active user sessions after a production deploy.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Chrome Stops Caching Failed Module Imports: How to Build Real Retry Logic for Lazy-Loaded Code \| Trade Assistance LLC](https://trade-assistance.com/blog/chrome-stops-caching-failed-module-imports-retry-dynamic-import) *(trade-assistance.com)*
  > The \*\*"Avoid Caching Module Failures"\*\* feature addresses a long-standing issue in JavaScript module loading Historically, the HTML Standard specified that the browser's internal \*\*module map\*\* must cache every module load result
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/avoid-caching-module-failures) *(chrome-platform-showcase.com)*
  > Historically, the HTML Standard specified that the browser's internal \*\*module map\*\* must cache every module load result While this prevented duplicate network requests for successful imports, it also meant that \*\*failed module loads were permanently...
- [pixoptimo.com](https://pixoptimo.com/javascript-module-retry-chrome-156) *(pixoptimo.com)*
  > \*\*Impact:\*\* Web developers can now build natural retry mechanisms (such as calling \`import()\` again inside a user-facing retry button or an exponential backoff loop) without relying on fragile hacks \*"JavaScript Module Retry: What Chrome 156 Changes"...
- [netlify.app](https://alexanderburgos.netlify.app/blog/retryable-dynamic-imports-chrome-156) *(alexanderburgos.netlify.app)*
  > \*"Retryable Dynamic Imports: Resilient Lazy-Loading"\* (Alexander Burgos)
- [dev.to](https://dev.to/sachith1/handling-reactlazy-chunk-load-errors-after-deployment-185a) *(dev.to)*
  > \*\*The Historical Pain:\*\* Modern Single-Page Applications (SPAs) rely heavily on code-splitting via \`import()\` or \`React.lazy()\` On mobile networks, transient connection drops caused "sticky" errors (e.g., \`TypeError: Failed to fetch dynamically impor...
- [reddit.com](https://www.reddit.com/r/CodingHelp/comments/142b1vo/browser_caching_issue_when_codesplitting_failed) *(reddit.com)*
  > On mobile networks, transient connection drops caused "sticky" errors (e.g., \`TypeError: Failed to fetch dynamically imported module\`), leaving UI routes permanently blank until the user performed a hard page refresh
- [Retry dynamic imports with “React.lazy” \| by Alon Mizrahi \| Medium](https://medium.com/@alonmiz1234/retry-dynamic-imports-with-react-lazy-c7755a7d557a) *(medium.com)*
  > \*\*Obsolete Workarounds:\*\* Previously, developers had to append cache-busting query parameters (\`import(\\\`./module.js?t=\\${Date.now()}\\\`)\`) or rely on specialized open-source libraries (like \`retry-dynamic-import\`) to force the browser to bypass the m...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks! On 9/10/26 8:43 a.m., Yoav We...
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact emails\* \[email&#160;protected\] \*E...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 LGTM3 On Thursday, September 1...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17431.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Chris Harrelson Thu, 10 Sep 2026 10:08:03 -0700 LGTM2 On Thu, Sep 10, 2026 at 6:36 AM Mi...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17434.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 12:16:49 -0700 On Thu, Sep 10, 2026 at 7:07 PM Ch...
- [Dynamic import(): the browser already caches our modules \| Joan León](https://joanleon.dev/en/dynamic-import-module-map) *(joanleon.dev · 2026-10-05T00:00:00)*
  > &lt;strong&gt;Calling import() every time a feature is used doesn&#x27;t download or evaluate the module again&lt;/strong&gt;: the browser reuses it from its module map. What it guarantees, when the same module stops being the same, and what happens when the fir...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > Currently web developers cannot retry failed module loads, as these failures are being cached (and retries just result in immediate failures). This change to the module loading behavior enables failed module loads to be manually retried (e.g.
- [@fatso83/retry-dynamic-import - npm](https://www.npmjs.com/package/@fatso83/retry-dynamic-import) *(npmjs.com · 2025-09-07T00:00:00)*
  > While that works fine in Firefox, in Chromium based browsers (Edge, Chrome, ...) a failed module import is cached and that failure is sticky: it is not retried on reload or over browser restarts (per Chrome 113).
- [TypeError: Failed to fetch dynamically imported module](https://www.iloveblogs.blog/post/failed-to-fetch-dynamically-imported-module) *(iloveblogs.blog · 2026-10-15T00:00:00)*
  > -- restore the v1 chunk on the server, click again in the same tab -- retry in same tab -&gt; TypeError: Failed to fetch dynamically imported module: http://127.0.0.1:4173/assets/page-BzSjuU40.js \[server\] 200 /assets/index-Bbext02G.js \[server\] 200 /a...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/CAOmohS%2ByokAFhVf66miVAqGqqO7Scps2GwrfqH3AO%2B0N72_Qeg%40mail.gmail.com) *(groups.google.com)*
  > Intent to Ship: Avoid caching module failures Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Avoid caching module failures 218...
- [Avoid caching module failures — Chrome 156 — gendn](http://gendn.dev/v156/avoid-caching-module-failures) *(gendn.dev)*
  > Avoid caching module failures — Chrome 156 — gendn &larr; Chrome 156 reference &middot; All APIs v156 &middot; network &middot; enabled by default Avoid caching module failures Changes HTML&rsquo;s fetch a single module script algorithm so that faile...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks! On 9/10/26 8:43 a.m...
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com · 2026-09-14T08:09:53)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your sessi...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Daniel has Add retriable module loading keys #30604 for https://&lt;strong&gt;chromestatus.com/feature/5214647044145152&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 LGTM3 On Thursday, S...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17431.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Chris Harrelson Thu, 10 Sep 2026 10:08:03 -0700 LGTM2 On Thu, Sep 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17434.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 12:16:49 -0700 On Thu, Sep 10, 2026 at ...
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > 2055211 - Don't cache HTTP errors in the module map Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Reports Documentation Please ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > (2 by josepharhar, tabatkins) ... - #12444 Add \`&lt;meta name=&quot;responsive-embedded-sizing&quot;&gt;\` (1 by zcorpan) https://github.com/whatwg/html/pull/12444 \[agenda+\] - #10327 Don&#x27;t cache HTTP errors in the module map (1 by hiros...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-13 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > parsing algorithm to match ... activation for same-origin navs and traversals (1 by foolip) https://github.com/whatwg/html/pull/11454 \[addition/proposal\] \[topic: user activation\] - #10327 Don&#x27;t cache HTTP errors in the module map (6 by...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-20 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > (1 by MicahZoltu) https://gith....com/whatwg/html/pull/12011 - #10995 Add reference target (1 by dandclark) https://github.com/whatwg/html/pull/10995 \[addition/proposal\] - #10327 Don&#x27;t cache HTTP errors in the module map (4 by guybedfo...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > essing a manifest (1 by marcoscaceres) ... array buffer awareness to structuredClone (1 by bakkot) https://github.com/whatwg/html/pull/11033 \[do not merge yet\] \[topic: script\] \[integration\] - #10327 Don&#x27;t cache HTTP errors in the modul...

## 📚 Platform Documentation & Specifications

- [Avoid caching module failures · Issue #4335 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4335) *(github.com)*
- [GitHub - fatso83/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/fatso83/retry-dynamic-import) *(github.com)*
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-13 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0001.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-20 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0002.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)*
- [GitHub - rcoopr/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/rcoopr/retry-dynamic-import) *(github.com)*
- [GitHub - cj0x39e/retrying-dynamic-import: It is possible retrying “dynamic import” · GitHub](https://github.com/cj0x39e/retrying-dynamic-import) *(github.com)*
- [Don't cache HTTP errors in the module map · Issue #64517 · nodejs/node · GitHub](https://github.com/nodejs/node/issues/64517) *(github.com)*
- [Improve user expeience in mobile phone on weekplan by FaezeMashreghi · Pull Request #17 · FaezeMashreghi/Foodly-Planner · GitHub](https://github.com/FaezeMashreghi/Foodly-Planner/pull/17) *(github.com)*
- [fix(dispatch): a page chunk that fails to load shows the failed download (LEGION-259) by sjawhar-agent\[bot\] · Pull Request #1330 · sjawhar/legion · GitHub](https://github.com/sjawhar/legion/pull/1330) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #448 · Dustin4444/wpt · GitHub](https://github.com/Dustin4444/wpt/pull/448) *(github.com)*
- [fix: restore Render imports — gemini-3.6-flash + lazy-chunk warm-up by ravenslight2010 · Pull Request #81 · ravenslight2010/Production-run-calculator · GitHub](https://github.com/ravenslight2010/Production-run-calculator/pull/81) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 12 planned queries — **27 verified relevant**
  - `"chromestatus.com/feature/5214647044145152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"gist.github.com/yoavweiss/a54501545ab2ad22bfde0ebed02a115c" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"github.com/whatwg/html/pull/10327" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Avoid caching module failures" API` — *Core feature API query* (8 returned)
  - `"Avoid caching module failures" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"import()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Avoid caching module failures" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Avoid caching module failures" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `javascript retry failed "dynamic import" OR "import()"` — *Finds developer guides and blog posts explaining how to handle and retry failed dynamic module imports.* (8 returned)
  - `"module map" "failed module" retry import() WHATWG` — *Searches for technical specifications and WebIDL/HTML spec details regarding non-caching of failed module loads in the module map.* (8 returned)
  - `"avoid caching module failures" OR "retry failed module loads" browser support` — *Tracks browser vendor intent to ship, feature implementation status, and standards adoption across Chromium, Firefox, and WebKit.* (8 returned)
  - `"retry dynamic import" OR "module loading failure" site:github.com OR site:news.ycombinator.com` — *Discovers developer discussions, issue trackers, and community feedback regarding network failures during JavaScript module loads.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 6 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5214647044145152)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5214647044145152)
- [Specification](https://github.com/whatwg/html/pull/10327)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/534781954)
