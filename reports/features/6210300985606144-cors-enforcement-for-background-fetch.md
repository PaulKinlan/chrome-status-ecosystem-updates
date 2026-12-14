# CORS enforcement for Background Fetch

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Starting in Chrome 157, the Background Fetch API now enforces Cross-Origin Resource Sharing (CORS).  This update aligns Chromium's implementation with the intent of the \[Background Fetch spec\](https://wicg.github.io/background-fetch/). This ensures that Background Fetch requests are subject to the same security policies as regular Fetch requests, such as Local Network Access checks.   This update prevents sites from bypassing CORS (and other security policy checks) by using Background Fetch instead of regular \[Fetch\](https://fetch.spec.whatwg.org/).

### Motivation

This fixes a security issue where Background Fetch unintentionally bypasses security policies such as CORS (and CORP/COEP/DIP).  (crbug.com/515243254 is our meta bug tracking all of the different web platform security issues with Background Fetch.)

## Ecosystem Status

- **Momentum:** Quiet (-80 points since 2026-11-16; footprint 140 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Background Fetch has historically existed almost exclusively as a Chromium-only capability where background downloads bypassed standard CORS preflights, CORP, and Local Network Access checks due to legacy internal navigation pipelines. Chrome 157 strictly enforces CORS to patch critical data-leak and CSRF security bypasses and align with the WICG specification. However, the broader API remains niche and non-interoperable across major competing browser engines.

### Recommendations
- Actionable Advice: Audit existing Background Fetch operations immediately to ensure third-party hosts and CDNs supply proper \`Access-Control-Allow-Origin\` headers and accommodate preflight checks before Chrome 157. Treat Background Fetch purely as an optional progressive enhancement with graceful degradation to standard Fetch or Cache Storage workflows, given its lack of cross-engine support.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`background-fetch`](https://webstatus.dev/features/background-fetch), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `background-fetch` on [wpt.fyi](https://wpt.fyi/results?q=feature:background-fetch) (via webstatus.dev) — stable: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%; experimental: Chrome 37.5% · Edge 37.5% · Firefox 0% · Safari 0%
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/30))
- **WebKit:** no position recorded ([standards position](https://github.com/WebKit/standards-positions/issues/149)) · concerns: `privacy`, `maintenance`

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w/m/BJp0B4C2AAAJ) *(groups.google.com)*
  > Starting with modern Chromium releases (beginning with the rollout tracked from Chrome 154 to 157), the \*\*Background Fetch API\*\* strictly enforces Cross-Origin Resource Sharing (CORS) Historically, Chromium implemented background downloads using inte...
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com)*
  > Starting with modern Chromium releases (beginning with the rollout tracked from Chrome 154 to 157), the \*\*Background Fetch API\*\* strictly enforces Cross-Origin Resource Sharing (CORS) This enforcement aligns Chromium with the original \*\*WICG Backgrou...
- [google.com](https://issuetracker.google.com/496008447) *(issuetracker.google.com)*
  > Historically, Chromium implemented background downloads using internal navigation/download pipelines that allowed Background Fetch requests to bypass certain web platform security policies—notably CORS preflights, Cross-Origin Resource Policy (CORP),...
- [Introducing Background Fetch  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/background-fetch) *(developer.chrome.com)*
  > \*\*Core Message:\*\* The update ensures that cross-origin requests scheduled via \`navigator.serviceWorker.ready -&gt; swReg.backgroundFetch.fetch(...)\` are blocked unless the receiving origin explicitly permits them via standard CORS response headers (such...
- [reddit.com](https://www.reddit.com/r/cybersecurity/comments/1quhzyb/background_fetch_api_in_chrome_allowed_a_remote) *(reddit.com)*
  > Because these requests carried credentials (\`kInclude\`) in certain contexts, they posed cross-site request forgery (CSRF) and data-leak risks
- [progressivewebapps.com](https://progressivewebapps.com/background/background-fetch) *(progressivewebapps.com)*
  > \*\*Deprecation vs. Fix:\*\* The Blink-dev discussion reveals that Chromium engineers considered deprecating and completely removing the Background Fetch API altogether due to very low web adoption and high security maintenance overhead However, because ...
- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w) *(groups.google.com)*
  > Intent to Ship: CORS enforcement for Background Fetch Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: CORS enforcement for Back...
- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Contact emails \[email&#160;protecte...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 -0700 LGTM1 On Fri, Oct 2, 202...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -0700 LGTM3 On 10/7/26 11:31 a.m.,...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -0700 LGTM2. Thanks for getting u...
- [Chrome 157 Tightens Background Download Checks \| Mobiletech](https://www.mobiletech.mobi/chrome-157-background-fetch-cors) *(mobiletech.mobi · 2026-11-04T11:06:46)*
  > &lt;strong&gt;Chrome 157 is tightening Cross-Origin Resource Sharing (CORS) checks for Background Fetch&lt;/strong&gt;, the API that lets a website hand a large…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > Starting in Chrome 157, the &lt;strong&gt;Background Fetch API now enforces Cross-Origin Resource Sharing (CORS)&lt;/strong&gt;.
- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w/m/nnq1yP5fAQAJ) *(groups.google.com)*
  > Starting in Chrome 157, the &lt;strong&gt;Background Fetch API now enforces Cross-Origin Resource Sharing (CORS)&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Ship: CORS enforcement for Background Fetch](https://groups.google.com/a/chromium.org/g/blink-dev/c/c-3hZsLwp3w) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Intent to Ship: CORS enforcement for Background Fetch Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: CORS enforcemen...
- [\[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17645.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chromestatus Fri, 02 Oct 2026 09:53:21 -0700 Contact emails \[email&#16...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17672.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Chris Harrelson Wed, 07 Oct 2026 08:25:59 -0700 LGTM1 On Fri, ...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17683.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Mike Taylor Wed, 07 Oct 2026 10:58:58 -0700 LGTM3 On 10/7/26 1...
- [Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch](http://www.mail-archive.com/blink-dev@chromium.org/msg17674.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6210300985606144`)*
  > Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CORS enforcement for Background Fetch Alex Russell Wed, 07 Oct 2026 08:31:37 -0700 LGTM2. Thanks for...

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 11 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/6210300985606144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"wicg.github.io/background-fetch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CORS enforcement for Background Fetch" API` — *Core feature API query* (8 returned)
  - `"CORS enforcement for Background Fetch" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wicg.github" OR "fetch.spec" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CORS enforcement for Background Fetch" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CORS enforcement for Background Fetch" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Background Fetch API" (CORS OR "cross-origin") guide OR tutorial` — *Discovers articles and developer guides covering Background Fetch handling and cross-origin resource sharing requirements.* (8 returned)
  - `"registration.backgroundFetch.fetch" ("mode: 'cors'" OR CORS OR "Access-Control-Allow-Origin")` — *Finds real-world JavaScript code examples invoking the Background Fetch API with explicit CORS modes or cross-origin configurations.* (8 returned)
  - `"Chrome" ("Background Fetch" OR "background-fetch") ("enforces CORS" OR "CORS enforcement")` — *Tracks browser release announcements, platform status changes, and feature rollout notifications regarding Background Fetch CORS enforcement.* (8 returned)
  - `"Background Fetch" bypass (CORS OR "Local Network Access" OR "CORP") (crbug OR WICG)` — *Surfaces community and standards discussions, vulnerability writeups, and Chromium tracker debates surrounding security bypasses via Background Fetch.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **6 verified relevant**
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
- **Sources cited by the AI synthesis:** 6 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6210300985606144)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6210300985606144)
- [Specification](https://wicg.github.io/background-fetch)
