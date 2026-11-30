# Media element pseudo-classes

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state.  This is one of the focus areas in https://wpt.fyi/interop-2026.

### Motivation

Allows styling of media elements or custom media controls based on the state of the media element. For example, a large play button overlaying a video could be hidden while playing.  There is no expectation that custom media controls can be implemented entirely with CSS, as there is still a lot of state not exposed to CSS.

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-11-02; footprint 335 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The media element pseudo-classes (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) enable declarative CSS styling for \`&lt;audio&gt;\` and \`&lt;video&gt;\` playback states without requiring manual JavaScript event listeners. With Chromium shipping support in Chrome 158 as part of the Interop 2026 focus area, the feature has achieved complete cross-engine consensus and Baseline Newly Available status. Web Platform Test pass rates reach 100% across experimental releases of all major browser engines.

### Recommendations
- Actionable Advice: Web teams should immediately adopt media pseudo-classes to simplify custom audio and video components, using \`:has()\` to style surrounding UI elements based on player state. For applications supporting legacy mobile browsers or older browser versions, a lightweight JavaScript class-toggling fallback can be retained as progressive enhancement.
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

- [loaiamr.com](https://www.loaiamr.com/blog/css-media-pseudo-classes-playing-paused) *(loaiamr.com)*
  > The \*\*Media element pseudo-classes\*\*—\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`—allow developers to directly style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their wrapper UI containers) based on real-time ...
- [Announcing Interop 2026 \| WebKit](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org)*
  > The \*\*Media element pseudo-classes\*\*—\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`—allow developers to directly style \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements (and their wrapper UI containers) based on real-time ...
- [CSS :playing, :paused, :muted Pseudo-Classes for Media](https://modern-css.com/video-player-states-without-javascript-events) *(modern-css.com)*
  > Historically, reflecting playback state in a media player required managing complex JavaScript event listeners (\`play\`, \`pause\`, \`waiting\`, \`seeking\`, \`volumechange\`) and toggling CSS classes manually With these pseudo-classes, the browser handles st...
- [caniuse.com](https://caniuse.com/wf-media-pseudos) *(caniuse.com)*
  > Following this effort, support expanded across engines—landing in Firefox (Firefox 150) and Chromium (Chrome/Edge 158)—bringing the feature into \*\*Baseline Newly Available\*\* status across all major browsers \*\*Cross-Browser Adoption:\*\* Because support...
- [web.dev](https://web.dev/blog/baseline-digest-aug-2026) *(web.dev)*
  > Following this effort, support expanded across engines—landing in Firefox (Firefox 150) and Chromium (Chrome/Edge 158)—bringing the feature into \*\*Baseline Newly Available\*\* status across all major browsers \`:paused\`: Media is paused or loaded but ha...
- [windows.com](https://blogs.windows.com/msedgedev/2026/02/12/microsoft-edge-and-interop-2026) *(blogs.windows.com)*
  > \*\*WebKit & Microsoft Edge Interop 2026 Posts\*\* (\*"Announcing Interop 2026" / "Microsoft Edge and Interop 2026"\*) \*\*Highlights:\*\* Browser vendors formally announced that Media pseudo-classes were accepted as a core focus area for Interop 2026
- [chrome.com](https://developer.chrome.com/blog/chrome-152-beta) *(developer.chrome.com)*
  > \*\*Chrome Developers / web.dev\*\* (\*"Chrome Beta & Baseline Updates"\*) \*\*Highlights:\*\* Detailed technical breakdowns in Google’s release notes tracked the rollout from beta stages through Chrome 158 stable release
- [The Shifting Line Between CSS States and JavaScript Events \| CSS-Tricks](https://css-tricks.com/css-states-and-javascript-events) *(css-tricks.com)*
  > \*\*Developer Analysis\*\* (\*"The Shifting Line Between CSS States and JavaScript Events"\*) \*\*Highlights:\*\* Examines the broader web platform paradigm shift where state reflection is moving from JS runtime logic into declarative CSS selectors
- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Specification h...
- [\[blink-dev\] Intent to Prototype: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg15214.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Media element pseudo-classes Chromestatus Mon, 17 Nov 2025 01:58:48 -0800 Contact emails \[email&#160;protected\] Speci...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16506.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Chris Harrelson Mon, 11 May 2026 12:52:19 -0700 LGTM1 On Mon, May 11, 2026 at 12:3...
- [\[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16505.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Philip Jägenstedt Mon, 11 May 2026 12:37:02 -0700 Please also consider this a PSA for the ...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > CSS Custom Highlight API at MDN. The following CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state: ... Use the above CSS pseudo-classes to style media elements, or their surrounding UI, without needing JavaScript t...
- [The Process of Shipping The CSS Media Pseudo Classes Polyfill - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/the-process-of-shipping-the-css-media-pseudo-classes-polyfill) *(schalkneethling.com)*
  > Second, it rewrites inline &lt;style&gt; elements by parsing the CSS with css-tree and injecting a class-based equivalent rule immediately after each original rule that uses a target pseudo-class. For example, given: ... video:playing { outline: 0.25...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16508.html) *(mail-archive.com)*
  > Still, I&#x27;ll put it behind a separate flag and enable is in the same CL that flips the flag for media element pseudos. On Mon, May 11, 2026 at 9:34 PM Chromestatus &lt;\[email protected\]&gt; wrote: \*Contact emails\* \[email protected\] \*Specification...
- [Media element pseudo-classes - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/media-pseudos) *(web-platform-dx.github.io)*
  > The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state.
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16528.html) *(mail-archive.com)*
  > &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Debuggability\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*Will this feature be supported on all six Blink platforms (Windows, &gt;&gt;&gt; Mac, Linu...
- [CSS :playing and friends: style media by its state - DEV Community](https://dev.to/richicodes/css-playing-and-friends-style-media-by-its-state-hgn) *(dev.to · 2026-11-28T08:30:40)*
  > The &lt;strong&gt;:playing, :paused, :seeking, :buffering, :stalled, :muted and :volume-locked&lt;/strong&gt; pseudo-classes are now Baseline, so a custom media player can take its whole look from the element&#x27;s state.
- [Style Video and Audio Players with Pure CSS: Media Pseudo-Classes in Chrome 152 \| Trade Assistance LLC](https://trade-assistance.com/blog/css-media-pseudo-classes-style-video-players-chrome-152) *(trade-assistance.com · 2026-08-05T00:00:00)*
  > They are one of the Interop 2026 ... on board before Chrome landed its implementation. &lt;strong&gt;Each pseudo-class matches a media element whenever it is in the corresponding state&lt;/strong&gt;: ... :paused — the media is paused....
- [Styling video Elements by State with \`:playing\` and \`:muted\`](https://azukiazusa.dev/en/blog/style-video-with-media-state-pseudo-classes) *(azukiazusa.dev)*
  > Note that which environments enable volume locked is left to the browser implementation, so developers cannot set this state arbitrarily from JavaScript. &lt;strong&gt;Let&#x27;s start by styling the &lt;video&gt; element that the pseudo-classes match dire...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Speci...
- [\[blink-dev\] Intent to Prototype: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg15214.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Prototype: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Media element pseudo-classes Chromestatus Mon, 17 Nov 2025 01:58:48 -0800 Contact emails \[email&#160;protec...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16506.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Chris Harrelson Mon, 11 May 2026 12:52:19 -0700 LGTM1 On Mon, May 11, 20...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up App...
- [\[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16505.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes Philip Jägenstedt Mon, 11 May 2026 12:37:02 -0700 Please also consider this a PS...
- [Updates for Chrome 158 beta by Elchi3 · Pull Request #31021 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31021) *(github.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > Updates for Chrome 158 beta by Elchi3 · Pull Request #31021 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh ...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/web-platform-tests/interop/issues/1003) *(github.com)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*
- [Updates for Chrome 158 beta by Elchi3 · Pull Request #31021 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31021) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/150.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/150.md) *(github.com)*
- [interop/2026/README.md at main · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/blob/main/2026/README.md) *(github.com)*
- [paused CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) *(developer.mozilla.org)*
- [stalled CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:stalled) *(developer.mozilla.org)*
- [:stalled CSS pseudo-class - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:stalled) *(developer.mozilla.org)*
- [:playing CSS pseudo-class - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:playing) *(developer.mozilla.org)*
- [playing CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing) *(developer.mozilla.org)*
- [Incorrect definition for media element pseudo class \`:stalled\` · Issue #12145 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12145) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 11 planned queries — **25 verified relevant**
  - `"chromestatus.com/feature/5068277495758848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"html.spec.whatwg.org/multipage/semantics-other.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Media element pseudo-classes" API` — *Core feature API query* (8 returned)
  - `"Media element pseudo-classes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wpt.fyi" OR "pseudo-classes" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Media element pseudo-classes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Media element pseudo-classes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `":playing" OR ":paused" CSS pseudo-class video audio custom controls tutorial` — *Tutorials and developer guides showing how to style video and audio elements with new CSS media pseudo-classes.* (8 returned)
  - `":playing" OR ":buffering" OR ":stalled" CSS selector video element styling example` — *Practical CSS code syntax examples demonstrating state-based media element selectors.* (8 returned)
  - `"Media element pseudo-classes" OR ":playing" "Interop 2026"` — *Browser support updates and adoption tracking for media element pseudo-classes as part of Interop 2026.* (8 returned)
  - `":playing" OR ":paused" CSS pseudo-classes site:github.com/whatwg/html OR site:discourse.wicg.io` — *Standardization discussions, feature feedback, and spec debates around media element pseudo-classes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 2 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "media-pseudos", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "media-pseudos": Chrome 87.5% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **5 verified relevant**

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
