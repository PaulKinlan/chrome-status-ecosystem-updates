# ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests

> **Report Week:** 2026-W52 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

When a Service Worker matches a Static Routing rule with 'race-network-and-fetch-handler' and calls fetch(event.request) inside its fetch handler, Chromium deduplicates the network request. If that raced request is cancelled before response headers arrive (net::ERR\_ABORTED)—for example, when an offline fallback timer resolves event.respondWith() first or the navigation is aborted—Chromium now rejects the fetch(event.request) promise with TypeError("The service worker race-network-and-fetch-handler request was cancelled before 'fetch()' settled.") instead of the generic TypeError("Failed to fetch"). This matches Service Worker Navigation Preload (event.preloadResponse) and allows web applications to distinguish expected pre-settlement race cancellations from genuine network errors.  Note: This is a small behavioral refinement to the already-shipped Service Worker Static Routing API with no IDL or specification changes. Because web applications may observe the updated TypeError message string, we are sending an Intent to Ship directly for web compatibility review.

### Motivation

In Service Worker Navigation Preload (event.preloadResponse), Chromium already distinguishes pre-settlement cancellation (net::ERR\_ABORTED) from genuine network failures by rejecting event.preloadResponse with "The service worker navigation preload request was cancelled before 'preloadResponse' settled.". Offline-capable web applications migrating from Navigation Preload to Static Routing ('race-network-and-fetch-handler') inspect this cancellation message to suppress expected cancellation noise in client error telemetry while still alerting on genuine network outages. Because 'race-network-and-fetch-handler' currently collapses net::ERR\_ABORTED into TypeError("Failed to fetch"), migrating causes false-positive network error spikes and triggers unnecessary offline fallback paths.

## Ecosystem Status

- **Momentum:** Moderate (+20 points since 2026-11-16; footprint 110 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Shipped enabled by default in Chromium 159 across Google Chrome and Microsoft Edge, this refinement replaces the generic TypeError("Failed to fetch") with an explicit cancellation message when deduplicated race-network-and-fetch-handler requests abort before headers settle. The update mirrors existing Service Worker Navigation Preload behavior to prevent false-positive error reporting during offline fallback races. However, it remains a Chromium-specific behavioral adjustment, with overall cross-engine interoperability for the static routing specification still in limited availability.

### Recommendations
- Actionable Advice: Teams migrating from Navigation Preload to Static Routing can immediately leverage this message in telemetry filters to silence expected race-cancellation noise in Chromium browsers. Because Safari and Firefox do not emit this distinct message, always write defensive error handlers that treat string matching as a progressive diagnostic enhancement rather than hard branching logic.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com)*
  > When \`fetch(event.request)\` is called within the handler, Chromium deduplicates the network request rather than making a duplicate call Previously, if that raced network request was aborted before response headers arrived (\`net::ERR\_ABORTED\`)—for ins...
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > This behavior mirrors Service Worker Navigation Preload (\`event.preloadResponse\`) and enables service workers to differentiate expected, pre-settlement race cancellations from genuine network failures without introducing any new IDL or specification ...
- [appspot.com](https://chromiumdash.appspot.com/commit/e825fb43d6f9d1e994a5dcf3c45df0f3437097d1) *(chromiumdash.appspot.com)*
  > The change was implemented in Blink’s \`FetchManager::Loader::DidFail()\` under the feature flag \`kServiceWorkerRaceNetworkRequestAbortedErrorMessage\`
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/master/third_party/blink/common/features.cc) *(chromium.googlesource.com)*
  > The change was implemented in Blink’s \`FetchManager::Loader::DidFail()\` under the feature flag \`kServiceWorkerRaceNetworkRequestAbortedErrorMessage\` Chromium commits indicate this dedicated message serves to align static routing race mechanics with n...
- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinc...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18001.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing:...
- [Google Chrome 159.0 (161.0 Bêta & Dev, 162.0 Canary) — n’1fo\[r-matik\]](https://www.n1fo.fr/telechargements/navigateurs-internet/google-chrome) *(n1fo.fr)*
  > Enabled by default: &lt;strong&gt;ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17995.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: ServiceWorker Static Routin...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18002.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5124748525830144`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17998.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg17996.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18000.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...
- [Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests](http://www.mail-archive.com/blink-dev@chromium.org/msg18001.html) *(mail-archive.com)* *(Cites: `https://crbug.com/584504247`)*
  > Re: \[blink-dev\] Intent to Ship: ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: ServiceWorker Stati...

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 49 result(s) found across 12 planned queries — **9 verified relevant**
  - `"chromestatus.com/feature/5124748525830144" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"crbug.com/584504247" -site:crbug.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (6 returned)
  - `"w3c.github.io/ServiceWorker" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" API` — *Core feature API query* (4 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"event.request" OR "event.respondwith" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"ServiceWorker Static Routing: Distinct TypeError message for cancelled race-network-and-fetch-handler fetch() requests" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"race-network-and-fetch-handler" "was cancelled before 'fetch()' settled" OR "Intent to Ship"` — *Finds Chromium blink-dev Intent to Ship threads, browser release notes, and commit logs introducing the refined TypeError message.* (6 returned)
  - `"race-network-and-fetch-handler" "addRoutes" "fetch(event.request)"` — *Locates real-world JavaScript code examples demonstrating ServiceWorker static routing rules combined with fetch handler request deduplication.* (8 returned)
  - `"race-network-and-fetch-handler" ("navigation preload" OR "preloadResponse") ("Failed to fetch" OR TypeError)` — *Surfaces technical articles and migration guides comparing error handling behaviors between Navigation Preload and Static Routing.* (7 returned)
  - `"race-network-and-fetch-handler" ("ERR_ABORTED" OR "Failed to fetch") (telemetry OR sentry OR error)` — *Discovers web developer discussions, issues, and sentiment regarding client-side telemetry noise and false-positive network error alerts.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "service-workers-static-routes", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "service-workers-static-routes" has no test results*
- **Sources cited by the AI synthesis:** 5 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5124748525830144)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5124748525830144)
- [Specification](https://w3c.github.io/ServiceWorker/#dom-routersourceenum-race-network-and-fetch-handler)
- [Chromium Tracking Bug](https://crbug.com/584504247)
