# CSS corner shorthand properties 

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Implements the CSS corner shorthand and per-corner sub-shorthands (corner-top-left, corner-top-right, corner-bottom-left, corner-bottom-right) as well as physical (corner-top, corner-bottom) and logical (corner-block-start, corner-block-end, etc.) edge  shorthands. These allow setting both border-radius and corner-shape for individual corners in a single declaration. Additionally, corners is retained as a compat alias for the corner shorthand.   sampler: https://static.januschka.com/i-425897047/  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994

### Motivation

Currently, setting both the radius and shape of a corner requires two separate declarations (border-radius and corner-shape). The CSSWG resolved ( https://github.com/w3c/csswg-drafts/issues/11623#issuecomment-2982179370  ) to add a corner shorthand that combines both properties, making it more ergonomic for authors to   style individual corners. For example:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           \`\`\`css                                                                                                                                                                                                                                                            /\* Before: two declarations needed \*/                                                                                                                                                                                                                           border-top-left-radius: 20px;                                                                                                                                                                                                                                   corner-shape-top-left: squircle;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 /\* After: single corner shorthand \*/                                                                                                                                                                                                                            corner-top-left: 20px squircle;                                                                                                                                                                                                                               \`\`\`

## Ecosystem Status

- **Momentum:** Quiet (-10 points since 2026-11-09; footprint 290 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** CSS corner shorthand properties consolidate corner size (border-radius) and corner geometry (corner-shape) into single, ergonomic declarations following resolutions in the W3C CSS Working Group. Chromium leads implementation with default support enabled in Chrome 160, streamlining advanced UI effects like squircles, bevels, and scoops. While WebKit and Mozilla maintain positive official standards positions, full cross-browser interop remains limited as non-Chromium implementations progress.

### Recommendations
- Actionable Advice: Development teams can safely adopt CSS corner shorthands as a progressive enhancement today, as non-supporting browsers gracefully fall back to standard \`border-radius\` rounding without breaking box layout. Where precise non-circular geometry is mandatory across all target browsers, teams should maintain fallback strategies or polyfills until interop widens.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @smfr: "We think that \`corner-shape\` will be useful to allow for bevel, and superellipse (aka squircle), but we believe that more complex corner shapes are be..."
- Standards Activity (Mozilla): Latest discussion from @dholbert: "&gt; @dholbert fwiw, I'm not so sure about it. \`corner-shape: angle\` messing with \`border-radius\` feels wrong somehow (even if it's the simplest way to s..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Corner-shape](https://github.com/WebKit/standards-positions/issues/229) [closed]
- **Mozilla:** [CSS corner-shape](https://github.com/mozilla/standards-positions/issues/823) [closed]

## Web-features Group

*group-level data: web-features [`corner-shape`](https://webstatus.dev/features/corner-shape)*

- Share of tests passing in the web-features group `corner-shape` on [wpt.fyi](https://wpt.fyi/results?q=feature:corner-shape) (via webstatus.dev) — stable: Chrome 76.5% · Edge 77.5% · Firefox 10.3% · Safari 9.3%; experimental: Chrome 87.7% · Edge 89.2% · Firefox 55.4% · Safari 74.5%
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/229))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/823))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://issuetracker.google.com/issues/550924692) *(issuetracker.google.com)*
  > The W3C CSS Working Group (CSS Borders and Box Decorations Module Level 4) introduced the \*\*CSS corner shorthand properties\*\* to resolve ergonomic friction in modern UI styling The corner shorthand suite consolidates radius and shape into a single de...
- [youtube.com](https://www.youtube.com/watch?v=kmfBt1gBAXQ) *(youtube.com)*
  > The status entry highlights how these shorthands make styling complex UI elements (like notched banners or squircle cards) much cleaner in CSS without needing verbose multi-line rules \*\*Replacing Hacks\*\*: Community articles celebrate moving away from...
- [I Love the New CSS corner-shape Property](https://blog.webdevsimplified.com/2026-05/corner-shape) *(blog.webdevsimplified.com)*
  > The status entry highlights how these shorthands make styling complex UI elements (like notched banners or squircle cards) much cleaner in CSS without needing verbose multi-line rules \*\*Replacing Hacks\*\*: Community articles celebrate moving away from...
- [medium.com](https://pixicstudio.medium.com/css-corner-shape-the-ui-property-most-developers-havent-tried-yet-606b3ee4e3fc) *(pixicstudio.medium.com)*
  > \*\*Summary\*\*: MDN reference pages detail how the shorthand parses combinations of lengths/percentages and shape keywords (\`round\`, \`squircle\`, \`bevel\`, \`scoop\`, \`notch\`, \`square\`, or \`superellipse(...)\`) MDN highlights that corner shapes only render w...
- [corner-shape \| CSS-Tricks](https://css-tricks.com/almanac/properties/c/corner-shape) *(css-tricks.com)*
  > \*\*Summary\*\*: MDN reference pages detail how the shorthand parses combinations of lengths/percentages and shape keywords (\`round\`, \`squircle\`, \`bevel\`, \`scoop\`, \`notch\`, \`square\`, or \`superellipse(...)\`) \*\*Source\*\*: \*CSS-Tricks, Master.dev, DEV Commun...
- [dev.to](https://dev.to/devsmitra/css-corner-shape-next-level-corners-for-your-ui-26db) *(dev.to)*
  > \*\*Summary\*\*: MDN reference pages detail how the shorthand parses combinations of lengths/percentages and shape keywords (\`round\`, \`squircle\`, \`bevel\`, \`scoop\`, \`notch\`, \`square\`, or \`superellipse(...)\`) \*\*Source\*\*: \*CSS-Tricks, Master.dev, DEV Commun...
- [cssportal.com](https://www.cssportal.com/css-properties/corner-shape.php) *(cssportal.com)*
  > MDN highlights that corner shapes only render when a non-zero corner radius is supplied, making the shorthand (\`corner-top-left: 20px notch\`) an ideal paired syntax \*\*Interoperability & Fallbacks\*\*: Developer posts (such as tutorials on \*Master.dev\* ...
- [js.org](https://squircle.js.org/blog/squircles-in-css) *(squircle.js.org)*
  > \*\*Ecosystem Sentiment\*\*: Developers praise the addition of logical shorthands (\`corner-block-start\`, \`corner-inline-end\`) for internationalized layouts (RTL/LTR), while recommending \`@supports (corner: 10px squircle)\` fallbacks during progressive bro...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17569.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 28 Sep 2026 16:48:56 -0700 Thanks for the update. LGTM1. O...
- [\[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17509.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Alex Russell Mon, 21 Sep 2026 11:46:37 -0700 This looks like a good feature; can you...
- [\[blink-dev\] Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17493.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS corner shorthand properties Helmut Januschka Fri, 18 Sep 2026 06:34:29 -0700 \*Contact emails\* \[email&#160;protected\] \*Ex...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17570.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties 'Dan Clark' via blink-dev Mon, 28 Sep 2026 16:48:58 -0700 LGTM2 On Monday, S...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17545.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Helmut Januschka Thu, 24 Sep 2026 03:12:34 -0700 ok was faster than i though...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17574.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Mike Taylor Mon, 28 Sep 2026 19:23:42 -0700 LGTM3 On 9/28/26 4:48 p.m., 'Dan...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > sampler: &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt;/ · CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17637.html) *(mail-archive.com)*
  > &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt; · Additionally, corners is retained as a compat &gt;&gt;&gt;&gt;&gt;&gt;&gt; alias &gt;&gt;&gt;&gt;&gt;&gt;&gt; for the corner shorthand.
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17538.html) *(mail-archive.com)*
  > &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt; · Additionally, corners is retained as a compat alias &gt;&gt;&gt; for the corner shorthand.
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > sampler: &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt;/ CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994 #
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > These allow setting both border-radius and &lt;strong&gt;corner&lt;/strong&gt;-shape for individual corners in a single declaration.
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > Additionally, corners is retained ... · for the &lt;strong&gt;corner shorthand&lt;/strong&gt;. This feature also includes caching controls.
- [CSS corner-shape in Chrome 157: Squircles, Bevels and Scoops Without clip-path \| Trade Assistance LLC](https://trade-assistance.com/blog/css-corner-shape-squircle-bevel-chrome-157-corner-shorthand) *(trade-assistance.com · 2026-11-04T00:00:00)*
  > Takeaways: &lt;strong&gt;Always set a border-radius; without it the property does nothing&lt;/strong&gt;.
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17987.html) *(mail-archive.com)*
  > to &lt;strong&gt;add a corner shorthand that combines both properties&lt;/strong&gt;, making it · Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties · Helmut…
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17531.html) *(mail-archive.com)*
  > &lt;strong&gt;https://github.com/w3c/csswg-drafts/issues/11623#issuecomment-2982179370&lt;/strong&gt; ) · Additionally, corners is retained as a compat alias &gt;&gt; for the corner shorthand.
- [Chrome 157 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/157?hl=ja) *(chromestatus.com · 2026-11-04T08:08:26)*
  > これにより、1つの宣言で個々の&lt;strong&gt;コーナーのborder-radiusとcorner-shapeの両方を設定できます&lt;/strong&gt;。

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
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17545.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Helmut Januschka Thu, 24 Sep 2026 03:12:34 -0700 ok was faster tha...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17574.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152215540039680`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties Mike Taylor Mon, 28 Sep 2026 19:23:42 -0700 LGTM3 On 9/28/26 4:48 ...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > sampler: &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt;/ · CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17637.html) *(mail-archive.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt; · Additionally, corners is retained as a compat &gt;&gt;&gt;&gt;&gt;&gt;&gt; alias &gt;&gt;&gt;&gt;&gt;&gt;&gt; for the corner shorthand.
- [Re: \[blink-dev\] Re: Intent to Ship: CSS corner shorthand properties](http://www.mail-archive.com/blink-dev@chromium.org/msg17538.html) *(mail-archive.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt; · Additionally, corners is retained as a compat alias &gt;&gt;&gt; for the corner shorthand.
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)* *(Cites: `https://static.januschka.com/i-425897047`)*
  > sampler: &lt;strong&gt;https://static.januschka.com/i-425897047&lt;/strong&gt;/ CL: https://chromium-review.googlesource.com/c/chromium/src/+/7747994 #
- [\[css-borders-4\] Fix corner-shape \|\| border-radius order to match resolution in #11623 by kbabbitt · Pull Request #14607 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14607) *(github.com)* *(Cites: `https://drafts.csswg.org/css-borders-4/#corner-shaping`)*
  > &lt;strong&gt;https://drafts.csswg.org/css-borders-4/#corner-shorthands&lt;/strong&gt; The corner and corner- shorthands were implemented from the pre-2025-08 prototype grammar…

## 📚 Platform Documentation & Specifications

- [CSS corner shorthand properties · Issue #1367 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1367) *(github.com)*
- [\[css-borders-4\] Fix corner-shape \|\| border-radius order to match resolution in #11623 by kbabbitt · Pull Request #14607 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14607) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5152215540039680" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"static.januschka.com/i-425897047" -site:static.januschka.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-borders-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS corner shorthand properties " API` — *Core feature API query* (8 returned)
  - `"CSS corner shorthand properties " (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"css                                                                                                                                                                                                                                                            /* before: two declarations needed */                                                                                                                                                                                                                           border-top-left-radius: 20px;                                                                                                                                                                                                                                   corner-shape-top-left: squircle;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 /* after: single corner shorthand */                                                                                                                                                                                                                            corner-top-left: 20px squircle;" OR "static.januschka" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (0 returned)
  - `"CSS corner shorthand properties " (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS corner shorthand properties " (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"corner-top-left" OR "corner-bottom-right" "corner-shape" CSS shorthand` — *Finds developer tutorials, guides, and blog posts demonstrating the new CSS corner shorthand properties.* (8 returned)
  - `"corner-top-left:" "squircle" OR "border-radius" CSS example` — *Discovers syntax examples and practical CSS declarations combining corner radius and corner-shape into a single shorthand.* (8 returned)
  - `"csswg-drafts" "11623" OR "corner shorthand" "corner-shape"` — *Tracks CSS Working Group discussions, GitHub issues, and Web Standards feedback regarding the corner shorthand specification.* (8 returned)
  - `"corner shorthand" OR "corner-shape" site:chromestatus.com OR site:caniuse.com OR site:webkit.org` — *Monitors browser implementation status and platform tracking pages for CSS corner shorthands across major browser engines.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "corner-shape", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "corner-shape": Chrome 76.5% passing (stable)*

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
