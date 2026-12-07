# WebTransport congestion control

> **Report Week:** 2026-W50 | **Milestone:** Chrome 159 | **Category:** Enabled by default

## Overview

Adds the congestionControl constructor option and read-only attribute to WebTransport. Applications can request "default", "throughput", or "low-latency" behavior, allowing the user agent to select suitable congestion-control behavior for each session.

### Motivation

WebTransport applications have different performance requirements. Interactive applications prioritize low latency, while bulk transfers prioritize throughput. This hint lets applications express that preference without selecting or controlling a specific congestion-control algorithm.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-09; footprint 310 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** WebTransport congestion control introduces high-level performance hints ('default', 'throughput', 'low-latency') that allow web applications to express session-level transport preferences to the user agent. With Chrome 159 shipping full support by mapping low-latency preferences to algorithms like BBRv2, the feature builds upon WebTransport's Baseline availability across major browser engines. While Firefox and Safari accept the spec-compliant syntax, both currently fall back to standard congestion control behavior in practice.

### Recommendations
- Actionable Advice: Development teams can safely pass 'low-latency' or 'throughput' in their WebTransport constructor options today, as the spec guarantees non-breaking silent fallback to 'default' when unsupported. After session creation, applications should inspect the read-only 'transport.congestionControl' property to confirm whether the requested preference was granted by the user agent.
- Shipping enabled by default in Chrome 159. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @larseggert: "CC @jesup @omansfeld @mxinden..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebTransport congestion control option and attribute](https://github.com/WebKit/standards-positions/issues/734) [open]
- **Mozilla:** [WebTransport congestion control option and attribute](https://github.com/mozilla/standards-positions/issues/1472) [open]

## Web-features Group

*group-level data: web-features [`webtransport`](https://webstatus.dev/features/webtransport), shared with 18 other ChromeStatus features*

- Share of tests passing in the web-features group `webtransport` on [wpt.fyi](https://wpt.fyi/results?q=feature:webtransport) (via webstatus.dev) — stable: Chrome 52.3% · Edge 52.3% · Firefox 75.8% · Safari 38.6%; experimental: Chrome 83.7% · Edge 83% · Firefox 83.7% · Safari 68%
- **Chrome usage:** 0.00039% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/80))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/167))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/18))

## 📰 Ecosystem Blogs & Articles

- [openreplay.com](https://blog.openreplay.com/low-latency-browser-communication-webtransport) *(blog.openreplay.com)*
  > This feature allows web applications to express a high-level performance preference when establishing an HTTP/3 transport session
- [trade-assistance.com](https://trade-assistance.com/blog/webtransport-chrome-159-firefox-160-datagram-streams-send-order) *(trade-assistance.com)*
  > \`"throughput"\`: Optimizes bandwidth utilization, making it ideal for bulk file uploads or background synchronization \`"low-latency"\`: Minimizes queueing delays and buffering, targeting interactive applications like cloud gaming, live audio/video stre...
- [appspot.com](https://2016-01-12-dot-cr-status.appspot.com/feature/5180947573112832/activity) *(2016-01-12-dot-cr-status.appspot.com)*
  > Because \`congestionControl\` is implemented as a \*\*hint\*\* rather than a strict command, the browser attempts to select an appropriate congestion control algorithm (such as BBR or CUBIC) for the session \*\*Privacy & Security\*\*: The feature poses minimal...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/webtransport-congestion-control) *(chrome-platform-showcase.com)*
  > If the user agent cannot satisfy the requested preference, it silently falls back to \`"default"\` Developers can inspect \`transport.congestionControl\` to read back the active behavior granted by the browser
- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[email&#160;protected\] Explainer...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/26 6:45 p.m., Chromestatus wrot...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17785.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 13:01:09 -0700 Thank you all. I’ve ...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17784.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Dan Clark' via blink-dev Mon, 19 Oct 2026 11:44:45 -0700 LGTM2 On Monday, October 1...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17750.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 15 Oct 2026 11:41:47 -0700 Thanks, the existing...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we update the positions of other br...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm concerned that shipping this is pre...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17888.html) *(mail-archive.com)*
  > This is an incremental implementation of an API already defined in the &lt;strong&gt;W3C WebTransport&lt;/strong&gt; specification and covered by the broader WebTransport TAG review…
- [Microsoft Edge 159 web platform release notes (Dec. 10, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/159) *(learn.microsoft.com · 2026-11-21T00:00:00)*
  > The WebTransport() constructor ... and &lt;strong&gt;WebTransport instances now have a read-only congestionControl property&lt;/strong&gt;.
- [Chrome 159 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/159) *(chromestatus.com)*
  > Adds the congestionControl constructor option and read-only attribute to &lt;strong&gt;WebTransport&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17886.html) *(mail-archive.com)*
  > &lt;strong&gt;Adds the congestionControl constructor option and read-only&lt;/strong&gt; · attribute to WebTransport. Applications can request &quot;default&quot;,
- [How to Implement WebTransport API using JS?](https://www.videosdk.live/developer-hub/webtransport/webtransport-api) *(videosdk.live)*
  > Choose congestion control per stream. Interactive traffic should &lt;strong&gt;request low-latency mode&lt;/strong&gt;; bulk transfers like asset downloads should request…
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17857.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected to happen organically through existing&lt;/strong&gt; WebTransport applications and documentation.
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17846.html) *(mail-archive.com)*
  > &lt;strong&gt;Adoption is expected to happen organically through existing&lt;/strong&gt; WebTransport applications and documentation.
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17804.html) *(mail-archive.com)*
  > &lt;strong&gt;Adds the congestionControl constructor option and read-only&lt;/strong&gt; · attribute to WebTransport. Applications can request &quot;default&quot;,
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17847.html) *(mail-archive.com)*
  > &lt;strong&gt;Expected to be adopted by games, interactive media&lt;/strong&gt;, · remote-interaction applications, and bulk-transfer services that · WebTransport applications and documentation.
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17815.html) *(mail-archive.com)*
  > &lt;strong&gt;Expected to be adopted by games, interactive media&lt;/strong&gt;, · remote-interaction applications, and bulk-transfer services that need
- [minutes-115-webtrans-202211101300-00](https://datatracker.ietf.org/meeting/115/materials/minutes-115-webtrans-202211101300-00) *(datatracker.ietf.org)*
  > &lt;strong&gt;The constructor argument allows the application to request an algorithm class (&quot;default&quot;, &quot;low latency&quot; or &quot;throughput&quot;)&lt;/strong&gt;, and the readonly attribute allows the application to see what is…
- [WebTransport Explained \| Egnworks](https://www.egnworks.com/blog/webtransport-explained) *(egnworks.com · 2026-09-24T00:00:00)*
  > &lt;strong&gt;congestionControl hints whether the connection should tune itself for &quot;throughput&quot; or &quot;low-latency&lt;/strong&gt;&quot;, and allowPooling controls whether…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17735.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebTransport congestion control Chromestatus Wed, 14 Oct 2026 22:53:52 -0700 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17748.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Mike Taylor Thu, 15 Oct 2026 10:13:09 -0700 On 10/14/26 6:45 p.m., Chromes...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17785.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Mon, 19 Oct 2026 13:01:09 -0700 Thank you ...
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com · 2026-10-21T17:43:58)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17784.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Dan Clark' via blink-dev Mon, 19 Oct 2026 11:44:45 -0700 LGTM2 On Monday,...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17750.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control 'Monica Chintala' via blink-dev Thu, 15 Oct 2026 11:41:47 -0700 Thanks, th...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17783.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Alex Russell Mon, 19 Oct 2026 11:30:39 -0700 Can we update the positions o...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17789.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5180947573112832`)*
  > Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: WebTransport congestion control Reilly Grant Mon, 19 Oct 2026 14:33:17 -0700 I'm concerned that shipping t...
- [Re: \[blink-dev\] Intent to Ship: WebTransport congestion control](http://www.mail-archive.com/blink-dev@chromium.org/msg17888.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/webtransport/blob/main/explainer.md`)*
  > This is an incremental implementation of an API already defined in the &lt;strong&gt;W3C WebTransport&lt;/strong&gt; specification and covered by the broader WebTransport TAG review…

## 📚 Platform Documentation & Specifications

- [WebTransport: congestionControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/congestionControl) *(developer.mozilla.org)*
- [WebTransport: WebTransport() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport/WebTransport) *(developer.mozilla.org)*
- [WebTransport congestion control option and attribute · Issue #734 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/734) *(github.com)*
- [WebTransport congestion control option and attribute · Issue #1472 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1472) *(github.com)*
- [WebTransport - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 75 result(s) found across 12 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/5180947573112832" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/w3c/webtransport/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"www.w3.org/TR/webtransport" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebTransport congestion control" API` — *Core feature API query* (8 returned)
  - `"WebTransport congestion control" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"read-only" OR "low-latency" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebTransport congestion control" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebTransport congestion control" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebTransport" "congestionControl" tutorial OR guide ("low-latency" OR "throughput")` — *Searches for developer guides, tutorials, and blog posts explaining how to use WebTransport congestion control hints.* (8 returned)
  - `"new WebTransport" "congestionControl" ("low-latency" OR "throughput") example` — *Finds code snippets and JavaScript API usage examples showing the congestionControl WebTransport constructor option.* (8 returned)
  - `"WebTransport" "congestionControl" "intent to ship" OR chromestatus` — *Tracks browser vendor implementation status, Intent to Ship announcements, and feature adoption across engines.* (8 returned)
  - `site:news.ycombinator.com OR site:reddit.com "WebTransport" "congestionControl"` — *Discovers community sentiment, developer feedback, and discussions about WebTransport congestion control hints.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webtransport", shared with 18 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webtransport": Chrome 52.3% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5180947573112832)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5180947573112832)
- [Specification](https://www.w3.org/TR/webtransport/#dom-webtransportoptions-congestioncontrol)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/501268547)
