# Creating always-on-top windows

> **Report Week:** 2026-W52 | **Milestone:** Chrome 157 | **Category:** In developer trial (Behind a flag)

## Overview

Allows a website to open a standalone popup window that stays above other non-always-on-top windows by passing \`alwaysOnTop=true\` in \`window.open()\`, and adds a read-only \`window.alwaysOnTopPopup\` boolean attribute on \`Window\` to reflect whether a top-level popup is pinned on top. Unlike Document Picture-in-Picture, the popup has an independent lifecycle and can outlive or navigate independently of its opener tab. Always-on-top elevation requires the \`window-management\` permission (and permissions policy) and silently falls back to a standard popup when ungranted or unsupported.

### Motivation

Currently, web applications cannot create standalone, independent windows that stay above other desktop applications. While the Document Picture-in-Picture API does allow for always-on-top windows, they are strictly tied to the lifecycle of the initiating tab and close automatically if that tab navigates or closes.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 175 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The 'Creating always-on-top windows' feature extends the W3C Window Management specification to allow web apps to spawn standalone, pinned popup windows via \`window.open(..., 'alwaysOnTop=true')\`. Unlike Document Picture-in-Picture, these popups operate independently of the opener tab's lifecycle. Currently in developer trial in Chromium behind a flag, the feature bridges a crucial native desktop parity gap for complex web applications.

### Recommendations
- Actionable Advice: Treat always-on-top window elevation strictly as a progressive enhancement. Because \`window.open()\` silently falls back to standard popups when the \`window-management\` permission is missing or unsupported, feature-detect \`window.alwaysOnTopPopup\` or fallback gracefully to standard popups or Document Picture-in-Picture.
- Standards Activity (WebKit): Latest discussion from @TingPing: "Not to block, but as a data point this feature isn't possible on the Linux ports (WebKitGTK, WPE), as there isn't a way for an application to request ..."
- Standards Activity (W3C TAG): Latest discussion from @christianliebel: "@steimelchrome Thanks for the detailed reply and for documenting the alternatives in the explainer. Two more questions:  1. Just for clarification, is..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [Creating Always-On-Top Windows (Window Management)](https://github.com/WebKit/standards-positions/issues/737) [open]
- **Mozilla:** [Creating Always-On-Top Windows (Window Management)](https://github.com/mozilla/standards-positions/issues/1478) [open]
- **W3C TAG:** [WG Revision: Creating Always-On-Top Windows (Window Management)](https://github.com/w3ctag/design-reviews/issues/1302) [open]

## Web-features Group

*group-level data: web-features [`window-management`](https://webstatus.dev/features/window-management), shared with 6 other ChromeStatus features*

- Share of tests passing in the web-features group `window-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:window-management) (via webstatus.dev) — stable: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 0% · Safari 0%
- **Chrome usage:** 0.00022% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/332))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/release-notes/162) *(chromestatus.com)*
  > If the permission is ungranted, denied, or unsupported by the platform, \`window.open()\` silently falls back to opening a standard (non-pinned) popup \| \*\*Fallback\*\* \| Throws error / rejected promise \| Silently opens as standard popup
- [chrome.com](https://developer.chrome.com/docs/capabilities/web-apis/window-management) *(developer.chrome.com)*
  > It formally positions the API as a broader Window Management extension tailored for multi-window web apps, financial trading desks, and productivity software that require floating companion windows
- [wails.io](https://wails.io/features/windows/basics) *(wails.io)*
  > \*\*Developer Impact\*\*: Previously, web applications (such as Jitsi, Zoom Web, or web-based IDEs/dashboards) relied on Chrome Extensions or desktop shells (like Electron or Wails)
- [github.io](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-electron-sdk) *(jitsi.github.io)*
  > \*\*Developer Impact\*\*: Previously, web applications (such as Jitsi, Zoom Web, or web-based IDEs/dashboards) relied on Chrome Extensions or desktop shells (like Electron or Wails)
- [\[blink-dev\] Intent to Prototype: Creating always-on-top windows](http://www.mail-archive.com/blink-dev@chromium.org/msg17325.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Creating always-on-top windows Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Creating always-on-top windows Tommy Steimel Fri, 28 Aug 2026 15:17:36 -0700 \*Contact emails\* \[email&#160;protected...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Creating always-on-top windows](http://www.mail-archive.com/blink-dev@chromium.org/msg17325.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5200904761507840`)*
  > \[blink-dev\] Intent to Prototype: Creating always-on-top windows Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Creating always-on-top windows Tommy Steimel Fri, 28 Aug 2026 15:17:36 -0700 \*Contact emails\* \[email&#160...
- [WG Revision: Creating Always-On-Top Windows (Window Management) · Issue #1302 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1302) *(github.com · 2026-11-02T18:26:34)* *(Cites: `https://chromestatus.com/feature/5200904761507840`)*
  > WG Revision: Creating Always-On-Top Windows (Window Management) · Issue #1302 · w3ctag/design-reviews · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...
- [Window Management](https://www.w3.org/TR/window-management) *(w3.org · 2026-12-11T07:57:38)* *(Cites: `https://w3c.github.io/window-management/#concept-always-on-top-popup-window`)*
  > Gating legacy screen and &lt;strong&gt;window&lt;/strong&gt; information on the specified permission may be feasible.

## 📚 Platform Documentation & Specifications

- [Creating Always-On-Top Windows (Window Management) · Issue #1478 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1478) *(github.com)*
- [Support always-on-top popup windows in window.open() and top-level traversable · Issue #13423 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13423) *(github.com)*
- [w3.org](https://www.w3.org/2026/10/30-webscreens-minutes.html) *(w3.org)*
- [github.com](https://github.com/w3c/window-management) *(github.com)*
- [Creating Always-On-Top Windows (Window Management) · Issue #737 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/737) *(github.com)*
- [WG Revision: Creating Always-On-Top Windows (Window Management) · Issue #1302 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1302) *(github.com)*
- [Window Management](https://www.w3.org/TR/window-management) *(w3.org)*
- [Disallow fullscreen in always-on-top popup windows · Issue #266 · whatwg/fullscreen · GitHub](https://github.com/whatwg/fullscreen/issues/266) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 12 planned queries — **7 verified relevant**
  - `"chromestatus.com/feature/5200904761507840" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/w3c/window-management/blob/main/EXPLAINER_always_on_top.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (1 returned)
  - `"w3c.github.io/window-management" -site:w3c.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Creating always-on-top windows" API` — *Core feature API query* (5 returned)
  - `"Creating always-on-top windows" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open()" OR "open()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Creating always-on-top windows" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Creating always-on-top windows" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"alwaysOnTop=true" window.open "window.alwaysOnTopPopup"` — *Finds code snippets and API usage examples for opening an always-on-top window and querying the window.alwaysOnTopPopup property.* (8 returned)
  - `"always-on-top" window.open "window-management" (guide OR tutorial OR blog)` — *Discovers developer tutorials and practical blog posts explaining how to request window-management permissions and spawn always-on-top windows.* (8 returned)
  - `"always-on-top windows" OR "alwaysOnTop" ("Intent to Prototype" OR "Intent to Ship" OR "Chrome Platform Status")` — *Tracks browser vendor implementation status, Chromium intent threads, and standard adoption announcements.* (1 returned)
  - `"alwaysOnTop" "window.open" ("Document Picture-in-Picture" OR "document-pip")` — *Surfaces community debates and architectural discussions comparing standalone always-on-top windows with the Document Picture-in-Picture API.* (4 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "window-management", shared with 6 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "window-management": Chrome 100% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5200904761507840)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5200904761507840)
- [Specification](https://w3c.github.io/window-management/#concept-always-on-top-popup-window)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/546631275)
