# js-profiling in dedicated workers

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Origin trial

## Overview

Allows js-profiling in dedicated workers  This feature enables the JavaScript Self‑Profiling (js-profiling) API in Dedicated Workers, while remaining gated by Document Policy. It allows developers to obtain low‑overhead CPU attribution for JavaScript execution in workers, with Document Policy support for workers tracked separately.

### Motivation

Modern web applications increasingly offload performance‑critical work to Dedicated Workers to keep the main thread responsive. While the JavaScript Self‑Profiling API provides low‑overhead CPU attribution for JavaScript execution, it is currently unavailable in workers due to its reliance on Document Policy, leaving developers without visibility into where CPU time is spent during background computation.  Enabling js-profiling in Dedicated Workers fills this gap by allowing developers to capture representative JavaScript CPU profiles for worker execution, using the same explicit opt‑in and policy‑gated model already required for documents.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 200 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The 'js-profiling in dedicated workers' feature, championed by Microsoft Edge engineers, extends the JavaScript Self-Profiling API into dedicated worker scopes gated by Document Policy. Scheduled for an Origin Trial in Chromium 161, the enhancement aims to unlock low-overhead CPU attribution for background computation offloaded from the main thread. However, because the underlying Self-Profiling API has been confined to Chromium since version 94, this extension remains isolated from the rest of the web platform.

### Recommendations
- Actionable Advice: Teams maintaining intensive background worker pipelines should evaluate the feature during the Chrome Origin Trial strictly through defensive feature detection (\`'Profiler' in self\`). For production architectures requiring cross-browser observability, developers must continue relying on devtools traces and lightweight custom instrumentation rather than native self-profiling.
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
- **Chrome usage:** 0.00016% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/278))
- **Mozilla:** no position recorded ([standards position](https://github.com/mozilla/standards-positions/issues/477)) · concerns: `security`

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/BcJhW_qGFG4/m/BfzrKWV8AgAJ) *(groups.google.com)*
  > The \*\*"js-profiling in dedicated workers"\*\* platform feature enables the JS Self-Profiling API inside dedicated worker scopes \*\*Policy gating:\*\* It relies on \`Document-Policy: js-profiling\`
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13:21:00 -0700 Contact emails \[e...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Contact emails \[email&#160;protec...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11:57:39 -0800 Contact emails \[e...
- [\[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18167.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Alex Russell Fri, 11 Dec 2026 15:22:39 -0800 LGTM On Friday, Decembe...
- [Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15888.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers 'Michal Mocny' via blink-dev Thu, 19 Feb 2026 10:27:54 -0800 Neat! Jus...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg17436.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Thu, 10 Sep 2026 13:21:00 -0700 Contact...
- [\[blink-dev\] Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18166.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: js-profiling in dedicated workers Chromestatus Fri, 11 Dec 2026 13:09:12 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15887.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Chromestatus Thu, 19 Feb 2026 10:11:40 -0800 Contact emails \[email&#...
- [\[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg16028.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: js-profiling in dedicated workers Chromestatus Fri, 06 Mar 2026 11:57:39 -0800 Contact...
- [\[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg18167.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: js-profiling in dedicated workers Alex Russell Fri, 11 Dec 2026 15:22:39 -0800 LGTM On Frida...
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your s...
- [Other Spec Review: Document Policy and JS Self-Profiling in Dedicated Workers · Issue #1318 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1318) *(github.com · 2026-12-03T22:47:13)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > Other Spec Review: Document Policy and JS Self-Profiling in Dedicated Workers · Issue #1318 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...
- [Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers](http://www.mail-archive.com/blink-dev@chromium.org/msg15888.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5159559872249856`)*
  > Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Prototype: js-profiling in dedicated workers 'Michal Mocny' via blink-dev Thu, 19 Feb 2026 10:27:54 -0800...

## 📚 Platform Documentation & Specifications

- [w3.org](https://www.w3.org/groups/other/tag/activity) *(w3.org)*
- [js-profiling in dedicated workers · Issue #31 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/31) *(github.com)*
- [Other Spec Review: Document Policy and JS Self-Profiling in Dedicated Workers · Issue #1318 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1318) *(github.com)*
- [v147: MDN-shape upgrade for js-profiling in dedicated workers (weekly hardening remainder) by PaulKinlan · Pull Request #11 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/11) *(github.com)*
- [How document and permissions policies should apply to Workers · Issue #98 · w3c/tpac2026-breakouts · GitHub](https://github.com/w3c/tpac2026-breakouts/issues/98) *(github.com)*
- [Support Document Policy in dedicated module workers by chromium-wpt-export-bot · Pull Request #65449 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/65449) *(github.com)*
- [GitHub - WICG/js-self-profiling: Proposal for a programmable JS profiling API for collecting JS profiles from real end-user environments · GitHub](https://github.com/WICG/js-self-profiling) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 12 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5159559872249856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/DocumentPolicy/DocumentPolicyInWorkers.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"wicg.github.io/js-self-profiling" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"js-profiling in dedicated workers" API` — *Core feature API query* (8 returned)
  - `"js-profiling in dedicated workers" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"js-profiling" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"js-profiling in dedicated workers" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"js-profiling in dedicated workers" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"js-profiling" OR "js-self-profiling" "dedicated worker" (tutorial OR guide OR performance)` — *Discovers community developer guides, blogs, and performance profiling tutorials leveraging the JS Self-Profiling API inside dedicated web workers.* (8 returned)
  - `"new Profiler(" ("worker.js" OR "DedicatedWorkerGlobalScope") "js-profiling"` — *Locates real-world JavaScript code examples and API usage demonstrating the Profiler constructor instantiated in dedicated worker scripts.* (8 returned)
  - `"js-profiling" ("dedicated workers" OR "worker") (site:chromestatus.com OR site:developer.chrome.com OR site:webkit.org)` — *Tracks platform adoption milestones, browser release notes, and vendor implementation statuses across Chromium and WebKit.* (1 returned)
  - `"js-self-profiling" OR "js-profiling" ("DocumentPolicyInWorkers" OR "dedicated worker") site:github.com (issues OR discussions)` — *Finds technical discussions, standardisation feedback, and issues related to Document Policy gating for workers in GitHub repositories.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **2 verified relevant**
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
- **Sources cited by the AI synthesis:** 4 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 9 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5159559872249856)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5159559872249856)
- [Specification](https://wicg.github.io/js-self-profiling/#the-profiler-interface)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/482085416)
