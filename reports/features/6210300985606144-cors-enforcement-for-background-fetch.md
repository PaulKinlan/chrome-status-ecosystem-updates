# CORS enforcement for Background Fetch

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Starting in Chrome 157, the Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).  This update aligns Chromium's implementation with the intent of the \[Background Fetch spec\](https://wicg.github.io/background-fetch/). This ensures that Background Fetch requests are subject to the same security policies as regular Fetch requests, such as Local Network Access checks.   This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).

### Motivation

This fixes a security issue where Background Fetch unintentionally bypasses security policies such as CORS (and CORP/COEP/DIP).  (crbug.com/515243254 is our meta bug tracking all of the different web platform security issues with Background Fetch.)

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-02; footprint 200 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** The Background Fetch API in Chromium-based browsers now enforces CORS and Local Network Access checks as of Chrome 157, closing a long-standing security gap that allowed cross-origin policy bypasses. While Chromium has aligned its implementation with the spec, overall ecosystem interoperability remains limited due to a lack of multi-browser adoption. Other engines have not yet committed to implementing the broader Background Fetch feature set.

### Recommendations
- Actionable Advice: Web development teams relying on background transfers for cross-origin resources must verify that target servers return proper CORS headers to prevent requests from being blocked under the updated enforcement rules.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

## 📰 Ecosystem Blogs & Articles

- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com)*
  > Starting in \*\*Chrome 157\*\* (and matching Chromium releases such as Microsoft Edge 157) Starting in \*\*Chrome 157\*\* (and matching Chromium releases such as Microsoft Edge 157), the \*\*Background Fetch API\*\* strictly enforces \*\*Cross-Origin Resource Shar...
- [microsoft.com](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com)*
  > Starting in \*\*Chrome 157\*\* (and matching Chromium releases such as Microsoft Edge 157) \*\*Source:\*\* \*Microsoft Learn / Edge Developer Documentation\*
- [chromestatus.com](https://chromestatus.com/feature/6210300985606144/activity) *(chromestatus.com)*
  > Previously, Chromium’s implementation of the Background Fetch API suffered from partial security policy enforcement Malicious or cross-origin sites could leverage \`backgroundFetch.fetch()\` inside service workers to bypass traditional CORS rules and r...
- [google.com](https://issuetracker.google.com/485855931) *(issuetracker.google.com)*
  > Malicious or cross-origin sites could leverage \`backgroundFetch.fetch()\` inside service workers to bypass traditional CORS rules and read responses from third-party origins or private local networks that standard \`fetch()\` calls would block \*\*Audit C...
- [biggo.com](https://finance.biggo.com/news/c21af77f-b6d9-46f8-9c5b-ab8496f0a1cd) *(finance.biggo.com)*
  > Background Fetch requests are subject to the same origin rules as standard web fetch requests
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/cors-enforcement-for-background-fetch/cross-origin) *(chrome-platform-showcase.com)*
  > Cross-origin downloads require appropriate server response headers (e.g., \`Access-Control-Allow-Origin\`) The documentation notes that any background fetches targeting cross-origin resources without valid CORS headers will be blocked
- [Background Fetch API: Large Downloads Beyond the Tab - Progressive Web Apps](https://progressivewebapps.com/background/background-fetch) *(progressivewebapps.com)*
  > Cross-origin downloads require appropriate server response headers (e.g., \`Access-Control-Allow-Origin\`) Ecosystem commentary warns PWA developers using Service Workers for large background media/asset downloads to audit their CDN configurations to p...
- [lucamoretti.io](https://lucamoretti.io/journal/chrome-157-background-fetch-html-insertion-audit) *(lucamoretti.io)*
  > Cross-origin requests without proper CORS permission will trigger a \`backgroundfetchfail\` event \*\*Source:\*\* \*Luca Moretti Tech Blog\*
- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Contact emails \[email&#160;protecte...
- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w) *(groups.google.com)*
  > Intent to Ship: CORS enforcement for Background Fetch Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: CORS enforcement for Back...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 -0700 LGTM1 On Fri, Oct 2, 202...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -0700 LGTM3 On 10/7/26 11:31 a.m.,...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -0700 LGTM2. Thanks for getting u...
- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w/m/nnq1yP5fAQAJ) *(groups.google.com)*
  > &lt;strong&gt;This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).&lt;/strong&gt;
- [Chrome 157 Tightens Background Download Checks \| Mobiletech](https://www.mobiletech.mobi/chrome-157-background-fetch-cors) *(mobiletech.mobi · 2026-11-04T11:06:46)*
  > Chrome 157 is tightening Cross-Origin Resource Sharing (CORS) checks for Background Fetch, &lt;strong&gt;the API that lets a website hand a large, user-visible download to the browser&lt;/strong&gt;. For a publisher whose “Save for offline” button retrieves audi...
- [PWA API Cheat Sheet: Signatures, Options & Support - Progressive Web Apps](https://progressivewebapps.com/reference/api-cheatsheet) *(progressivewebapps.com · 2026-09-25T00:00:00)*
  > CORS and Local Network Access: Chrome Platform Status lists enforcement for &lt;strong&gt;Chrome 154&lt;/strong&gt;, after which cross-origin downloads need Access-Control-Allow-Origin like any fetch(). In November 2025 an intent to deprecate and remove Backgrou...
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Starting in Chrome 157, &lt;strong&gt;the Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).&lt;/strong&gt; This update aligns Chromium&#x27;s implementation with the intent of the \[Background Fetch spec\](https://wicg.github.io/background-fe...
- [Intent to Ship: Local Network Access restrictions for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/FsKB9x1grTc) *(groups.google.com)*
  > This aligns Chromium&#x27;s implementation with the intent of the Background Fetch spec (that such requests go through the Fetch spec and have the same security policies applied to them, in this case Local Network Access checks). This prevents sites ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Contact emails \[email&#16...
- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Intent to Ship: CORS enforcement for Background Fetch Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: CORS enforcemen...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 -0700 LGTM1 On Fri, ...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -0700 LGTM3 On 10/7/26 1...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -0700 LGTM2. Thanks for...

## 📚 Platform Documentation & Specifications

- [Enforce CORS in Background Fetch by chromium-wpt-export-bot · Pull Request #63357 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63357) *(github.com)*
- [Address various Background Fetch CORS issues by chromium-wpt-export-bot · Pull Request #63356 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63356) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/6210300985606144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"wicg.github.io/background-fetch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CORS enforcement for Background Fetch" API` — *Core feature API query* (8 returned)
  - `"CORS enforcement for Background Fetch" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wicg.github" OR "fetch.spec" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CORS enforcement for Background Fetch" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CORS enforcement for Background Fetch" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Background Fetch API" CORS Chrome 157 OR "cross-origin"` — *Find developer tutorials and blog posts explaining the new CORS enforcement requirement for Background Fetch API.* (8 returned)
  - `"backgroundFetch.fetch" CORS OR "Local Network Access" mode` — *Search for code examples and API usage showing Background Fetch API with CORS handling.* (8 returned)
  - `"Background Fetch" CORS enforcement Chrome release OR "security policy"` — *Discover browser release notes, standards announcements, and migration documentation regarding CORS enforcement.* (8 returned)
  - `"Background Fetch" CORS OR "crbug.com/515243254" OR "security policy" bypass` — *Uncover security issue discussions, Chromium bug trackers, and developer feedback on Background Fetch CORS behavior.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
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
