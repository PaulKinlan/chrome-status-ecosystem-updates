# Canvas2D tone mapping

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify 'standard' or 'extended' tone mapping behavior when displaying HDR content, unifying the tone mapping API across 2D canvas and WebGPU.

### Motivation

By default, HTML canvas elements limit their contents to the standard dynamic range (SDR) color volume of the target display. While WebGPU already supports configuring canvas tone mapping via GPUCanvasToneMapping, 2D canvas contexts lack a way to opt into displaying extended dynamic range (HDR) pixel values (such as those in float16 canvases) or explicitly constrain output to SDR. Unifying CanvasToneMapping across 2D canvas, WebGL, and WebGPU gives web developers a consistent mechanism to control how HDR canvas contents are tone mapped to the output device.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 285 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Canvas2D tone mapping unifies HDR display controls across 2D canvas, WebGL, and WebGPU by adding the \`toneMapping\` setting (\`'standard'\` vs \`'extended'\`) to \`CanvasRenderingContext2DSettings\`. Formally merged into the WHATWG HTML Living Standard via PR #11734, the API is enabled by default in Chrome 160. Engine consensus is solid, with WebKit supporting the unified architecture and Gecko actively tracking implementation.

### Recommendations
- Actionable Advice: Web development teams handling wide-gamut or floating-point canvas content should adopt progressive enhancement by passing \`{ toneMapping: { mode: 'extended' } }\` on context creation. Feature-detect support via \`getContextAttributes().toneMapping\` while relying on standard SDR fallback in legacy browsers.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open]

## Web-features Group

*group-level data: web-features [`canvas-2d-color-management`](https://webstatus.dev/features/canvas-2d-color-management), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 75.9%; experimental: Chrome 62.1% · Edge 69% · Firefox 13.8% · Safari 75.9%

## 📰 Ecosystem Blogs & Articles

- [critique — v160/canvas2d-tone-mapping](http://gendn.dev/v160/canvas2d-tone-mapping/critique) *(gendn.dev)*
  > critique — v160/canvas2d-tone-mapping Skip to main content gd gendn &larr; v160/canvas2d-tone-mapping &middot; conformance critique · rev 1 v160/canvas2d-tone-mapping Implementation-sufficient Chrome 160 reference for Canvas2D tone mapping, sourced f...
- [It's always been you, Canvas2D  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/canvas2d) *(developer.chrome.com)*
  > \*\*Key Insights:\*\* The article highlights that while WebGPU previously received tone mapping controls, Canvas2D (which powers ~98% of all web canvases) lacked native parameters for handling floating-point and wide-gamut pixel data
- [google.com](https://issuetracker.google.com/issues/590212663) *(issuetracker.google.com)*
  > \*\*Headroom Semantics:\*\* Details how \`mode: 'standard'\` enforces an HDR headroom of 0 (clamped to sRGB/Display-P3 SDR boundaries), whereas \`mode: 'extended'\` grants access to Apple EDR or OS-level HDR headroom \*\*Browser Vendor Alignment:\*\* WebKit and ...
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=272702) *(bugs.webkit.org)*
  > \*\*TestUFO & Motion Benchmarking (Mark Rejhon):\*\* Developers behind tools like \*TestUFO 2.0\* highlighted the necessity of unified Canvas2D/WebGPU tone mapping for cross-browser testing of Wide Color Gamut (WCG) and HDR display responsiveness \*\*Browser...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content&lt;/strong&gt;, unifying the tone mapping API acro...
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > This feature adds a minor improvement, ... pseudo element from CSS. ... &lt;strong&gt;Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior ...
- [\[blink-dev\] Intent to prototype: HDR headroom for drawing to 2D canvas](https://www.mail-archive.com/blink-dev@chromium.org/msg14067.html) *(mail-archive.com)*
  > Contact \[email protected\] Explainer https://github.com/ccameron-chromium/ColorWeb-CG/blob/master/canvas2d\_hdr\_headroom.md SpecificationNone Summary Adds a global HDR headroom attribute to CanvasRenderingContext2D. When drawing HDR content (e.g, gain ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2025-10-06 (public-html@w3.org from October 2025)](https://lists.w3.org/Archives/Public/public-html//2025Oct/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > topic: aborting\] - #1365 ... - \[Not for review yet\] Add CanvasToneMapping to CanvasSettings (by ccameron-chromium) https://&lt;strong&gt;github.com/whatwg/html/pull/11734&lt;/strong&gt; - \[focusgroup\] Early Draft to add the focusgroup attribute (by jan...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-16 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > amr) https://github.com/whatwg...tml/pull/12960 - #12922 Validate integrity metadata in module map (1 by hiroshige-g) https://github.com/whatwg/html/pull/12922 - #11734 &lt;strong&gt;Add tone mapping to canvas&lt;/strong&gt; (1 by ccameron-chromium) ht...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-12 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0001.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > - #12585 Introduce HTML &lt;Poster&gt; ... - #12000 Introduce scopedcustomelementregistry global attribute (2 by ja-y-son) https://github.com/whatwg/html/pull/12000 - #11734 &lt;strong&gt;Add CanvasToneMapping to CanvasSettings&lt;/strong&gt; (1 by cca...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > oss-origin NavigateEvent sourceElement ... #12000 Introduce scopedcustomelementregistry global attribute (2 by jakearchibald) https://github.com/whatwg/html/pull/12000 - #11734 &lt;strong&gt;Add CanvasToneMapping to CanvasSettings&lt;/strong&gt; (1 by ...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-19 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > ata in module map (1 by camillelamy) ... \`targetSnapshotParams\` to evaluate a \`javascript:\` URL (1 by AtkinsSJ) https://github.com/whatwg/html/pull/12303 \[topic: javascript: URLs\] - #11734 Add CanvasToneMapping to CanvasSettings (1 by ccame...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/GPUCanvasContext/configure) *(developer.mozilla.org)*
- [github.com](https://github.com/whatwg/html/issues/11424) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) *(developer.mozilla.org)*
- [github.com](https://github.com/gpuweb/gpuweb/issues/4828) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2025-10-06 (public-html@w3.org from October 2025)](https://lists.w3.org/Archives/Public/public-html//2025Oct/0000.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-16 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0002.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-12 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0001.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-26 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0003.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-10-19 (public-html@w3.org from October 2026)](https://lists.w3.org/Archives/Public/public-html/2026Oct/0002.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [HTML # the-canvas-element](https://html.spec.whatwg.org/multipage/canvas.html) *(html.spec.whatwg.org)*
- [GitHub - luruke/browser-2027: Things you can do with a browser in 2027 ☕️ · GitHub](https://github.com/luruke/browser-2027) *(github.com)*
- [Add CanvasToneMapping to CanvasRenderingContext2DSettings by squelart · Pull Request #80270 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/80270) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [GitHub - cmahnke/hdr-canvas · GitHub](https://github.com/cmahnke/hdr-canvas) *(github.com)*
- [Make the color space and tone mapping of bitmaps explicit · Issue #13235 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13235) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [\[hdr\] Migrate to common canvas tone mapping types. by ccameron-chromium · Pull Request #11105 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/11105) *(github.com)*
- [Canvas tone mapping · Issue #46476 · mdn/content · GitHub](https://github.com/mdn/content/issues/46476) *(github.com)*
- [HDR interactions with 2D canvas, WebGL and WebGPU · Issue #618 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/618) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 47 result(s) found across 12 planned queries — **19 verified relevant**
  - `"chromestatus.com/feature/5077164932333568" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/canvas-tone-map.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/hdr-big-picture.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/whatwg/html/pull/11734" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (5 returned)
  - `"Canvas2D tone mapping" API` — *Core feature API query* (5 returned)
  - `"Canvas2D tone mapping" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"Canvas2D tone mapping" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Canvas2D tone mapping" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"toneMapping" "getContext('2d')" HDR canvas tutorial OR guide` — *Find developer tutorials and guides explaining how to configure HDR tone mapping for 2D canvas context settings.* (2 returned)
  - `"CanvasRenderingContext2DSettings" "toneMapping" "extended"` — *Locate code examples and WebIDL definitions showing the toneMapping property usage in 2D canvas settings.* (8 returned)
  - `"Canvas2D tone mapping" OR "CanvasToneMapping" "Chromium" OR "intent to"` — *Track browser vendor implementation progress, intent-to-ship threads, and platform adoption status.* (8 returned)
  - `"canvas-tone-map" OR "Canvas2D tone mapping" site:github.com OR site:w3.org` — *Discover standard group discussions, GitHub issues, and spec feedback regarding 2D canvas tone mapping.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "canvas-2d-color-management": Chrome 58.6% passing (stable)*
- **Sources cited by the AI synthesis:** 5 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 4 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5077164932333568)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5077164932333568)
- [Specification](https://github.com/whatwg/html/pull/11734)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/448552449)
