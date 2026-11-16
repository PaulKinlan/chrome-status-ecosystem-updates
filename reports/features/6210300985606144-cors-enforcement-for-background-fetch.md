# CORS enforcement for Background Fetch

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Starting in Chrome 157, the Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).  This update aligns Chromium's implementation with the intent of the \[Background Fetch spec\](https://wicg.github.io/background-fetch/). This ensures that Background Fetch requests are subject to the same security policies as regular Fetch requests, such as Local Network Access checks.   This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).

### Motivation

This fixes a security issue where Background Fetch unintentionally bypasses security policies such as CORS (and CORP/COEP/DIP).  (crbug.com/515243254 is our meta bug tracking all of the different web platform security issues with Background Fetch.)

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-10-19; footprint 220 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** Starting in Chrome 157, Chromium enforces Cross-Origin Resource Sharing (CORS) on the Background Fetch API, aligning implementation with the WICG specification to plug security vulnerabilities such as cross-origin data leakage and Local Network Access bypasses. Because Chromium engineers previously attempted to deprecate Background Fetch due to low usage and neither Firefox nor Safari support the API, multi-engine consensus remains non-existent. The update replaces legacy download mechanisms with standard network request machinery, requiring third-party asset hosts to explicitly permit background fetching.

### Recommendations
- Actionable Advice: Web development teams utilizing the Background Fetch API must immediately audit cross-origin endpoints to ensure target servers supply proper Access-Control-Allow-Origin headers and support preflight requests. Because the API remains confined to Chromium browsers with limited availability overall, applications should continue using progressive enhancement with feature detection and standard fetch fallbacks.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

## 📰 Ecosystem Blogs & Articles

- [Introducing Background Fetch  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/background-fetch) *(developer.chrome.com)*
  > \*\*CORS Compliance:\*\* Cross-origin file downloads/uploads initiated in the background require valid \`Access-Control-Allow-Origin\` headers from the destination server \*\*Key Takeaway for Developers:\*\* Cross-origin assets (e.g., large video files, audio ...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com)*
  > \*\*Core Update:\*\* The official Chrome release notes and feature status entry outline the technical rationale behind the change
- [medium.com](https://medium.com/@rajat29gupta/what-is-cors-3a199d30b3dd) *(medium.com)*
  > \*\*Key Takeaway for Developers:\*\* Cross-origin assets (e.g., large video files, audio tracks, or assets hosted on a separate CDN) requested via \`backgroundFetch.fetch()\` will fail if the target server does not return proper CORS headers or fails prefl...
- [sentinelone.com](https://www.sentinelone.com/vulnerability-database/cve-2026-1504) *(sentinelone.com)*
  > \*\*Historical Context (CVE-2026-1504):\*\* Security publications detailed prior security flaws in Chromium's implementation where the missing cross-origin boundary enforcement in Background Fetch enabled data leakage vulnerabilities \*\*Why the Change Mat...
- [cyberpress.org](https://cyberpress.org/chrome-security-update-background-fetch-api-vulnerability) *(cyberpress.org)*
  > \*\*Historical Context (CVE-2026-1504):\*\* Security publications detailed prior security flaws in Chromium's implementation where the missing cross-origin boundary enforcement in Background Fetch enabled data leakage vulnerabilities
- [openreplay.com](https://blog.openreplay.com/debug-cors-errors) *(blog.openreplay.com)*
  > \*\*Ecosystem Impact & Debugging:\*\* Technical write-ups focus on practical debugging strategies for developers encountering CORS errors Check DevTools Network logs for failed background fetch preflight \`OPTIONS\` requests if a download fails immediately...
- [medium.com](https://medium.com/@aleksej.gudkov/understanding-and-fixing-the-strict-origin-when-cross-origin-cors-error-340c6614f701) *(medium.com)*
  > Ensure CDN endpoints serving background downloads are configured with appropriate \`Access-Control-Allow-Origin\` and \`Access-Control-Allow-Headers\`
- [medium.com](https://medium.com/frontend-simplified/how-cors-works-in-the-background-web-application-security-286e911f97d4) *(medium.com)*
  > Ensure CDN endpoints serving background downloads are configured with appropriate \`Access-Control-Allow-Origin\` and \`Access-Control-Allow-Headers\` Check DevTools Network logs for failed background fetch preflight \`OPTIONS\` requests if a download fail...
- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Contact emails \[email&#160;protecte...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 -0700 LGTM1 On Fri, Oct 2, 202...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -0700 LGTM3 On 10/7/26 11:31 a.m.,...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -0700 LGTM2. Thanks for getting u...
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com · 2026-09-02T00:00:00)*
  > &lt;strong&gt;The Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).&lt;/strong&gt;
- [Chrome 154  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/154) *(developer.chrome.com · 2026-09-22T00:00:00)*
  > &lt;strong&gt;The Background Fetch API enforces Cross-Origin Resource Sharing (CORS).&lt;/strong&gt;
- [PWA API Cheat Sheet: Signatures, Options & Support - Progressive Web Apps](https://progressivewebapps.com/reference/api-cheatsheet) *(progressivewebapps.com · 2026-09-25T00:00:00)*
  > CORS and Local Network Access: Chrome Platform Status lists enforcement for &lt;strong&gt;Chrome 154&lt;/strong&gt;, after which cross-origin downloads need Access-Control-Allow-Origin like any fetch(). In November 2025 an intent to deprecate and remove Backgrou...
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > &lt;strong&gt;This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).&lt;/strong&gt;
- [What’s New in Google Chrome 157? Features and Security Fixes](https://windows101tricks.com/google-chrome) *(windows101tricks.com · 2026-11-07T16:16:47)*
  > Starting with Chrome 157, &lt;strong&gt;Background Fetch requests must follow Cross-Origin Resource Sharing (CORS) rules&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: Local Network Access restrictions for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17193.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Re: Intent to Ship: Local Network Access restrictions for Background Fetch · Alex Russell Mon, 17 Aug 2026 11:49:38 -0700 · LGTM1 On Friday, August 14, 2026 at 4:10:14 PM UTC-7 Chromestatus wrote: ·...
- [Re: \[blink-dev\] Re: Intent to Ship: Local Network Access restrictions for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17209.html) *(mail-archive.com)*
  > On Friday, August 14, 2026 at 4:10:14 ...ackground-fetch&gt; \*Summary\* &lt;strong&gt;Background Fetch requests will now require that the service worker&#x27;s origin has the necessary Local Network Access (LNA) permission in order to send requests to local...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 -0700 LGTM1 On Fri, ...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -0700 LGTM3 On 10/7/26 1...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -0700 LGTM2. Thanks for...

## 📚 Platform Documentation & Specifications

- [Enforce CORS in Background Fetch by chromium-wpt-export-bot · Pull Request #63357 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63357) *(github.com)*
- [Address various Background Fetch CORS issues by chromium-wpt-export-bot · Pull Request #63356 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63356) *(github.com)*
- [Release merge\_pr\_63356 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63356) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 11 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/6210300985606144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"wicg.github.io/background-fetch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CORS enforcement for Background Fetch" API` — *Core feature API query* (8 returned)
  - `"CORS enforcement for Background Fetch" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wicg.github" OR "fetch.spec" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CORS enforcement for Background Fetch" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CORS enforcement for Background Fetch" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Background Fetch" CORS enforcement OR "Chrome 157"` — *Guides and blog posts explaining CORS enforcement updates for Background Fetch in Chrome 157.* (8 returned)
  - `navigator.serviceWorker.ready backgroundFetch.fetch CORS example` — *JavaScript code examples and API usage for handling cross-origin Background Fetch requests with CORS.* (8 returned)
  - `"Background Fetch" CORS OR "Local Network Access" "Chrome 157" OR chromestatus` — *Chrome release announcements and browser status tracking for Background Fetch security policy enforcement.* (8 returned)
  - `"Background Fetch" CORS security bypass OR bug site:github.com OR site:stackoverflow.com` — *Community discussions, GitHub issues, and web developer feedback regarding CORS breaking changes in Background Fetch.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "background-fetch", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "background-fetch": Chrome 37.5% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6210300985606144)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6210300985606144)
- [Specification](https://wicg.github.io/background-fetch)
