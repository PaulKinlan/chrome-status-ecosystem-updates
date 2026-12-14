# Canvas2D tone mapping

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify 'standard' or 'extended' tone mapping behavior when displaying HDR content, unifying the tone mapping API across 2D canvas and WebGPU.

### Motivation

By default, HTML canvas elements limit their contents to the standard dynamic range (SDR) color volume of the target display. While WebGPU already supports configuring canvas tone mapping via GPUCanvasToneMapping, 2D canvas contexts lack a way to opt into displaying extended dynamic range (HDR) pixel values (such as those in float16 canvases) or explicitly constrain output to SDR. Unifying CanvasToneMapping across 2D canvas, WebGL, and WebGPU gives web developers a consistent mechanism to control how HDR canvas contents are tone mapped to the output device.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 225 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Canvas2D tone mapping API introduces explicit 'standard' and 'extended' dynamic range controls to 2D canvas context settings, harmonizing tone mapping behavior across Canvas2D, WebGL, and WebGPU. Formally merged into the WHATWG HTML specification and enabled by default in Chromium 160, the feature eliminates SDR clipping bottlenecks when working with high-dynamic-range content and float16 backing stores. Cross-browser consensus is actively solidifying, though multi-engine deployment remains underway.

### Recommendations
- Actionable Advice: Teams building HDR media viewers or creative canvases can progressively enhance contexts immediately by supplying \`{ toneMapping: { mode: 'extended' } }\` during context initialization. Unsupported browsers gracefully ignore unrecognized dictionary keys and fall back to standard dynamic range rendering, which can be verified at runtime via \`getContextAttributes()\`.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open]

## Web-features Group

*group-level data: web-features [`canvas-2d-color-management`](https://webstatus.dev/features/canvas-2d-color-management), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 75.9%; experimental: Chrome 62.1% · Edge 75.9% · Firefox 13.8% · Safari 79.3%

## 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://cr-status.appspot.com/feature/5077164932333568?gate=5962964008042496) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [Release Notes for Safari Technology Preview 258 \| WebKit](https://webkit.org/blog/18658/release-notes-for-safari-technology-preview-258) *(webkit.org)*
  > \*\*Source:\*\* \*WebKit Release Notes / Planet WebKit\* \*\*Details:\*\* WebKit added support for \`CanvasToneMapping\` in Safari Technology Preview 258
- [oemahsolution.com](https://oemahsolution.com/en/blog/safari-technology-preview-258-css-integrity-sri-preload) *(oemahsolution.com)*
  > \*\*Key Takeaway:\*\* Safari's quick adoption of \`getContext("2d", { colorType: "float16", toneMapping: { mode: "extended" } })\` indicates strong cross-vendor consensus, showing that HDR canvas support is swiftly becoming standard across major rendering ...
- [sirocco18.jp](https://sirocco18.jp/journal/en/threejs-r187.html) *(sirocco18.jp)*
  > \*\*Three.js & WebGPU Renderers:\*\* Graphics frameworks like Three.js (around releases r186–r187) have expanded support for HDR display headroom and \`float16\` Canvas targets The unification of tone mapping parameters between WebGPU and Canvas2D eliminat...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > …allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content, &lt;strong&gt;unifying the tone mapping API across 2D canvas and WebGPU&lt;/strong&gt;. #
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > …reflects &#x27;standard&#x27; and invalid modes do not throw); with --enable-experimental-web-platform-features invalid modes throw TypeError, while &lt;strong&gt;extended still reflects &#x27;standard&#x27; (4/6)&lt;/strong&gt;.

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/gpuweb/gpuweb/issues/5236) *(github.com)*
- [github.com](https://github.com/gpuweb/gpuweb/issues/4828) *(github.com)*
- [github.com](https://github.com/ccameron-chromium/webgpu-hdr/blob/main/EXPLAINER.md) *(github.com)*
- [Make the color space and tone mapping of bitmaps explicit · Issue #13235 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/13235) *(github.com)*
- [4.12.5 The canvas element](https://html.spec.whatwg.org/multipage/canvas.html) *(html.spec.whatwg.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=1539685) *(bugzilla.mozilla.org)*
- [w3.org](https://www.w3.org/2023/09/15-immersive-web-minutes.html) *(w3.org)*
- [GitHub - cmahnke/hdr-canvas · GitHub](https://github.com/cmahnke/hdr-canvas) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Add CanvasToneMapping to CanvasRenderingContext2DSettings by squelart · Pull Request #80270 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/80270) *(github.com)*
- [GitHub - bhouston/hdr-capabilities: Compare HDR display capabilities across Canvas 2D, WebGPU, and native image formats. · GitHub](https://github.com/bhouston/hdr-capabilities) *(github.com)*
- [プレイヤーで、SDR の映像を HDR に変換して表示する · Issue #1656 · SlashNephy/kotatsu · GitHub](https://github.com/SlashNephy/kotatsu/issues/1656) *(github.com)*
- [Add tone mapping parameters to CanvasRenderingContext2DSettings · Issue #11424 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11424) *(github.com)*
- [ColorWeb-CG/hdr-big-picture.md at main · w3c-cg/ColorWeb-CG · GitHub](https://github.com/w3c-cg/ColorWeb-CG/blob/main/hdr-big-picture.md) *(github.com)*
- [Adding support for High Dynamic Range (HDR) imagery to HTML Canvas: a baseline proposal · Issue #9461 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/9461) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 55 result(s) found across 12 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5077164932333568" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/canvas-tone-map.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/hdr-big-picture.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/whatwg/html/pull/11734" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (5 returned)
  - `"Canvas2D tone mapping" API` — *Core feature API query* (6 returned)
  - `"Canvas2D tone mapping" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"Canvas2D tone mapping" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Canvas2D tone mapping" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"getContext('2d'" "toneMapping" "extended"` — *Finds actual JavaScript code snippets and implementation examples configuring tone mapping on a 2D canvas context.* (8 returned)
  - `("HDR canvas" OR "HTML5 canvas HDR") "tone mapping" (tutorial OR guide OR float16)` — *Discovers developer tutorials, guides, and explainers detailing how to handle HDR rendering and tone mapping in HTML canvas.* (8 returned)
  - `"CanvasRenderingContext2DSettings" "toneMapping" ("Intent to Ship" OR "Chrome" OR "WebKit")` — *Tracks browser vendor release notes, implementation status updates, and intent-to-ship threads.* (8 returned)
  - `site:github.com (whatwg/html OR ColorWeb-CG) "toneMapping" "CanvasRenderingContext2D"` — *Surfaces standard body discussions, developer feedback, and specification debates on GitHub regarding 2D canvas tone mapping.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "canvas-2d-color-management", shared with 4 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "canvas-2d-color-management": Chrome 58.6% passing (stable)*
- **Sources cited by the AI synthesis:** 3 result(s) found — **2 verified relevant**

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
