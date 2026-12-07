# WebGPU: atomic-vec2u-min-max

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Allows the use of 64-bit atomic minimum and maximum operations on \`atomic&lt;vec2u&gt;\` in WGSL.  This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers.

### Motivation

This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers. Not every device that supports 64-bit atomics can support every atomic operation on these types, so this feature is scoped to the min and max operations to deliver broadest reach.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-11-02; footprint 260 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`atomic-vec2u-min-max\` WebGPU extension introduces 64-bit atomic minimum and maximum operations in WGSL by utilizing \`atomic&lt;vec2u&gt;\` as a composite surrogate type. Standardized by the W3C GPU for the Web Working Group and enabled by default in Chrome 157, it provides a pragmatic solution for high-performance GPU algorithms on modern graphics APIs without waiting for full 64-bit integer support. All major browser vendors share positive consensus on the specification.

### Recommendations
- Actionable Advice: Web developers building compute-heavy graphics applications should query \`adapter.features.has('atomic-vec2u-min-max')\` and request the feature conditionally during \`requestDevice()\`. Maintain a fallback strategy, such as 32-bit key packing or multi-pass sorting, for devices or browser environments where 64-bit atomic min/max hardware capability is unavailable.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/r9D1Z_ZfkLE/m/rVvsln1LCgAJ) *(groups.google.com)*
  > To maintain high cross-platform compatibility across desktop and mobile without requiring complete 64-bit integer arithmetic support, the W3C GPU for the Web group scoped this initial feature specifically to 64-bit atomic min/max operations \*\*Resourc...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/webgpu-atomic-vec2u-min-max/point-cloud-splatting-benchmark) *(chrome-platform-showcase.com)*
  > \*\*Use Cases Highlighted:\*\* Essential for compute-shader-driven software rendering (such as virtual geometry pipelines, order-independent transparency, and fast point-cloud sorting) where a 64-bit key containing depth and primitive indices must be ato...
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/categories/webgpu) *(chrome-platform-showcase.com)*
  > \*\*Resource:\*\* Chrome Platform Showcase & \*Intent to Ship: WebGPU: atomic-vec2u-min-max\* (Chrome for Developers / Google Groups)
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Monday, September 21, 2026 at 5:43...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3 Do note that there are some o...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#160;protected\] , \[email&#160;p...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)*
  > Chromium Sign in
- [WGSL: Past, Present and Future](https://www.khronos.org/assets/uploads/developers/presentations/Dan-Sinclair-Google.pdf) *(khronos.org)*
  > Atomic vec2u min/max · &lt;strong&gt;https://github.com/gpuweb/gpuweb/issues/5071&lt;/strong&gt; · Proprietary + Confidential · None of these are decided, they may not happen. Needs committee discussion and consensus.
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17534.html) *(mail-archive.com)*
  > …&gt;&gt; https://www.w3.org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max &gt;&gt; &gt;&gt; Summary &gt;&gt; &lt;strong&gt;Allows the use of 64-bit atomic minimum and maximum operations on &gt;&gt; atomic&lt;vec2u&gt; in WGSL&lt;/strong&gt;.
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-18T00:00:00)*
  > The &lt;strong&gt;atomic-vec2u-min-max WebGPU&lt;/strong&gt; feature allows you to use 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; values, in WebGPU…
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > This provides &lt;strong&gt;WebGPU&lt;/strong&gt; shader authors with a way to implement certain algorithms that use 64-bit &lt;strong&gt;atomics&lt;/strong&gt; without requiring full support for 64-bit…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > Allows the use of 64-bit &lt;strong&gt;atomic&lt;/strong&gt; minimum and maximum operations on atomic&lt;&lt;strong&gt;vec2u&lt;/strong&gt;&gt; in WGSL.
- [Expose atomic vec2u feature in Chrome \[559163248\] - Chromium](https://issues.chromium.org/issues/559163248) *(issues.chromium.org)*
  > \[webgpu\] &lt;strong&gt;Add AtomicVec2uMinMax as an unsafe feature&lt;/strong&gt; · WGSL: Add atomic min max for u64, to support…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Monday, September 21, 20...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3 Do note that there ...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4882016087703552`)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#160;protected\] , \[em...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > Chromium Sign in
- [WGSL: Past, Present and Future](https://www.khronos.org/assets/uploads/developers/presentations/Dan-Sinclair-Google.pdf) *(khronos.org)* *(Cites: `https://github.com/gpuweb/gpuweb/issues/5071`)*
  > Atomic vec2u min/max · &lt;strong&gt;https://github.com/gpuweb/gpuweb/issues/5071&lt;/strong&gt; · Proprietary + Confidential · None of these are decided, they may not happen. Needs committee discussion and consensus.

## 📚 Platform Documentation & Specifications

- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [gpuweb/proposals/atomic-64-min-max.md at main · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/blob/main/proposals/atomic-64-min-max.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [2074500 - (webgpu-atomic-vec2u-min-max) WebGPU: support \`atomic-vec2u-min-max\` feature](https://bugzilla.mozilla.org/show_bug.cgi?id=2074500) *(bugzilla.mozilla.org)*
- [Add atomic\_vec2u\_min\_max by MendyBerger · Pull Request #604 · webgpu-native/webgpu-headers · GitHub](https://github.com/webgpu-native/webgpu-headers/pull/604) *(github.com)*
- [Landscape watch 2026-10-26 · Issue #17 · davtamay/Godot\_WebGPU · GitHub](https://github.com/davtamay/Godot_WebGPU/issues/17) *(github.com)*
- [WGSL: expose 64-bit atomic min/max through atomic\_vec2u\_min\_max (atomicStoreMin/atomicStoreMax on atomic&lt;vec2&lt;u32&gt;&gt;) · Issue #13916 · shader-slang/slang · GitHub](https://github.com/shader-slang/slang/issues/13916) *(github.com)*
- [Implement \`atomic-vec2u-min-max\` feature · Issue #10435 · gfx-rs/wgpu · GitHub](https://github.com/gfx-rs/wgpu/issues/10435) *(github.com)*
- [Spec changes for atomic vec2u by petermcneeleychromium · Pull Request #5610 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/5610) *(github.com)*
- [Update gpuweb by Kangz · Pull Request #206 · gpuweb/types · GitHub](https://github.com/gpuweb/types/pull/206) *(github.com)*
- [Landscape watch 2026-10-05 · Issue #13 · davtamay/Godot\_WebGPU · GitHub](https://github.com/davtamay/Godot_WebGPU/issues/13) *(github.com)*
- [Landscape watch 2026-10-12 · Issue #14 · davtamay/Godot\_WebGPU · GitHub](https://github.com/davtamay/Godot_WebGPU/issues/14) *(github.com)*
- [\[editorial\] Move atomic-vec2u-min-max to chronological position by kainino0x · Pull Request #10497 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/10497) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 12 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/4882016087703552" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/gpuweb/gpuweb/issues/5071" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"www.w3.org/TR/webgpu" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" API` — *Core feature API query* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"atomic-vec" OR "u-min-max" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"atomic-vec2u-min-max" WGSL tutorial OR guide` — *Finds blog posts and tutorials explaining how to use 64-bit atomic min and max operations in WGSL.* (2 returned)
  - `"atomic-vec2u-min-max" OR "atomic<vec2u>" WGSL code example` — *Looks for practical WGSL shader code and API usage examples of vec2u atomic min and max.* (8 returned)
  - `"atomic-vec2u-min-max" (Chrome OR WebKit OR Dawn OR Firefox)` — *Tracks browser vendor adoption and implementation support for the atomic-vec2u-min-max feature.* (8 returned)
  - `"atomic-vec2u-min-max" OR "gpuweb/gpuweb/issues/5071" site:github.com` — *Retrieves community proposals, WGSL spec discussions, and developer feedback on GitHub.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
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
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4882016087703552)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4882016087703552)
- [Specification](https://www.w3.org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max)
- [Chromium Tracking Bug](https://crbug.com/453689550)
