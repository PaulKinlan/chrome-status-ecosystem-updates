# CSS corner shorthand properties 

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Implements the CSS corner shorthand and per-corner sub-shorthands (corner-top-left, corner-top-right, corner-bottom-left, corner-bottom-right) as well as physical (corner-top, corner-bottom) and logical (corner-block-start, corner-block-end, etc.) edge  shorthands. These allow setting both border-radius and corner-shape for individual corners in a single declaration. Additionally, corners is retained as a compat alias for the corner shorthand.   sampler: https://static.januschka.com/i-425897047/  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994

### Motivation

Currently, setting both the radius and shape of a corner requires two separate declarations (border-radius and corner-shape). The CSSWG resolved ( https://github.com/w3c/csswg-drafts/issues/11623#issuecomment-2982179370  ) to add a corner shorthand that combines both properties, making it more ergonomic for authors to   style individual corners. For example:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           \`\`\`css                                                                                                                                                                                                                                                            /\* Before: two declarations needed \*/                                                                                                                                                                                                                           border-top-left-radius: 20px;                                                                                                                                                                                                                                   corner-shape-top-left: squircle;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 /\* After: single corner shorthand \*/                                                                                                                                                                                                                            corner-top-left: 20px squircle;                                                                                                                                                                                                                               \`\`\`

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-02; footprint 270 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The CSS corner shorthand properties (including \`corner\` and per-corner variants like \`corner-top-left\`) streamline UI styling by unifying \`border-radius\` and \`corner-shape\` into single declarations. Following W3C CSS Working Group resolutions, Chromium enabled these shorthands by default in Chrome 160, building on its initial \`corner-shape\` release. The feature promises to eliminate legacy \`clip-path\` and SVG masking hacks for complex geometries like squircles, scoops, and bevels across modern design systems.

### Recommendations
- Actionable Advice: Development teams can safely adopt CSS corner shorthands today by practicing progressive enhancement—providing a standard \`border-radius\` fallback and wrapping \`corner\` declarations inside \`@supports\` feature queries. For mission-critical design systems requiring exact visual parity across all browsers immediately, teams should pair native CSS declarations with lightweight SVG or clip-path polyfills.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "We think that \`corner-shape\` will be useful to allow for bevel, and superellipse (aka squircle), but we believe that more complex corner shapes are be..."
- Standards Activity (Mozilla): Latest discussion from @dholbert: "&gt; @dholbert fwiw, I'm not so sure about it. \`corner-shape: angle\` messing with \`border-radius\` feels wrong somehow (even if it's the simplest way to s..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Corner-shape](https://github.com/WebKit/standards-positions/issues/229) [closed]
- **Mozilla:** [CSS corner-shape](https://github.com/mozilla/standards-positions/issues/823) [closed]

## Web-features Group

*group-level data: web-features [`corner-shape`](https://webstatus.dev/features/corner-shape)*

- Share of tests passing in the web-features group `corner-shape` on [wpt.fyi](https://wpt.fyi/results?q=feature:corner-shape) (via webstatus.dev) — stable: Chrome 76.4% · Edge 77.3% · Firefox 9.9% · Safari 8.9%; experimental: Chrome 87.7% · Edge 89.2% · Firefox 55.2% · Safari 74.9%
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/229))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/823))

## 📰 Ecosystem Blogs & Articles

- [webdevsimplified.com](https://blog.webdevsimplified.com/2026-05/corner-shape) *(blog.webdevsimplified.com)*
  > Historically, customizing both the curvature size and geometric shape of an element's corner required declaring separate properties: \`border-radius\` (or \`border-top-left-radius\`) alongside \`corner-shape\` (or \`corner-top-left-shape\`) Examples include ...
- [google.com](https://issuetracker.google.com/issues/550924692) *(issuetracker.google.com)*
  > The \*\*CSS Corner Shorthand Properties\*\* feature—part of the \*\*CSS Borders and Box Decorations Module Level 4\*\* spec—simplifies this by combining radius and shape values into single declarations \*\*Main Shorthand:\*\* \`corner\` (e.g., \`corner: 20px squirc...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > Chrome officially announced the implementation of the CSS corner shorthand properties, showing how \`corner-top-left: 20px squircle\` replaces two separate declarations
- [What Can We Actually Do With corner-shape? \| CSS-Tricks](https://css-tricks.com/what-can-we-actually-do-with-corner-shape) *(css-tricks.com)*
  > CSS-Tricks featured several guides explaining why corner shapes and shorthands are major upgrades over legacy techniques
- [css-tricks.com](https://css-tricks.com/using-css-corner-shape-for-folded-corners) *(css-tricks.com)*
  > CSS-Tricks featured several guides explaining why corner shapes and shorthands are major upgrades over legacy techniques
- [thoughtbot.com](https://thoughtbot.com/blog/when-to-use-and-not-use-css-shorthand-properties) *(thoughtbot.com)*
  > Focuses on code readability and ergonomics While shorthand properties like \`corner-top-left\` streamline CSS files, Thoughtbot evaluates the trade-off between explicit longhands vs. intuitive directional shorthands in modern design systems
- [youtube.com](https://www.youtube.com/watch?v=AhBL2MYlQj0) *(youtube.com)*
  > Video walkthroughs cover practical applications of \`corner-shape\` shorthands Examples include speech bubbles (mixing \`round\` and \`square\` corners), sale badges, custom card containers, and animated squircle transitions without needing extra DOM eleme...
- [youtube.com](https://www.youtube.com/watch?v=kmfBt1gBAXQ) *(youtube.com)*
  > Video walkthroughs cover practical applications of \`corner-shape\` shorthands Examples include speech bubbles (mixing \`round\` and \`square\` corners), sale badges, custom card containers, and animated squircle transitions without needing extra DOM eleme...
- [CSS corner-shape in Chrome 157: Squircles, Bevels and Scoops Without clip-path \| Trade Assistance LLC](https://trade-assistance.com/blog/css-corner-shape-squircle-bevel-chrome-157-corner-shorthand) *(trade-assistance.com)*
  > \*\*Elimination of \`clip-path\` Hacks:\*\* Developers strongly celebrate that shapes like beveled corners or notched tags no longer require cutting elements off using \`clip-path\`, which historically chopped off outer \`box-shadow\` or \`border\` styling
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17569.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 28 Sep 2026 16:48:56 -0700 Thanks for the update. LGTM1. O...
- [\[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17509.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 21 Sep 2026 11:46:37 -0700 This looks like a good feature; can you...
- [\[blink-dev\] Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17493.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS corner shorthand properties Helmut Januschka Fri, 18 Sep 2026 06:34:29 -0700 \*Contact emails\* \[email&#160;protected\] \*Ex...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17570.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties 'Dan Clark' via blink-dev Mon, 28 Sep 2026 16:48:58 -0700 LGTM2 On Monday, S...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17574.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Mike Taylor Mon, 28 Sep 2026 19:23:42 -0700 LGTM3 On 9/28/26 4:48 p.m., 'Dan...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17545.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Helmut Januschka Thu, 24 Sep 2026 03:12:34 -0700 ok was faster than i though...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > sampler: https://&lt;strong&gt;static.januschka.com/i-425897047&lt;/strong&gt;/
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17637.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; Best, &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; Alex &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; On Friday, September 18, 2026 at 6:33:46 AM UTC-7 \[email protected\] &gt;&gt;&gt;&gt;&gt;&...
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > These &lt;strong&gt;allow setting both border-radius and corner-shape for individual corners in a single declaration&lt;/strong&gt;. Additionally, corners is retained as a compat alias for the corner shorthand. sampler: https://static.januschka.com/i-425897047/ ...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > These &lt;strong&gt;allow setting both border-radius and corner-shape for individual corners in a single declaration&lt;/strong&gt;. Additionally, corners is retained as a compat alias for the corner shorthand. sampler: https://static.januschka.com/i-425897047/ ...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17538.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; Best, &gt;&gt; &gt;&gt; Alex &gt;&gt; &gt;&gt; On Friday, September 18, 2026 at 6:33:46 AM UTC-7 \[email protected\] &gt;&gt; wrote: &gt;&gt; &gt;&gt;&gt; \*Contact emails\* &gt;&gt;&gt; \[email protected\] &gt;&gt;&gt; &gt;&gt;&gt; \*Expl...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17987.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties · Helmut Januschka Tue, 10 Nov 2026 00:43:09 -0800 · what a ride: https://chromium-review.googlesource.com/c/chromium/src/+/8775919 is landing...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1367) *(github.com · 2026-08-23T14:10:52)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh y...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17569.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 28 Sep 2026 16:48:56 -0700 Thanks for the update...
- [\[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17509.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 21 Sep 2026 11:46:37 -0700 This looks like a good featur...
- [\[blink-dev\] Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17493.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > \[blink-dev\] Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS corner shorthand properties Helmut Januschka Fri, 18 Sep 2026 06:34:29 -0700 \*Contact emails\* \[email&#160;prot...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17570.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties 'Dan Clark' via blink-dev Mon, 28 Sep 2026 16:48:58 -0700 LGTM2 On...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17574.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Mike Taylor Mon, 28 Sep 2026 19:23:42 -0700 LGTM3 On 9/28/26 4:48 ...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17545.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Helmut Januschka Thu, 24 Sep 2026 03:12:34 -0700 ok was faster tha...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > sampler: https://&lt;strong&gt;static.januschka.com/i-425897047&lt;/strong&gt;/
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17637.html) *(mail-archive.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; Best, &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; Alex &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; On Friday, September 18, 2026 at 6:33:46 AM UTC-7 \[email protected\] &gt;&gt;&gt...
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > These &lt;strong&gt;allow setting both border-radius and corner-shape for individual corners in a single declaration&lt;/strong&gt;. Additionally, corners is retained as a compat alias for the corner shorthand. sampler: https://static.januschka.com/i-4...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > These &lt;strong&gt;allow setting both border-radius and corner-shape for individual corners in a single declaration&lt;/strong&gt;. Additionally, corners is retained as a compat alias for the corner shorthand. sampler: https://static.januschka.com/i-4...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17538.html) *(mail-archive.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > &gt;&gt; &gt;&gt; Best, &gt;&gt; &gt;&gt; Alex &gt;&gt; &gt;&gt; On Friday, September 18, 2026 at 6:33:46 AM UTC-7 \[email protected\] &gt;&gt; wrote: &gt;&gt; &gt;&gt;&gt; \*Contact emails\* &gt;&gt;&gt; \[email protected\] &gt;&gt;&gt; &gt;&gt;...
- [\[css-borders-4\] Fix corner-shape \|\| border-radius order to match resolution in #11623 by kbabbitt · Pull Request #14607 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14607) *(github.com)* *(Cites: `https://drafts.csswg.org/css-borders-4/#corner-shaping`)*
  > \[css-borders-4\] Fix corner-shape \|\| border-radius order to match reso… … ... @noamr could you ptal? The order doesn&#x27;t matter for parsing but I believe it does for serialization, so this brings the spec in line with the resolution. ... ...

## 📚 Platform Documentation & Specifications

- [CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1367) *(github.com)*
- [\[css-borders-4\] Fix corner-shape \|\| border-radius order to match resolution in #11623 by kbabbitt · Pull Request #14607 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14607) *(github.com)*
- [\[css-borders-4\] corner-shape initial value ("round") is strange in some cases (e.g. bevel) · Issue #11623 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11623) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 12 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/5152215540039680" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"static.januschka.com/i-425897047" -site:static.januschka.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-borders-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS corner shorthand properties " API` — *Core feature API query* (8 returned)
  - `"CSS corner shorthand properties " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"css                                                                                                                                                                                                                                                            /* before: two declarations needed */                                                                                                                                                                                                                           border-top-left-radius: 20px;                                                                                                                                                                                                                                   corner-shape-top-left: squircle;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 /* after: single corner shorthand */                                                                                                                                                                                                                            corner-top-left: 20px squircle;" OR "static.januschka" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (0 returned)
  - `"CSS corner shorthand properties " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS corner shorthand properties " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"corner-top-left" OR "corner-shape" css tutorial "border-radius"` — *Finds practical developer guides and tutorials explaining CSS corner shorthand syntax and corner-shape integration.* (8 returned)
  - `"corner-top-left:" OR "corners:" OR "corner-block-start:" css example` — *Searches for real-world CSS code snippets and syntax examples demonstrating corner shorthand properties.* (8 returned)
  - `"css-borders-4" OR "w3c/csswg-drafts/issues/11623" "corner" shorthand` — *Discovers specification discussions and CSSWG issue threads regarding the design and resolution of corner shorthands.* (8 returned)
  - `"corner-shape" OR "corner-top-left" "Chromium" OR "CSSWG" squircle` — *Tracks web engine implementation progress, announcements, and web developer sentiment regarding corner shaping shorthands.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "corner-shape", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "corner-shape": Chrome 76.4% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 6 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5152215540039680)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5152215540039680)
- [Specification](https://drafts.csswg.org/css-borders-4/#corner-shaping)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/425897047)
