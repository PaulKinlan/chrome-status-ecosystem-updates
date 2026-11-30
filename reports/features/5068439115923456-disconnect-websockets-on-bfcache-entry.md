# Disconnect WebSockets on BFCache entry

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Stepped rollout

## Overview

Chrome is changing its behavior to allow pages with active WebSocket connections to enter the Back/Forward Cache. To achieve this, active WebSockets are now disconnected when a page is cached. Previously, active WebSocket connections prevented pages from entering BFCache.  To revert to the previous behavior (preventing pages with active WebSockets from entering BFCache), we previously provided a \[BackForwardCacheForWebSocketsAllowed\](https://chromeenterprise.google/policies/#BackForwardCacheForWebSocketsAllowed) policy. Admins can set this policy to \_Disabled\_ , which will prevent breakage in legacy apps that lack WebSocket reconnection logic. This policy will be deprecated in Chrome 157.   For more information on BFCache, see \[Test back/forward cache\](https://developer.chrome.com/docs/devtools/application/back-forward-cache).

### Motivation

Currently, any active WebSocket connection forces the browser to discard the page when the user navigates away, preventing it from being stored in the Back/Forward Cache (BFCache).  We are changing this behavior to allow these pages to be cached by closing any active WebSocket connections upon entry. This approach mirrors the behavior for WebTransport.  For web developers, this change is designed to be compatible with existing patterns. When a page is restored from BFCache, the browser fires the error and close events, enabling applications to simply trigger their existing reconnection logic to pick up where they left off.

## Ecosystem Status

- **Momentum:** Moderate (+90 points since 2026-11-02; footprint 290 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Disconnecting active WebSockets upon Back/Forward Cache (BFCache) entry represents a major optimization shift that permits real-time web applications to participate in instant back and forward navigation. Chromium's rollout aligns its implementation with WebKit's existing behavior and ongoing standardization efforts within a WHATWG HTML specification pull request. Engine consensus across browser vendors is strong, as this design mirrors established BFCache teardown patterns previously defined for WebTransport.

### Recommendations
- Actionable Advice: Web development teams should verify that their WebSocket abstraction layers listen for standard \`onclose\` and \`onerror\` events or inspect \`event.persisted\` during \`pageshow\` to seamlessly trigger reconnection routines. Enterprise developers using legacy internal tools should update frontends to handle disconnections before enterprise opt-out policies are fully deprecated.
- Standards Activity (Mozilla): Latest discussion from @jesup: "I'm in favor; this is in line with what we've defined for WebTransport (@jan-ivar fyi)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/WebKit/standards-positions/issues/648) [open]
- **Mozilla:** [WebSocket BFCache integration (Disconnect on entry)](https://github.com/mozilla/standards-positions/issues/1390) [closed]

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5068439115923456) *(cr-status.appspot.com)*
  > The web platform feature \*\*"Disconnect WebSockets on BFCache entry"\*\* changes how browsers handle pages utilizing active WebSocket connections during back/forward navigations When the user navigates back to the page and it is restored from BFCache, t...
- [New in Chrome 149  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-149) *(developer.chrome.com)*
  > When users navigated away, the page was discarded instead of cached in memory, meaning hitting "Back" or "Forward" forced a full page reload \*\*The New Behavior:\*\* Browsers now allow pages with active WebSockets to enter BFCache
- [reddit.com](https://www.reddit.com/r/PACSAdmin/comments/1xmqm0n/philips_vuepacs_client_crashes_often_since) *(reddit.com)*
  > To accomplish this safely while freezing the page, the browser \*\*proactively disconnects active WebSockets\*\* the moment the page enters the cache Ecosystem chatter—particularly among enterprise administrators managing specialized software (such as me...
- [chromium.org](https://issues.chromium.org/issues/531545512) *(issues.chromium.org)*
  > When the user navigates back to the page and it is restored from BFCache, the application is expected to handle re-establishing the connection (reconnection logic) \*\*Enterprise Opt-Out / Grace Period:\*\* To mitigate potential breakages in legacy enter...
- [chrome.com](https://developer.chrome.com/blog/chrome-149-beta?hl=en) *(developer.chrome.com)*
  > Documented initially around Chrome 149, browser release updates emphasize that this modification significantly improves instant page-navigation performance across web apps that rely heavily on real-time data or notifications
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: Disconnect...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blink-dev Fri, 17 Apr 2026 08:01:0...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16330.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Adam Rice Fri, 17 Apr 2026 05:56:53 -0700 Robust users o...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16329.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Yoav Weiss (@Shopify) Fri, 17 Apr 2026 04:08:34 -0700 Wh...
- [\[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16328.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Chromestatus Fri, 17 Apr 2026 03:17:18 -0700 Contact emails \[ema...
- [Chrome 149  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/149) *(developer.chrome.com · 2026-06-02T00:00:00)*
  > &lt;strong&gt;By closing connections on bfcache entry instead of marking the document as ineligible, the browser allows pages with active WebSockets to be stored and restored&lt;/strong&gt;. Tracking bug #467838624 \| ChromeStatus.com entry \| Spec · Extends the G...
- [Chrome 149 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-149-beta) *(developer.chrome.com · 2026-05-06T00:00:00)*
  > Active WebSocket connections no ... (bfcache). &lt;strong&gt;By closing connections on bfcache entry instead of marking the document as ineligible, the browser allows pages with active websockets to be stored and restored&lt;/strong&gt;....
- [Back/forward cache  \|  Articles  \|  web.dev](https://web.dev/articles/bfcache) *(web.dev · 2026-10-16T00:00:00)*
  > As a result, some browsers won&#x27;t attempt to put a page in bfcache in the following scenarios: Pages with an open IndexedDB connection. Pages with in-progress fetch() or XMLHttpRequest. Pages with an open WebSocket or WebRTC connection. Chrome (a...
- [bfcache: The Instant Back Button Your Site Is Probably Blocking - DEV Community](https://dev.to/grimicorn/bfcache-the-instant-back-button-your-site-is-probably-blocking-67a) *(dev.to · 2026-11-03T11:11:09)*
  > If you just want fresh content, no-cache or max-age=0 makes the browser revalidate normal loads without costing you bfcache. Open connections. Some browsers won&#x27;t cache a page holding an open IndexedDB connection, an in-flight fetch(), or a WebR...
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=152&featId=5148353408139264) *(chromeenterprise.google · 2026-11-04T13:09:25)*
  > Chrome is changing its behavior to allow pages with active WebSocket connections to enter the Back/Forward Cache. To achieve this, &lt;strong&gt;active WebSockets are now disconnected when a page is cached&lt;/strong&gt;. Previously, active WebSocket connections...
- [WebSockets and bfcache: Chrome 150 Still Said 'websocket' — jangwook.net Archive](https://jangwook.net/en/blog/en/websocket-bfcache-eligibility-remeasure) *(jangwook.net · 2026-07-24T00:00:00)*
  > &lt;strong&gt;Always branch on event.&lt;/strong&gt;persisted === true in pageshow. When the browser closes the WebSocket to freeze the page, the restored view comes back with a dead connection. In that branch, reconnect and re-fetch the values that went stale w...
- [Microsoft Edge Browser Policy Documentation BackForwardCacheForWebSocketsAllowed \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/backforwardcacheforwebsocketsallowed) *(learn.microsoft.com · 2026-10-22T17:02:38)*
  > Active WebSocket connections previously ... cache, but &lt;strong&gt;Microsoft Edge has changed this behavior to disconnect the WebSockets instead, allowing the page to be cached and restoring it in a disconnected state&lt;/strong&gt;....
- [\[bfcache\] Pages with closed WebSocket should be bfcache-able \[chromium/src : main\]](https://groups.google.com/a/chromium.org/g/blink-reviews/c/2ZXSXvCFwFA) *(groups.google.com)*
  > to Yuzu Saijo, blink-...@chromium.org, ... required from: Fergal Daly, Yuzu Saijo, Yutaka Hirano. ... Patch Set #3, Line 12: &lt;strong&gt;Pages that close WebSocket connections should be eligible for bfcache&lt;/strong&gt;....
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/fil_PH/resources/release-notes) *(chromeenterprise.google · 2026-10-07T00:00:00)*
  > To achieve this, &lt;strong&gt;active WebSockets are now disconnected when a page is cached&lt;/strong&gt;. Previously, active WebSocket connections prevented pages from entering BFCache. To revert to the previous behavior (preventing pages with active WebSocket...
- [Handling Bfcache With Active WebSocket Connections In React: A Complete Tutorial \| Neuraldemy](https://neuraldemy.com/handling-bfcache-with-active-websocket-connections-in-react) *(neuraldemy.com)*
  > Handling Bfcache With Active WebSocket Connections In React: A Complete Tutorial \| Neuraldemy Join our WhatsApp Channel Cart / &#36; 0.00 No products in the cart. Visit Support Portal No Result View All Result Monday, November 30, 2026 Home Tutorials...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com · 2026-10-05T08:17:16)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh y...
- [Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](https://groups.google.com/a/chromium.org/g/blink-dev/c/52nlr8z3Png) *(groups.google.com · 2026-04-17T00:00:00)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Web-Facing Change PSA: ...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16331.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry 'Gilberto Cocchi' via blink-dev Fri, 17 Apr 20...
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed i...
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com · 2026-08-12T17:37:25)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to re...
- [Document Chrome bfcache support for websockets and unload by tunetheweb · Pull Request #30473 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30473) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > websocket - https://&lt;strong&gt;chromestatus.com/feature/5068439115923456&lt;/strong&gt;. unload: https://chromestatus.com/feature/5579556305502208 · https://developer.chrome.com/docs/web-platform/deprecating-unload · https://developer.chrome.com/doc...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16330.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Adam Rice Fri, 17 Apr 2026 05:56:53 -0700 Robu...
- [Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16329.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068439115923456`)*
  > Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) Re: \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Yoav Weiss (@Shopify) Fri, 17 Apr 2026 04:08:3...
- [\[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry](http://www.mail-archive.com/blink-dev@chromium.org/msg16328.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/12349`)*
  > \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Disconnect WebSockets on BFCache entry Chromestatus Fri, 17 Apr 2026 03:17:18 -0700 Contact e...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/12349`)*
  > whatwg/html/issues/617 ... (by marcoscaceres) https://github.com/whatwg/html/pull/12353 - 12352 (by Nikfuad) https://github.com/whatwg/html/pull/12352 - 12349 (by llannasatoll) https://&lt;strong&gt;github.com/whatwg/html/pull/12349&lt;/strong&gt; - 12...

## 📚 Platform Documentation & Specifications

- [Disconnect WebSockets on BFCache entry · Issue #40 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/40) *(github.com)*
- [Chrome 149 active WebSockets no longer stop pages entering bfcache by chrisdavidmills · Pull Request #30179 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30179) *(github.com)*
- [Disconnect WebSockets on BFCache entry · Issue #1262 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1262) *(github.com)*
- [Document Chrome bfcache support for websockets and unload by tunetheweb · Pull Request #30473 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30473) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-04-13 (public-html@w3.org from April 2026)](https://lists.w3.org/Archives/Public/public-html/2026Apr/0001.html) *(lists.w3.org)*
- [Proposal: Unblock bfcache for active WebSockets by disconnecting on entry · Issue #12085 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12085) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5068439115923456" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/whatwg/html/pull/12349" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (3 returned)
  - `"Disconnect WebSockets on BFCache entry" API` — *Core feature API query* (8 returned)
  - `"Disconnect WebSockets on BFCache entry" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chromeenterprise.google" OR "developer.chrome" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Disconnect WebSockets on BFCache entry" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Disconnect WebSockets on BFCache entry" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"bfcache" "websocket" "reconnect" OR "pageshow" guide OR tutorial` — *Find developer tutorials and guides on handling BFCache restoration and WebSocket reconnection strategies.* (8 returned)
  - `"BackForwardCacheForWebSocketsAllowed" OR ("bfcache" "WebSocket" "close")` — *Search for code patterns, enterprise policy configurations, and spec-compliant handling of WebSockets during BFCache entry.* (8 returned)
  - `"Disconnect WebSockets on BFCache" OR "BackForwardCacheForWebSocketsAllowed"` — *Track official Chrome announcements, enterprise policy deprecation timelines, and web ecosystem adoption.* (8 returned)
  - `site:stackoverflow.com OR site:reddit.com "bfcache" "websocket" disconnect OR closed` — *Discover community discussions, developer sentiment, and troubleshooting around WebSockets breaking or closing in BFCache.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 5 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068439115923456)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068439115923456)
- [Specification](https://github.com/whatwg/html/pull/12349)
- [Chromium Tracking Bug](https://g-issues.chromium.org/issues/467838624)
