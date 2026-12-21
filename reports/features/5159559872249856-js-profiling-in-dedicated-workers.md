# js-profiling in dedicated workers

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Origin trial

## Overview

Allows js-profiling in dedicated workers  This feature enables the JavaScript Self‑Profiling (js-profiling) API in Dedicated Workers, while remaining gated by Document Policy. It allows developers to obtain low‑overhead CPU attribution for JavaScript execution in workers, with Document Policy support for workers tracked separately.

### Motivation

Modern web applications increasingly offload performance‑critical work to Dedicated Workers to keep the main thread responsive. While the JavaScript Self‑Profiling API provides low‑overhead CPU attribution for JavaScript execution, it is currently unavailable in workers due to its reliance on Document Policy, leaving developers without visibility into where CPU time is spent during background computation.  Enabling js-profiling in Dedicated Workers fills this gap by allowing developers to capture representative JavaScript CPU profiles for worker execution, using the same explicit opt‑in and policy‑gated model already required for documents.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 200 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The 'js-profiling in dedicated workers' feature extends the JavaScript Self-Profiling API to worker threads by enabling Document Policy propagation and enforcement in Dedicated Workers. Led by Microsoft Edge and Chromium engineers as an Origin Trial in Chrome 161, it aims to eliminate a major production telemetry blind spot for compute-intensive web applications. However, because the underlying JS Self-Profiling specification remains unimplemented outside Chromium, the feature inherits substantial cross-browser interoperability barriers.

### Recommendations
- Actionable Advice: Teams running CPU-heavy logic in Web Workers should test the Origin Trial behind feature detection ('Profiler' in self) paired with the appropriate Document-Policy HTTP header, but must treat collected profiles purely as progressive real-user monitoring (RUM) telemetry rather than an architectural dependency.
- In active Origin Trial in Chrome 161. Validate API ergonomics in staging/pilot environments before general availability.
- Standards Activity (WebKit): Latest discussion from @monica-ch: "Thanks @kmiller68   1. UA-enforced sample limits: The \[spec\](https://wicg.github.io/js-self-profiling/#states) makes sampling best-effort and explicit..."
- Standards Activity (Mozilla): Latest discussion from @sefeng211: "Side note: Apple was strongly against this API during TPAC 2020...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [JS Self-Profiling API (including the Markers extension)](https://github.com/WebKit/standards-positions/issues/717) [open]
- **Mozilla:** [JS Self-Profiling API](https://github.com/mozilla/standards-positions/issues/477) [open]
- **W3C TAG:** [Other Spec Review:  Document Policy and JS Self-Profiling in Dedicated Workers](https://github.com/w3ctag/design-reviews/issues/1318) [open]

## Web-features Group

*group-level data: web-features [`profiler`](https://webstatus.dev/features/profiler), shared with 2 other ChromeStatus features*

- Share of tests passing in the web-features group `profiler` on [wpt.fyi](https://wpt.fyi/results?q=feature:profiler) (via webstatus.dev) — stable: Chrome 64.3% · Edge 64.3% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%
- **Chrome usage:** 0.0003% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/278))
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/477)) · concerns: `security`

## 📰 Ecosystem Blogs & Articles

- [956688 - chromium - An open-source project to help move the web forward. - Monorail](https://bugs.chromium.org/p/chromium/issues/detail?id=956688) *(bugs.chromium.org)*
  > This limitation existed because the API requires an explicit opt-in via \*\*Document Policy\*\* (\`Document-Policy: js-profiling\`), and Document Policy propagation to worker contexts was historically undefined
- [chromestatus.com](https://chromestatus.com/feature/6242687411945472) *(chromestatus.com)*
  > By extending \*\*Document Policy enforcement and inheritance to Dedicated Workers\*\*, browsers unlocked the \`js-profiling\` feature within worker threads Developers and observability tools can now obtain low-overhead, sampled CPU stack traces directly in...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13:21:00 -0700 Contact emails \[e...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Contact emails \[email&#160;protec...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11:57:39 -0800 Contact emails \[e...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 Contact emails \[email&#160;prot...
- [\[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18167.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Alex Russell Fri, 11 Dec 2026 15:22:39 -0800 LGTM On Friday, Decembe...
- [Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15888.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers 'Michal Mocny' via blink-dev Thu, 19 Feb 2026 10:27:54 -0800 Neat! Jus...
- [dedicated-worker-data.https.html - mozsearch](https://searchfox.org/firefox-main/source/testing/web-platform/tests/js-self-profiling/with-document-policy/dedicated-worker-data.https.html) *(searchfox.org)*
  > /js-self-&lt;strong&gt;profiling&lt;/strong&gt;/with-&lt;strong&gt;document-policy&lt;/strong&gt;/dedicated-worker-data.https.html - WPT Dashboard Interop Dashboard
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > This feature &lt;strong&gt;enables the JavaScript Self‑Profiling (js-profiling) API in Dedicated Workers, while remaining gated by Document Policy&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13:21:00 -0700 Contact...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Contact emails \[email&#...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11:57:39 -0800 Contact...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 Contact emails \[email...
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your s...
- [\[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18167.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Alex Russell Fri, 11 Dec 2026 15:22:39 -0800 LGTM On Frida...
- [Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15888.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers 'Michal Mocny' via blink-dev Thu, 19 Feb 2026 10:27:54 -0800...

## 📚 Platform Documentation & Specifications

- [Other Spec Review: Document Policy and JS Self-Profiling in Dedicated Workers · Issue #1318 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1318) *(github.com)*
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com)*
- [v147: MDN-shape upgrade for js-profiling in dedicated workers (weekly hardening remainder) by PaulKinlan · Pull Request #11 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/11) *(github.com)*
- [js-self-profiling/README.md at main · WICG/js-self-profiling · GitHub](https://github.com/WICG/js-self-profiling/blob/main/README.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5159559872249856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/DocumentPolicy/DocumentPolicyInWorkers.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"wicg.github.io/js-self-profiling" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"js-profiling in dedicated workers" API` — *Core feature API query* (8 returned)
  - `"js-profiling in dedicated workers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"js-profiling" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"js-profiling in dedicated workers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"js-profiling in dedicated workers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"js-profiling" OR "js self-profiling" "dedicated worker" tutorial OR guide` — *Find developer tutorials and guides detailing how to profile JavaScript CPU execution within dedicated workers.* (8 returned)
  - `"new Profiler" worker "js-profiling" OR "Document-Policy" sample OR example` — *Search for real-world JavaScript code snippets and syntax for initializing the JS Self-Profiling API in background worker contexts.* (8 returned)
  - `"js-profiling" worker chromestatus OR "Document Policy" site:chromestatus.com OR site:developer.chrome.com` — *Locate official browser implementation status updates, intent to ship announcements, and documentation for worker profiling.* (2 returned)
  - `"js-profiling" worker OR "dedicated worker" site:github.com/WICG OR site:bugs.chromium.org` — *Identify browser standards discussions, issue tracker entries, and design feedback around bringing Document Policy and Profiler to workers.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "profiler", shared with 2 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "profiler": Chrome 64.3% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 9 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5159559872249856)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5159559872249856)
- [Specification](https://wicg.github.io/js-self-profiling/#the-profiler-interface)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/482085416)
