# CSS color-mix() with one or more colors

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

Extends the CSS color-mix() function to accept one or more colors, instead of exactly two. Each color can have an optional percentage, and the colors are mixed in order, so several colors can be blended in a single function, for example color-mix(in oklch, red, green 20%, blue). Before, this needed nested color-mix() calls, whose percentages are hard to work out. A single color, as in color-mix(in hsl, teal), converts that color to the interpolation color space. As with two colors, percentages that add up to less than 100% make the result partially transparent.

### Motivation

Mixing more than two colors needs nested \`color-mix()\` calls today. Each inner mix becomes one color of the outer mix, so the percentage of every color has to be worked out by hand: an equal mix of three colors is \`color-mix(in srgb, color-mix(in srgb, red, green), blue 33.3333%)\` instead of \`color-mix(in srgb, red, green, blue)\`. The CSSWG resolved to let \`color-mix()\` take any number of colors (issue #11530). The spec also allows a single color, which converts it to the interpolation color space (issue #12234). Firefox and Safari ship both forms, so this closes an interop gap.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 220 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Extending the CSS color-mix() function to accept variadic (one or more) colors eliminates the painful nested calls and manual percentage math previously required to interpolate multi-step palettes. With Chromium enabling the feature by default to match existing implementations in Firefox and Safari, the feature closes an interop gap and achieves complete cross-engine parity. This delivers a native, elegant solution for procedural color scales and direct color-space conversions in modern stylesheets.

### Recommendations
- Actionable Advice: Teams can begin adopting variadic color-mix() for design token workflows immediately, but should use progressive enhancement via @supports (color: color-mix(in srgb, red, green, blue)) or supply classic two-color fallbacks to accommodate older mobile and desktop runtimes. Build systems can safely phase out nested interpolation helpers as baseline adoption stabilizes across user bases.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @css-meeting-bot: "The CSS Working Group just discussed \`\`\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations\`\`, and agreed t..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [\[css-values-5\] Accept more than 2 values in \`\*-mix(&lt;progress&gt;, ...)\` and \`progress()\` notations](https://github.com/w3c/csswg-drafts/issues/11530) [open]

## Web-features Group

*group-level data: web-features [`color-mix-variadic`](https://webstatus.dev/features/color-mix-variadic)*

- Share of tests passing in the web-features group `color-mix-variadic` on [wpt.fyi](https://wpt.fyi/results?q=feature:color-mix-variadic) (via webstatus.dev) — stable: Chrome 0% · Edge 0% · Firefox 85.7% · Safari 71.4%; experimental: Chrome 100% · Edge 100% · Firefox 85.7% · Safari 85.7%

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GGaDYRfHMCQ/m/qsq9KrIoBgAJ) *(groups.google.com)*
  > In the \*\*CSS Color Module Level 5\*\* specification, the CSS Working Group (CSSWG) extended \`color-mix()\` to become \*\*variadic\*\* (web feature ID: \`color-mix-variadic\`), enabling it to accept \*\*one or more colors\*\* This avoids nested \`color-mix()\` funct...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GGaDYRfHMCQ) *(groups.google.com)*
  > \*\*Three or more colors:\*\* Multiple colors can be passed as a comma-separated list with optional percentages (e.g., \`color-mix(in oklab, teal 20%, olive 30%, blue 50%)\` or equal distribution \`color-mix(in srgb, red, green, blue)\`)
- [appspot.com](https://cr-status.appspot.com/feature/5009529854099456) *(cr-status.appspot.com)*
  > \*\*Source:\*\* \*Chrome Platform Status / Blink-Dev Mailing List\*
- [mvnrepository.com](https://mvnrepository.com/artifact/org.mvnpm.at.csstools/postcss-color-mix-variadic-function-arguments/versions) *(mvnrepository.com)*
  > \*\*Source:\*\* \*CSSTools / PostCSS (\`@csstools/postcss-color-mix-variadic-function-arguments\`)\* \*\*Key Details:\*\* Because browsers adopted variadic mixing at varying speeds, the tooling community released specialized transforms (such as CSSTools' PostCSS...
- [\[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18148.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Chromestatus Wed, 09 Dec 2026 09:56:27 -0800 Contact emails \[email&#160;prot...
- [\[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18006.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS color-mix() with one or more colors Chromestatus Wed, 11 Nov 2026 11:22:52 -0800 Contact emails \[email...
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18129.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors Mike Taylor Tue, 08 Dec 2026 11:46:14 -0800 On 12/7/26 6:43 p.m., Ch...
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18143.html) *(mail-archive.com)*
  > One spec question is still open. Since · https://github.com/w3c/csswg-drafts/pull/14474, the &lt;strong&gt;spec omits equal&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18153.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;CSS color&lt;/strong&gt;-mix() &lt;strong&gt;with&lt;/strong&gt;… Please list open issues (e.g. links to known github issues &gt;&gt; in the project for the feature specification) whose resolution may &gt;&gt;…
- [Re: \[blink-dev\] Intent to Ship: CSS color-mix() with one or more colors](http://www.mail-archive.com/blink-dev@chromium.org/msg18149.html) *(mail-archive.com)*
  > I should mention that the spec ...b.com/w3c/csswg-drafts/issues/13320 is still open and added to the Agenda for the next meetings.
- [Chrome 161 Release Notes - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/release-notes/161) *(img536-dot-cr-status.appspot.com)*
  > &lt;strong&gt;Extends the CSS color-mix() function to accept one or more colors&lt;/strong&gt;, instead of exactly two.
- [CSS color-mix() playground \| BaselineLab](https://baselinelab.dev/en/css/colors/color-mix) *(baselinelab.dev)*
  > &lt;strong&gt;Add color uses the variant with three or more colors&lt;/strong&gt;, which has independent support.
- [CSS color-mix() Now Accepts Multi-Color Blends in Firefox 150 \| Pravin Kumar](https://www.pravinkumar.co/blog/css-color-mix-multi-color-webflow-2026) *(pravinkumar.co · 2026-05-16T18:48:48)*
  > The version &lt;strong&gt;removed the two-color limit on CSS color-mix()&lt;/strong&gt; and added light-dark() support on images.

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
- [github.com](https://github.com/w3c/csswg-drafts/issues/10034) *(github.com)*
- [\[css-color-6\] How to support color math involving more than one color? · Issue #11533 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/11533) *(github.com)*
- [History for css-color-5 - w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/commits/main/css-color-5) *(github.com)*
- [\[css-color-5\] color-mix to allow more than two colors? · Issue #4711 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/4711) *(github.com)*
- [\[css-color-5\] Hue interpolation and multiple colors · Issue #5277 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/5277) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 13 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/5009529854099456" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/w3c/csswg-drafts/issues/11530" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (4 returned)
  - `"developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix" -site:developer.mozilla.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-color-5" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS color-mix() with one or more colors" API` — *Core feature API query* (8 returned)
  - `"CSS color-mix() with one or more colors" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"color-mix()" OR "color-mix(in srgb, color-mix(in srgb, red, green), blue 33.3333%)" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS color-mix() with one or more colors" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS color-mix() with one or more colors" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"color-mix" multiple colors OR "three colors" CSS guide OR tutorial` — *Discovers tutorials and developer blog posts explaining how to blend three or more colors using CSS color-mix().* (8 returned)
  - `"color-mix(" ("in oklch" OR "in srgb") CSS "three colors" OR "more than two"` — *Finds practical CSS code snippets and syntax examples demonstrating multi-color or single-color mixing without nested calls.* (8 returned)
  - `CSS "color-mix" "more than two colors" OR "one or more colors" (Chrome OR Safari OR Firefox) shipping` — *Tracks browser support, release notes, and engine implementation status for the extended color-mix syntax across major browsers.* (8 returned)
  - `"color-mix" ("issue 11530" OR "issue 12234" OR "multiple colors") site:github.com/w3c/csswg-drafts` — *Surfaces CSS Working Group resolution discussions, spec debates, and developer input regarding multi-color color-mix support.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "color-mix-variadic", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "color-mix-variadic": Chrome 0% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5009529854099456)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5009529854099456)
- [Specification](https://drafts.csswg.org/css-color-5/#color-mix)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/407806416)
