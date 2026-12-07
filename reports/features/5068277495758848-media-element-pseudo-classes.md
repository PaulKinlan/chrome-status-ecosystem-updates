# Media element pseudo-classes

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state.  This is one of the focus areas in https://wpt.fyi/interop-2026.

### Motivation

Allows styling of media elements or custom media controls based on the state of the media element. For example, a large play button overlaying a video could be hidden while playing.  There is no expectation that custom media controls can be implemented entirely with CSS, as there is still a lot of state not exposed to CSS.

## Ecosystem Status

- **Momentum:** Quiet (-40 points since 2026-11-09; footprint 295 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Media element pseudo-classes (:playing, :paused, :seeking, :buffering, :stalled, :muted, :volume-locked) allow developers to style media elements directly based on playback and audio state without requiring JavaScript event listeners. Selected as a core focus area for Interop 2026, the feature reached Baseline Newly Available status following Chromium's shipping in version 158 alongside Firefox and Safari. This represents a significant milestone in standardizing declarative CSS state management for media controls.

### Recommendations
- Actionable Advice: Teams should adopt media pseudo-classes today as a progressive enhancement strategy for custom audio and video components. When targeting older browser versions that lack full Baseline coverage, developers should maintain class-toggling JavaScript event listeners as a fallback path while leveraging pure CSS for modern browsers.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Media element pseudo-classes](https://github.com/mozilla/standards-positions/issues/1319) [open]

## Web-features Group

*group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

- Share of tests passing in the web-features group `media-pseudos` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-pseudos) (via webstatus.dev) — stable: Chrome 87.5% · Edge 87.5% · Firefox 87.5% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%
- **Chrome usage:** 0.00043% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/436))

## 📰 Ecosystem Blogs & Articles

- [web.dev](https://web.dev/blog/interop-2026) *(web.dev)*
  > The Web Platform feature \*\*Media element pseudo-classes\*\* has gained significant attention across browser announcements, tutorials, and developer blogs as part of \*\*Interop 2026\*\* \*\*Interop 2026 Focus Area\*\*: Web platform teams from Google, Apple, Mo...
- [CSS :playing, :paused, :muted Pseudo-Classes for Media](https://modern-css.com/video-player-states-without-javascript-events) *(modern-css.com)*
  > Media element pseudo-classes allow developers to directly target \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements in CSS based on their playback, buffering, and audio states without requiring JavaScript event listeners \`:playing\` and \`:paused\`: Match when media is a...
- [Styling video Elements by State with \`:playing\` and \`:muted\`](https://azukiazusa.dev/en/blog/style-video-with-media-state-pseudo-classes) *(azukiazusa.dev)*
  > \`:seeking\`: Matches while the user or script is scrubbing/seeking through the media \`:muted\`: Matches when media is explicitly muted
- [cssportal.com](https://www.cssportal.com/css-pseudo-class/volume-locked.php) *(cssportal.com)*
  > \`:volume-locked\`: Matches when the device hardware/OS locks volume control from web page scripts (notably iOS/iPadOS) \*\*MDN Specifications\*\*: Updated MDN documentation details the distinction between \`:muted\` (forcibly silenced state) and setting \`vo...
- [css-tricks.com](https://css-tricks.com/interop-2026) *(css-tricks.com)*
  > \*\*CSS-Tricks Highlight\*\*: Writers noted how intuitive styling becomes, citing examples like displaying loading spinners dynamically
- [caniuse.com](https://caniuse.com/wf-media-pseudos) *(caniuse.com)*
  > \*\*Safari (WebKit)\*\* supported these early starting in Safari 15.4 \*\*Firefox\*\* shipped support in version 150
- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Specification h...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > &lt;strong&gt;Media element pseudo-classes&lt;/strong&gt;: :playing · :paused · :seeking · :buffering · :stalled · :muted · :volume-locked
- [The Process of Shipping The CSS Media Pseudo Classes Polyfill - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/the-process-of-shipping-the-css-media-pseudo-classes-polyfill) *(schalkneethling.com)*
  > &lt;strong&gt;It polyfills six of the seven CSS media element pseudo-classes — :playing, :paused, :seeking, :buffering, :stalled, and :muted&lt;/strong&gt; — for browsers that do…
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16508.html) *(mail-archive.com)*
  > &lt;\[email protected\]&gt; wrote: The :playing, :paused, :seeking, :buffering, :stalled, :muted, · and :&lt;strong&gt;volume-locked CSS pseudo-classes match &lt;audio&lt;/strong&gt;&gt; and
- [Media element pseudo-classes - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/media-pseudos) *(web-platform-dx.github.io)*
  > &lt;strong&gt;The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&lt;/strong&gt;&gt; and &lt;video&gt; elements based on…
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16506.html) *(mail-archive.com)*
  > Still, I&#x27;ll put it behind a separate flag &gt; and &lt;strong&gt;enable is in the same CL that flips the flag for media element pseudos&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16505.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Philip Jägenstedt Mon, 11 May 2026 12:37:02 -0700
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16528.html) *(mail-archive.com)*
  > …The remaining &gt;&gt;&gt; &lt;strong&gt;failure in sound-state.html depends on a change to how the muted content &gt;&gt;&gt; attribute should work in HTML&lt;/strong&gt;: https://crbug.com/5095701
- [Style Video and Audio Players with Pure CSS: Media Pseudo-Classes in Chrome 152 \| Trade Assistance LLC](https://trade-assistance.com/blog/css-media-pseudo-classes-style-video-players-chrome-152) *(trade-assistance.com · 2026-08-05T00:00:00)*
  > It ships seven &lt;strong&gt;CSS pseudo-classes&lt;/strong&gt; that match &lt;audio&gt; and &lt;video&gt; elements based on their current playback state, so the browser keeps…
- [CSS Media State: Build a Custom Video Player — CODERCOPS](https://blog.codercops.com/blog/css-media-state-custom-video-player-tutorial-2026) *(blog.codercops.com · 2026-08-26T00:00:00)*
  > Chrome 152 added :&lt;strong&gt;playing&lt;/strong&gt;, :paused, :buffering, and :muted as real &lt;strong&gt;pseudo-classes&lt;/strong&gt;.
- [CSS :playing and friends: style media by its state - DEV Community](https://dev.to/richicodes/css-playing-and-friends-style-media-by-its-state-hgn) *(dev.to · 2026-11-28T08:30:40)*
  > :&lt;strong&gt;buffering matches when the element isn&#x27;t paused&lt;/strong&gt;, networkState is NETWORK\_LOADING and the ready state is HAVE\_CURRENT\_DATA or less.
- [Announcing Interop 2026 \| WebKit](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org · 2026-03-05T00:18:00)*
  > :buffering — media is buffering · :stalled — playback has stalled · :muted — audio is muted · :&lt;strong&gt;volume-locked — volume cannot be changed&lt;/strong&gt;
- [:paused Pseudo Class - CSS Portal](https://www.cssportal.com/css-pseudo-class/paused.php) *(cssportal.com)*
  > :paused Pseudo Class - CSS Portal Skip to main content CSS Portal Categories CSS Generators Accordion Generator Animated Text Generator Animation / Keyframe Generator Border Image Generator Border Radius Generator Box Shadow Generator Button Generato...
- [Media element pseudo-classes — Browser Stability & Timeline — Time to Stable](https://timetostable.com/feature/media-pseudos) *(timetostable.com)*
  > Media element pseudo-classes — Browser Stability & Timeline — Time to Stable Time to Stable BCD v8.1.12 · WF v3.49.0 For Agents Theme: System Baseline Newly Media elements Media element pseudo-classes The :playing, :paused, :seeking, :buffering, :sta...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Speci...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up App...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/web-platform-dx/developer-signals/issues/927) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) *(developer.mozilla.org)*
- [interop/2026/README.md at main · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/blob/main/2026/README.md) *(github.com)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/150.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/150.md) *(github.com)*
- [Media element pseudo-classes · Issue #1003 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1003) *(github.com)*
- [Make muted content attribute affect muted IDL attribute only once by foolip · Pull Request #12473 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/12473) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 11 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5068277495758848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"html.spec.whatwg.org/multipage/semantics-other.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Media element pseudo-classes" API` — *Core feature API query* (8 returned)
  - `"Media element pseudo-classes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wpt.fyi" OR "pseudo-classes" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Media element pseudo-classes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Media element pseudo-classes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"CSS" (":playing" OR ":paused" OR ":buffering") media pseudo-classes tutorial` — *Finds developer tutorials and blog posts explaining how to style HTML media elements using new CSS pseudo-classes.* (8 returned)
  - `":playing" ":paused" ":seeking" CSS custom video controls code example` — *Searches for practical CSS code snippets demonstrating state-based media control styling.* (8 returned)
  - `"media element pseudo-classes" OR ":volume-locked" "Interop 2026"` — *Tracks web standards momentum, Interop 2026 progress, and browser engine adoption for media pseudo-classes.* (8 returned)
  - `site:github.com/whatwg/html ":playing" OR ":stalled" OR ":muted" pseudo-class` — *Discovers spec discussions, developer feedback, and edge-case issues regarding media state pseudo-classes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 2 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "media-pseudos", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "media-pseudos": Chrome 87.5% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068277495758848)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068277495758848)
- [Specification](https://html.spec.whatwg.org/multipage/semantics-other.html#pseudo-classes)
- [Chromium Tracking Bug](https://crbug.com/40246121)
