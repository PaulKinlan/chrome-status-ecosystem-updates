# Canvas2D tone mapping

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify 'standard' or 'extended' tone mapping behavior when displaying HDR content, unifying the tone mapping API across 2D canvas and WebGPU.

### Motivation

By default, HTML canvas elements limit their contents to the standard dynamic range (SDR) color volume of the target display. While WebGPU already supports configuring canvas tone mapping via GPUCanvasToneMapping, 2D canvas contexts lack a way to opt into displaying extended dynamic range (HDR) pixel values (such as those in float16 canvases) or explicitly constrain output to SDR. Unifying CanvasToneMapping across 2D canvas, WebGL, and WebGPU gives web developers a consistent mechanism to control how HDR canvas contents are tone mapped to the output device.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 205 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Canvas2D tone mapping introduces a \`toneMapping\` parameter (\`'standard'\` or \`'extended'\`) to \`CanvasRenderingContext2DSettings\`, standardizing HDR output controls across 2D Canvas, WebGL, and WebGPU. Enabled by default in Chrome 160, it enables float16 backing stores to display high dynamic range colors or explicitly constrain output to SDR. The feature establishes a unified HDR rendering pipeline across all major web rendering contexts.

### Recommendations
- Actionable Advice: Teams utilizing float16 canvas contexts or HDR content should adopt progressive enhancement by passing \`{ toneMapping: { mode: 'extended' } }\` during context creation. Developers should query \`canvas.getContextAttributes()?.toneMapping\` at runtime and gracefully fall back to standard SDR rendering when extended mode is unreflected.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open]

## Web-features Group

*group-level data: web-features [`canvas-2d-color-management`](https://webstatus.dev/features/canvas-2d-color-management), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 79.3%; experimental: Chrome 62.1% · Edge 75.9% · Firefox 13.8% · Safari 75.9%

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/6196313866895360) *(chromestatus.com)*
  > \*\*\`'standard'\`\*\*: Restricts rendered canvas content to the Standard Dynamic Range (SDR) color volume of the output display by clamping color values above 1.0 SDR white \*\*\`'extended'\`\*\*: Enables the context to display High Dynamic Range (HDR) / Extend...
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments/?compose=Popover+API) *(chrome-platform-showcase.com)*
  > v160/&lt;strong&gt;canvas2d-tone-mapping&lt;/strong&gt;/dynamic-range-limit-interplay · Result: In Chrome 153 headless with --enable-experimental-web-platform-features and --enable-unsafe-webgpu, WebGPU reports MATCH…
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > …allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content, &lt;strong&gt;unifying the tone mapping API across 2D canvas and WebGPU&lt;/strong&gt;. #
- [HDR Canvas Example](https://ccameron-chromium.github.io/webgl-examples/canvas-hdr.html) *(ccameron-chromium.github.io)*
  > &lt;strong&gt;This canvas has a float16 backing, and its color space is extended-sRGB&lt;/strong&gt;. This canvas is populated by ImageData with increasing linear light values.
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > Result: In &lt;strong&gt;Chrome&lt;/strong&gt; 153 headless, flag-off scores 4/6 on the WPT matrix (extended reflects &#x27;standard&#x27; and invalid modes do not throw); with --enable-experimental-web-platform-features…
- [Chrome Platform Status](https://cr-status.appspot.com/feature/5077164932333568?gate=5203017473327104) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [c1464358e2bfaa3d8a1e975af8cc9389744883f5 - chromium/src - Git at Google](https://chromium.googlesource.com/chromium/src/+/c1464358e2bfaa3d8a1e975af8cc9389744883f5) *(chromium.googlesource.com)*
  > c1464358e2bfaa3d8a1e975af8cc9389744883f5 - chromium/src - Git at Google Sign in &#9681; Theme chromium / chromium / src / c1464358e2bfaa3d8a1e975af8cc9389744883f5 commit c1464358e2bfaa3d8a1e975af8cc9389744883f5 \[ log \] author Christopher Cameron &lt;cca...
- [Canvas2D tone mapping — Chrome 160 — chrome platform showcase](https://chrome-platform-showcase.com/v160/canvas2d-tone-mapping) *(chrome-platform-showcase.com)*
  > Canvas2D tone mapping — Chrome 160 — chrome platform showcase 1.0 highlights side by side, peak slider, pixel sampling proving values are unaltered) 4. edge/failure/migration → encode-and-bitmap-roundtrip (WPT encode-hdr matrix for every export path,...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/whatwg/html/issues/11424) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Add CanvasToneMapping to CanvasRenderingContext2DSettings by squelart · Pull Request #80270 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/80270) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/canvas.html) *(html.spec.whatwg.org)*
- [GitHub - bhouston/hdr-capabilities: Compare HDR display capabilities across Canvas 2D, WebGPU, and native image formats. · GitHub](https://github.com/bhouston/hdr-capabilities) *(github.com)*
- [プレイヤーで、SDR の映像を HDR に変換して表示する · Issue #1656 · SlashNephy/kotatsu · GitHub](https://github.com/SlashNephy/kotatsu/issues/1656) *(github.com)*
- [ColorWeb-CG/hdr-big-picture.md at main · w3c-cg/ColorWeb-CG · GitHub](https://github.com/w3c-cg/ColorWeb-CG/blob/main/hdr-big-picture.md) *(github.com)*
- [\[hdr\] Migrate to common canvas tone mapping types. by ccameron-chromium · Pull Request #11105 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/11105) *(github.com)*
- [Make the color space and tone mapping of bitmaps explicit · Issue #13235 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13235) *(github.com)*
- [webgpu-hdr/EXPLAINER.md at main · ccameron-chromium/webgpu-hdr · GitHub](https://github.com/ccameron-chromium/webgpu-hdr/blob/main/EXPLAINER.md) *(github.com)*
- [HDR interactions with 2D canvas, WebGL and WebGPU · Issue #618 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/618) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5077164932333568" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/canvas-tone-map.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/hdr-big-picture.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/whatwg/html/pull/11734" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (5 returned)
  - `"Canvas2D tone mapping" API` — *Core feature API query* (6 returned)
  - `"Canvas2D tone mapping" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"Canvas2D tone mapping" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Canvas2D tone mapping" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `getContext("2d" "toneMapping" "extended" OR "standard")` — *Finds direct JavaScript code snippets configuring the toneMapping option inside CanvasRenderingContext2DSettings.* (8 returned)
  - `"Canvas2D" "toneMapping" HDR OR "extended" tutorial OR guide OR example` — *Discovers developer guides and blog tutorials demonstrating how to render extended dynamic range HDR content on a 2D canvas.* (8 returned)
  - `"toneMapping" "CanvasRenderingContext2DSettings" "Intent to Ship" OR "Chrome" OR "WebKit"` — *Tracks browser vendor implementation status, intent to ship announcements, and platform release notes.* (8 returned)
  - `"CanvasToneMapping" OR "canvas-tone-map" "2d" site:github.com OR site:w3.org` — *Surfaces community feedback, spec discussion threads, and design debates in WHATWG and W3C ColorWeb-CG repos.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "canvas-2d-color-management": Chrome 58.6% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5077164932333568)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5077164932333568)
- [Specification](https://github.com/whatwg/html/pull/11734)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/448552449)
