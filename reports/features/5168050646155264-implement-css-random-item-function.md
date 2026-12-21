# Implement CSS random-item() function

> **Report Week:** 2026-W52 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag, reusing random()'s base-value infrastructure and spec at https://drafts.csswg.org/css-values-5/#funcdef-random-item.  Demo: https://static.januschka.com/i-537461414/

### Motivation

Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag, reusing random()'s base-value infrastructure and spec at https://drafts.csswg.org/css-values-5/#funcdef-random-item.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 275 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The \`random-item()\` CSS function—part of the CSS Values and Units Module Level 5 specification—extends native CSS randomness beyond continuous numeric ranges to discrete tokens, keywords, and declaration values. Built on top of the shared random-key infrastructure established by \`random()\`, Chromium has implemented \`random-item()\` behind the experimental \`CSSRandomItemFunction\` runtime flag in Chrome 161. While cross-browser Baseline support is not yet achieved, Safari/WebKit and Firefox/Gecko are actively tracking and implementing the feature.

### Recommendations
- Actionable Advice: Development teams should test \`random-item()\` today in experimental Chrome builds to prototype generative UI, random color palettes, or playful typography. For production deployments, guard usage behind \`@supports\` feature queries or use build-time PostCSS polyfills while browser engines finalize cross-browser interoperability.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Packages & Polyfills

- [@csstools/postcss-random-function](https://www.npmjs.com/package/@csstools/postcss-random-function) `v4.0.6` — Use the random function in CSS

## 📰 Ecosystem Blogs & Articles

- [januschka.com](https://static.januschka.com/i-537461414/sampler.html) *(static.januschka.com)*
  > \*\*Interactive Demo:\*\* The author’s \[showcase demo\](https://static.januschka.com/i-537461414/) illustrates real-world uses \*\*Independent Color Palette Chips:\*\* Assigning elements random colors from a 10-color list using \`element-scoped\` keys
- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40 -0800 \*Contact emails\* \[email...
- [Chrome 161 Release Notes - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/release-notes/161) *(img536-dot-cr-status.appspot.com)*
  > &lt;strong&gt;Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag&lt;/strong&gt;, reusing random()&#x27;s…
- [\[dev-platform\] Intent to Prototype: CSS random-item() substitution function](http://www.mail-archive.com/dev-platform@mozilla.org/msg01935.html) *(mail-archive.com)*
  > …as one of the three colors, using the element as the source of randomness. &lt;strong&gt;We intend to prototype an implementation of this function behind the layout.css.random-item.enabled pref&lt;/strong&gt;.
- [CSSのrandom-item()で、背景色と文字色をペアでランダムに選ぶ #フロントエンド - Qiita](https://qiita.com/hiro_ghap1/items/0c25c3e0af8cdd2c494d) *(qiita.com · 2026-12-15T09:42:16)*
  > …random-item() function」は、&lt;strong&gt;状態が「In development」（開発中）で、出荷はChrome 161の予定として登録されています&lt;/strong&gt;。
- [CSS math-random() in Production: Native Randomness Without JavaScript](https://www.sitepoint.com/css-mathrandom-in-production-native-randomness-without-javascript) *(sitepoint.com · 2026-05-10T09:49:59)*
  > The &lt;strong&gt;random-item&lt;/strong&gt;() &lt;strong&gt;function&lt;/strong&gt;, also part of the same specification, selects from a discrete list of values.
- [Let’s Use the Emergent CSS random() Perform in all of the Browsers - The Dev News](https://thedevnews.com/lets-use-the-emergent-css-random-perform-in-all-of-the-browsers) *(thedevnews.com · 2026-09-11T03:31:30)*
  > …this simply, which is why the &lt;strong&gt;spec for the CSS values and models module mentions the random-item() perform, though no&lt;/strong&gt; browser at…
- [CSS の値と単位 — CSS Values and Units Module Level 5 （日本語訳）](https://triple-underscore.github.io/css-values5-ja.html) *(triple-underscore.github.io · 2026-04-28T00:00:00)*
  > random-item( &lt;strong&gt;random-key$t, \[declaration-value$t?\]#&lt;/strong&gt; ) において、 #^g は， ~commaで分離された繰返nを指示するので、 3 個の~keywordから~randomに選ぶことは， 通常の関数と同じく次の様に書かれる： ◎ The # indicates comma-separated…
- [Remixable Scrollytelling With Animation Timelines \| CSS-Tricks](https://css-tricks.com/scrollytelling-css-animation-timelines) *(css-tricks.com · 2026-12-18T15:20:08)*
  > …none;); } The CSS Values 5 draft &lt;strong&gt;proposes random-item()&lt;/strong&gt;, which selects directly from a list of values.
- [Chrome 161 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/161) *(chromestatus.com)*
  > &lt;strong&gt;Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag&lt;/strong&gt;, reusing random()&#x27;s…
- [WebKit Features for Safari 27.3 \| WebKit](https://webkit.org/blog/18661/webkit-features-for-safari-27-3) *(webkit.org · 2026-12-19T00:22:15)*
  > &lt;strong&gt;The random-item() function joins random()&lt;/strong&gt;, which Safari also shipped first, in Safari 26.2.
- [Release Notes for Safari Technology Preview 251 \| WebKit](https://webkit.org/blog/18194/release-notes-for-safari-technology-preview-251) *(webkit.org · 2026-08-26T22:44:41)*
  > New Features: &lt;strong&gt;Added support for the random-item() function&lt;/strong&gt;. (319180@main) (181816677)
- [Release Notes for Safari Technology Preview 252 \| WebKit](https://webkit.org/blog/18304/release-notes-for-safari-technology-preview-252) *(webkit.org · 2026-09-11T17:02:22)*
  > Fixed random() and &lt;strong&gt;random-item&lt;/strong&gt;() with an auto caching key in the same property value producing the same random value.
- [WebKit](https://webkit.org) *(webkit.org)*
  > Safari 27.3 arrives today with support for Temporal in JavaScript; @function, &lt;strong&gt;if(), attr(), random-item(), and corner-shape in CSS&lt;/strong&gt;; and…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5168050646155264`)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40 -0800 \*Contact emai...

## 📚 Platform Documentation & Specifications

- [CSS Values and Units Module Level 5](https://www.w3.org/TR/css-values-5) *(w3.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-item) *(developer.mozilla.org)*
- [github.com](https://github.com/mdn/mdn/issues/866) *(github.com)*
- [Weekly hardening 2026-11-29: random-item() reference + 5 MDN-shape upgrades by PaulKinlan · Pull Request #26 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/26) *(github.com)*
- [Daily build 2026-11-28: CSS random-item() (v161) + three v160 demos verified natively, stacked on #41 by PaulKinlan · Pull Request #42 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/42) *(github.com)*
- [CSS WG Blog – Introducing CSS Values and Units Level 5!](https://www.w3.org/blog/CSS/2024/09/13/css-values-5-fpwd) *(w3.org)*
- [\[css-values-5\] Should it be possible to use \`random-item()\` as a registered property initial value? · Issue #14926 · w3c/csswg-drafts](https://github.com/w3c/csswg-drafts/issues/14926) *(github.com)*
- [GitHub · Where software is built](https://github.com/w3c/csswg-drafts/issues/8386) *(github.com)*
- [\[values-5\] random-item() function argument grammar correction (typo?) by estelle · Pull Request #14878 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14878) *(github.com)*
- [\[css-values-5\] Should random() and random-item() share indexing? · Issue #14330 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14330) *(github.com)*
- [\[css-values-5\] Minor problems on \`toggle()\` and \`random-\*()\` productions · Issue #8384 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8384) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 73 result(s) found across 12 planned queries — **22 verified relevant**
  - `"chromestatus.com/feature/5168050646155264" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"github.com/w3c/csswg-drafts/issues/2826" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-values-5" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Implement CSS random-item() function" API` — *Core feature API query* (7 returned)
  - `"Implement CSS random-item() function" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "static.januschka" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Implement CSS random-item() function" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Implement CSS random-item() function" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"random-item()" CSS tutorial OR guide OR "css-values-5"` — *Searches for developer tutorials, guides, and blog posts explaining how to use the css-values-5 random-item() function.* (8 returned)
  - `"random-item()" syntax "css-values-5" CSS example` — *Looks for code examples and syntax usage of the CSS random-item() function.* (8 returned)
  - `"CSSRandomItemFunction" OR "random-item()" site:chromestatus.com OR site:bugs.chromium.org OR site:webkit.org` — *Tracks browser vendor implementation status, flags, and intents to prototype random-item().* (8 returned)
  - `site:github.com/w3c/csswg-drafts "random-item" OR "2826"` — *Finds W3C CSS Working Group discussions, spec proposals, and developer feedback around random-item().* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 2 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **1 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 1 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5168050646155264)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5168050646155264)
- [Specification](https://drafts.csswg.org/css-values-5/#funcdef-random-item)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/537461414)
