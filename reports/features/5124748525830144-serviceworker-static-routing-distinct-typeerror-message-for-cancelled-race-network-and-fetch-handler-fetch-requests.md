# ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests

> **Report Week:** 2026-W51 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

When a Service Worker matches a Static Routing rule with 'race-network-and-fetch-handler' and calls fetch(event.request) inside its fetch handler, Chromium deduplicates the network request. If that raced request is cancelled before response headers arrive (net::ERR\_ABORTED)—for example, when an offline fallback timer resolves event.respondWith() first or the navigation is aborted—Chromium now rejects the fetch(event.request) promise with TypeError("The service worker race-network-and-fetch-handler request was cancelled before 'fetch()' settled.") instead of the generic TypeError("Failed to fetch"). This matches Service Worker Navigation Preload (event.preloadResponse) and allows web applications to distinguish expected pre-settlement race cancellations from genuine network errors.  Note: This is a small behavioral refinement to the already-shipped Service Worker Static Routing API with no IDL or specification changes. Because web applications may observe the updated TypeError message string, we are sending an Intent to Ship directly for web compatibility review.

### Motivation

In Service Worker Navigation Preload (event.preloadResponse), Chromium already distinguishes pre-settlement cancellation (net::ERR\_ABORTED) from genuine network failures by rejecting event.preloadResponse with "The service worker navigation preload request was cancelled before 'preloadResponse' settled.". Offline-capable web applications migrating from Navigation Preload to Static Routing ('race-network-and-fetch-handler') inspect this cancellation message to suppress expected cancellation noise in client error telemetry while still alerting on genuine network outages. Because 'race-network-and-fetch-handler' currently collapses net::ERR\_ABORTED into TypeError("Failed to fetch"), migrating causes false-positive network error spikes and triggers unnecessary offline fallback paths.

## Ecosystem Status

- **Momentum:** Moderate (+30 points since 2026-11-16; footprint 120 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chrome 159 ships a targeted behavioral refinement to the Service Worker Static Routing API that rejects cancelled deduplicated network requests with a distinct TypeError string instead of generic 'Failed to fetch' errors under 'race-network-and-fetch-handler'. This change directly mirrors the legacy Service Worker Navigation Preload behavior to solve real-world telemetry noise when requests are cancelled before settling. While shipped directly via Chromium's web-compatibility process, cross-browser availability for the broader Static Routing feature set remains limited.

### Recommendations
- Actionable Advice: Web teams adopting 'race-network-and-fetch-handler' should progressively enhance their telemetry filters by checking for this new cancellation substring alongside existing Navigation Preload cancellation strings. However, developers must avoid tying critical offline fallback control flow strictly to error message strings, keeping generic TypeError handling intact for cross-browser reliability.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5124748525830144?gate=6357574193643520) *(cr-status.appspot.com)*
  > When using the \*\*Service Worker Static Routing API\*\* with the \`race-network-and-fetch-handler\` source, Chromium initiates the network request simultaneously with invoking the Service Worker’s fetch handler If the fetch handler also executes \`fetch(ev...
- [appspot.com](https://img784-dot-cr-status.appspot.com/feature/5124748525830144/activity) *(img784-dot-cr-status.appspot.com)*
  > \*\*Scope:\*\* The error is only exposed internally within the Service Worker’s \`fetch(event.request)\` call and does not change IDL definitions or outer page APIs
- [Static routing race-network-and-fetch-handler breaks request handling after service worker boot \[351796122\] - Chromium](https://issues.chromium.org/issues/351796122) *(issues.chromium.org)*
  > \*\*Chromium Issue Tracker (Issue 351796122 & 340949948):\*\* \*Static routing race-network-and-fetch-handler breaks request handling after service worker boot\* Developers testing edge cases with \`race-network-and-fetch-handler\` observed race condition ca...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinc...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18001.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com · 2026-12-08T14:17:39)*
  > …with &#x27;race-network-and-fetch-handler&#x27; and calls fetch(event.request) inside its fetch handler, &lt;strong&gt;Chromium deduplicates the network request&lt;/strong&gt;.
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Intent to Ship: &lt;strong&gt;ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests&lt;/strong&gt;
- [Google Chrome 159.0 (160.0 Bêta, 161.0 Dev & Canary) — n’1fo\[r-matik\]](https://www.n1fo.fr/telechargements/navigateurs-internet/google-chrome) *(n1fo.fr)*
  > Enabled by default: ServiceWorker Static Routing: &lt;strong&gt;Distinct TypeError&lt;/strong&gt; message for &lt;strong&gt;cancelled race-network-and-fetch-handler fetch() requests&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: ServiceWorker Static Routin...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18001.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 12 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/5124748525830144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"crbug.com/584504247" -site:crbug.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"w3c.github.io/ServiceWorker" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" API` — *Core feature API query* (5 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"event.request" OR "event.respondwith" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"The service worker race-network-and-fetch-handler request was cancelled" OR "race-network-and-fetch-handler"` — *Find implementation snippets, tests, and code reviews handling the distinct TypeError cancellation message in Service Worker Static Routing.* (8 returned)
  - `"race-network-and-fetch-handler" ("navigation preload" OR "preloadResponse") "service worker"` — *Discover developer guides and technical write-ups covering migration from Navigation Preload to Static Routing race mode.* (8 returned)
  - `"Intent to Ship" "race-network-and-fetch-handler" ("TypeError" OR "Blink")` — *Track official browser vendor intent threads, Chromium release milestones, and standards adoption status.* (8 returned)
  - `"race-network-and-fetch-handler" ("ERR_ABORTED" OR "Failed to fetch") telemetry OR error` — *Uncover developer discussions and bug reports regarding telemetry false positives and pre-settlement race cancellations.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "service-workers-static-routes" has no test results*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124748525830144)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124748525830144)
- [Specification](https://w3c.github.io/ServiceWorker/#dom-routersourceenum-race-network-and-fetch-handler)
- [Chromium Tracking Bug](https://crbug.com/584504247)
