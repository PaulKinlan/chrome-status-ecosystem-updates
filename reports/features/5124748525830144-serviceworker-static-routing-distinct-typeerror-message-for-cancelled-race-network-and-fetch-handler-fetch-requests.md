# ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests

> **Report Week:** 2026-W47 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

When a Service Worker matches a Static Routing rule with 'race-network-and-fetch-handler' and calls fetch(event.request) inside its fetch handler, Chromium deduplicates the network request. If that raced request is cancelled before response headers arrive (net::ERR\_ABORTED)—for example, when an offline fallback timer resolves event.respondWith() first or the navigation is aborted—Chromium now rejects the fetch(event.request) promise with TypeError("The service worker race-network-and-fetch-handler request was cancelled before 'fetch()' settled.") instead of the generic TypeError("Failed to fetch"). This matches Service Worker Navigation Preload (event.preloadResponse) and allows web applications to distinguish expected pre-settlement race cancellations from genuine network errors.  Note: This is a small behavioral refinement to the already-shipped Service Worker Static Routing API with no IDL or specification changes. Because web applications may observe the updated TypeError message string, we are sending an Intent to Ship directly for web compatibility review.

### Motivation

In Service Worker Navigation Preload (event.preloadResponse), Chromium already distinguishes pre-settlement cancellation (net::ERR\_ABORTED) from genuine network failures by rejecting event.preloadResponse with "The service worker navigation preload request was cancelled before 'preloadResponse' settled.". Offline-capable web applications migrating from Navigation Preload to Static Routing ('race-network-and-fetch-handler') inspect this cancellation message to suppress expected cancellation noise in client error telemetry while still alerting on genuine network outages. Because 'race-network-and-fetch-handler' currently collapses net::ERR\_ABORTED into TypeError("Failed to fetch"), migrating causes false-positive network error spikes and triggers unnecessary offline fallback paths.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 90 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** Shipping enabled by default in Chrome 159, this refinement updates Chromium's Service Worker Static Routing implementation when using the 'race-network-and-fetch-handler' strategy. When a raced network request is cancelled prior to header settlement, Chromium now rejects the fetch(event.request) promise with a distinct TypeError message rather than a generic 'Failed to fetch'. This brings parity with Service Worker Navigation Preload error handling while eliminating false-positive network failure noise in client telemetry.

### Recommendations
- Actionable Advice: Web application teams using 'race-network-and-fetch-handler' should update client error handlers to recognize the new TypeError message string alongside the legacy 'Failed to fetch' message. This ensures telemetry filters out expected race cancellations across older and newer browser releases without missing genuine network outages.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5124748525830144?gate=6076099216932864) *(chromestatus.com)*
  > When a Service Worker uses the \`'race-network-and-fetch-handler'\` routing rule and calls \`fetch(event.request)\` inside its fetch handler When a Service Worker uses the \`'race-network-and-fetch-handler'\` routing rule and calls \`fetch(event.request)\` i...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinc...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18001.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests
- [Static routing race-network-and-fetch-handler breaks request handling after service worker boot \[351796122\] - Chromium](https://issues.chromium.org/issues/351796122) *(issues.chromium.org)*
  > The resulting page will show “Generated navigation” but the page will stay white. &lt;strong&gt;The missing green color indicates that the raced network request was canceled even though the service worker was waiting for the response in order to hand it to...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: ServiceWorker Static Routin...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18001.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 12 planned queries — **8 verified relevant**
  - `"chromestatus.com/feature/5124748525830144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"crbug.com/584504247" -site:crbug.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"w3c.github.io/ServiceWorker" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" API` — *Core feature API query* (4 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"event.request" OR "event.respondwith" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Service Worker Static Routing" "race-network-and-fetch-handler" tutorial OR example` — *Discover practical developer guides and tutorials covering Service Worker Static Routing and race-network-and-fetch-handler error handling.* (8 returned)
  - `"The service worker race-network-and-fetch-handler request was cancelled before 'fetch()' settled"` — *Find exact code samples, tests, and web platform test references matching the updated TypeError exception string.* (7 returned)
  - `"race-network-and-fetch-handler" "Intent to Ship" OR "chromestatus"` — *Track Chromium Intent to Ship discussions, feature status updates, and browser standards review threads.* (8 returned)
  - `"race-network-and-fetch-handler" "TypeError" OR "Failed to fetch" OR "preloadResponse"` — *Locate web platform discussions and issue reports comparing Navigation Preload and Static Routing fetch cancellation behaviors.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **1 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "service-workers-static-routes" has no test results*
- **Sources cited by the AI synthesis:** 2 result(s) found — **1 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124748525830144)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124748525830144)
- [Specification](https://w3c.github.io/ServiceWorker/#dom-routersourceenum-race-network-and-fetch-handler)
- [Chromium Tracking Bug](https://crbug.com/584504247)
