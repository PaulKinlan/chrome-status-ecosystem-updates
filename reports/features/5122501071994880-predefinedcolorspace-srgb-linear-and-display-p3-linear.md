# PredefinedColorSpace srgb-linear and display-p3-linear

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

Add srgb-linear and display-p3-linear color spaces (as defined by CSS) to PredefinedColorSpace for use with canvases.

### Motivation

Linear color spaces (where pixel values correspond linearly to luminance) are extremely commonly used in applications with connections to physical light rendering (e.g, games) or spatial processing (e.g, decimation, anti-aliasing, and interpolation).

## Ecosystem Status

- **Momentum:** Quiet (-50 points since 2026-10-19; footprint 185 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** Adding \`srgb-linear\` and \`display-p3-linear\` to \`PredefinedColorSpace\` allows 2D canvas, WebGL, and WebGPU contexts to operate natively in linear-light pixel buffers without gamma encoding. Enabled by default in Chrome 155, the feature addresses long-standing requirements for physically accurate light rendering, blending, and spatial processing. Cross-engine consensus is strong, originating from WebKit proposals and official standardization in the WHATWG HTML specification.

### Recommendations
- Actionable Advice: Web teams building 3D, canvas, or WebGPU applications should adopt \`srgb-linear\` and \`display-p3-linear\` using feature detection on context creation or color unpacking. Maintain fallback logic to standard \`srgb\` or \`display-p3\` with shader-level gamma conversion for browsers still finalizing support.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X" (0 points, 0 comments).

## Standards Positions

- **Mozilla:** [srgb-linear and display-p3-linear PredefinedColorSpace](https://github.com/mozilla/standards-positions/issues/1453) [open]

## Web-features Group

*group-level data: web-features [`canvas-2d-color-management`](https://webstatus.dev/features/canvas-2d-color-management), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `canvas-2d-color-management` on [wpt.fyi](https://wpt.fyi/results?q=feature:canvas-2d-color-management) (via webstatus.dev) — stable: Chrome 57.1% · Edge 71.4% · Firefox 14.3% · Safari 82.1%; experimental: Chrome 60.7% · Edge 75% · Firefox 14.3% · Safari 82.1%

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X](https://x.com/ChromiumDev/status/2105325011116646507) — *by @ChromiumDev, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/MoKhf3DLhQM/m/41Asvc44CQAJ?e=48417069&hl=id) *(groups.google.com)*
  > The \*\*\`srgb-linear\`\*\* and \*\*\`display-p3-linear\`\*\* additions to \*\*\`PredefinedColorSpace\`\*\* extend the Web Platform’s canvas color management capabilities In contrast, \*\*linear color spaces\*\* represent pixel values directly proportional to light intens...
- [Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17494.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear ccameron chromium Fri, 18 Sep 2026 06:...
- [Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17384.html) *(mail-archive.com)*
  > &gt; \*Contact emails\* &gt; \[email protected\] &gt; &gt; \*Specification\* &gt; &gt; https://html.spec.whatwg.org/multipage/canvas.html#colour-spaces-and-colour-correction &gt; &gt; \*Summary\* &gt; Add srgb-linear and display-p3-linear color spaces (as de...
- [Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17396.html) *(mail-archive.com)*
  > &gt; LGTM2 &gt; &gt; On Mon, Sep 7, 2026 ...l#colour-spaces-and-colour-correction &gt;&gt;&gt; &gt;&gt;&gt; \*Summary\* &gt;&gt;&gt; &lt;strong&gt;Add srgb-linear and display-p3-linear color spaces (as defined by CSS) &gt;&gt;&gt; to PredefinedColorSpace for...
- [Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17391.html) *(mail-archive.com)*
  > &gt; LGTM1 &gt; &gt; On Fri, Sep 4, 2026 ...html#colour-spaces-and-colour-correction &gt;&gt; &gt;&gt; \*Summary\* &gt;&gt; &lt;strong&gt;Add srgb-linear and display-p3-linear color spaces (as defined by CSS) to &gt;&gt; PredefinedColorSpace for use with can...
- [\[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17379.html) *(mail-archive.com)*
  > Specification https://html.spec.whatwg.org/multipage/canvas.html#colour-spaces-and-colour-correction Summary &lt;strong&gt;Add srgb-linear and display-p3-linear color spaces (as defined by CSS) to PredefinedColorSpace for use with canvases&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17407.html) *(mail-archive.com)*
  > On Tue, Sep 8, 2026 at 10:49 PM ...age/canvas.html#colour-spaces-and-colour-correction \*Summary\* &lt;strong&gt;Add srgb-linear and display-p3-linear color spaces (as defined by CSS) to PredefinedColorSpace for use with canvases&lt;/strong&gt;....
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > &lt;strong&gt;Add srgb-linear and display-p3-linear color spaces (as defined by CSS) to PredefinedColorSpace for use with canvases&lt;/strong&gt;.
- [What's New in WebGPU (Chrome 155-156)  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-webgpu-155-156) *(developer.chrome.com · 2026-10-15T00:00:00)*
  > With the addition of the &quot;srgb-linear&quot; and &quot;display-p3-linear&quot; predefined color spaces, &lt;strong&gt;the WebGPU canvas context can now render directly into extended-range linear color spaces to support wide-gamut displays&lt;/strong&gt;.
- [Search Conversations](https://groups.google.com/a/chromium.org/g/blink-dev/search?q=Intent+to+Ship) *(groups.google.com)*
  > Chromestatus, … ccameron chromium6 · Sep 18 · Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear ·
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > &lt;strong&gt;Add srgb-linear and display-p3-linear color spaces (as defined by CSS) to PredefinedColorSpace for use with canvases&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear](http://www.mail-archive.com/blink-dev@chromium.org/msg17494.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5122501071994880`)*
  > Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: PredefinedColorSpace srgb-linear and display-p3-linear ccameron chromium Fri, 18 Se...

## 📚 Platform Documentation & Specifications

- [srgb-linear and display-p3-linear PredefinedColorSpace · Issue #1453 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1453) *(github.com)*
- [github.com](https://github.com/mdn/content/issues/42050) *(github.com)*
- [Add srgb-linear, display-p3-linear, and rec2020-linear color spaces by ccameron-chromium · Pull Request #42 · WICG/canvas-color-space · GitHub](https://github.com/WICG/canvas-color-space/pull/42) *(github.com)*
- [Is a canvas swap chain in sRGB or linear space? · gpuweb/gpuweb · Discussion #2537 · GitHub](https://github.com/gpuweb/gpuweb/discussions/2537) *(github.com)*
- [from\_css refuses color() in display-p3-linear, a CSS Color 4 space Chrome paints · Issue #687 · l7aromeo/meo-skia-canvas · GitHub](https://github.com/l7aromeo/meo-skia-canvas/issues/687) *(github.com)*
- [ColorManagement: Remove ExtendedSRGBColorSpace by donmccurdy · Pull Request #34914 · mrdoob/three.js · GitHub](https://github.com/mrdoob/three.js/pull/34914) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 59 result(s) found across 11 planned queries — **15 verified relevant**
  - `"chromestatus.com/feature/5122501071994880" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"html.spec.whatwg.org/multipage/canvas.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"PredefinedColorSpace srgb-linear and display-p3-linear" API` — *Core feature API query* (8 returned)
  - `"PredefinedColorSpace srgb-linear and display-p3-linear" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"srgb-linear" OR "display-p" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"PredefinedColorSpace srgb-linear and display-p3-linear" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"PredefinedColorSpace srgb-linear and display-p3-linear" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"colorSpace" ("srgb-linear" OR "display-p3-linear") canvas tutorial OR guide` — *Discover blog posts and practical guides explaining how to use linear color spaces for canvas rendering.* (2 returned)
  - `"PredefinedColorSpace" "srgb-linear" OR "display-p3-linear" "getContext"` — *Find exact WebIDL definitions and JavaScript canvas context initialization code examples.* (8 returned)
  - `"srgb-linear" "PredefinedColorSpace" ("Intent to Ship" OR "chromestatus" OR "webkit")` — *Track browser vendor implementation status, Intent to Ship announcements, and platform adoption.* (8 returned)
  - `("srgb-linear" OR "display-p3-linear") "canvas" (site:github.com OR site:w3.org OR site:stackoverflow.com)` — *Locate developer discussions, spec issues, and Q&As regarding linear color space rendering in HTML canvas.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **3 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "canvas-2d-color-management", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "canvas-2d-color-management": Chrome 57.1% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5122501071994880)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5122501071994880)
- [Specification](https://html.spec.whatwg.org/multipage/canvas.html#colour-spaces-and-colour-correction)
- [Chromium Tracking Bug](https://issuetracker.google.com/issues/454152417)
