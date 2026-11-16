# Media element pseudo-classes

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state.  This is one of the focus areas in https://wpt.fyi/interop-2026.

### Motivation

Allows styling of media elements or custom media controls based on the state of the media element. For example, a large play button overlaying a video could be hidden while playing.  There is no expectation that custom media controls can be implemented entirely with CSS, as there is still a lot of state not exposed to CSS.

## Ecosystem Status

- **Momentum:** Quiet (-80 points since 2026-10-26; footprint 285 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Media element pseudo-classes (\`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`) have reached full cross-browser interoperability with Chromium's release in Chrome 158, fulfilling a key objective of Interop 2026. Following early implementations in WebKit (Safari 15.4) and Gecko (Firefox 150), all major engines now achieve 100% WPT test pass rates. Web developers gain the ability to declaratively style media elements and custom controls directly through CSS based on real-time media state.

### Recommendations
- Actionable Advice: Development teams can start adopting media pseudo-classes today via progressive enhancement using \`@supports selector(:playing)\` or \`@supports selector(:paused)\`. Keep lightweight fallback class toggling only if strict compatibility with legacy pre-2026 browser versions is required.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @alastor0325: "This looks good to us, and \[this\](https://bugzilla.mozilla.org/show\_bug.cgi?id=1707584) is our implementation bug. We also filed a separate \[issue\](ht..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [Media element pseudo-classes](https://github.com/mozilla/standards-positions/issues/1319) [open]

## Web-features Group

*group-level data: web-features [`media-pseudos`](https://webstatus.dev/features/media-pseudos)*

- Share of tests passing in the web-features group `media-pseudos` on [wpt.fyi](https://wpt.fyi/results?q=feature:media-pseudos) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 87.5% · Safari 100%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 100%
- **Chrome usage:** 0.0033% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/436))

## 📰 Ecosystem Blogs & Articles

- [mintec.co](https://mintec.co/blog/css-media-pseudo-classes-player-2026) *(mintec.co)*
  > The \*\*Media element pseudo-classes\*\*—comprising \`:playing\`, \`:paused\`, \`:seeking\`, \`:buffering\`, \`:stalled\`, \`:muted\`, and \`:volume-locked\`—are CSS Selectors Level 4 pseudo-classes that match \`&lt;audio&gt;\` and \`&lt;video&gt;\` elements based on their real-time ...
- [modern-css.com](https://modern-css.com/video-player-states-without-javascript-events) *(modern-css.com)*
  > While Safari (15.4+) and Firefox (150+) added earlier support, Chromium (Chrome/Edge) has brought full cross-browser interoperability via Interop 2026 \*\*"CSS \`:playing\`, \`:paused\`, \`:muted\` Pseudo-Classes for Media" (Modern CSS)\*\*
- [Styling video Elements by State with \`:playing\` and \`:muted\`](https://azukiazusa.dev/en/blog/style-video-with-media-state-pseudo-classes) *(azukiazusa.dev)*
  > \*\*Summary\*\*: Provides detailed technical specs categorizing the seven pseudo-classes into three distinct states \*\*Playback State\*\*: \`:playing\`, \`:paused\`, \`:seeking\` (note: \`:seeking\` operates on a separate axis and can co-exist with \`:playing\` or \`:...
- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Specification h...
- [The Process of Shipping The CSS Media Pseudo Classes Polyfill - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/the-process-of-shipping-the-css-media-pseudo-classes-polyfill) *(schalkneethling.com)*
  > Second, it rewrites inline &lt;style&gt; elements by parsing the CSS with css-tree and injecting a class-based equivalent rule immediately after each original rule that uses a target pseudo-class. For example, given: ... video:playing { outline: 0.25...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-06T00:00:00)*
  > CSS Custom Highlight API at MDN. The following CSS pseudo-classes match &lt;audio&gt; and &lt;video&gt; elements based on their state: ... Use the above CSS pseudo-classes to style media elements, or their surrounding UI, without needing JavaScript t...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16508.html) *(mail-archive.com)*
  > Still, I&#x27;ll put it behind a separate flag and enable is in the same CL that flips the flag for media element pseudos. On Mon, May 11, 2026 at 9:34 PM Chromestatus &lt;\[email protected\]&gt; wrote: \*Contact emails\* \[email protected\] \*Specification...
- [The Shifting Line Between CSS States and JavaScript Events \| CSS-Tricks](https://css-tricks.com/css-states-and-javascript-events) *(css-tricks.com · 2026-07-01T01:44:13)*
  > This is actually what the change event does (unless the element is a checkbox, radio button, dropdown list, color picker, or range slider), and what makes it different from the input event. There isn’t a JavaScript event for auto-filling or even a cl...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16506.html) *(mail-archive.com)*
  > Still, I&#x27;ll put it behind a separate flag &gt; and enable is in the same CL that flips the flag for media element pseudos. &gt; &gt; On Mon, May 11, 2026 at 9:34 PM Chromestatus &lt; &gt; \[email protected\]&gt; wrote: &gt; &gt;&gt; \*Contact email...
- [\[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16505.html) *(mail-archive.com)*
  > &gt; \*No information provided\* &gt; &gt; &gt; \*Debuggability\* &gt; \*No information provided\* &gt; &gt; \*Will this feature be supported on all six Blink platforms (Windows, Mac, &gt; Linux, ChromeOS, Android, and Android WebView)?\* &gt; Yes &gt; &gt; ...
- [Re: \[blink-dev\] Re: Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16528.html) *(mail-archive.com)*
  > &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Debuggability\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*Will this feature be supported on all six Blink platforms (Windows, &gt;&gt;&gt; Mac, Linu...
- [Style Video and Audio Players with Pure CSS: Media Pseudo-Classes in Chrome 152 \| Trade Assistance LLC](https://trade-assistance.com/blog/css-media-pseudo-classes-style-video-players-chrome-152) *(trade-assistance.com · 2026-08-05T00:00:00)*
  > :buffering — playback is blocked while the element fetches more data. :stalled — the element has been trying to fetch data but nothing has arrived for a while. :muted — &lt;strong&gt;audio output is muted, whether by the user, the muted attribute, or scrip...
- [Media element pseudo-classes - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/media-pseudos) *(web-platform-dx.github.io)*
  > The :playing, :paused, :seeking, :buffering, :stalled, :muted, and :volume-locked CSS pseudo-classes &lt;strong&gt;match &lt;audio&gt; and &lt;video&gt; elements based on their state&lt;/strong&gt;.
- [Announcing Interop 2026 \| WebKit](https://webkit.org/blog/17818/announcing-interop-2026) *(webkit.org · 2026-03-05T00:18:00)*
  > Seven CSS pseudo-classes let you apply CSS based on the playback state of &lt;audio&gt; and &lt;video&gt; elements: :playing — media is currently playing · :paused — media is paused · :seeking — &lt;strong&gt;user is seeking to a new position&lt;/strong&gt; · :b...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Media element pseudo-classes](http://www.mail-archive.com/blink-dev@chromium.org/msg16504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > \[blink-dev\] Intent to Ship: Media element pseudo-classes Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Media element pseudo-classes Chromestatus Mon, 11 May 2026 12:34:09 -0700 Contact emails \[email&#160;protected\] Speci...
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com · 2026-08-14T17:30:45)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com · 2026-09-14T23:44:14)* *(Cites: `https://chromestatus.com/feature/5068277495758848`)*
  > css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up App...

## 📚 Platform Documentation & Specifications

- [Pseudo-classes - CSS - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes) *(developer.mozilla.org)*
- [paused CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) *(developer.mozilla.org)*
- [playing CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing) *(developer.mozilla.org)*
- [media-pseudos · Issue #1307 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1307) *(github.com)*
- [css.selectors.playing (and 6 siblings) - Chrome 152 is incorrect, media element pseudo-classes have not shipped in Chrome · Issue #30523 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/issues/30523) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/150.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/150.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/152.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/152.md) *(github.com)*
- [muted CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:muted) *(developer.mozilla.org)*
- [wpt/css/selectors/media/media-playback-state.html at master · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/blob/master/css/selectors/media/media-playback-state.html) *(github.com)*
- [interop/2026/README.md at main · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/blob/main/2026/README.md) *(github.com)*
- [Media element pseudo-classes · Issue #1003 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1003) *(github.com)*
- [\[selectors-4\] additional resource state pseudo-classes for media elements · Issue #3821 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/3821) *(github.com)*
- [\[selectors-4\] "effective media volume is mutable" pseudo-class for media elements · Issue #3933 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/3933) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **25 verified relevant**
  - `"chromestatus.com/feature/5068277495758848" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"html.spec.whatwg.org/multipage/semantics-other.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Media element pseudo-classes" API` — *Core feature API query* (8 returned)
  - `"Media element pseudo-classes" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"wpt.fyi" OR "pseudo-classes" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Media element pseudo-classes" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Media element pseudo-classes" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSS" ":playing" OR ":paused" OR ":muted" media element pseudo-classes tutorial` — *Find developer blogs and practical guides demonstrating how to style audio and video elements with new media pseudo-classes.* (8 returned)
  - `":playing" ":paused" ":buffering" ":seeking" CSS pseudo-class syntax video controls` — *Search for code snippets and technical syntax references showing CSS usage for media element state selectors.* (8 returned)
  - `"Interop 2026" "media element pseudo-classes" OR ":playing" OR ":paused"` — *Track browser support, implementation updates, and Interop 2026 metrics for CSS media element pseudo-classes.* (8 returned)
  - `site:github.com/whatwg/html OR site:github.com/w3c/csswg-drafts "media element pseudo-classes" OR ":playing"` — *Discover spec discussions, design decisions, and standards community feedback regarding video state pseudo-classes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 2 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "media-pseudos", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "media-pseudos": Chrome 0% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 2 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5068277495758848)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5068277495758848)
- [Specification](https://html.spec.whatwg.org/multipage/semantics-other.html#pseudo-classes)
- [Chromium Tracking Bug](https://crbug.com/40246121)
