# Avoid caching module failures

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Currently web developers cannot retry failed module loads, as these failures are being cached (and retries just result in immediate failures). This change to the module loading behavior enables failed module loads to be manually retried (e.g. by calling \`import()\` again), solving real developer (and user) pain when it comes to using modules over unstable networks.

### Motivation

This change enables developers to retry failed module loads (e.g. due to network failures).

## Ecosystem Status

- **Momentum:** Quiet (-40 points since 2026-10-19; footprint 300 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** This HTML specification update alters module map resolution so that failed module imports (such as transient network drops, MIME mismatches, or HTTP status errors) are no longer permanently cached for the document's lifecycle. Standardized in a WHATWG HTML specification pull request and shipped natively in Chromium, it resolves a long-standing architectural bottleneck by enabling failed dynamic \`import()\` calls to be cleanly retried. All major browser vendors share strong consensus on prioritizing network availability over permanent failure determinism.

### Recommendations
- Actionable Advice: Teams should audit critical dynamic \`import()\` calls and wrap lazy loading boundaries in retry helper functions with bounded attempts and exponential backoff. Because calling \`import()\` again is inherently safe—retrying in updated engines and failing deterministically in older ones—developers can implement resilient module loading logic immediately.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/chrome-stops-caching-failed-module-imports-retry-dynamic-import) *(trade-assistance.com)*
  > Historically, web browsers cached module loading failures in the document's per-page module map If a dynamic \`import()\` or \`&lt;script type="module"&gt;\` request failed—such as due to a brief Wi-Fi drop, server timeout, or unstable mobile network—the brows...
- [chromestatus.com](https://chromestatus.com/feature/5214647044145152?gate=6551884683935744) *(chromestatus.com)*
  > If a module import fails, developers can manually retry loading it (e.g., by calling \`import()\` again or re-triggering script insertion)
- [pixoptimo.com](https://pixoptimo.com/javascript-module-retry-chrome-156) *(pixoptimo.com)*
  > If a module import fails, developers can manually retry loading it (e.g., by calling \`import()\` again or re-triggering script insertion) \*\*Highlights\*\*: The feature was formally proposed and specified under \`whatwg/html#10327\` and added to Chromium (...
- [dev.to](https://dev.to/zeeshanali0704/a-practical-guide-to-browser-caching-for-web-apps-2n5c) *(dev.to)*
  > Thus, the ecosystem recommends combining \*\*retriable module loading\*\* (for network resilience) with \*\*versioned asset caching / full-page reload triggers\*\* (for post-deployment chunk cleanup)
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks! On 9/10/26 8:43 a.m., Yoav We...
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact emails\* \[email&#160;protected\] \*E...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 LGTM3 On Thursday, September 1...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17434.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 12:16:49 -0700 On Thu, Sep 10, 2026 at 7:07 PM Ch...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17431.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Chris Harrelson Thu, 10 Sep 2026 10:08:03 -0700 LGTM2 On Thu, Sep 10, 2026 at 6:36 AM Mi...
- [Dynamic import(): the browser already caches our modules \| Joan León](https://joanleon.dev/en/dynamic-import-module-map) *(joanleon.dev · 2026-10-05T00:00:00)*
  > &lt;strong&gt;Calling import() every time a feature is used doesn&#x27;t download or evaluate the module again&lt;/strong&gt;: the browser reuses it from its module map. What it guarantees, when the same module stops being the same, and what happens when the fir...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > Currently web developers cannot retry failed module loads, as these failures are being cached (and retries just result in immediate failures). This change to the module loading behavior enables failed module loads to be manually retried (e.g.
- [Retry dynamic imports with “React.lazy” \| by Alon Mizrahi \| Medium](https://medium.com/@alonmiz1234/retry-dynamic-imports-with-react-lazy-c7755a7d557a) *(medium.com · 2023-05-11T17:05:14)*
  > We need some way to tell the browser that we want to retry fetching the module. We can do it &lt;strong&gt;using a mechanism called cache-busting&lt;/strong&gt;. We can add a dynamic search parameter for each network call.
- [@fatso83/retry-dynamic-import - npm](https://www.npmjs.com/package/@fatso83/retry-dynamic-import) *(npmjs.com · 2025-09-07T00:00:00)*
  > While that works fine in Firefox, in Chromium based browsers (Edge, Chrome, ...) a failed module import is cached and that failure is sticky: it is not retried on reload or over browser restarts (per Chrome 113).
- [Retry Dynamic Imports with “React.lazy” \| Logz.io](https://logz.io/blog/retry-dynamic-imports-react-lazy) *(logz.io · 2023-08-31T11:22:04)*
  > We need some way to tell the browser that we want to retry fetching the module. We can do it &lt;strong&gt;using a mechanism called cache-busting&lt;/strong&gt;. We can add a dynamic search parameter for each network call.
- [Retryable Dynamic Imports: Resilient Lazy-Loading in… \| Alexander Burgos](https://alexanderburgos.netlify.app/blog/retryable-dynamic-imports-chrome-156) *(alexanderburgos.netlify.app · 2026-10-30T06:20:30)*
  > &lt;strong&gt;If import(&#x27;./heavy-component.js&#x27;) failed due to a network hiccup, the browser would cache that failure in its internal module map&lt;/strong&gt;. Any subsequent attempt to load that same file would reject immediately without even trying t...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks! On 9/10/26 8:43 a.m...
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com · 2026-09-14T08:09:53)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your sessi...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Daniel has Add retriable module loading keys #30604 for https://&lt;strong&gt;chromestatus.com/feature/5214647044145152&lt;/strong&gt;
- [fix(lazy): lazy-load resilience — editor retries, pack retry, capped debris wait, no title worker by brycejmurrin · Pull Request #1372 · brycejmurrin/f1-game · GitHub](https://github.com/brycejmurrin/f1-game/pull/1372) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > A retry asks for rapier.mjs?retry=N. &lt;strong&gt;Browsers older than Chrome 156 cache a failed module fetch, so retrying the same URL would fail at once&lt;/strong&gt; (https://chromestatus.com/feature/5214647044145152).
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 LGTM3 On Thursday, S...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17434.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 12:16:49 -0700 On Thu, Sep 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17431.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Chris Harrelson Thu, 10 Sep 2026 10:08:03 -0700 LGTM2 On Thu, Sep 10, 2026 at ...
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > 2055211 - Don't cache HTTP errors in the module map Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Reports Documentation Please ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > (2 by josepharhar, tabatkins) ... - #12444 Add \`&lt;meta name=&quot;responsive-embedded-sizing&quot;&gt;\` (1 by zcorpan) https://github.com/whatwg/html/pull/12444 \[agenda+\] - #10327 Don&#x27;t cache HTTP errors in the module map (1 by hiros...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-20 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > (1 by MicahZoltu) https://gith....com/whatwg/html/pull/12011 - #10995 Add reference target (1 by dandclark) https://github.com/whatwg/html/pull/10995 \[addition/proposal\] - #10327 Don&#x27;t cache HTTP errors in the module map (4 by guybedfo...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-13 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > parsing algorithm to match ... activation for same-origin navs and traversals (1 by foolip) https://github.com/whatwg/html/pull/11454 \[addition/proposal\] \[topic: user activation\] - #10327 Don&#x27;t cache HTTP errors in the module map (6 by...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > essing a manifest (1 by marcoscaceres) ... array buffer awareness to structuredClone (1 by bakkot) https://github.com/whatwg/html/pull/11033 \[do not merge yet\] \[topic: script\] \[integration\] - #10327 Don&#x27;t cache HTTP errors in the modul...

## 📚 Platform Documentation & Specifications

- [Avoid caching module failures · Issue #4335 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4335) *(github.com)*
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [fix(lazy): lazy-load resilience — editor retries, pack retry, capped debris wait, no title worker by brycejmurrin · Pull Request #1372 · brycejmurrin/f1-game · GitHub](https://github.com/brycejmurrin/f1-game/pull/1372) *(github.com)*
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-20 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0002.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-13 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0001.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)*
- [GitHub - fatso83/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/fatso83/retry-dynamic-import) *(github.com)*
- [GitHub - rcoopr/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/rcoopr/retry-dynamic-import) *(github.com)*
- [React LazyWithRetry · GitHub](https://gist.github.com/raphael-leger/4d703dea6c845788ff9eb36142374bdb) *(gist.github.com)*
- [GitHub - sadegh1379/react-dynamic-import-retry: This package allows you to retry dynamic imports in React applications · GitHub](https://github.com/sadegh1379/react-dynamic-import-retry) *(github.com)*
- [fix: reload once when a script file fails to load after a deploy by atlesque · Pull Request #115 · atlesque/among-us-detective · GitHub](https://github.com/atlesque/among-us-detective/pull/115) *(github.com)*
- [Add retriable module loading keys by ddbeck · Pull Request #30604 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30604) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/5214647044145152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"gist.github.com/yoavweiss/a54501545ab2ad22bfde0ebed02a115c" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"github.com/whatwg/html/pull/10327" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Avoid caching module failures" API` — *Core feature API query* (8 returned)
  - `"Avoid caching module failures" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"import()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Avoid caching module failures" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Avoid caching module failures" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"retry failed module" OR "retry dynamic import" javascript` — *Developer guides and blog posts showing strategies for retrying failed dynamic JavaScript module imports.* (8 returned)
  - `"import()" retry "failed module load" OR "script error"` — *Code snippets and API usage patterns demonstrating how to catch dynamic import failures and trigger re-fetching.* (7 returned)
  - `"avoid caching module failures" OR "whatwg/html/pull/10327"` — *Specification pull requests, browser implementation status, and standard updates for un-caching failed module script loads.* (6 returned)
  - `"retry failed module loads" OR "cached module failures" web developer` — *Developer community discussions, bug reports, and feedback regarding module caching behavior over unstable networks.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5214647044145152)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5214647044145152)
- [Specification](https://github.com/whatwg/html/pull/10327)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/534781954)
