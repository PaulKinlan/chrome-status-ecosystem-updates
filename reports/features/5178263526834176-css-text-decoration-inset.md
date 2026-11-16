# CSS text-decoration-inset

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

CSS text-decoration-inset controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges. It supports auto, length, and percentage values, including one-value and two-value syntax for setting the start and end offsets. This lets developers adjust decoration spacing and create reveal effects with native text decorations instead of background gradients or additional elements.   sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

### Motivation

This change implements CSS text-decoration-inset (CSS Text Decoration Level 4), including percentage values. It gives authors direct control over decoration inset and reduces the need for wrapper/pseudo-element workarounds used to fine-tune underline/overline/line-through rendering.    sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

## Ecosystem Status

- **Momentum:** High (+170 points since 2026-10-19; footprint 330 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** CSS text-decoration-inset (part of CSS Text Decoration Level 4) provides native control over trimming, extending, or shifting text decorations without relying on pseudo-element or background-gradient workarounds. The property is enabled by default in Chrome 157, while Firefox and WebKit have active implementations and preview support. Cross-engine consensus is strong, moving the feature rapidly toward baseline interoperability.

### Recommendations
- Actionable Advice: Developers should adopt text-decoration-inset today via progressive enhancement to refine typographic underlines and line-throughs, allowing unsupported browsers to gracefully fallback to standard text decorations.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 154 is rolling out now ⬇️ https://t.co/rteT1QOjaQ" / X" (0 points, 0 comments).

## Web-features Group

*group-level data: web-features [`text-decoration`](https://webstatus.dev/features/text-decoration), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 80.9% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 82.4% · Safari 84.4%

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers on X: "Chrome 154 is rolling out now ⬇️ https://t.co/rteT1QOjaQ" / X](https://x.com/ChromiumDev/status/2102804599325528424) — *by @ChromiumDev, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [lunamoth on X: "Chrome 154 \| Release notes](https://x.com/lunamoth/status/2103097878411710954) — *by @lunamoth, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [text-decoration-inset is Like Padding for Text Decorations \| CSS-Tricks](https://css-tricks.com/text-decoration-inset-is-like-padding-for-text-decorations) *(css-tricks.com)*
  > It accepts one-value syntax (applies to both start and end) or two-value syntax (\`&lt;start-inset&gt; &lt;end-inset&gt;\`) \*\*Asymmetrical offsets\*\*: Shifting decoration lines horizontally by specifying different start and end values (e.g., \`text-decoration-inset:...
- [youtube.com](https://m.youtube.com/shorts/slGH6f2XY7E) *(m.youtube.com)*
  > \*\*Positive vs. Negative Values\*\*: Positive values \*trim\* or \*inset\* the line inward, while negative values \*stretch\* or \*outset\* the line outward beyond the text run \*\*Core Benefit\*\*: Eliminates long-standing workarounds using \`::after\` pseudo-elemen...
- [css-tricks.com](https://css-tricks.com/when-to-avoid-css-text-decoration-shorthand) *(css-tricks.com)*
  > Highlights how combining \`text-decoration-inset\` with existing properties like \`text-underline-offset\` and \`text-decoration-thickness\` provides complete native typographic control over web underlines Alongside existing properties like \`text-underline...
- [\[blink-dev\] Intent to Prototype: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg16309.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Helmut Januschka Fri, 10 Apr 2026 04:36:16 -0700 \*Contact emails\* \[email&#160;protected\] \*Spec...
- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#160;protected\] \*Specification\*...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17259.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Mike Taylor Mon, 24 Aug 2026 06:36:24 -0700 On 8/23/26 9:43 a.m., Helmut Januschka wrote: \*Conta...
- [Chrome 154  \|  Release notes  \|  Chrome for Developers](https://developer.chrome.com/release-notes/154) *(developer.chrome.com · 2026-09-22T00:00:00)*
  > The text-decoration-inset CSS property &lt;strong&gt;controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges&lt;/strong&gt;. It supports auto, length, and percentage values, including one-value and tw...
- [New in Chrome 154  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-154) *(developer.chrome.com · 2026-09-22T00:00:00)*
  > text-decoration-inset &lt;strong&gt;accepts auto, length, and percentage values using either one-value or two-value syntax&lt;/strong&gt;, for example to inset both ends by 10px: ... Positive values inset the decoration (making it shorter), while negative values...
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com · 2026-09-02T00:00:00)*
  > The text-decoration-inset CSS property &lt;strong&gt;controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges&lt;/strong&gt;. It supports auto, length, and percentage values, including one-value and tw...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > CSS text-decoration-inset &lt;strong&gt;controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges&lt;/strong&gt;. It supports auto, length, and percentage values, including one-value and two-value synta...
- [text-decoration-inset is Like Padding for Text Decorations](https://247webdevs.blogspot.com/2025/12/text-decoration-inset-is-like-padding.html) *(247webdevs.blogspot.com · 2025-12-22T15:22:48)*
  > We often animate underlines, or should I say faux ::after underlines, but with text-decoration-inset we can do it natively. In the example below I &lt;strong&gt;multiply the insets by ten on :hover&lt;/strong&gt;.
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com · 2026-11-08T00:00:00)*
  > Example values. &lt;strong&gt;\*/ transition: text-decoration-inset var(--reveal-duration, 0.25s) ease-out; }&lt;/strong&gt; /\* Include :focus-visible so keyboard users get the same reveal as pointer users.
- [Chrome 157 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/157?hl=ja) *(chromestatus.com · 2026-11-04T08:08:26)*
  > サンプラー: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset
- [Experimental Chromium Web Platform Features \| Polypane](https://polypane.app/experimental-web-platform-features) *(polypane.app)*
  > This lets developers adjust decoration spacing and create reveal effects with native text decorations instead of background gradients or additional elements. sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla....
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17290.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; &gt;&gt; \*Initial public proposal\* &gt;&gt; \*No information provided\* &gt;&gt; &gt;&gt; \*TAG review\* &gt;&gt; \*No information provided\* &gt;&gt; &gt;&gt; \*TAG review status\* &gt;&gt; Not applicable &gt;&gt; &gt;&gt; \*Goals for exper...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17282.html) *(mail-archive.com)*
  > Can we please request signals? &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset in Firefox 146&lt;/strong&gt;, see https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146#css, though they are currently still working on su...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17303.html) *(mail-archive.com)*
  > Can we please request signals? &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset in Firefox 146&lt;/strong&gt;, see https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146#css, though they are currently still working on su...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17304.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; &gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*TAG review\* &gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt; &gt;&gt;&gt; \*TAG review status\* &gt;&gt;&gt; Not appli...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17445.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; Mozilla has already shipped support for text-decoration-inset in &gt;&gt;&gt;&gt;&gt; Firefox 146, see &gt;&gt;&gt;&gt;&gt; https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releas...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17305.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Initial public proposal\* &gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*TAG review\* &gt;&gt;&gt;&gt; \*No information provided\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*TAG r...
- [New in Chrome 154 \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2102804599325528424) *(x.com · 2026-09-23T16:56:48)*
  > CSS text-decoration-inset &lt;strong&gt;lets you adjust the start and end points of text decorations&lt;/strong&gt;.
- [text-decoration-inset is Like Padding for Text Decorations \| 67nj](https://www.67nj.org/text-decoration-inset-is-like-padding-for-text-decorations) *(67nj.org · 2025-12-22T13:39:52)*
  > This is the syntax: &lt;strong&gt;text-decoration-inset: &lt;left-inset&gt; &lt;right-inset&gt;;&lt;/strong&gt; Yes, this means that we can set different inset values for the left and right sides. These values must be &lt;length&gt;s, but we can use relative len...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17567.html) *(mail-archive.com)*
  > &lt;strong&gt;It gives authors &gt;&gt;&gt;&gt;&gt;&gt;&gt; direct &gt;&gt;&gt;&gt;&gt;&gt;&gt; control over decoration inset&lt;/strong&gt; and reduces the need for &gt;&gt;&gt;&gt;&gt;&gt;&gt; wrapper/pseudo-element workarounds used to fine-tune &gt;&gt;&gt;&g...
- [text decoration needs to skip spaces at start/end of lines \[40862777\] - Chromium](https://issues.chromium.org/issues/40862777) *(issues.chromium.org)*
  > M third\_party/blink/web\_tests/external/wpt/css/css-text-decor/reference/&lt;strong&gt;text-decoration-inset&lt;/strong&gt;-020-ref.html
- [319178 &ndash; \[css-text-decor-4\] Add support for text-decoration-inset](https://bugs.webkit.org/show_bug.cgi?id=319178) *(bugs.webkit.org)*
  > 319178 &ndash; \[css-text-decor-4\] Add support for text-decoration-inset WebKit Bugzilla Bug 319178: \[css-text-decor-4\] Add support for text-decoration-inset --&gt; New Browse Search+ Log In &times; Sign in with GitHub or Remember my login Create Account...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg16309.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Helmut Januschka Fri, 10 Apr 2026 04:36:16 -0700 \*Contact emails\* \[email&#160;protec...
- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#160;protected\] \*Spec...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17259.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Mike Taylor Mon, 24 Aug 2026 06:36:24 -0700 On 8/23/26 9:43 a.m., Helmut Januschka wro...

## 📚 Platform Documentation & Specifications

- [CSS Text Decoration Module Level 3](https://www.w3.org/TR/css-text-decor-3) *(w3.org)*
- [github.com](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1349) *(github.com)*
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com)*
- [text-decoration-inset CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) *(developer.mozilla.org)*
- [CSS text decoration - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [\[css-text-decor-4\] Allow percentages in \`text-decoration-inset\` · Issue #8403 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8403) *(github.com)*
- [\[css-text-decor-4\] Consider renaming \`text-decoration-trim\` · Issue #8402 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8402) *(github.com)*
- [\[css-text-decor-4\] Allow to interpolate between \`auto\` and length values in \`text-decoration-inset\` · Issue #13036 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/13036) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 11 planned queries — **29 verified relevant**
  - `"chromestatus.com/feature/5178263526834176" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-text-decor-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-decoration-inset" API` — *Core feature API query* (8 returned)
  - `"CSS text-decoration-inset" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"static.januschka" OR "developer.mozilla" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-decoration-inset" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-decoration-inset" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-decoration-inset" tutorial OR guide OR "CSS Text Decoration"` — *Searches for developer guides, tutorials, and overview articles explaining how to use text-decoration-inset.* (8 returned)
  - `"text-decoration-inset" syntax OR example OR codepen OR demo` — *Finds code samples, syntax definitions, and interactive demonstrations of text-decoration-inset values.* (8 returned)
  - `"text-decoration-inset" "Intent to" OR chromestatus OR caniuse` — *Monitors browser vendor signals, Intent to Ship/Implement posts, and support tracking.* (8 returned)
  - `"text-decoration-inset" site:github.com/w3c/csswg-drafts OR site:issues.chromium.org` — *Discovers spec standardization discussions, browser issue reports, and standards feedback.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **2 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **5 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "text-decoration", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "text-decoration": Chrome 89.4% passing (stable)*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5178263526834176)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5178263526834176)
- [Specification](https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/468928416)
