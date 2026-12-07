# CORS enforcement for Background Fetch

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Starting in Chrome 157, the Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).  This update aligns Chromium's implementation with the intent of the \[Background Fetch spec\](https://wicg.github.io/background-fetch/). This ensures that Background Fetch requests are subject to the same security policies as regular Fetch requests, such as Local Network Access checks.   This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).

### Motivation

This fixes a security issue where Background Fetch unintentionally bypasses security policies such as CORS (and CORP/COEP/DIP).  (crbug.com/515243254 is our meta bug tracking all of the different web platform security issues with Background Fetch.)

## Ecosystem Status

- **Momentum:** Moderate (+50 points since 2026-11-09; footprint 170 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Neutral
- **Executive Take:** The Background Fetch API remains a Chromium-exclusive feature, with Chrome 157 enforcing strict Cross-Origin Resource Sharing (CORS) and Local Network Access (LNA) checks to eliminate security policy bypasses. This update aligns Chromium's implementation with the WICG specification, ensuring background downloads adhere to the same security boundaries as standard Fetch requests. While Safari/WebKit and Firefox/Gecko show no posture toward adopting Background Fetch, this update standardizes request security across Chromium engines.

### Recommendations
- Actionable Advice: Audit service worker \`registration.backgroundFetch.fetch()\` calls to ensure target file servers return proper \`Access-Control-Allow-Origin\` headers and satisfy Local Network Access policies. Maintain standard \`fetch()\` or traditional download fallbacks for users on non-Chromium browsers such as Safari and Firefox.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

## 📰 Ecosystem Blogs & Articles

- [vercel.app](https://informai.vercel.app/chrome-157-background-fetch-cors-enforced) *(informai.vercel.app)*
  > Starting in \*\*Chrome 157\*\*, Chromium enforces Cross-Origin Resource Sharing (CORS) rules and Local Network Access (LNA) checks for requests made using the \*\*Background Fetch API\*\* As a result, cross-origin downloads initiated in service workers will ...
- [chromestatus.com](https://chromestatus.com/feature/6210300985606144/activity) *(chromestatus.com)*
  > Previously, Chromium’s implementation lacked full CORS and preflight enforcement for background downloads, creating potential security vulnerabilities where malicious sites could attempt to bypass cross-origin restrictions or Local Network Access pol...
- [google.com](https://issuetracker.google.com/496008447) *(issuetracker.google.com)*
  > Previously, Chromium’s implementation lacked full CORS and preflight enforcement for background downloads, creating potential security vulnerabilities where malicious sites could attempt to bypass cross-origin restrictions or Local Network Access pol...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v157) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Status Entry\*\*: Formally announces "CORS enforcement for Background Fetch" as shipped in Chrome 157
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v154/cors-enforcement-for-background-fetch/same-origin) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Showcase\*\*: Explains where CORS errors manifest in code Specifically, in the Service Worker event pipeline, a CORS failure surfaces when attempting to access \`record.responseReady\`, causing the fetch operation to reject if cross-ori...
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-157-text-overflow-html-streaming) *(stacklumen.com)*
  > \*\*Stacklumen Chrome 157 Release Summary\*\*: Advises developers to audit all Service Worker \`registration.backgroundFetch.fetch()\` calls in production It also reminds developers that because Background Fetch remains a Chromium-only feature (unsupported...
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
  > Summary Starting in Chrome 157, the &lt;strong&gt;Background Fetch API now enforces Cross-Origin Resource Sharing (CORS)&lt;/strong&gt;.
- [Chrome 157 Tightens Background Download Checks \| Mobiletech](https://www.mobiletech.mobi/chrome-157-background-fetch-cors) *(mobiletech.mobi · 2026-11-04T11:06:46)*
  > &lt;strong&gt;Chrome 157 is tightening Cross-Origin Resource Sharing (CORS) checks for Background Fetch&lt;/strong&gt;, the API that lets a website hand a large…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > Starting in Chrome 157, the &lt;strong&gt;Background Fetch API now enforces Cross-Origin Resource Sharing (CORS)&lt;/strong&gt;.
- [PWA API Cheat Sheet: Signatures, Options & Support - Progressive Web Apps](https://progressivewebapps.com/reference/api-cheatsheet) *(progressivewebapps.com · 2026-09-25T00:00:00)*
  > Chrome 149 restricts Background Fetch started from a service worker, and &lt;strong&gt;Chrome Platform Status lists CORS and Local Network Access&lt;/strong&gt;…
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Starting in Chrome 157, the &lt;strong&gt;Background Fetch API now enforces Cross-Origin Resource Sharing (CORS)&lt;/strong&gt;.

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

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 50 result(s) found across 11 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/6210300985606144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"wicg.github.io/background-fetch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CORS enforcement for Background Fetch" API` — *Core feature API query* (8 returned)
  - `"CORS enforcement for Background Fetch" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wicg.github" OR "fetch.spec" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CORS enforcement for Background Fetch" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CORS enforcement for Background Fetch" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Background Fetch" CORS enforcement Chrome tutorial OR guide` — *Search for developer tutorials and guides explaining CORS enforcement in Background Fetch.* (1 returned)
  - `"backgroundFetch.fetch" CORS mode "BackgroundFetchManager" code example` — *Find JavaScript code examples and WebIDL usage for Background Fetch API with CORS policies.* (8 returned)
  - `"Background Fetch" CORS Chrome 157 OR "intent to ship" OR chromestatus` — *Track browser adoption, Chrome 157 release updates, and standard intent-to-ship threads.* (8 returned)
  - `"Background Fetch" CORS bypass OR "515243254" OR "Local Network Access"` — *Identify community discussions, security vulnerability reports, and bug discussions around Background Fetch security.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "background-fetch", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "background-fetch": Chrome 37.5% passing (stable)*
- **Sources cited by the AI synthesis:** 2 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6210300985606144)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6210300985606144)
- [Specification](https://wicg.github.io/background-fetch)
