# Canvas2D tone mapping

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Adds a toneMapping option to CanvasRenderingContext2DSettings, allowing a 2D canvas context to specify 'standard' or 'extended' tone mapping behavior when displaying HDR content, unifying the tone mapping API across 2D canvas and WebGPU.

### Motivation

By default, HTML canvas elements limit their contents to the standard dynamic range (SDR) color volume of the target display. While WebGPU already supports configuring canvas tone mapping via GPUCanvasToneMapping, 2D canvas contexts lack a way to opt into displaying extended dynamic range (HDR) pixel values (such as those in float16 canvases) or explicitly constrain output to SDR. Unifying CanvasToneMapping across 2D canvas, WebGL, and WebGPU gives web developers a consistent mechanism to control how HDR canvas contents are tone mapped to the output device.

## Ecosystem Status

- **Momentum:** Quiet (-70 points since 2026-11-30; footprint 215 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Canvas2D tone mapping standardizes context configuration settings in the WHATWG HTML Living Standard, enabling 2D contexts to specify standard or extended tone mapping when presenting HDR content. Chromium has shipped the feature enabled by default, bridging a long-standing gap for float16 and wide-gamut 2D surfaces by aligning them with WebGPU's tone-mapping architecture. Broader cross-engine consensus is strong through joint W3C Color on the Web Community Group efforts, though multi-engine shipping is still unfolding.

### Recommendations
- Actionable Advice: Teams building HDR image viewers, creative tools, or float16 rendering pipelines should adopt the API using progressive enhancement, checking context support via getContextAttributes() and providing SDR-clamped fallbacks for browsers still implementing the standard.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [HDR interactions with 2D canvas, WebGL and WebGPU](https://github.com/mozilla/standards-positions/issues/1359) [open]

## Web-features Group

*group-level data: web-features [`canvas-2d-color-management`](https://webstatus.dev/features/canvas-2d-color-management), shared with 4 other ChromeStatus features*

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 58.6% · Edge 69% · Firefox 13.8% · Safari 79.3%; experimental: Chrome 62.1% · Edge 75.9% · Firefox 13.8% · Safari 93.1%

## 📰 Ecosystem Blogs & Articles

- [Chrome Platform Status](https://cr-status.appspot.com/feature/5077164932333568?gate=5962964008042496) *(cr-status.appspot.com)*
  > Chrome Platform Status
- [meziantou.net](https://framework.meziantou.net/webplatform/rendering/canvas.html) *(framework.meziantou.net)*
  > \`"extended"\`: Opts the canvas output into using the extended dynamic range of HDR displays, allowing pixel values greater than \`1.0\` to render with true HDR highlight headroom The group addressed edge cases such as how drawing operations, CSS filters...
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Highlight:\*\* Chrome’s release documentation highlights that unifying tone mapping behavior across Canvas2D and WebGPU provides developers with a single, predictable HDR rendering pipeline
- [github.io](https://gpuweb.github.io/gpuweb) *(gpuweb.github.io)*
  > \*\*Unification Across APIs:\*\* Graphics engineers have welcomed the consistency: whether using \`GPUCanvasConfiguration.toneMapping\` in WebGPU or \`CanvasRenderingContext2DSettings.toneMapping\` in Canvas2D, the configuration options and expected composit...
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments/?compose=Popover+API) *(chrome-platform-showcase.com)*
  > v160/&lt;strong&gt;canvas2d-tone-mapping&lt;/strong&gt;/dynamic-range-limit-interplay · Result: In Chrome 153 headless with --enable-experimental-web-platform-features and --enable-unsafe-webgpu, WebGPU reports MATCH…
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > …allowing a 2D canvas context to specify &#x27;standard&#x27; or &#x27;extended&#x27; tone mapping behavior when displaying HDR content, &lt;strong&gt;unifying the tone mapping API across 2D canvas and WebGPU&lt;/strong&gt;. #
- [HTML Standard — canvas 要素（日本語訳）](https://triple-underscore.github.io/HTML-canvas-ja.html) *(triple-underscore.github.io · 2026-06-03T00:00:00)*
  > &lt;strong&gt;CanvasToneMappingMode$I 列挙は、［ 当の文脈の出力~bitmap$2Dを出力~機器へ描画するときに遂行する色調~対応付け ］を指定するために利用される&lt;/strong&gt; — それを成す値は： ◎…
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > &quot;&lt;strong&gt;standard&lt;/strong&gt;&quot;, to limit the content to the Standard Dynamic Range (SDR). This is the default value.
- [HTML Standard, Edition for Web Developers日本語訳](https://momdo.github.io/html/dev/canvas.html) *(momdo.github.io · 2026-04-19T00:00:00)*
  > context = canvas.&lt;strong&gt;getContext&lt;/strong&gt;(&#x27;&lt;strong&gt;2d&lt;/strong&gt;&#x27; \[, { \[ alpha: true \] \[, desynchronized: false \] \[, colorSpace: &#x27;srgb&#x27;\] \[, toneMapping: { mode: &#x27;standard&#x27; }\] \[, willReadFrequently: false \]}…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Specification change for CanvasToneMapping ready for review from Christopher Cameron on 2026-09-02 (public-colorweb@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-colorweb/2026Sep/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11734`)*
  > This allows extended-range 2D canvas, like present in WebGPU (a similar API will be added to WebGL). The patch is ready for review here: &lt;strong&gt;https://github.com/whatwg/html/pull/11734&lt;/strong&gt;

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/w3c-cg/ColorWeb-CG/blob/main/canvas-tone-map.md) *(github.com)*
- [github.com](https://github.com/w3c-cg/ColorWeb-CG/issues/129) *(github.com)*
- [Specification change for CanvasToneMapping ready for review from Christopher Cameron on 2026-09-02 (public-colorweb@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-colorweb/2026Sep/0000.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/canvas.html) *(html.spec.whatwg.org)*
- [Add CanvasToneMapping to CanvasRenderingContext2DSettings by squelart · Pull Request #80270 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/80270) *(github.com)*
- [ColorWeb-CG/hdr-big-picture.md at main · w3c-cg/ColorWeb-CG · GitHub](https://github.com/w3c-cg/ColorWeb-CG/blob/main/hdr-big-picture.md) *(github.com)*
- [Fix accidental settings differences between CanvasRenderingContext2D and OffscreenCanvasRenderingContext2D by ccameron-chromium · Pull Request #10904 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/10904) *(github.com)*
- [\[hdr\] Migrate to common canvas tone mapping types. by ccameron-chromium · Pull Request #11105 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/11105) *(github.com)*
- [fix(html): a 2d context is made with its settings, and alpha false is an opaque bitmap by sidorares · Pull Request #2142 · sidorares/react-x11-components · GitHub](https://github.com/sidorares/react-x11-components/pull/2142) *(github.com)*
- [Add tone mapping parameters to CanvasRenderingContext2DSettings · Issue #11424 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11424) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 12 planned queries — **14 verified relevant**
  - `"chromestatus.com/feature/5077164932333568" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/canvas-tone-map.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/w3c/ColorWeb-CG/blob/main/hdr-big-picture.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (0 returned)
  - `"github.com/whatwg/html/pull/11734" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"Canvas2D tone mapping" API` — *Core feature API query* (6 returned)
  - `"Canvas2D tone mapping" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"Canvas2D tone mapping" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Canvas2D tone mapping" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"CanvasRenderingContext2D" "toneMapping" HDR (tutorial OR guide OR example)` — *Find practical guides and tutorials explaining how to use toneMapping in 2D canvas contexts for HDR display.* (8 returned)
  - `"getContext('2d'" "toneMapping" ("standard" OR "extended")` — *Search for code snippets demonstrating the CanvasRenderingContext2DSettings toneMapping dictionary usage with standard or extended modes.* (8 returned)
  - `"Canvas2D tone mapping" OR "CanvasToneMapping" (site:chromestatus.com OR "Intent to Ship" OR "Release Notes")` — *Track browser implementation status, release notes, and official intents to ship Canvas2D tone mapping.* (8 returned)
  - `("CanvasRenderingContext2DSettings" OR "canvas-tone-map") "toneMapping" (site:github.com OR site:w3.org) (issue OR discussion OR feedback)` — *Discover technical discussions, standards feedback, and issue tracking related to unifying canvas tone mapping across WHATWG and W3C.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 15 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **1 verified relevant**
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
