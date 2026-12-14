# CSS text-decoration-inset

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

CSS text-decoration-inset controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges. It supports auto, length, and percentage values, including one-value and two-value syntax for setting the start and end offsets. This lets developers adjust decoration spacing and create reveal effects with native text decorations instead of background gradients or additional elements.   sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

### Motivation

This change implements CSS text-decoration-inset (CSS Text Decoration Level 4), including percentage values. It gives authors direct control over decoration inset and reduces the need for wrapper/pseudo-element workarounds used to fine-tune underline/overline/line-through rendering.    sampler: https://static.januschka.com/i-468928416/?asddsaasd MDN: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset  CL: https://chromium-review.googlesource.com/c/chromium/src/+/7748204

## Ecosystem Status

- **Momentum:** High (+90 points since 2026-11-16; footprint 420 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Specified in the CSS Text Decoration Module Level 4, text-decoration-inset enables authors to trim, extend, or shift text decorations using length and percentage values. Having launched in stable versions of Firefox and Chrome while progressing through Safari Technology Preview, the property eliminates decades of brittle styling workarounds. Cross-engine consensus is strong, with remaining effort focused on harmonizing percentage resolution and multiline fragment painting across all implementations.

### Recommendations
- Actionable Advice: Teams should adopt text-decoration-inset immediately as a progressive enhancement, because unsupported engines gracefully render standard underlines without visual breakage. For interactive underline animations and negative outset designs, scope the enhanced styles inside CSS @supports (text-decoration-inset: 1px) blocks.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`text-decoration`](https://webstatus.dev/features/text-decoration), shared with 3 other ChromeStatus features*

- Share of tests passing in the web-features group `text-decoration` on [wpt.fyi](https://wpt.fyi/results?q=feature:text-decoration) (via webstatus.dev) — stable: Chrome 89.4% · Edge 89.9% · Firefox 82.4% · Safari 66.8%; experimental: Chrome 95% · Edge 95.5% · Firefox 82.4% · Safari 84.4%

## 📰 Ecosystem Blogs & Articles

- [text-decoration-inset is Like Padding for Text Decorations \| CSS-Tricks](https://css-tricks.com/text-decoration-inset-is-like-padding-for-text-decorations) *(css-tricks.com)*
  > Part of the \*\*CSS Text Decoration Module Level 4\*\* (originally discussed in early drafts under names like \`text-decoration-trim\`), \`text-decoration-inset\` gives authors direct control over where text decoration lines (such as underlines, overlines, a...
- [chromium.org](https://issues.chromium.org/issues/498974811) *(issues.chromium.org)*
  > \*\*Syntax & Values:\*\* Accepts \`auto\`, \`&lt;length&gt;\`, or \`&lt;percentage&gt;\` values, following a standard 1- or 2-value syntax (\`text-decoration-inset: &lt;start&gt; &lt;end&gt;\`)
- [wpt.live](https://wpt.live/css/css-text-decor/text-decoration-inset-009.html) *(wpt.live)*
  > A single value applies symmetrically to both ends
- [uxlift.org](https://www.uxlift.org/articles/text-decoration-inset-is-like-padding-for-text-decorations-css-tricks) *(uxlift.org)*
  > \*\*Positive vs. Negative Insets:\*\* Positive lengths or percentages trim (inset) the decoration inward from the text run's start and end boundaries, preventing awkward visual overhang \*\*Focus:\*\* Conceptual tutorial and design rationale
- [januschka.com](https://www.januschka.com/chromium-text-decoration-inset.html) *(januschka.com)*
  > \*\*Positive vs. Negative Insets:\*\* Positive lengths or percentages trim (inset) the decoration inward from the text run's start and end boundaries, preventing awkward visual overhang Negative values push the line outward (outset), extending the line p...
- [Custom text decorations  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/custom-text-decorations) *(developer.chrome.com)*
  > \*\*Design Benefits:\*\* Eliminates the need for pseudo-elements (\`::after\`), border hacks, or complex \`background-image\` / CSS gradient tricks previously used to create shortened underlines, hanging underline accents, or line-expansion reveal animations...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > Highlighted in Chrome release coverage alongside sister typographic enhancements such as \`text-decoration-skip-spaces\` and modern decorative styling
- [januschka.com](https://static.januschka.com/i-468928416/?asddsaasd=) *(static.januschka.com)*
  > \*\*Resource:\*\* \`static.januschka.com\` test sampler suite Percentage resolution over multi-line inline wrappers
- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#160;protected\] \*Specification\*...
- [\[blink-dev\] Intent to Prototype: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg16309.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Helmut Januschka Fri, 10 Apr 2026 04:36:16 -0700 \*Contact emails\* \[email&#160;protected\] \*Spec...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17259.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Mike Taylor Mon, 24 Aug 2026 06:36:24 -0700 On 8/23/26 9:43 a.m., Helmut Januschka wrote: \*Conta...
- [CSS Text Decoration Module Level 4](https://w3c.github.io/csswg-drafts/css-text-decor-4) *(w3c.github.io)*
  > CSS Text Decoration Module Level 4 CSS Text Decoration Module Level 4 Editor’s Draft , 17 August 2026 More details about this document This version: https://drafts.csswg.org/css-text-decor-4/ Latest published version: https://www.w3.org/TR/css-text-d...
- [New in Chrome 154  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/new-in-chrome-154) *(developer.chrome.com · 2026-09-22T00:00:00)*
  > &lt;strong&gt;CSS text-decoration-inset&lt;/strong&gt; lets you adjust the start and end points of text decorations.
- [What’s New in Google Chrome 157? Features and Security Fixes](https://windows101tricks.com/google-chrome) *(windows101tricks.com · 2026-11-07T16:16:47)*
  > Chrome 157 adds support for the &lt;strong&gt;CSS text-decoration-inset&lt;/strong&gt; property.
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com · 2026-09-02T00:00:00)*
  > The &lt;strong&gt;text-decoration-inset CSS&lt;/strong&gt; property controls how far underlines, overlines, and line-through decorations are inset from or extended…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;CSS text-decoration-inset&lt;/strong&gt; controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run…
- [text-decoration-inset is Like Padding for Text Decorations](https://247webdevs.blogspot.com/2025/12/text-decoration-inset-is-like-padding.html) *(247webdevs.blogspot.com · 2025-12-22T15:22:48)*
  > Nothing too crazy, but remember that &lt;strong&gt;we can only use &lt;length&gt; values&lt;/strong&gt;, so try to use em units, or at least test the text with different…
- [Chrome 157 リリースノート - Chrome Platform Status](https://chromestatus.com/release-notes/157?hl=ja) *(chromestatus.com · 2026-11-04T08:08:26)*
  > サンプラー: &lt;strong&gt;https://static.januschka.com/i-468928416/?asddsaasd&lt;/strong&gt; MDN…
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17303.html) *(mail-archive.com)*
  > &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset in Firefox 146&lt;/strong&gt;, see https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146#css, though they are currently still…
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17305.html) *(mail-archive.com)*
  > &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset&lt;/strong&gt; in · Firefox 146, see · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset ·…
- [Five New CSS Properties Just Landed in WebKit](https://brndle.com/new-css-properties-webkit-safari-technology-preview-250) *(brndle.com · 2026-08-14T05:42:16)*
  > …something people currently fake. &lt;strong&gt;Name: text-decoration-inset&lt;/strong&gt; Value: &lt;length-percentage&gt;{1,2} \| auto Initial: 0 Applies to: all elements…
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17445.html) *(mail-archive.com)*
  > &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset in &gt;&gt;&gt;&gt;&gt; Firefox 146&lt;/strong&gt;, see &gt;&gt;&gt;&gt;&gt; https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/146#css, &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17290.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;CSS text-decoration-inset&lt;/strong&gt; · Helmut Januschka Tue, 25 Aug 2026 10:37:02 -0700 · @mike: feature entry updated and the…
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17567.html) *(mail-archive.com)*
  > &lt;strong&gt;Mozilla has already shipped support for text-decoration-inset&lt;/strong&gt; in · Firefox 146, see · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset ·…
- [text-decoration-inset is Like Padding for Text Decorations – Ohh Rex Dino Design](https://o-rex.com/text-decoration-inset-is-like-padding-for-text-decorations) *(o-rex.com · 2025-12-22T14:39:52)*
  > …of the underline or whatever text-decoration-line is computed. This is the syntax: &lt;strong&gt;text-decoration-inset: &lt;left-inset&gt; &lt;right-inset&lt;/strong&gt;&gt;;
- [text-decoration-inset \| CSS CSS Properties](https://modern-css.com/reference/properties/text-decoration-inset) *(modern-css.com)*
  > An experimental property that allows you to adjust the position of an &lt;strong&gt;underline or overline&lt;/strong&gt;, pushing it closer to or further away from the &lt;strong&gt;text&lt;/strong&gt; baseline.
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes) *(chromestatus.com)*
  > CSS &lt;strong&gt;text-decoration-inset&lt;/strong&gt; controls how far underlines, overlines, and line-through decorations are inset from or extended beyond text run edges.
- [Search Conversations](https://groups.google.com/a/chromium.org/g/blink-dev/search?q=Intent+to+Ship) *(groups.google.com)*
  > &lt;strong&gt;Intent to Ship: CSS text-decoration-inset&lt;/strong&gt; · LGTM1 to ship, assuming we land animation support. Does this intent deprecate or change behavior of existing APIs, such that &gt; it has…
- [Chrome Platform Status](https://chromestatus.com/feature/5178263526834176?gate=6555321377095680) *(chromestatus.com)*
  > Chrome Platform Status
- [youtube.com](https://m.youtube.com/shorts/slGH6f2XY7E) *(m.youtube.com)*
  > Stop Faking Underlines in CSS (New text-decoration-inset) - YouTube About Press Copyright Contact us Creators Advertise Developers Terms Privacy Policy & Safety How YouTube works Test new features NFL Sunday Ticket &copy; 2026 Google LLC var ytInitia...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17255.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS text-decoration-inset Helmut Januschka Sun, 23 Aug 2026 07:20:14 -0700 \*Contact emails\* \[email&#160;protected\] \*Spec...
- [\[blink-dev\] Intent to Prototype: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg16309.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS text-decoration-inset Helmut Januschka Fri, 10 Apr 2026 04:36:16 -0700 \*Contact emails\* \[email&#160;protec...
- [Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset](http://www.mail-archive.com/blink-dev@chromium.org/msg17259.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS text-decoration-inset Mike Taylor Mon, 24 Aug 2026 06:36:24 -0700 On 8/23/26 9:43 a.m., Helmut Januschka wro...
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com · 2026-10-02T00:49:44)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...
- [CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1349) *(github.com · 2026-08-17T19:47:28)* *(Cites: `https://chromestatus.com/feature/5178263526834176`)*
  > CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your se...
- [csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-text-decor-4/Overview.bs) *(github.com)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset`)*
  > csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You...
- [CSS Text Decoration Module Level 4](https://w3c.github.io/csswg-drafts/css-text-decor-4) *(w3c.github.io)* *(Cites: `https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset`)*
  > CSS Text Decoration Module Level 4 CSS Text Decoration Module Level 4 Editor’s Draft , 17 August 2026 More details about this document This version: https://drafts.csswg.org/css-text-decor-4/ Latest published version: https://www.w3.org/TR/...

## 📚 Platform Documentation & Specifications

- [CSS Text Decoration Module Level 4](https://www.w3.org/TR/css-text-decor-4) *(w3.org)*
- [text-decoration-inset CSS property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text_decoration) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration) *(developer.mozilla.org)*
- [text-decoration-inset · Issue #4462 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4462) *(github.com)*
- [CSS text-decoration-inset · Issue #1349 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1349) *(github.com)*
- [csswg-drafts/css-text-decor-4/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-text-decor-4/Overview.bs) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/visual-design/custom-text-decorations.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/visual-design/custom-text-decorations.md) *(github.com)*
- [GitHub - GoogleChrome/modern-web-guidance: Keep your coding agent up to date with the latest web best practices · GitHub](https://github.com/GoogleChrome/modern-web-guidance) *(github.com)*
- [\[css-text-decor-4\] Allow percentages in \`text-decoration-inset\` · Issue #8403 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8403) *(github.com)*
- [\[css-text-decor-4\] Consider renaming \`text-decoration-trim\` · Issue #8402 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8402) *(github.com)*
- [\[css-text-decor-4\] Allow to interpolate between \`auto\` and length values in \`text-decoration-inset\` · Issue #13036 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/13036) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 70 result(s) found across 11 planned queries — **32 verified relevant**
  - `"chromestatus.com/feature/5178263526834176" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-text-decor-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS text-decoration-inset" API` — *Core feature API query* (8 returned)
  - `"CSS text-decoration-inset" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"static.januschka" OR "developer.mozilla" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS text-decoration-inset" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS text-decoration-inset" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"text-decoration-inset" (tutorial OR guide OR "how to")` — *Finds developer tutorials, write-ups, and guides covering the text-decoration-inset CSS property.* (8 returned)
  - `"text-decoration-inset" ("auto" OR "%" OR "px") ("underline" OR "overline") syntax` — *Discovers practical CSS snippets and syntax examples showing one-value and two-value inset definitions.* (8 returned)
  - `"text-decoration-inset" ("Intent to Ship" OR "Chrome Platform Status" OR "support")` — *Tracks browser vendor implementation status, shipping announcements, and support roadmaps.* (8 returned)
  - `"text-decoration-inset" (site:github.com/w3c/csswg-drafts OR site:reddit.com/r/css OR site:news.ycombinator.com)` — *Surfaces community feedback, specification discussions, and developer sentiment in web standards forums.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 16 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **5 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "text-decoration", shared with 3 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "text-decoration": Chrome 89.4% passing (stable)*
- **Sources cited by the AI synthesis:** 7 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 13 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5178263526834176)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5178263526834176)
- [Specification](https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/468928416)
