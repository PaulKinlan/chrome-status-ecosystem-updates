# Enhanced Canvas TextMetrics

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Expand the Canvas 2D text API to support text shaping inspection, selection rectangles, bounding box queries, and glyph run/cluster rendering.  This new functionality should enable complex text editing applications with accurate selection, caret positioning, and hit testing.  Additionally, cluster-based rendering facilitates sophisticated text effects such as independent character animations and styling.

### Motivation

The existing TextMetrics API provides measurements for atomic text, but offers no facilities to break down that information to a more granular level.  Sophisticated text applications (editors in particular) require such granular information in order to support accurate selection, caret positioning and hit testing at a cluster level. Currently they are resorting to various inaccurate approximations to work around API limitations.  Another complex use case involves rendering fragments of pre-shaped text with different attributes - e.g. different colors or different transforms. This is of particular interest to animation frameworks which allow characters to be animated independently. Such functionality is not directly supported in existing APIs, and implementers must again resort to approximate workarounds.  This proposal introduces Canvas 2D text shaping functionality to address these API shortcomings and offer first-class support for the above use cases.

## Ecosystem Status

- **Momentum:** Emerging (+40 points since 2026-11-09; footprint 320 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Enhanced Canvas TextMetrics expands Canvas 2D text APIs with granular text shaping inspection, selection bounding boxes, and glyph cluster operations, targeting shipping in Chrome 160 following extensive origin trials. Spearheaded by Google and Igalia, the proposal eliminates reliance on heavy WebAssembly text-shaping libraries and offscreen DOM measurement workarounds. Platform enthusiasm is strong, though complete cross-browser consensus across WebKit and Gecko remains in active discussion.

### Recommendations
- Actionable Advice: Web development teams building canvas editors or animated typography should begin prototyping with feature detection (such as checking for \`getSelectionRects\` on \`TextMetrics.prototype\`). Production systems should treat the API as a progressive enhancement, maintaining current DOM-measurement or WASM-shaping fallbacks until Safari and Firefox deliver native support.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @shallawa: "&gt; This API should only be used for use cases where HTML-in-Canvas would not be appropriate--and it would be good to clarify here what those use cases ..."
- Standards Activity (Mozilla): Latest discussion from @schenney-chromium: "Yes. The need for per-grapheme rendering control is still there, along with ways to facilitate editing. While HTML-in-Canvas covers the use cases for ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[HTML Canvas\] TextMetrics Additions for Editing and Graphic Design](https://github.com/WebKit/standards-positions/issues/436) [open]
- **Mozilla:** [\[HTML Canvas\] TextMetrics Additions](https://github.com/mozilla/standards-positions/issues/1144) [open]

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v141/enhanced-canvas-textmetrics) *(chrome-platform-showcase.com)*
  > Historically, the \`TextMetrics\` interface provided basic atomic measurements (such as advance width and font baselines), forcing canvas-based application developers to create complex workarounds, approximate character widths, or import heavy WebAssem...
- [Lesson 15 - Text rendering \| An infinite canvas tutorial](https://infinitecanvas.cc/guide/lesson-015) *(infinitecanvas.cc)*
  > Historically, the \`TextMetrics\` interface provided basic atomic measurements (such as advance width and font baselines), forcing canvas-based application developers to create complex workarounds, approximate character widths, or import heavy WebAssem...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v144/enhanced-canvas-textmetrics) *(chrome-platform-showcase.com)*
  > \`selectionRects(start, end)\` returns exact highlighted bounding boxes across wrapped lines, bi-directional (BiDi) runs, and complex scripts Methods like \`advanceToPosition()\` and \`positionToAdvance()\` map pixel clicks directly to UTF-16 code unit str...
- [chrome.com](https://developer.chrome.com/release-notes/144?hl=it) *(developer.chrome.com)*
  > \*\*Article/Source\*\*: \*Chrome Platform Status & Chrome 144 / Chrome Release Announcements\* \*\*Summary\*\*: Chrome officially announced the Origin Trial for "Enhanced Canvas TextMetrics" (starting in Chrome 144)
- [wpt.fyi](https://wpt.fyi/results/html/canvas/element/text/2d.text.shape.glyph-clusters-position.tentative.html) *(wpt.fyi)*
  > \*\*Article/Source\*\*: \*MDN Documentation Requests & WPT (Web Platform Tests)\* \*\*Summary\*\*: Test suites added to \`web-platform-tests\` (WPT) validate compliance for \`ShapedText::glyphClusters()\` and \`ShapedText::glyphRuns()\` positioning relative to ancho...
- [googleusercontent.com](https://doc-3io0-4ra0-issuetracker.googleusercontent.com/issues/559195585/resources) *(doc-3io0-4ra0-issuetracker.googleusercontent.com)*
  > \*\*Article/Source\*\*: \*MDN Documentation Requests & WPT (Web Platform Tests)\* Documentation tracking on MDN records the transition from basic \`TextMetrics\` (width/height bounds) to the new multi-run shaping primitives
- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact emails\* \[email&#160;protected\] , \[e...
- [\[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15075.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Tue, 04 Nov 2025 12:11:02 -0800 \*Contact emails\* \[email&#160;protected\] , ...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:29 -0700 On 5/18/26 4:11 p.m., ...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17454.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Alex Russell Mon, 14 Sep 2026 14:17:56 -0700 LGTM1. Let's make sure we get a Web Fea...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15087.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Chris Harrelson Wed, 05 Nov 2025 05:59:31 -0800 LGTM On Tue, Nov 4, 2025 at 3:10...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15090.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Wed, 05 Nov 2025 06:55:20 -0800 On Wed, Nov 5, 2025 at 9:08 AM Ash...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16563.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Florin Malita Tue, 19 May 2026 12:20:16 -0700 Thanks Vlad and Mike...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17424.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Florin Malita Wed, 09 Sep 2026 14:33:20 -0700 On Wed, Sep 9, 2026 at 6:49 AM Yoav We...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17401.html) *(mail-archive.com)*
  > Yoav Weiss (@Shopify) Wed, 09 Sep 2026 04:41:01 -0700 · On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt; Contact emails &gt; &gt; \[email protected\], \[email protected\]…
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17422.html) *(mail-archive.com)*
  > &lt;strong&gt;https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md&lt;/strong&gt; · Igalia and Google have been trying to solve real problems for web developers in this space for several years now.
- [\[blink-dev\] Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17383.html) *(mail-archive.com)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;fserb/canvas2D/blob/master/spec/enhanced-textmetrics&lt;/strong&gt;.md https://github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md…
- [\[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16550.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Extend Experiment: &lt;strong&gt;Enhanced&lt;/strong&gt; Canvas &lt;strong&gt;TextMetrics&lt;/strong&gt; · Florin Malita Mon, 18 May 2026 13:12:08 -0700 · \*Contact emails\* \[email…
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16571.html) *(mail-archive.com)*
  > On Mon, May 18, 2026 at 5:55 PM Mike Taylor &lt;\[email protected\]&gt; wrote: On 5/18/26 4:11 p.m., Florin Malita wrote: · Can you also comment on progress in the following areas?
- [\[blink-dev\] Ready for Developer Testing: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15048.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Ready for Developer Testing: &lt;strong&gt;Enhanced&lt;/strong&gt; Canvas &lt;strong&gt;TextMetrics&lt;/strong&gt; · Chromestatus Thu, 30 Oct 2025 13:33:06 -0700 · Contact emails \[email…
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17527.html) *(mail-archive.com)*
  > Update from API owners: If it doesn&#x27;t cause too much of a delay, we&#x27;d like to ship things alongside HTML-in-canvas (instead of ahead of it) in order to help mitigate the TAG concerns.
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17529.html) *(mail-archive.com)*
  > &lt;strong&gt;The primary interoperability risk is that other browser engines&lt;/strong&gt; (Gecko · Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics · Chris…
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17552.html) *(mail-archive.com)*
  > I updated the WHATWG Issue with my findings from comparing the WebKit and Blink proposals &lt;&lt;strong&gt;https://github.com/whatwg/html/issues/10677#issuecomment-5767686355&lt;/strong&gt;&gt;.
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16558.html) *(mail-archive.com)*
  > https://github.com/&lt;strong&gt;Igalia&lt;/strong&gt;/explainers/blob/main/canvas-formatted-text/text-metrics-&lt;strong&gt;additions&lt;/strong&gt;.md · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Extend Experiment…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact emails\* \[email&#160;prote...
- [\[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15075.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Tue, 04 Nov 2025 12:11:02 -0800 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:29 -0700 On 5/18/26 4...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17454.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Alex Russell Mon, 14 Sep 2026 14:17:56 -0700 LGTM1. Let's make sure we get...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15087.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Chris Harrelson Wed, 05 Nov 2025 05:59:31 -0800 LGTM On Tue, Nov 4, 20...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15090.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Wed, 05 Nov 2025 06:55:20 -0800 On Wed, Nov 5, 2025 at 9...
- [Canvas Text Metrics for Editing, Art and Design · Issue #1095 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1095) *(github.com · 2025-05-18T16:16:54)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Multi-stakeholder support³: Chromium comments: Positive, &lt;strong&gt;https://chromestatus.com/feature/5075532483657728&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16563.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Florin Malita Tue, 19 May 2026 12:20:16 -0700 Thanks Vla...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17424.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Florin Malita Wed, 09 Sep 2026 14:33:20 -0700 On Wed, Sep 9, 2026 at 6:49 ...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17401.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Yoav Weiss (@Shopify) Wed, 09 Sep 2026 04:41:01 -0700 · On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt; Contact emails &gt; &gt; \[email protected\], \[email protected\]…
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17422.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > &lt;strong&gt;https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md&lt;/strong&gt; · Igalia and Google have been trying to solve real problems for web developers in this space for several years now.
- [\[blink-dev\] Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17383.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;fserb/canvas2D/blob/master/spec/enhanced-textmetrics&lt;/strong&gt;.md https://github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md…
- [\[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16550.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Intent to Extend Experiment: &lt;strong&gt;Enhanced&lt;/strong&gt; Canvas &lt;strong&gt;TextMetrics&lt;/strong&gt; · Florin Malita Mon, 18 May 2026 13:12:08 -0700 · \*Contact emails\* \[email…
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16571.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > On Mon, May 18, 2026 at 5:55 PM Mike Taylor &lt;\[email protected\]&gt; wrote: On 5/18/26 4:11 p.m., Florin Malita wrote: · Can you also comment on progress in the following areas?
- [\[blink-dev\] Ready for Developer Testing: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15048.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Skip to site navigation (Press enter) · \[blink-dev\] Ready for Developer Testing: &lt;strong&gt;Enhanced&lt;/strong&gt; Canvas &lt;strong&gt;TextMetrics&lt;/strong&gt; · Chromestatus Thu, 30 Oct 2025 13:33:06 -0700 · Contact emails \[email…
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17527.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Update from API owners: If it doesn&#x27;t cause too much of a delay, we&#x27;d like to ship things alongside HTML-in-canvas (instead of ahead of it) in order to help mitigate the TAG concerns.
- [design-reviews#1095: Canvas Text Metrics for Editing, Art and Design](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1095) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md`)*
  > Explainer¹: https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions&lt;/strong&gt;.md
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17529.html) *(mail-archive.com)* *(Cites: `https://github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md`)*
  > &lt;strong&gt;The primary interoperability risk is that other browser engines&lt;/strong&gt; (Gecko · Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics · Chris…
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17552.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/issues/10677`)*
  > I updated the WHATWG Issue with my findings from comparing the WebKit and Blink proposals &lt;&lt;strong&gt;https://github.com/whatwg/html/issues/10677#issuecomment-5767686355&lt;/strong&gt;&gt;.
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-14 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/issues/10677`)*
  > (2 by apasel422) https://github.com/whatwg/html/issues/11365 \[topic: cross-origin-opener-policy\] - &lt;strong&gt;#10677 Canvas TextMetrics additions for editing and text styling&lt;/strong&gt; (1 by thejustinwalsh)…

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics) *(developer.mozilla.org)*
- [github.com](https://github.com/web-platform-tests/interop/issues/817) *(github.com)*
- [Canvas Text Metrics for Editing, Art and Design · Issue #1095 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1095) *(github.com)*
- [design-reviews#1095: Canvas Text Metrics for Editing, Art and Design](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1095) *(tag-github-bot.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-14 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0002.html) *(lists.w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 57 result(s) found across 14 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5075532483657728" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/whatwg/html/issues/10677" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/whatwg/html/pull/11000" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Enhanced Canvas TextMetrics" API` — *Core feature API query* (8 returned)
  - `"Enhanced Canvas TextMetrics" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"cluster-based" OR "pre-shaped" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Enhanced Canvas TextMetrics" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Enhanced Canvas TextMetrics" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"TextMetrics" "canvas" ("text shaping" OR "selection rectangles" OR "caret positioning") tutorial OR guide` — *Find developer guides and tutorials covering enhanced canvas TextMetrics, selection rectangles, and caret positioning.* (2 returned)
  - `"TextMetrics" ("getSelectionRectangles" OR "getTextClusters" OR "glyph run") "CanvasRenderingContext2D"` — *Locate JavaScript code examples and WebIDL API usage for enhanced Canvas TextMetrics methods.* (8 returned)
  - `"Enhanced TextMetrics" OR "TextMetrics additions" ("Intent to Prototype" OR "Intent to Ship" OR "Igalia")` — *Track browser vendor implementation status, intent to ship, and standards adoption for Enhanced TextMetrics.* (8 returned)
  - `"Canvas 2D" "TextMetrics" ("text editing" OR "hit testing" OR "character animation") site:news.ycombinator.com OR site:reddit.com OR site:github.com` — *Gather community feedback and discussions regarding web canvas text editing limitations and new TextMetrics proposals.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 3 document(s) analyzed
- **Standards Discussion Comments:** 7 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5075532483657728)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5075532483657728)
- [Specification](https://github.com/whatwg/html/pull/11000)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/341213359)
