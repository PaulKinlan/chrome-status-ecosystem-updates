# Media element pseudo-classes

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state.  This is one of the focus areas in https://wpt.fyi/interop-2026.

### Motivation

Allows styling of media elements or custom media controls based on the state of the media element. For example, a large play button overlaying a video could be hidden while playing.  There is no expectation that custom media controls can be implemented entirely with CSS, as there is still a lot of state not exposed to CSS.

## Ecosystem Status

- **Momentum:** Moderate (+70 points since 2026-11-16; footprint 355 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Media element pseudo-classes (:playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked) achieved Baseline Newly Available status following Chrome and Edge 158's release, joining Firefox 150 and long-standing Safari 15.4 support. Selected as a priority in the Interop 2026 initiative, the feature gives web developers native, declarative CSS hooks into media playback states without relying on JavaScript event listeners. All major engine vendors have reached consensus, making declarative media styling fully standardized across the web platform.

### Recommendations
- Actionable Advice: Teams can safely adopt media pseudo-classes today via progressive enhancement, particularly when styling container chrome using selectors like :has(video:playing). If your user base includes non-evergreen browsers on slower release cycles, retain a fallback JavaScript class-toggle strategy until market share catches up with Baseline.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Media element pseudo-classes](https://github.com/mozilla/standards-positions/issues/1319) [open]

## Web-features Group

*group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

- Share of tests passing in the web-features group `media-pseudos` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-pseudos) (via webstatus.dev) — stable: Chrome 88.9% · Edge 88.9% · Firefox 88.9% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%
- **Chrome usage:** 0.00043% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/436))

## 📰 Ecosystem Blogs & Articles

- [medium.com](https://medium.com/@tangweikun123/stop-toggling-play-classes-from-javascript-media-pseudo-classes-became-newly-available-on-19-f81f6015176e) *(medium.com)*
  > The \*\*Media element pseudo-classes\*\* (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) allow developers to style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their surrounding containers) directly through CSS base...
- [cssportal.com](https://www.cssportal.com/css-pseudo-class/volume-locked.php) *(cssportal.com)*
  > The \*\*Media element pseudo-classes\*\* (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) allow developers to style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their surrounding containers) directly through CSS base...
- [web.dev](https://web.dev/blog/interop-2026) *(web.dev)*
  > \*\*Interop 2026 Focus Area:\*\* Selected as a key Interop 2026 focus area by Apple, Google, Microsoft, and Mozilla to ensure cross-engine consistency \*\*WebKit Blog & Web.dev Announcements:\*\* In February 2026, browser vendors announced Interop 2026, feat...
- [Announcing Interop 2026 \| WebKit](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org)*
  > \*\*Interop 2026 Focus Area:\*\* Selected as a key Interop 2026 focus area by Apple, Google, Microsoft, and Mozilla to ensure cross-engine consistency \*\*WebKit Blog & Web.dev Announcements:\*\* In February 2026, browser vendors announced Interop 2026, feat...
- [css-tricks.com](https://css-tricks.com/interop-2026) *(css-tricks.com)*
  > \*\*Interop 2026 Coverage on CSS-Tricks & Syntax.fm:\*\* Developer outlets highlighted how long developers have wanted native CSS state queries for media
- [syntax.fm](https://syntax.fm/show/981/browsers-are-finally-catching-up-interop-2026) *(syntax.fm)*
  > \*\*Interop 2026 Coverage on CSS-Tricks & Syntax.fm:\*\* Developer outlets highlighted how long developers have wanted native CSS state queries for media
- [CSS :playing, :paused, :muted Pseudo-Classes for Media](https://modern-css.com/video-player-states-without-javascript-events) *(modern-css.com)*
  > Commentators pointed out that media styling previously forced developers to write glue code using \`play\`, \`pause\`, \`waiting\`, and \`volumechange\` event listeners \*\*"Stop Toggling Play Classes From JavaScript" & Developer Blog Posts:\*\* Tutorials demons...
- [CSS Media Pseudo-Classes: Style Your Video Player Without Event Listeners - DEV Community](https://dev.to/grimicorn/css-media-pseudo-classes-style-your-video-player-without-event-listeners-4nki) *(dev.to)*
  > Commentators pointed out that media styling previously forced developers to write glue code using \`play\`, \`pause\`, \`waiting\`, and \`volumechange\` event listeners \*\*\`:playing\` vs \`:paused\`:\*\* \`:playing\` represents an element whose user intent is active...
- [Styling video Elements by State with \`:playing\` and \`:muted\`](https://azukiazusa.dev/en/blog/style-video-with-media-state-pseudo-classes) *(azukiazusa.dev)*
  > \*\*\`:seeking\`:\*\* Operates on an independent axis and matches while the user scrubs through a media resource MDN notes that an element can be simultaneously \`:playing\` and \`:buffering\` because \`:playing\` denotes intent, not active frame advancement
- [frontend-practical.dev](https://frontend-practical.dev/en/css/media-pseudos) *(frontend-practical.dev)*
  > \*\*\`:buffering\` and \`:stalled\`:\*\* Indicates network or data buffering states
- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Specification h...
- [The Process of Shipping The CSS Media Pseudo Classes Polyfill - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/the-process-of-shipping-the-css-media-pseudo-classes-polyfill) *(schalkneethling.com)*
  > &lt;strong&gt;It polyfills six of the seven CSS media element pseudo-classes — :playing, :paused, :seeking, :buffering, :stalled, and :muted&lt;/strong&gt; — for browsers that do…
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > &lt;strong&gt;Media element pseudo-classes&lt;/strong&gt;: :playing · :paused · :seeking · :buffering · :stalled · :muted · :volume-locked
- [Styling &lt;audio&gt; and &lt;video&gt; with CSS \| CSS-Tricks](https://css-tricks.com/styling-audio-video-css) *(css-tricks.com · 2026-12-11T14:41:35)*
  > :&lt;strong&gt;playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked are recent pseudo classes&lt;/strong&gt; that allow styling &lt;audio&gt; and…
- [CSS :playing and friends: style media by its state - DEV Community](https://dev.to/richicodes/css-playing-and-friends-style-media-by-its-state-hgn) *(dev.to · 2026-11-28T08:30:40)*
  > Seven pseudo-classes, one per state: :&lt;strong&gt;muted matches media elements that are muted&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16508.html) *(mail-archive.com)*
  > Groups &quot;blink-dev&quot; group. To unsubscribe from this group and stop receiving emails from it, send an email to \[email protected\].
- [\[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16505.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Philip Jägenstedt Mon, 11 May 2026 12:37:02 -0700
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16528.html) *(mail-archive.com)*
  > …The remaining &gt;&gt;&gt; &lt;strong&gt;failure in sound-state.html depends on a change to how the muted content &gt;&gt;&gt; attribute should work in HTML&lt;/strong&gt;: https://crbug.com/5095701
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16506.html) *(mail-archive.com)*
  > Rollout plan · &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes · Chris Harrelson Mon, 11 May 2026…
- [CSS Media State: Build a Custom Video Player — CODERCOPS](https://blog.codercops.com/blog/css-media-state-custom-video-player-tutorial-2026) *(blog.codercops.com · 2026-08-26T00:00:00)*
  > Chrome 152 added :&lt;strong&gt;playing&lt;/strong&gt;, :&lt;strong&gt;paused&lt;/strong&gt;, :buffering, and :muted as real pseudo-classes.
- [Media pseudo-classes: :paused/:playing/:seeking/:buffering/:stalled/:muted/:volume-locked \[40246121\] - Chromium](https://issues.chromium.org/issues/40246121) *(issues.chromium.org)*
  > &lt;strong&gt;These pseudo-classes are implemented in WebKit&lt;/strong&gt;, but not in Blink or Gecko. Project: chromium/src Branch: main Author: Philip Jägenstedt foolip@chromium.org Link…
- [Media element pseudo-classes - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/media-pseudos) *(web-platform-dx.github.io)*
  > MDN documentation: :paused CSS pseudo-class · :&lt;strong&gt;playing CSS pseudo-class&lt;/strong&gt; · Specifications: HTML (#pseudo-classes), from HTML Workstream (WHATWG).
- [Style Video and Audio Players with Pure CSS: Media Pseudo-Classes in Chrome 152 \| Trade Assistance LLC](https://trade-assistance.com/blog/css-media-pseudo-classes-style-video-players-chrome-152) *(trade-assistance.com · 2026-08-05T00:00:00)*
  > The seven states: :&lt;strong&gt;playing — the media is actively playing&lt;/strong&gt;. Chrome 152 — in beta as of July 30, 2026 — closes that gap.
- [BaseWatch — Track CSS & Browser Feature Support, Get Baseline Alerts](https://basewatch.dev/feature/wf-media-pseudos) *(basewatch.dev)*
  > BaseWatch — Track CSS & Browser Feature Support, Get Baseline Alerts Edit with

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Speci...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up App...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:seeking) *(developer.mozilla.org)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/150.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/150.md) *(github.com)*
- [I want state-based pseudo-classes for media elements · WebWeWant/webwewant.fyi · Discussion #47 · GitHub](https://github.com/WebWeWant/webwewant.fyi/discussions/47) *(github.com)*
- [muted CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:muted) *(developer.mozilla.org)*
- [:buffering CSS pseudo-class - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:buffering) *(developer.mozilla.org)*
- [Incorrect definition for media element pseudo class \`:stalled\` · Issue #12145 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12145) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 71 result(s) found across 11 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5068277495758848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (5 returned)
  - `"html.spec.whatwg.org/multipage/semantics-other.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Media element pseudo-classes" API` — *Core feature API query* (8 returned)
  - `"Media element pseudo-classes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wpt.fyi" OR "pseudo-classes" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Media element pseudo-classes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Media element pseudo-classes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `css (":playing" OR ":paused") (video OR audio) tutorial OR guide "custom controls"` — *Finds developer guides and tutorials demonstrating how to build custom media players and overlay buttons using media state pseudo-classes.* (8 returned)
  - `"video:playing" OR "video:paused" OR "video:buffering" OR "video:muted" css example` — *Surfaces concrete CSS code snippets and selectors showcasing the practical syntax of media element pseudo-classes.* (8 returned)
  - `"media element pseudo-classes" OR ":playing" "Interop 2026" OR "WebKit" OR "Chromium"` — *Tracks browser vendor implementation status, inclusion in Interop 2026, and browser release notes.* (8 returned)
  - `site:news.ycombinator.com OR site:reddit.com/r/webdev "media element pseudo-classes" OR (":playing" ":paused" css)` — *Discovers web developer reactions, community debates, and discussions around stateful media pseudo-classes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **13 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **2 verified relevant**
- **Hacker News Algolia:** 2 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "media-pseudos", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "media-pseudos": Chrome 88.9% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068277495758848)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068277495758848)
- [Specification](https://html.spec.whatwg.org/multipage/semantics-other.html#pseudo-classes)
- [Chromium Tracking Bug](https://crbug.com/40246121)
