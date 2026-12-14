# WebTransport draining

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

WebTransport.draining is a promise that resolves when the server indicates that the WebTransport session will be gracefully retired. Applications can use this signal to establish a replacement session while existing streams and the current session remain usable.

### Motivation

A WebTransport server may need to retire a session for maintenance, load balancing, deployment, or connection-lifetime management. Without a draining signal, an application learns about this only when the session closes, which can cause an avoidable interruption while a replacement connection is established. The draining promise gives the application advance notice without changing the lifetime or usability of the current session.

## Ecosystem Status

- **Momentum:** Moderate (+20 points since 2026-11-16; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** WebTransport.draining resolves a long-standing operational hurdle for real-time web applications by providing a client promise that fulfills when a server signals graceful retirement via HTTP/3 DRAIN\_WEBTRANSPORT\_SESSION capsules or GOAWAY frames. Shipping enabled by default in Chromium and Microsoft Edge 158, the API enables seamless zero-downtime session handovers without prematurely severing active streams or datagram traffic. Multi-engine alignment is strong, with Mozilla actively landing neqo-backed implementation fixes in Gecko and WebKit maintaining an officially supportive posture toward the WebTransport standard.

### Recommendations
- Actionable Advice: Teams maintaining WebTransport services should feature-detect the property using \`'draining' in transport\` and attach a handler to preemptively initiate new session handshakes and stop creating new streams while existing ones finish. Applications should continue maintaining resilient fallback handling on \`transport.closed\` to support older clients and browsers where draining signals are not yet exposed.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 78.4% · Edge 78.4% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83.7% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00026% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img480-dot-cr-status.appspot.com/feature/6427766428925952?gate=4865096399585280) *(img480-dot-cr-status.appspot.com)*
  > In HTTP/3 and WebTransport architectures, servers periodically need to shut down or rotate connections for rolling deployments, load balancing, or routine infrastructure maintenance Before this feature, a client only learned a session was ending when...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/033691e2ca005b97e379e9b43c425be1bf7fda8c) *(chromium.googlesource.com)*
  > \*\*Zero-Downtime Rollover:\*\* When the promise fulfills (triggered by an HTTP/3 \`DRAIN\_WEBTRANSPORT\_SESSION\` capsule or a \`GOAWAY\` frame), existing streams and in-flight datagrams remain functional \*\*Source:\*\* \[Chrome Platform Status – WebTransport dra...
- [googleusercontent.com](https://doc-21lg-2500-issuetracker.googleusercontent.com/issues/567785962) *(doc-21lg-2500-issuetracker.googleusercontent.com)*
  > \*\*DevTools & Observability:\*\* Discussions across the Chromium issue tracker and Chrome DevTools Protocol (CDP) have pushed to expose the draining state directly within the DevTools Network panel, allowing developers to visually debug session handover...
- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\] Explainer https://github.com/...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., Chromestatus wrote: \*Contact em...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15, 2026 at 5:47:21 PM UTC-7 Mik...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20 01:36, Alex Russell wrote: LG...
- [WebTransport API cheat sheet \| WebTransport Day](https://webtransport.day/cheatsheet) *(webtransport.day · 2026-10-28T00:00:00)*
  > &lt;strong&gt;Draining&lt;/strong&gt; is only a request: either side may keep using the session, but the app is expected to wrap up soon.
- [WebTransport glossary \| WebTransport Day](https://webtransport.day/glossary) *(webtransport.day · 2026-10-28T00:00:00)*
  > At the protocol level the &lt;strong&gt;HTTP/3 draft signals draining with a WT\_DRAIN\_SESSION capsule or an HTTP/3 GOAWAY&lt;/strong&gt;.
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > &lt;strong&gt;WebTransport&lt;/strong&gt;.&lt;strong&gt;draining&lt;/strong&gt; is a promise that resolves when the server indicates that the WebTransport session will be gracefully retired.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17754.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport draining Chromestatus Thu, 15 Oct 2026 14:50:06 -0700 Contact emails \[email&#160;protected\] Explainer https://g...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17761.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Mike Taylor Thu, 15 Oct 2026 17:47:21 -0700 LGTM1 On 10/15/26 5:49 p.m., Chromestatus wrote: \*...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17795.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Alex Russell Mon, 19 Oct 2026 16:36:47 -0700 LGTM2 On Thursday, October 15, 2026 at 5:47:21 PM...
- [Re: \[blink-dev\] Intent to Ship: WebTransport draining](http://www.mail-archive.com/blink-dev@chromium.org/msg17812.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6427766428925952`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport draining Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport draining Daniel Bratell Wed, 21 Oct 2026 07:48:16 -0700 LGTM3 /Daniel On 2026-10-20 01:36, Alex Russell...

## 📚 Platform Documentation & Specifications

- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230405) *(w3.org)*
- [WebTransport API - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) *(developer.mozilla.org)*
- [WebTransport: draining property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/draining) *(developer.mozilla.org)*
- [WebTransport.draining docs by hamishwillee · Pull Request #45306 · mdn/content · GitHub](https://github.com/mdn/content/pull/45306) *(github.com)*
- [WebTransport](https://www.w3.org/TR/2024/WD-webtransport-20240531) *(w3.org)*
- [WebTransport](https://www.w3.org/TR/2023/WD-webtransport-20230712) *(w3.org)*
- [WebTransport - Research browser WebTransport and exporter constraints for Tunnel design · Issue #515 · runewarp/runewarp · GitHub](https://github.com/runewarp/runewarp/issues/515) *(github.com)*
- [Draining WebTransport connections · Issue #432 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/432) *(github.com)*
- [WebTransport http2 idea's suggestions · Issue #518 · w3c/webtransport · GitHub](https://github.com/w3c/webtransport/issues/518) *(github.com)*
- [2060466 - \[wpt-sync\] Sync PR 61713 - WebTransport: draining promise implementation](https://bugzilla.mozilla.org/show_bug.cgi?id=2060466) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 12 planned queries — **17 verified relevant**
  - `"chromestatus.com/feature/6427766428925952" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"w3c.github.io/webtransport" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport draining" API` — *Core feature API query* (8 returned)
  - `"WebTransport draining" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"webtransport.draining" OR "connection-lifetime" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport draining" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport draining" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"WebTransport" "draining" (tutorial OR guide OR "graceful shutdown")` — *Finds developer guides and articles explaining how to handle graceful session retirement and connection handoff with WebTransport.* (8 returned)
  - `"WebTransport" ("transport.draining" OR "session.draining") (await OR promise)` — *Discovers real-world JavaScript and TypeScript code snippets demonstrating handling of the transport.draining promise.* (8 returned)
  - `"WebTransport" "draining" ("Intent to Ship" OR "Chrome Status" OR "Chromium")` — *Tracks browser engine implementation milestones, feature shipping intents, and platform status updates.* (7 returned)
  - `site:github.com/w3c/webtransport "draining" OR "WebTransport.draining"` — *Surfaces specification issues, working group consensus discussions, and pull requests regarding the draining API lifecycle.* (5 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **3 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 78.4% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6427766428925952)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6427766428925952)
- [Specification](https://w3c.github.io/webtransport/#dom-webtransport-draining)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/564353368)
