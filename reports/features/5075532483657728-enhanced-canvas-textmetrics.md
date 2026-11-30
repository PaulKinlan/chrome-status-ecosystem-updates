# Enhanced Canvas TextMetrics

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Expand the Canvas 2D text API to support text shaping inspection, selection rectangles, bounding box queries, and glyph run/cluster rendering.  This new functionality should enable complex text editing applications with accurate selection, caret positioning, and hit testing.  Additionally, cluster-based rendering facilitates sophisticated text effects such as independent character animations and styling.

### Motivation

The existing TextMetrics API provides measurements for atomic text, but offers no facilities to break down that information to a more granular level.  Sophisticated text applications (editors in particular) require such granular information in order to support accurate selection, caret positioning and hit testing at a cluster level. Currently they are resorting to various inaccurate approximations to work around API limitations.  Another complex use case involves rendering fragments of pre-shaped text with different attributes - e.g. different colors or different transforms. This is of particular interest to animation frameworks which allow characters to be animated independently. Such functionality is not directly supported in existing APIs, and implementers must again resort to approximate workarounds.  This proposal introduces Canvas 2D text shaping functionality to address these API shortcomings and offer first-class support for the above use cases.

## Ecosystem Status

- **Momentum:** Emerging (+30 points since 2026-11-09; footprint 310 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Enhanced Canvas TextMetrics expands Canvas 2D to provide text shaping inspection, grapheme cluster metrics, selection rectangles, and granular glyph run rendering primitives. Spearheaded by Google and Igalia to support complex web editors, games, and animation frameworks, the API provides native replacements for costly off-screen DOM layout hacks. Enabled by default in Chrome 160, it represents a major upgrade for canvas graphics, though cross-browser baseline status is still evolving.

### Recommendations
- Actionable Advice: Teams building canvas-heavy applications, graphics software, or animation libraries should begin leveraging methods like \`shapeText()\` and \`getTextClusters()\` using progressive enhancement and feature detection. For core UI text requiring find-in-page or screen reader accessibility, developers should pair canvas rendering with DOM-overlay or HTML-in-Canvas techniques.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @shallawa: "&gt; This API should only be used for use cases where HTML-in-Canvas would not be appropriate--and it would be good to clarify here what those use cases ..."
- Standards Activity (Mozilla): Latest discussion from @schenney-chromium: "Yes. The need for per-grapheme rendering control is still there, along with ways to facilitate editing. While HTML-in-Canvas covers the use cases for ..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\[HTML Canvas\] TextMetrics Additions for Editing and Graphic Design](https://github.com/WebKit/standards-positions/issues/436) [open]
- **Mozilla:** [\[HTML Canvas\] TextMetrics Additions](https://github.com/mozilla/standards-positions/issues/1144) [open]

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5075532483657728?gate=5187337646243840) *(chromestatus.com)*
  > Canvas-heavy applications—such as web-based graphics editors, rich document layout tools, game engines, and framework renderers like Flutter Web—were forced to resort to inaccurate approximations or slow DOM-synchronization hacks to measure sub-strin...
- [gendn.dev](http://gendn.dev/v160/enhanced-canvas-textmetrics/critique) *(gendn.dev)*
  > \*\*Text Shaping & Cluster Inspection:\*\* Exposes methods like \`getTextClusters()\` and objects such as \`ShapedText\` / \`GlyphRun\` to break formatted text into discrete grapheme clusters and glyph runs \*\*Glyph Run / Cluster Rendering:\*\* Introduces direct ...
- [chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/expose-canvas-content-to-browser-features) *(developer.chrome.com)*
  > Specifically, WebKit contributors noted a distinction between pure canvas text shaping (for graphics/games) and UI text, encouraging developers to evaluate complimentary specs like \*\*HTML-in-Canvas\*\* for cases where accessibility (screen readers, tra...
- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact emails\* \[email&#160;protected\] , \[e...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17401.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Yoav Weiss (@Shopify) Wed, 09 Sep 2026 04:41:01 -0700 Can you ask for a review on the "adopt...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:29 -0700 On 5/18/26 4:11 p.m., ...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17454.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Alex Russell Mon, 14 Sep 2026 14:17:56 -0700 LGTM1. Let's make sure we get a Web Fea...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15087.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Chris Harrelson Wed, 05 Nov 2025 05:59:31 -0800 LGTM On Tue, Nov 4, 2025 at 3:10...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15090.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Wed, 05 Nov 2025 06:55:20 -0800 On Wed, Nov 5, 2025 at 9:08 AM Ash...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16558.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Vladimir Levin Tue, 19 May 2026 07:48:03 -0700 On Mon, May 18, 202...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17424.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Florin Malita Wed, 09 Sep 2026 14:33:20 -0700 On Wed, Sep 9, 2026 at 6:49 AM Yoav We...
- [\[blink-dev\] Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17383.html) *(mail-archive.com)*
  > Explainer https://github.com/f... https://github.com/whatwg/html/pull/11000 Summary &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17527.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt;&gt;&gt; &gt;&gt;&gt;&gt; Contact emails &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \[email protected\], \[email protected\], \[email protected\], &gt;&gt;&gt;&gt; \[email pr...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17422.html) *(mail-archive.com)*
  > &gt; &gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt; &gt;&gt; Contact emails &gt;&gt; &gt;&gt; \[email protected\], \[email protected\], \[email protected\], &gt;&gt; \[email protected\] &gt;&gt; &gt;&gt; Explainer &gt;&gt; &g...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16563.html) *(mail-archive.com)*
  > On Tue, May 19, 2026 at 10:47 AM Vladimir Levin &lt;\[email protected\]&gt; wrote: &gt; &gt; &gt; On Mon, May 18, 2026 at 5:55 PM Mike Taylor &lt;\[email protected\]&gt; &gt; wrote: &gt; &gt;&gt; On 5/18/26 4:11 p.m., Florin Malita wrote: &gt;&gt; &gt;&g...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16571.html) *(mail-archive.com)*
  > \*Contact emails\* \[email protected\], ... https://github.com/whatwg/html/pull/11000 \*Summary\* &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [\[blink-dev\] Ready for Developer Testing: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15048.html) *(mail-archive.com)*
  > Explainer https://github.com/f... https://github.com/whatwg/html/pull/11000 Summary &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17529.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; Contact emails &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \[email protected\], \[email protected\], \[email protected\], &g...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17552.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; Contact emails &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \[email protected\], \[email protected...
- [\[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16550.html) *(mail-archive.com)*
  > \*Explainer\* https://github.com... https://github.com/whatwg/html/pull/11000 \*Summary\* &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [\[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15075.html) *(mail-archive.com)*
  > \*Explainer\* https://github.com...ub.com/whatwg/html/pull/11000 \*Summary\* Expand the TextMetrics Canvas API to &lt;strong&gt;support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics](https://www.mail-archive.com/blink-dev@chromium.org/msg13889.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Enhanced Canvas TextMetrics Florin Malita Wed, 11 Jun 2025 06:14:30 -0700 \*Contact emails\* \[email&#160;prote...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17401.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Yoav Weiss (@Shopify) Wed, 09 Sep 2026 04:41:01 -0700 Can you ask for a review on ...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16554.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Mike Taylor Mon, 18 May 2026 14:55:29 -0700 On 5/18/26 4...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17454.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Alex Russell Mon, 14 Sep 2026 14:17:56 -0700 LGTM1. Let's make sure we get...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15087.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Chris Harrelson Wed, 05 Nov 2025 05:59:31 -0800 LGTM On Tue, Nov 4, 20...
- [Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15090.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Enhanced Canvas TextMetrics Florin Malita Wed, 05 Nov 2025 06:55:20 -0800 On Wed, Nov 5, 2025 at 9...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16558.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics Vladimir Levin Tue, 19 May 2026 07:48:03 -0700 On Mon, M...
- [Canvas Text Metrics for Editing, Art and Design · Issue #1095 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1095) *(github.com · 2025-05-18T16:16:54)* *(Cites: `https://chromestatus.com/feature/5075532483657728`)*
  > Chromium comments: Positive, https://&lt;strong&gt;chromestatus.com/feature/5075532483657728&lt;/strong&gt; · Mozilla comments: \[HTML Canvas\] TextMetrics Additions mozilla/standards-positions#1144 · WebKit comments: \[HTML Canvas\] TextMetrics Additions ...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17424.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics Florin Malita Wed, 09 Sep 2026 14:33:20 -0700 On Wed, Sep 9, 2026 at 6:49 ...
- [\[blink-dev\] Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17383.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Explainer https://github.com/f... https://github.com/whatwg/html/pull/11000 Summary &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17527.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > &gt;&gt; &gt;&gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt;&gt;&gt; &gt;&gt;&gt;&gt; Contact emails &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \[email protected\], \[email protected\], \[email protected\], &gt;&gt;&gt;&gt;...
- [\[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17422.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > &gt; &gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt; &gt;&gt; Contact emails &gt;&gt; &gt;&gt; \[email protected\], \[email protected\], \[email protected\], &gt;&gt; \[email protected\] &gt;&gt; &gt;&gt; Explainer &...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16563.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > On Tue, May 19, 2026 at 10:47 AM Vladimir Levin &lt;\[email protected\]&gt; wrote: &gt; &gt; &gt; On Mon, May 18, 2026 at 5:55 PM Mike Taylor &lt;\[email protected\]&gt; &gt; wrote: &gt; &gt;&gt; On 5/18/26 4:11 p.m., Florin Malita wrote: &gt;&...
- [Re: \[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16571.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > \*Contact emails\* \[email protected\], ... https://github.com/whatwg/html/pull/11000 \*Summary\* &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [\[blink-dev\] Ready for Developer Testing: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg15048.html) *(mail-archive.com)* *(Cites: `https://github.com/fserb/canvas2D/blob/master/spec/enhanced-textmetrics.md`)*
  > Explainer https://github.com/f... https://github.com/whatwg/html/pull/11000 Summary &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....
- [design-reviews#1095: Canvas Text Metrics for Editing, Art and Design](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1095) *(tag-github-bot.w3.org)* *(Cites: `https://github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md`)*
  > We don&#x27;t expect drawElementImage() itself to expose glyph information. Instead, something like the sketch in https://&lt;strong&gt;github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md&lt;/strong&gt;#dom-element-in...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17529.html) *(mail-archive.com)* *(Cites: `https://github.com/Igalia/explainers/blob/main/canvas-formatted-text/text-metrics-additions.md`)*
  > &gt;&gt;&gt; &gt;&gt;&gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; Contact emails &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \[email protected\], \[email protected\], \[email prot...
- [Re: \[blink-dev\] Re: Intent to Ship: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg17552.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/issues/10677`)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; On Monday, September 7, 2026 at 2:57:49 PM UTC+2 Florin Malita wrote: &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; Contact emails &gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt; \[email protected\], \[email...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-14 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0002.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/issues/10677`)*
  > (2 by apasel422) https://github.com/whatwg/html/issues/11365 \[topic: cross-origin-opener-policy\] - #10677 &lt;strong&gt;Canvas TextMetrics additions for editing and text styling&lt;/strong&gt; (1 by thejustinwalsh) https://github.com/whatwg/html/issues...
- [\[blink-dev\] Intent to Extend Experiment: Enhanced Canvas TextMetrics](http://www.mail-archive.com/blink-dev@chromium.org/msg16550.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11000`)*
  > \*Explainer\* https://github.com... https://github.com/whatwg/html/pull/11000 \*Summary\* &lt;strong&gt;Expand the TextMetrics Canvas API to support selection rectangles, bounding box queries, and glyph cluster-based operations&lt;/strong&gt;....

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics) *(developer.mozilla.org)*
- [github.com](https://github.com/WebKit/standards-positions/issues/436) *(github.com)*
- [Canvas Text Metrics for Editing, Art and Design · Issue #1095 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1095) *(github.com)*
- [design-reviews#1095: Canvas Text Metrics for Editing, Art and Design](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1095) *(tag-github-bot.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-09-14 (public-html@w3.org from September 2026)](https://lists.w3.org/Archives/Public/public-html/2026Sep/0002.html) *(lists.w3.org)*
- [canvas: text metrics, spacing, and clusters by ericc-ch · Pull Request #118 · ericc-ch/tinybrowser · GitHub](https://github.com/ericc-ch/tinybrowser/pull/118) *(github.com)*
- [WebPlatform: canvas text clusters and shaped text by meziantou · Pull Request #5017 · meziantou/Meziantou.Framework · GitHub](https://github.com/meziantou/Meziantou.Framework/pull/5017) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 14 planned queries — **23 verified relevant**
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
  - `"Canvas" "TextMetrics" ("text shaping" OR "caret positioning" OR "selection rects")` — *Blog posts and developer guides explaining how to use new Canvas TextMetrics APIs for text selection and caret positioning.* (8 returned)
  - `"TextMetrics" ("getSelectionRects" OR "renderTextCluster" OR "getTextClusters")` — *JavaScript code samples and API usage for proposed Canvas 2D TextMetrics cluster rendering and bounding box methods.* (8 returned)
  - `"enhanced textmetrics" OR "text-metrics-additions" OR "whatwg/html/pull/11000"` — *Spec discussions, feedback, and architectural rationale on WHATWG HTML GitHub repository and explainers.* (8 returned)
  - `"TextMetrics" ("Igalia" OR "Chromium" OR "Blink") ("text shaping" OR "glyph cluster")` — *Browser engine implementation updates, intent-to-prototype announcements, and platform status reports from key implementers.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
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
