# Disconnect WebSockets on BFCache entry

> **Report Week:** 2026-W52 | **Milestone:** Chrome 157 | **Category:** Stepped rollout

## Overview

Chrome is changing its behavior to allow pages with active WebSocket connections to enter the Back/Forward Cache. To achieve this, active WebSockets are now disconnected when a page is cached. Previously, active WebSocket connections prevented pages from entering BFCache.  To revert to the previous behavior (preventing pages with active WebSockets from entering BFCache), we previously provided a \[BackForwardCacheForWebSocketsAllowed\](https://chromeenterprise.google/policies/#BackForwardCacheForWebSocketsAllowed) policy. Admins can set this policy to \_Disabled\_ , which will prevent breakage in legacy apps that lack WebSocket reconnection logic. This policy will be deprecated in Chrome 157.   For more information on BFCache, see \[Test back/forward cache\](https://developer.chrome.com/docs/devtools/application/back-forward-cache).

### Motivation

Currently, any active WebSocket connection forces the browser to discard the page when the user navigates away, preventing it from being stored in the Back/Forward Cache (BFCache).  We are changing this behavior to allow these pages to be cached by closing any active WebSocket connections upon entry. This approach mirrors the behavior for WebTransport.  For web developers, this change is designed to be compatible with existing patterns. When a page is restored from BFCache, the browser fires the error and close events, enabling applications to simply trigger their existing reconnection logic to pick up where they left off.

## Ecosystem Status

- **Momentum:** Moderate (+40 points since 2026-11-16; footprint 320 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium has transitioned its Back/Forward Cache (BFCache) behavior to disconnect active WebSocket connections upon cache entry rather than disqualifying pages from being cached entirely, with its temporary enterprise policy escape hatch deprecated in Chrome 157. This aligns the WebSocket specification with existing WebTransport mechanics and brings Chromium into harmony with long-standing Safari behavior and an officially positive Mozilla consensus. Developer perception is favorable toward the resulting performance and navigation speedups, though the transition has surfaced breakage in legacy real-time applications and SDKs that lack automatic reconnection logic.

### Recommendations
- Actionable Advice: Audit WebSocket management to ensure clients listen to standard close and error events or hook into the \`pageshow\` lifecycle event (verifying \`event.persisted\`) to reconnect seamlessly. Avoid permanently destroying socket managers or tearing down state inside \`pagehide\` handlers without first checking if the document is being persisted into the cache.
- Standards Activity (Mozilla): Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/WebKit/standards-positions/issues/648) [open]
- **Mozilla:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/mozilla/standards-positions/issues/1390) [closed]

## 📰 Ecosystem Blogs & Articles

- [WebSockets and bfcache: Chrome 150 Still Said 'websocket' — jangwook.net Archive](https://jangwook.net/en/blog/en/websocket-bfcache-eligibility-remeasure) *(jangwook.net)*
  > Historically, an active WebSocket connection was an explicit blocker for Chrome’s \*\*Back/Forward Cache (BFCache)\*\* Because a backgrounded or cached tab cannot maintain a live network socket, Chrome previously discarded the entire page upon navigation...
- [New in Chrome 149  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-149) *(developer.chrome.com)*
  > Starting in \*\*Chrome 149\*\*, Chrome updated this behavior \*\*Automatic Disconnection\*\*: Instead of rendering a page ineligible for BFCache, the browser automatically closes active WebSocket connections when the page enters the BFCache
- [Handling Bfcache With Active WebSocket Connections In React: A Complete Tutorial \| Neuraldemy](https://neuraldemy.com/handling-bfcache-with-active-websocket-connections-in-react) *(neuraldemy.com)*
  > Robust real-time applications with built-in reconnection logic automatically re-establish their sockets upon page restoration (\`pageshow\` event where \`event.persisted === true\`) It provides best-practice code snippets showing developers how to handle...
- [chromestatus.com](https://chromestatus.com/feature/5068439115923456/activity) *(chromestatus.com)*
  > \*\*Enterprise Control & Deprecation\*\*: To accommodate legacy enterprise applications lacking WebSocket reconnect handlers, Google introduced the \`BackForwardCacheForWebSocketsAllowed\` policy to temporarily revert to the old behavior
- [microsoft.com](https://learn.microsoft.com/ga-ie/deployedge/microsoft-edge-policies/backforwardcacheforwebsocketsallowed) *(learn.microsoft.com)*
  > \*\*Enterprise Control & Deprecation\*\*: To accommodate legacy enterprise applications lacking WebSocket reconnect handlers, Google introduced the \`BackForwardCacheForWebSocketsAllowed\` policy to temporarily revert to the old behavior This policy is dep...
- [whoooop.co.uk](https://whoooop.co.uk/blog/bfcache-not-working) *(whoooop.co.uk)*
  > Prior to this change, active WebSocket interaction with BFCache was undefined in the HTML standard, creating browser divergence: WebKit (Safari) had already been closing WebSockets on entry, while Chromium and Firefox evicted pages \*\*Source\*\*: \*jangw...
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: Disconnect...
- [\[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16328.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Chromestatus Fri, 17 Apr 2026 03:17:18 -0700 Contact emails \[ema...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16330.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Adam Rice Fri, 17 Apr 2026 05:56:53 -0700 Robust users o...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blink-dev Fri, 17 Apr 2026 08:01:0...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16329.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Yoav Weiss (@Shopify) Fri, 17 Apr 2026 04:08:34 -0700 Wh...
- [Chrome 149  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/149) *(developer.chrome.com · 2026-06-02T00:00:00)*
  > Active &lt;strong&gt;WebSocket&lt;/strong&gt; connections no longer prevent a page from entering the Back/Forward Cache (&lt;strong&gt;bfcache&lt;/strong&gt;).
- [BackForwardCacheForWebSocketsAllowed: Microsoft Edge BFCache Policy Guide \| IT trip](https://en.ittrip.xyz/windows/edge/edge-websocket-bfcache) *(en.ittrip.xyz · 2026-08-25T02:40:59)*
  > In that state, &lt;strong&gt;Edge disconnects active WebSockets before caching the page&lt;/strong&gt;, then restores the page with those connections closed.
- [Chrome 149 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-149-beta) *(developer.chrome.com · 2026-05-06T00:00:00)*
  > By closing connections on &lt;strong&gt;bfcache entry&lt;/strong&gt; instead of marking the document as ineligible, the browser allows pages with active &lt;strong&gt;websockets&lt;/strong&gt; to…
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=152&featId=5148353408139264) *(chromeenterprise.google · 2026-11-04T13:09:25)*
  > To achieve this, &lt;strong&gt;active WebSockets are now disconnected when a page is cached&lt;/strong&gt;.
- [Microsoft Edge Browser Policy Documentation BackForwardCacheForWebSocketsAllowed \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/backforwardcacheforwebsocketsallowed) *(learn.microsoft.com · 2026-10-22T00:00:00)*
  > &lt;strong&gt;This policy controls whether active WebSocket connections are disconnected when a page enters back/forward cache&lt;/strong&gt;.
- [Allow Back/Forward Cache for WebSockets (deprecated) - ADMX Viewer](https://gpedit.tplant.com.au/en-us/policy/msedge/BackForwardCacheForWebSocketsAllowed) *(gpedit.tplant.com.au)*
  > Policy Details: &lt;strong&gt;Policy Name: BackForwardCacheForWebSocketsAllowed&lt;/strong&gt; · Registry Key: Software\\Policies\\Microsoft\\Edge
- [Microsoft Edge Beta 152.0.4191.10: Changes to Test Before Stable \| IT trip](https://en.ittrip.xyz/windows/edge/edge-beta-152-test-guide) *(en.ittrip.xyz · 2026-08-25T11:26:41)*
  > &lt;strong&gt;Edge 152 adds the BackForwardCacheForWebSocketsAllowed policy&lt;/strong&gt;. When it is enabled or left unconfigured, Edge disconnects an active WebSocket when the page enters the…
- [Microsoft Edge Browser Policy Documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies) *(learn.microsoft.com · 2026-12-09T00:00:00)*
  > BackForwardCacheForWebSocketsAllowed · &lt;strong&gt;Allow Back/Forward Cache for WebSockets (deprecated)&lt;/strong&gt;
- [Microsoft Edge 157 Stable is now available](https://winaero.com/microsoft-edge-157-stable-is-now-available) *(winaero.com · 2026-11-06T20:43:57)*
  > BackForwardCacheForWebSocketsAllowed - &lt;strong&gt;enables the use of Back/Forward Cache for WebSockets&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: ...
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed i...
- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh y...
- [\[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16328.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Chromestatus Fri, 17 Apr 2026 03:17:18 -0700 Contact e...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16330.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Adam Rice Fri, 17 Apr 2026 05:56:53 -0700 Robu...
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com · 2026-08-12T17:37:25)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to re...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blink-dev Fri, 17 Apr 20...
- [Document Chrome bfcache support for websockets and unload by tunetheweb · Pull Request #30473 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30473) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > websocket - &lt;strong&gt;https://chromestatus.com/feature/5068439115923456&lt;/strong&gt;. Summary A follow on from #30179. See discussion with @chrisdavidmills there.
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12349`)*
  > 12349 (by llannasatoll) &lt;strong&gt;https://github.com/whatwg/html/pull/12349&lt;/strong&gt; 12348 (by bakkot) · whatwg/html/issues/617 ... (by marcoscaceres) https://github.com/whatwg/html/pull/12353 - 12352 (by…
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16329.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/12349`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Yoav Weiss (@Shopify) Fri, 17 Apr 2026 04:08:3...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Monitoring_bfcache_blocking_reasons) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/12085) *(github.com)*
- [github.com](https://github.com/Automattic/jetpack/issues/45149) *(github.com)*
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com)*
- [Document Chrome bfcache support for websockets and unload by tunetheweb · Pull Request #30473 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30473) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)*
- [WebSocket does not reconnect on Chrome 149 after switching apps on mobile · Issue #6804 · phoenixframework/phoenix](https://github.com/phoenixframework/phoenix/issues/6804) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 11 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5068439115923456" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/whatwg/html/pull/12349" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"Disconnect WebSockets on BFCache entry" API` — *Core feature API query* (8 returned)
  - `"Disconnect WebSockets on BFCache entry" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromeenterprise.google" OR "developer.chrome" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Disconnect WebSockets on BFCache entry" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Disconnect WebSockets on BFCache entry" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"WebSocket" "BFCache" reconnect OR disconnect tutorial` — *Find developer guides and tutorials detailing how to handle WebSocket reconnections when BFCache is enabled.* (8 returned)
  - `window.addEventListener("pageshow") WebSocket reconnect BFCache persisted` — *Locate JavaScript code examples handling WebSocket reconnection during BFCache pageshow events.* (8 returned)
  - `"BackForwardCacheForWebSocketsAllowed"` — *Search for enterprise administrative documentation, policy announcements, and deprecation details for WebSocket BFCache behavior.* (8 returned)
  - `"WebSocket" "BFCache" OR "Back/Forward Cache" site:chromestatus.com OR site:groups.google.com/a/chromium.org` — *Track Chromium Intent to Ship discussions, developer feedback, and web standards rationale for closing WebSockets on BFCache entry.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068439115923456)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068439115923456)
- [Specification](https://github.com/whatwg/html/pull/12349)
- [Chromium Tracking Bug](https://g-issues.chromium.org/issues/467838624)
