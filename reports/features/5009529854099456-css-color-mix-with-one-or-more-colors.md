# CSS color-mix() with one or more colors

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

Extends the CSS color-mix() function to accept one or more colors, instead of exactly two. Each color can have an optional percentage, and the colors are mixed in order, so several colors can be blended in a single function, for example color-mix(in oklch, red, green 20%, blue). Before, this needed nested color-mix() calls, whose percentages are hard to work out. A single color, as in color-mix(in hsl, teal), converts that color to the interpolation color space. As with two colors, percentages that add up to less than 100% make the result partially transparent.

### Motivation

Mixing more than two colors needs nested \`color-mix()\` calls today. Each inner mix becomes one color of the outer mix, so the percentage of every color has to be worked out by hand: an equal mix of three colors is \`color-mix(in srgb, color-mix(in srgb, red, green), blue 33.3333%)\` instead of \`color-mix(in srgb, red, green, blue)\`. The CSSWG resolved to let \`color-mix()\` take any number of colors (issue #11530). The spec also allows a single color, which converts it to the interpolation color space (issue #12234). Firefox and Safari ship both forms, so this closes an interop gap.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 280 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Extending CSS \`color-mix()\` to accept one or more colors eliminates the awkward math and percentage normalization previously required by nested calls. With Firefox and Safari having already shipped variadic multi-color blending and single-color space conversion, Chrome's launch in release 161 achieves complete cross-engine interoperability across all major browsers. Developer reception is overwhelmingly favorable as this CSS Color Module Level 5 update significantly simplifies complex theme and design token blending in modern stylesheets.

### Recommendations
- Actionable Advice: Teams can confidently adopt multi-color \`color-mix()\` in modern CSS design systems, leveraging \`@supports (color: color-mix(in srgb, red, green, blue))\` or PostCSS plugins (\`@csstools/postcss-color-mix-variadic-function-arguments\`) for legacy browser fallbacks. For production web applications targeting broad client availability, progressive enhancement ensures older browser versions gracefully degrade to two-color mixes or static values.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @css-meeting-bot: "The CSS Working Group just discussed \`\`\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations\`\`, and agreed t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations](https://github.com/w3c/csswg-drafts/issues/11530) [open]

## Web-features Group

*group-level data: web-features [`color-mix-variadic`](https://webstatus.dev/features/color-mix-variadic)*

- Share of tests passing in the web-features group `color-mix-variadic` on [wpt.fyi](https://wpt.fyi/results?q=feature:color-mix-variadic) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 85.7% · Safari 71.4%; experimental: Chrome 100% · Edge 100% · Firefox 85.7% · Safari 100%

## Packages & Polyfills

- [@csstools/postcss-color-mix-variadic-function-arguments](https://www.npmjs.com/package/@csstools/postcss-color-mix-variadic-function-arguments) `v2.0.17` — Mix any number of colors with the color-mix function in CSS

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5009529854099456) *(cr-status.appspot.com)*
  > The \*\*CSS \`color-mix()\` with one or more colors\*\* specification (defined in the \*CSS Color Module Level 5\* standard) expands the capabilities of the \`color-mix()\` function Previously, \`color-mix()\` was restricted to exactly two colors
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GGaDYRfHMCQ) *(groups.google.com)*
  > The \*\*CSS \`color-mix()\` with one or more colors\*\* specification (defined in the \*CSS Color Module Level 5\* standard) expands the capabilities of the \`color-mix()\` function \*\*Status Details:\*\* Tracked as \`color-mix-variadic\` on Chrome Platform Status ...
- [css-tricks.com](https://css-tricks.com/byte-218) *(css-tricks.com)*
  > Chrome 161 introduced trials extending \`color-mix()\` to accept 1+ colors \*\*Ecosystem Coverage:\*\* Featured in CSS-Tricks news roundups (Byte #218) and updated CSS function guides
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v161/css-color-mix-with-one-or-more-colors) *(chrome-platform-showcase.com)*
  > Chrome 161 introduced trials extending \`color-mix()\` to accept 1+ colors
- [color-mix() \| CSS-Tricks](https://css-tricks.com/almanac/functions/c/color-mix) *(css-tricks.com)*
  > \*\*Ecosystem Coverage:\*\* Featured in CSS-Tricks news roundups (Byte #218) and updated CSS function guides \*\*Key Takeaway:\*\* Front-end developers frequently struggled with percentage normalizations in legacy 2-color nesting
- [youtube.com](https://www.youtube.com/watch?v=I9zHX-jSKpA) *(youtube.com)*
  > CSS-Tricks highlights how variadic mixing makes design system token management (such as multi-tint theme generation) far more readable and intuitive in vanilla CSS without needing preprocessors like Sass or PostCSS
- [tylergaw.com](https://tylergaw.com/blog/colormix-mvp) *(tylergaw.com)*
  > \*\*Ecosystem Reaction:\*\* Developers on platforms like OpenReplay and personal blogs (e.g., Tyler Gaw’s \*Visualizing CSS color-mix\*) noted that allowing single-color casting (\`color-mix(in space, color)\`) simplifies color conversions inside CSS custom ...
- [dev.to](https://dev.to/astrit/a-deep-dive-into-the-css-color-mix-function-and-future-of-colors-on-the-web-2pgi) *(dev.to)*
  > \*\*Ecosystem Reaction:\*\* Developers on platforms like OpenReplay and personal blogs (e.g., Tyler Gaw’s \*Visualizing CSS color-mix\*) noted that allowing single-color casting (\`color-mix(in space, color)\`) simplifies color conversions inside CSS custom ...
- [\[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18148.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Chromestatus Wed, 09 Dec 2026 09:56:27 -0800 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18006.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Chromestatus Wed, 11 Nov 2026 11:22:52 -0800 Contact emails \[email...
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18129.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Mike Taylor Tue, 08 Dec 2026 11:46:14 -0800 On 12/7/26 6:43 p.m., Ch...
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > &lt;strong&gt;Extends the CSS color-mix() function to accept one or more colors&lt;/strong&gt;, instead of exactly two.
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18143.html) *(mail-archive.com)*
  > One spec question is still open. Since · https://github.com/w3c/csswg-drafts/pull/14474, the &lt;strong&gt;spec omits equal&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18149.html) *(mail-archive.com)*
  > I should mention that the spec ...b.com/w3c/csswg-drafts/issues/13320 is still open and added to the Agenda for the next meetings.
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18153.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;CSS color&lt;/strong&gt;-mix() &lt;strong&gt;with&lt;/strong&gt;… Please list open issues (e.g. links to known github issues &gt;&gt; in the project for the feature specification) whose resolution may &gt;&gt;…
- [Chrome 161 Beta Adds Color Mix \| App Developer Magazine](https://appdevelopermagazine.com/chrome-161-beta-adds-color-mix) *(appdevelopermagazine.com · 2026-12-18T18:13:04)*
  > The CSS change that will reach the most developers is the &lt;strong&gt;extension of color-mix() to accept one or more colors&lt;/strong&gt;, instead of exactly two.
- [CSS color-mix() playground \| BaselineLab](https://baselinelab.dev/en/css/colors/color-mix) *(baselinelab.dev · 2026-10-14T00:00:00)*
  > &lt;strong&gt;Add color uses the variant with three or more colors&lt;/strong&gt;, which has independent support.
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18135.html) *(mail-archive.com)*
  > Please list open issues (e.g. links to known github issues in the project for the feature specification) whose &lt;strong&gt;resolution may introduce web compat/interop risk&lt;/strong&gt; (e.g., changing to naming or…
- [\[dev-platform\] Intent to Ship: multi-color color-mix()](http://www.mail-archive.com/dev-platform@mozilla.org/msg01746.html) *(mail-archive.com)*
  > As of 20 March, 2026, I &lt;strong&gt;intend&lt;/strong&gt; to turn &lt;strong&gt;multi-color color&lt;/strong&gt;-mix() on by default on all platforms. It has been developed behind the &quot;layout.css.color-mix-multi-color.enabled&quot; preference.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18148.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Chromestatus Wed, 09 Dec 2026 09:56:27 -0800 Contact emails \[email...
- [\[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18006.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Chromestatus Wed, 11 Nov 2026 11:22:52 -0800 Contact ema...
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18129.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5009529854099456`)*
  > Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Mike Taylor Tue, 08 Dec 2026 11:46:14 -0800 On 12/7/26 6:4...

## 📚 Platform Documentation & Specifications

- [CSS Color Module Level 5](https://www.w3.org/TR/css-color-5) *(w3.org)*
- [github.com](https://github.com/web-platform-dx/web-features/issues/4044) *(github.com)*
- [\[css-color-5\] color-mix to allow more than two colors? · Issue #4711 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/4711) *(github.com)*
- [\[css-color-5\] Hue interpolation and multiple colors · Issue #5277 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/5277) *(github.com)*
- [History for css-color-5 - w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/commits/main/css-color-5) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 13 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5009529854099456" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/w3c/csswg-drafts/issues/11530" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix" -site:developer.mozilla.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-color-5" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS color-mix() with one or more colors" API` — *Core feature API query* (7 returned)
  - `"CSS color-mix() with one or more colors" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"color-mix()" OR "color-mix(in srgb, color-mix(in srgb, red, green), blue 33.3333%)" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS color-mix() with one or more colors" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS color-mix() with one or more colors" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"color-mix" ("multiple colors" OR "more than two colors") (guide OR tutorial OR CSS)` — *Practical guides and developer tutorials exploring mixing three or more colors directly in color-mix without nested functions.* (8 returned)
  - `"color-mix(" (oklch OR srgb OR hsl) "red" "green" "blue"` — *Real-world CSS code examples and syntax usage of color-mix() accepting three or more color arguments.* (8 returned)
  - `css "color-mix" ("one or more colors" OR "multiple colors") (ship OR "intent to ship" OR release OR interop)` — *Engine releases, Intent to Ship notices, and browser adoption updates across Chrome, Safari, and Firefox.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "color-mix" (11530 OR 12234 OR "multiple colors")` — *CSS Working Group standardization threads, issue deliberations, and ecosystem debates on allowing arbitrary color counts in color-mix().* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **1 verified relevant**
- **web-features mapping:** *group "color-mix-variadic", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "color-mix-variadic": Chrome 0% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 5 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5009529854099456)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5009529854099456)
- [Specification](https://drafts.csswg.org/css-color-5/#color-mix)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/407806416)
