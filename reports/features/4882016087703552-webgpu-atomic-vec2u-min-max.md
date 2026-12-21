# WebGPU: atomic-vec2u-min-max

> **Report Week:** 2026-W52 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Allows the use of 64-bit atomic minimum and maximum operations on \`atomic&lt;vec2u&gt;\` in WGSL.  This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers.

### Motivation

This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers. Not every device that supports 64-bit atomics can support every atomic operation on these types, so this feature is scoped to the min and max operations to deliver broadest reach.

## Ecosystem Status

- **Momentum:** High (+90 points since 2026-11-16; footprint 270 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`WebGPU: atomic-vec2u-min-max\` feature has shipped enabled by default in Chromium (Chrome 157) and is standardized within the W3C WebGPU Shading Language (WGSL) specification. By enabling 64-bit atomic minimum and maximum operations on composite \`atomic&lt;vec2u&gt;\` types, it unlocks modern GPU-driven rendering algorithms—such as visibility buffers and software rasterization—without waiting for full hardware 64-bit integer atomics. Browser consensus is strong across working group members, though ecosystem availability remains tied to underlying GPU hardware support.

### Recommendations
- Actionable Advice: Web development teams building advanced WebGPU compute shaders should treat this as an optional extension, using feature detection via \`adapter.features.has('atomic-vec2u-min-max')\` before requesting it. Renderers should maintain 32-bit fallback pipelines or multi-pass alternatives for devices and browser engines that lack hardware support.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.094% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

## 📰 Ecosystem Blogs & Articles

- [What's new in WebGPU (Chrome 157-160)  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-webgpu-157-160) *(developer.chrome.com)*
  > The \*\*\`WebGPU: atomic-vec2u-min-max\`\*\* feature introduces 64-bit unsigned integer atomic minimum (\`atomicStoreMin\`) and maximum (\`atomicStoreMax\`) operations in the WebGPU Shading Language (WGSL) \*\*Component 0 (\`.x\`)\*\*: Holds the least significant 32...
- [imasters.com](https://imasters.com/front-end/webgpu-gains-64-bit-atomics-for-more-complex-shaders-in-chrome-157-160) *(imasters.com)*
  > Because WGSL does not natively support 64-bit integer types (such as \`u64\`), shader authors previously had no direct way to execute 64-bit atomic operations Used in modern GPU-driven geometry pipelines (similar to Unreal Engine's \*Nanite\*) running cu...
- [webgpu.report](https://webgpu.report/features/atomic-vec2u-min-max) *(webgpu.report)*
  > This feature uses a two-component 32-bit unsigned vector (\`atomic&lt;vec2u&gt;\` / \`atomic&lt;vec2&lt;u32&gt;&gt;\`) as an 8-byte composite surrogate type \*\*Component 0 (\`.x\`)\*\*: Holds the least significant 32 bits
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/r9D1Z_ZfkLE/m/rVvsln1LCgAJ) *(groups.google.com)*
  > Scoping the WebGPU feature specifically to \*\*min and max\*\* allows WebGPU to deliver broad cross-platform coverage without waiting for universal 64-bit hardware integer support \*\*Summary\*\*: Confirms standardization consensus across major browser vendo...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#160;protected\] , \[email&#160;p...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Monday, September 21, 2026 at 5:43...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3 Do note that there are some o...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17534.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Alex Russell Wed, 23 Sep 2026 08:27:12 -0700 LGTM2 On Wednesday, September 23, 2026 at 8:2...
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > The &lt;strong&gt;atomic-vec2u-min-max WebGPU&lt;/strong&gt; feature allows you to use 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; values, in WebGPU…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > Allows the use of 64-bit &lt;strong&gt;atomic&lt;/strong&gt; minimum and maximum operations on atomic&lt;&lt;strong&gt;vec2u&lt;/strong&gt;&gt; in WGSL.
- [Visibility Buffer - GPU Études](https://gpu.krupitskas.com/visibility-buffer) *(gpu.krupitskas.com)*
  > That needs a 64-bit atomic, which &lt;strong&gt;WebGPU gained in Chrome 157 to 160 as atomic-vec2u-min-max&lt;/strong&gt;.
- [Chrome WebGPU ships 64-bit atomic min/max… · AGI Hunt](https://agihunt.info/en/p/1a27f513e6422999e924b06b372) *(agihunt.info · 2026-12-16T14:40:11)*
  > …(Chrome 157-160), &lt;strong&gt;enabling 64-bit unsigned atomic min/max operations on atomic&lt;vec2u&gt; values&lt;/strong&gt; in WGSL — a workaround for…
- [Google Release Notes - December 2026 Latest Updates - Releasebot](https://releasebot.io/updates/google) *(releasebot.io · 2026-12-15T00:00:00)*
  > An &lt;strong&gt;atomic&lt;/strong&gt;&lt;&lt;strong&gt;vec2u&lt;/strong&gt;&gt; value holds a 64-bit unsigned integer: component 0 holds the least significant 32 bits, and component 1 holds the most significant 32 bits.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#160;protected\] , \[em...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Monday, September 21, 20...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3 Do note that there ...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17534.html) *(mail-archive.com)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Alex Russell Wed, 23 Sep 2026 08:27:12 -0700 LGTM2 On Wednesday, September 23, 2...

## 📚 Platform Documentation & Specifications

- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [gpuweb/proposals/atomic-64-min-max.md at main · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/blob/main/proposals/atomic-64-min-max.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [2074500 - (webgpu-atomic-vec2u-min-max) WebGPU: support \`atomic-vec2u-min-max\` feature](https://bugzilla.mozilla.org/show_bug.cgi?id=2074500) *(bugzilla.mozilla.org)*
- [No spelling for 64-bit atomic min and max: the WGSL extension \`atomic\_vec2u\_min\_max\` (\`atomic&lt;vec2u&gt;\`, \`atomicStoreMin\`, \`atomicStoreMax\`) and the device feature \`atomic-vec2u-min-max\`, which a compute rasterizer's visibility buffer needs · Issue #2329 · typeshade/typeshade · GitHub](https://github.com/typeshade/typeshade/issues/2329) *(github.com)*
- [Add atomic\_vec2u\_min\_max by MendyBerger · Pull Request #604 · webgpu-native/webgpu-headers · GitHub](https://github.com/webgpu-native/webgpu-headers/pull/604) *(github.com)*
- [Landscape watch 2026-12-07 · Issue #31 · davtamay/Godot\_WebGPU · GitHub](https://github.com/davtamay/Godot_WebGPU/issues/31) *(github.com)*
- [WebGPU Shading Language](https://www.w3.org/TR/2026/CRD-WGSL-20260921) *(w3.org)*
- [WGSL: expose 64-bit atomic min/max through atomic\_vec2u\_min\_max (atomicStoreMin/atomicStoreMax on atomic&lt;vec2&lt;u32&gt;&gt;) · Issue #13916 · shader-slang/slang · GitHub](https://github.com/shader-slang/slang/issues/13916) *(github.com)*
- [WebGPU](https://www.w3.org/TR/2026/CRD-webgpu-20260915) *(w3.org)*
- [Update gpuweb by Kangz · Pull Request #206 · gpuweb/types · GitHub](https://github.com/gpuweb/types/pull/206) *(github.com)*
- [Spec changes for atomic vec2u by petermcneeleychromium · Pull Request #5610 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/5610) *(github.com)*
- [\[editorial\] Move atomic-vec2u-min-max to chronological position by kainino0x · Pull Request #10497 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/10497) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 13 planned queries — **24 verified relevant**
  - `"chromestatus.com/feature/4882016087703552" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/gpuweb/gpuweb/issues/5071" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"www.w3.org/TR/webgpu" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" API` — *Core feature API query* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"atomic-vec" OR "u-min-max" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"atomic-vec2u-min-max" OR "atomic<vec2u>" WGSL tutorial guide` — *Find blog posts, tutorials, and guides explaining how to use 64-bit atomic min and max in WGSL.* (8 returned)
  - `"atomic-vec2u-min-max" "atomicMin" OR "atomicMax" WGSL` — *Search for WGSL shader code examples demonstrating atomicMin and atomicMax operations on atomic vec2u types.* (8 returned)
  - `requiredFeatures "atomic-vec2u-min-max" WebGPU` — *Discover WebGPU JavaScript initialization code requesting the atomic-vec2u-min-max feature in requestDevice.* (8 returned)
  - `"atomic-vec2u-min-max" (site:github.com/gpuweb OR site:chromestatus.com)` — *Track standard specification progress, browser implementation status, and feature announcements for atomic-vec2u-min-max.* (7 returned)
  - `"atomic-vec2u-min-max" OR "5071" WebGPU 64-bit atomic` — *Explore community feedback, GitHub issue discussions, and design trade-offs regarding atomic vec2u min/max support in WebGPU.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webgpu", shared with 44 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webgpu": no stable pass rate for Chrome yet*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4882016087703552)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4882016087703552)
- [Specification](https://www.w3.org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max)
- [Chromium Tracking Bug](https://crbug.com/453689550)
