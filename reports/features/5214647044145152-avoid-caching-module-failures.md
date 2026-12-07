# Avoid caching module failures

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

Currently web developers cannot retry failed module loads, as these failures are being cached (and retries just result in immediate failures). This change to the module loading behavior enables failed module loads to be manually retried (e.g. by calling \`import()\` again), solving real developer (and user) pain when it comes to using modules over unstable networks.

### Motivation

This change enables developers to retry failed module loads (e.g. due to network failures).

## Ecosystem Status

- **Momentum:** Moderate (+110 points since 2026-11-02; footprint 300 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The 'Avoid caching module failures' specification update—adopted in WHATWG HTML pull request #10327—revises the module map loading model so that network and HTTP fetch failures are no longer permanently cached. Enabled by default starting in Chrome 156 and backed by implementation commitments in WebKit and Gecko, the change eliminates a long-standing web platform flaw where dropped connections permanently broke module loading. Developers can now programmatically retry dynamic module requests without resorting to manual URL cache-busting hacks.

### Recommendations
- Actionable Advice: Development teams should build retry logic (such as exponential backoff wrappers) around dynamic \`import()\` calls to handle transient network errors gracefully. While modern browsers handle native re-fetching out of the box, teams supporting legacy browser versions should keep lightweight fallback cache-busting parameters in place until baseline adoption catches up.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Chrome Stops Caching Failed Module Imports: How to Build Real Retry Logic for Lazy-Loaded Code \| Trade Assistance LLC](https://trade-assistance.com/blog/chrome-stops-caching-failed-module-imports-retry-dynamic-import) *(trade-assistance.com)*
  > The \*\*"Avoid caching module failures"\*\* feature represents a fundamental change to how web browsers handle JavaScript ES module fetching in the per-page \*\*module map\*\* Historically, the HTML specification dictated that all module load results—both su...
- [loaiamr.com](https://www.loaiamr.com/blog/retry-failed-dynamic-imports) *(loaiamr.com)*
  > Calling \`import('./chunk.js')\` again will issue a fresh network request \*\*Chrome / Chromium\*\*: Announced in Chrome 155 Beta and shipped stable in \*\*Chrome 156\*\*
- [Dynamic import(): the browser already caches our modules \| Joan León](https://joanleon.dev/en/dynamic-import-module-map) *(joanleon.dev)*
  > \*\*What stays cached\*\*: \*\*Module evaluation errors\*\* (runtime JavaScript syntax or execution exceptions thrown inside the module code when evaluated) remain cached to preserve execution determinism \*\*Source\*\*: \*Joan León (Web Performance Blog)\*
- [chrome.com](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > \*\*Chrome / Chromium\*\*: Announced in Chrome 155 Beta and shipped stable in \*\*Chrome 156\*\* \*\*Source\*\*: \*Chrome for Developers\* (\`developer.chrome.com\`)
- [nbellocam.dev](https://nbellocam.dev/blog/module-map-reintentos-text-modules) *(nbellocam.dev)*
  > Notes that real-world e-commerce usage—specifically data submitted by Shopify engineering—helped drive this spec proposal through WHATWG
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks! On 9/10/26 8:43 a.m., Yoav We...
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact emails\* \[email&#160;protected\] \*E...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17431.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Chris Harrelson Thu, 10 Sep 2026 10:08:03 -0700 LGTM2 On Thu, Sep 10, 2026 at 6:36 AM Mi...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 LGTM3 On Thursday, September 1...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17434.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 12:16:49 -0700 On Thu, Sep 10, 2026 at 7:07 PM Ch...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > This change to the module loading behavior enables failed module loads to be &lt;strong&gt;manually retried&lt;/strong&gt; (e.g. by calling import() again), solving…
- [Retry dynamic imports with “React.lazy” \| by Alon Mizrahi \| Medium](https://medium.com/@alonmiz1234/retry-dynamic-imports-with-react-lazy-c7755a7d557a) *(medium.com · 2023-05-11T17:05:14)*
  > &lt;strong&gt;We can do it using a mechanism called cache-busting&lt;/strong&gt;. We can add a dynamic search parameter for each network call.
- [javascript - Failed to fetch dynamically imported module - Stack Overflow](https://stackoverflow.com/questions/72376333/failed-to-fetch-dynamically-imported-module) *(stackoverflow.com)*
  > 1 Comment: &lt;strong&gt;You need to cache-bust the module the browser loads&lt;/strong&gt;, as this is per spec. · See more fatso83.github.io/retry-dynamic-import/…
- [Retry Dynamic Imports with “React.lazy” \| Logz.io](https://logz.io/blog/retry-dynamic-imports-react-lazy) *(logz.io · 2023-08-31T11:22:04)*
  > &lt;strong&gt;We can do it using a mechanism called cache-busting&lt;/strong&gt;. We can add a dynamic search parameter for each network call.
- [@fatso83/retry-dynamic-import - npm](https://www.npmjs.com/package/@fatso83/retry-dynamic-import) *(npmjs.com · 2025-09-07T00:00:00)*
  > ) a &lt;strong&gt;failed module import is cached and that failure is sticky: it is not retried on reload or over browser restarts&lt;/strong&gt; (per Chrome 113).
- [Fix: Loading chunk failed / ChunkLoadError - FixDevs](https://fixdevs.com/blog/loading-chunk-failed) *(fixdevs.com · 2026-05-22T00:00:00)*
  > &lt;strong&gt;Wrap your import() calls with a retry function&lt;/strong&gt;. Parcel’s runtime does not retry — wrap your imports manually.
- [Failed to fetch dynamically imported module: Vite fix › Interfere](https://interfere.com/guides/failed-to-fetch-dynamically-imported-module) *(interfere.com · 2026-11-12T00:00:00)*
  > It’s how browsers report a failed import(). That’s why the Vite docs &lt;strong&gt;suggest reloading on vite:preloadError&lt;/strong&gt;, as above.
- [Retryable Dynamic Imports: Resilient Lazy-Loading in… \| Alexander Burgos](https://alexanderburgos.netlify.app/blog/retryable-dynamic-imports-chrome-156) *(alexanderburgos.netlify.app · 2026-10-30T06:20:30)*
  > Evaluation is still final: If your module has a ReferenceError at the &lt;strong&gt;top level, retrying import() won&#x27;t help&lt;/strong&gt;.
- [service worker - Retrying a failed dynamic import? (SPA/PWA) - Stack Overflow](https://stackoverflow.com/questions/58311129/retrying-a-failed-dynamic-import-spa-pwa) *(stackoverflow.com)*
  > Solved it by checking if the user has network connection before trying to do the &lt;strong&gt;import&lt;/strong&gt; like this:

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17429.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Mike Taylor Thu, 10 Sep 2026 07:33:43 -0700 LGTM - thanks! On 9/10/26 8:43 a.m...
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com · 2026-09-14T08:09:53)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your sessi...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Daniel has Add retriable module loading keys #30604 for &lt;strong&gt;https://chromestatus.com/feature/5214647044145152&lt;/strong&gt;
- [\[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17430.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 08:43:49 -0700 \*Contact emails\* \[email&#160;pro...
- [fix(lazy): lazy-load resilience — editor retries, pack retry, capped debris wait, no title worker by brycejmurrin · Pull Request #1372 · brycejmurrin/f1-game · GitHub](https://github.com/brycejmurrin/f1-game/pull/1372) *(github.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > …race entry or DEBRIS OFF-&gt;ON, on a fresh URL (pre-Chrome-156 engines cache a failed module fetch: &lt;strong&gt;https://chromestatus.com/feature/5214647044145152&lt;/strong&gt;).
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17431.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Chris Harrelson Thu, 10 Sep 2026 10:08:03 -0700 LGTM2 On Thu, Sep 10, 2026 at ...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17447.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures 'Dan Clark' via blink-dev Mon, 14 Sep 2026 14:00:15 -0700 LGTM3 On Thursday, S...
- [Re: \[blink-dev\] Intent to Ship: Avoid caching module failures](http://www.mail-archive.com/blink-dev@chromium.org/msg17434.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5214647044145152`)*
  > Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Avoid caching module failures Yoav Weiss (@Shopify) Thu, 10 Sep 2026 12:16:49 -0700 On Thu, Sep 10, 2026 at ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > (2 by josepharhar, tabatkins) ... - #12444 Add \`&lt;meta name=&quot;responsive-embedded-sizing&quot;&gt;\` (1 by zcorpan) https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/12444 \[agenda+\] - #10327 Don&#x27;t cache HTTP…
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > 2055211 - Don't cache HTTP errors in the module map Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Reports Documentation Please ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-20 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/10327`)*
  > (1 by MicahZoltu) https://gith....com/&lt;strong&gt;whatwg/html/pull&lt;/strong&gt;/12011 - #10995 Add reference target (1 by dandclark) https://&lt;strong&gt;github&lt;/strong&gt;.com/whatwg/html/pull/10995 \[addition/proposal\] - #10327 Don&#x27;t…

## 📚 Platform Documentation & Specifications

- [Avoid caching module failures · Issue #4335 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4335) *(github.com)*
- [Avoid caching module failures · Issue #33 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/33) *(github.com)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [fix(lazy): lazy-load resilience — editor retries, pack retry, capped debris wait, no title worker by brycejmurrin · Pull Request #1372 · brycejmurrin/f1-game · GitHub](https://github.com/brycejmurrin/f1-game/pull/1372) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-08-03 (public-html@w3.org from August 2026)](https://lists.w3.org/Archives/Public/public-html/2026Aug/0000.html) *(lists.w3.org)*
- [2055211 - Don't cache HTTP errors in the module map](https://bugzilla.mozilla.org/show_bug.cgi?id=2055211) *(bugzilla.mozilla.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-07-20 (public-html@w3.org from July 2026)](https://lists.w3.org/Archives/Public/public-html/2026Jul/0002.html) *(lists.w3.org)*
- [GitHub - fatso83/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/fatso83/retry-dynamic-import) *(github.com)*
- [GitHub - rcoopr/retry-dynamic-import: Workaround for when failed dynamic import resolutions are cached in browsers · GitHub](https://github.com/rcoopr/retry-dynamic-import) *(github.com)*
- [React LazyWithRetry · GitHub](https://gist.github.com/raphael-leger/4d703dea6c845788ff9eb36142374bdb) *(gist.github.com)*
- [Add retriable module loading keys by ddbeck · Pull Request #30604 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30604) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 12 planned queries — **27 verified relevant**
  - `"chromestatus.com/feature/5214647044145152" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"gist.github.com/yoavweiss/a54501545ab2ad22bfde0ebed02a115c" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"github.com/whatwg/html/pull/10327" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Avoid caching module failures" API` — *Core feature API query* (8 returned)
  - `"Avoid caching module failures" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"import()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Avoid caching module failures" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Avoid caching module failures" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"retry failed module" OR "retry dynamic import" javascript` — *Search for tutorials and developer guides explaining how to retry failed dynamic JavaScript module imports.* (8 returned)
  - `"import()" retry OR "failed module script" load failure` — *Find code snippets and syntax patterns demonstrating how retrying dynamic import calls works.* (8 returned)
  - `"Avoid caching module failures" OR "whatwg/html/pull/10327"` — *Track browser vendor adoption, spec PR status, and feature shipping announcements.* (7 returned)
  - `dynamic import retry "cached failure" OR "module graph" site:github.com OR site:news.ycombinator.com` — *Discover developer pain points and community discussions regarding dynamic module load retries.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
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
