# WebGPU: atomic-vec2u-min-max

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Allows the use of 64-bit atomic minimum and maximum operations on \`atomic&lt;vec2u&gt;\` in WGSL.  This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers.

### Motivation

This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for 64-bit integers. Not every device that supports 64-bit atomics can support every atomic operation on these types, so this feature is scoped to the min and max operations to deliver broadest reach.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-02; footprint 240 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The atomic-vec2u-min-max feature enables 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; vectors in WGSL, giving WebGPU developers a pragmatic solution for 64-bit key-value atomic updates without requiring full scalar 64-bit integer support. Standardized by the W3C GPUWeb Working Group and enabled by default in Chromium 157, it bridges driver and hardware constraints across desktop and mobile platforms. Engine consensus within the working group is solid, though availability remains limited to Chromium while Firefox and WebKit expand overall WebGPU coverage.

### Recommendations
- Actionable Advice: Treat atomic-vec2u-min-max as an optional adapter capability by inspecting navigator.gpu.requestAdapter().features for 'atomic-vec2u-min-max' before requesting it on the GPUDevice. Maintain fallback multi-pass compute shaders or 32-bit packing strategies for hardware and browser engines where the extension is unsupported.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`webgpu`](https://webstatus.dev/features/webgpu), shared with 44 other ChromeStatus features*

- Results of the web-features group `webgpu` on [wpt.fyi](https://wpt.fyi/results?q=feature:webgpu) (webstatus.dev has no pass rates for it)
- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/290))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/239))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v156/webgpu-atomic-vec2u-min-max) *(chrome-platform-showcase.com)*
  > The \*\*\`atomic-vec2u-min-max\`\*\* WebGPU feature (and corresponding WGSL extension \`enable atomic\_vec2u\_min\_max;\`) adds 64-bit atomic minimum and maximum operations to WGSL using \`atomic&lt;vec2u&gt;\` (a 2-component 32-bit unsigned integer vector) as a compos...
- [gendn.dev](http://gendn.dev/v157/webgpu-atomic-vec2u-min-max) *(gendn.dev)*
  > Details the required WGSL syntax: adding \`enable atomic\_vec2u\_min\_max;\` and utilizing built-in functions like \`atomicStoreMin()\` and \`atomicStoreMax()\`
- [khronos.org](https://www.khronos.org/developers/linkto/wgsl) *(khronos.org)*
  > \*\*Overview:\*\* Presented at industry graphics forums, this roadmap review positions \`atomic-vec2u-min-max\` alongside other advanced WGSL features like subgroup matrices and buffer views Categorizes the feature as a high-impact, pragmatic compromise: i...
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17533.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Vladimir Levin Wed, 23 Sep 2026 08:21:02 -0700 LGTM1 On Monday, September 21, 2026 at 5:43...
- [Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17537.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max Daniel Bratell Wed, 23 Sep 2026 08:35:46 -0700 LGTM3 Do note that there are some o...
- [\[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: WebGPU: atomic-vec2u-min-max Chromestatus Mon, 21 Sep 2026 14:43:50 -0700 Contact emails \[email&#160;protected\] , \[email&#160;p...
- [WGSL: Add atomic min max for u64, to support Nanite \[453689550\] - Chromium](https://issues.chromium.org/issues/453689550) *(issues.chromium.org)*
  > Chromium Sign in
- [WGSL: Past, Present and Future](https://www.khronos.org/assets/uploads/developers/presentations/Dan-Sinclair-Google.pdf) *(khronos.org)*
  > https://&lt;strong&gt;github.com/gpuweb/gpuweb/issues/5071&lt;/strong&gt; · Proprietary + Confidential · Q&amp;A · Proprietary + Confidential ·
- [\[blink-dev\] Re: Intent to Ship: WebGPU: atomic-vec2u-min-max](http://www.mail-archive.com/blink-dev@chromium.org/msg17534.html) *(mail-archive.com)*
  > &gt; LGTM1 &gt; &gt; On Monday, September ...org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max &gt;&gt; &gt;&gt; \*Summary\* &gt;&gt; &lt;strong&gt;Allows the use of 64-bit atomic minimum and maximum operations on &gt;&gt; \`atomic&lt;vec2u&gt;\` in WGSL&lt;...
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-19T08:58:25)*
  > The atomic-vec2u-min-max WebGPU feature &lt;strong&gt;allows you to use 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; values, in WebGPU Shading Language (WGSL) shaders&lt;/strong&gt;.
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;Allows the use of 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; in WGSL&lt;/strong&gt;. This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for ...
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > &lt;strong&gt;Allows the use of 64-bit atomic minimum and maximum operations on atomic&lt;vec2u&gt; in WGSL&lt;/strong&gt;. This provides WebGPU shader authors with a way to implement certain algorithms that use 64-bit atomics without requiring full support for ...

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
  > https://&lt;strong&gt;github.com/gpuweb/gpuweb/issues/5071&lt;/strong&gt; · Proprietary + Confidential · Q&amp;A · Proprietary + Confidential ·

## 📚 Platform Documentation & Specifications

- [WebGPU Shading Language](https://www.w3.org/TR/WGSL) *(w3.org)*
- [gpuweb/proposals/atomic-64-min-max.md at main · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/blob/main/proposals/atomic-64-min-max.md) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [2074500 - (webgpu-atomic-vec2u-min-max) WebGPU: support \`atomic-vec2u-min-max\` feature](https://bugzilla.mozilla.org/show_bug.cgi?id=2074500) *(bugzilla.mozilla.org)*
- [Implement \`atomic-vec2u-min-max\` feature · Issue #10435 · gfx-rs/wgpu · GitHub](https://github.com/gfx-rs/wgpu/issues/10435) *(github.com)*
- [Add atomic\_vec2u\_min\_max by MendyBerger · Pull Request #604 · webgpu-native/webgpu-headers · GitHub](https://github.com/webgpu-native/webgpu-headers/pull/604) *(github.com)*
- [Landscape watch 2026-11-16 · Issue #22 · davtamay/Godot\_WebGPU · GitHub](https://github.com/davtamay/Godot_WebGPU/issues/22) *(github.com)*
- [WGSL: expose 64-bit atomic min/max through atomic\_vec2u\_min\_max (atomicStoreMin/atomicStoreMax on atomic&lt;vec2&lt;u32&gt;&gt;) · Issue #13916 · shader-slang/slang · GitHub](https://github.com/shader-slang/slang/issues/13916) *(github.com)*
- [WebGPU](https://www.w3.org/TR/2026/CRD-webgpu-20260915) *(w3.org)*
- [Spec changes for atomic vec2u by petermcneeleychromium · Pull Request #5610 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/5610) *(github.com)*
- [Update gpuweb by Kangz · Pull Request #206 · gpuweb/types · GitHub](https://github.com/gpuweb/types/pull/206) *(github.com)*
- [\[editorial\] Move atomic-vec2u-min-max to chronological position by kainino0x · Pull Request #10497 · gpuweb/gpuweb · GitHub](https://github.com/gpuweb/gpuweb/pull/10497) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 61 result(s) found across 13 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/4882016087703552" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"github.com/gpuweb/gpuweb/issues/5071" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"www.w3.org/TR/webgpu" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" API` — *Core feature API query* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"atomic-vec" OR "u-min-max" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebGPU: atomic-vec2u-min-max" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"atomic-vec2u-min-max" OR "atomic<vec2u>" WGSL tutorial guide` — *Finds developer tutorials and blog posts explaining atomic-vec2u-min-max and WGSL atomic operations on vec2u.* (8 returned)
  - `WGSL "atomicMin" OR "atomicMax" "atomic<vec2u>" example` — *Searches for WGSL code snippets using 64-bit atomic min and max on vec2u.* (8 returned)
  - `"atomic-vec2u-min-max" WebGPU "hasFeature" OR "GPUFeatureName"` — *Looks for JavaScript WebGPU API code examples checking feature support for atomic-vec2u-min-max.* (8 returned)
  - `"atomic-vec2u-min-max" webgpu support OR impl OR status` — *Tracks browser engine support and feature implementation status across Chromium, Firefox, and WebKit.* (8 returned)
  - `site:github.com/gpuweb "atomic-vec2u-min-max" OR "5071"` — *Retrieves W3C GPUWeb working group discussions and issues regarding the atomic-vec2u-min-max feature proposal.* (7 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "webgpu", shared with 44 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "webgpu": no stable pass rate for Chrome yet*
- **Sources cited by the AI synthesis:** 6 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4882016087703552)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4882016087703552)
- [Specification](https://www.w3.org/TR/webgpu/#dom-gpufeaturename-atomic-vec2u-min-max)
- [Chromium Tracking Bug](https://crbug.com/453689550)
