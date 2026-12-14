# Implement CSS random-item() function

> **Report Week:** 2026-W51 | **Milestone:** Chrome 161 | **Category:** Enabled by default

## Overview

Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag, reusing random()'s base-value infrastructure and spec at https://drafts.csswg.org/css-values-5/#funcdef-random-item.  Demo: https://static.januschka.com/i-537461414/

### Motivation

Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag, reusing random()'s base-value infrastructure and spec at https://drafts.csswg.org/css-values-5/#funcdef-random-item.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 335 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The CSS \`random-item()\` function expands native browser generative capabilities by allowing selection from discrete, non-numeric lists of arguments—such as keywords, colors, or font families—reusing the caching and scoping infrastructure established by \`random()\`. Standardized in CSS Values and Units Module Level 5, the feature builds on top of recently shipped numeric randomness to fill a key design-system capability gap. Chromium has introduced experimental support behind the \`CSSRandomItemFunction\` flag, while Firefox Gecko and WebKit Safari have assigned implementation tracking bugs.

### Recommendations
- Actionable Advice: Web development teams should experiment with \`random-item()\` behind feature flags in Chromium to prototype dynamic design features, but avoid shipping it as a required component in production today. Leverage progressive enhancement strategies \`@supports\` or build-time fallbacks until cross-browser implementation matures into stable releases.
- Shipping enabled by default in Chrome 161. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://img896-dot-cr-status.appspot.com/feature/5168050646155264) *(img896-dot-cr-status.appspot.com)*
  > The \*\*\`random-item()\`\*\* function is an arbitrary-substitution CSS function defined in the \*\*CSS Values and Units Module Level 5\*\* specification In Chromium, the feature is introduced behind the experimental runtime flag \*\*\`CSSRandomItemFunction\`\*\*
- [erikrunyon.com](https://erikrunyon.com/2025/10/css-random) *(erikrunyon.com)*
  > While the numeric \`random()\` function generates values across a continuous or stepped range (e.g., \`random(10px, 100px, 10px)\`), \`random-item()\` allows developers to choose one value at random from a discrete list of arguments (e.g., keywords, colors...
- [chromestatus.com](https://chromestatus.com/feature/5324559251275776) *(chromestatus.com)*
  > It leverages the existing base-value infrastructure and caching options created for \`random()\`, such as \`&lt;random-key&gt;\` identifiers and \`element-scoped\` controls to govern value synchronization across elements and properties
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| CSS-Tricks](https://css-tricks.com/css-random-function-polyfill) *(css-tricks.com)*
  > Discussed generative UI, controlled unpredictability, and the demand for picking items from arrays in pure CSS Authors previously had to mock \`random-item()\` by pairing \`random()\` numeric steps with custom CSS property indexing or container queries, ...
- [Experimenting with the new pure CSS random() function \| Polypane](https://polypane.app/blog/experimenting-with-the-new-pure-css-random-function) *(polypane.app)*
  > Explored generative CSS design, scoping random values per-element with \`element-scoped\`, and detailed why developers frequently run into walls with purely numeric \`random()\` Valkhof demonstrated simulated random choices and advocated for native \`rand...
- [swrice.com](https://swrice.com/css-random-function) *(swrice.com)*
  > Both articles reviewed native CSS randomness, noting that while numeric \`random()\` landed in stable browser builds, \`random-item()\` was the missing piece developers were waiting for to avoid convoluted combinations of \`random()\` + inline \`if()\` logic
- [netlify.app](https://alexanderburgos.netlify.app/blog/css-random-function-design-systems) *(alexanderburgos.netlify.app)*
  > Both articles reviewed native CSS randomness, noting that while numeric \`random()\` landed in stable browser builds, \`random-item()\` was the missing piece developers were waiting for to avoid convoluted combinations of \`random()\` + inline \`if()\` logic...
- [experiments — chrome platform showcase](https://chrome-platform-showcase.com/experiments) *(chrome-platform-showcase.com)*
  > \*\*Composability with \`if()\` and \`@property\`:\*\* Demos from the Chrome Showcase and developer experiments highlight testing suites pairing \`random-item()\` with registered custom properties and fallback strategies using the CSS \`if()\` function while bro...
- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40 -0800 \*Contact emails\* \[email...
- [Chrome 161 Release Notes - Chrome Platform Status](https://img536-dot-cr-status.appspot.com/release-notes/161) *(img536-dot-cr-status.appspot.com)*
  > &lt;strong&gt;Adds the css-values-5 random-item() arbitrary-substitution function behind the experimental CSSRandomItemFunction runtime flag&lt;/strong&gt;, reusing random()&#x27;s…
- [\[dev-platform\] Intent to Prototype: CSS random-item() substitution function](http://www.mail-archive.com/dev-platform@mozilla.org/msg01935.html) *(mail-archive.com)*
  > …as one of the three colors, using the element as the source of randomness. &lt;strong&gt;We intend to prototype an implementation of this function behind the layout.css.random-item.enabled pref&lt;/strong&gt;.
- [CSS math-random() in Production: Native Randomness Without JavaScript](https://www.sitepoint.com/css-mathrandom-in-production-native-randomness-without-javascript) *(sitepoint.com · 2026-05-10T09:49:59)*
  > The &lt;strong&gt;random-item&lt;/strong&gt;() &lt;strong&gt;function&lt;/strong&gt;, also part of the same specification, selects from a discrete list of values.
- [random() \| CSS-Tricks](https://css-tricks.com/almanac/functions/r/random) *(css-tricks.com · 2024-10-31T14:09:49)*
  > ISSUE 13 Since &lt;strong&gt;random-item&lt;/strong&gt;() is var()-like, we probably want to restrict it to only be usable in properties.
- [Let’s Use the Emergent CSS random() Function in all the Browsers - Small Articles](https://smallarticles.com/lets-use-the-emergent-css-random-function-in-all-the-browsers) *(smallarticles.com · 2026-09-03T16:39:08)*
  > If unpredictable user experiences are having a moment, it follows that &lt;strong&gt;CSS&lt;/strong&gt; will do its part to make randomized layouts easy to &lt;strong&gt;implement&lt;/strong&gt;.
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| daily.dev](https://daily.dev/posts/let-s-use-the-emergent-css-random-function-in-all-the-browsers-yi8ggjuka) *(daily.dev · 2026-09-13T19:59:16)*
  > &lt;strong&gt;Safari became the first browser to support the CSS random() spec, shipping it in late 2025&lt;/strong&gt; as part of an update focused on solving common…
- [Let’s Use the Emergent CSS random() Perform in all of the Browsers - The Dev News](https://thedevnews.com/lets-use-the-emergent-css-random-perform-in-all-of-the-browsers) *(thedevnews.com · 2026-09-11T03:31:30)*
  > …this simply, which is why the &lt;strong&gt;spec for the CSS values and models module mentions the random-item() perform&lt;/strong&gt;, though no browser at…
- [Native Random Values in CSS - DEV Community](https://dev.to/alvaromontoro/native-random-values-in-css-a7e) *(dev.to · 2026-02-26T17:07:20)*
  > The &lt;strong&gt;CSS&lt;/strong&gt; Working Group has published the Values and Units Module Level 5, which introduces native mechanisms for generating &lt;strong&gt;random&lt;/strong&gt; content…
- [Native Random Values in CSS - Alvaro Montoro](https://alvaromontoro.com/blog/68092/native-random-values-in-css) *(alvaromontoro.com · 2026-02-26T00:00:00)*
  > One important detail: in &lt;strong&gt;random-item&lt;/strong&gt;(), the sharing variable is not optional, it is required.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Prototype: Implement CSS random-item() function](http://www.mail-archive.com/blink-dev@chromium.org/msg18099.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5168050646155264`)*
  > \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Implement CSS random-item() function Helmut Januschka Tue, 01 Dec 2026 13:45:40 -0800 \*Contact emai...

## 📚 Platform Documentation & Specifications

- [CSS Values and Units Module Level 5](https://www.w3.org/TR/css-values-5) *(w3.org)*
- [random-item() CSS function - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-item) *(developer.mozilla.org)*
- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/14079) *(github.com)*
- [Weekly hardening 2026-11-29: random-item() reference + 5 MDN-shape upgrades by PaulKinlan · Pull Request #26 · PaulKinlan/gendn · GitHub](https://github.com/PaulKinlan/gendn/pull/26) *(github.com)*
- [Daily build 2026-11-28: CSS random-item() (v161) + three v160 demos verified natively, stacked on #41 by PaulKinlan · Pull Request #42 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/42) *(github.com)*
- [CSS WG Blog – Introducing CSS Values and Units Level 5!](https://www.w3.org/blog/CSS/2024/09/13/css-values-5-fpwd) *(w3.org)*
- [CSS \`random-item()\` · Issue #1403 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1403) *(github.com)*
- [Weekly hardening 2026-11-29: fix dropped telemetry, v143 menu bar on Chrome 158, 42 critiques (stacked on #42) by PaulKinlan · Pull Request #43 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/43) *(github.com)*
- [\[css-values-5\] Should it be possible to use \`random-item()\` as a registered property initial value? · Issue #14926 · w3c/csswg-drafts](https://github.com/w3c/csswg-drafts/issues/14926) *(github.com)*
- [\[css-values-5\] Require two or more random-item() s #8386](https://github.com/w3c/csswg-drafts/issues/8386) *(github.com)*
- [\[css-values-5\] Should random() and random-item() share indexing? · Issue #14330 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14330) *(github.com)*
- [\[values-5\] random-item() function argument grammar correction (typo?) by estelle · Pull Request #14878 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14878) *(github.com)*
- [\[css-values-5\] Minor problems on \`toggle()\` and \`random-\*()\` productions · Issue #8384 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/8384) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 12 planned queries — **26 verified relevant**
  - `"chromestatus.com/feature/5168050646155264" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"github.com/w3c/csswg-drafts/issues/2826" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"drafts.csswg.org/css-values-5" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Implement CSS random-item() function" API` — *Core feature API query* (6 returned)
  - `"Implement CSS random-item() function" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"drafts.csswg" OR "static.januschka" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Implement CSS random-item() function" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Implement CSS random-item() function" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"random-item()" CSS (tutorial OR guide OR "css-values-5")` — *Searches for web developer tutorials, blog posts, and practical guides introducing the new CSS random-item() function.* (8 returned)
  - `"random-item(" CSS (example OR syntax OR code)` — *Finds code samples, syntax demonstrations, and usage patterns of random-item() in CSS rules.* (8 returned)
  - `"CSSRandomItemFunction" OR "random-item()" ("Chrome Platform Status" OR Chromium OR "Intent to")` — *Discovers browser implementation updates, Intent to Prototype/Ship announcements, and runtime flag tracking.* (8 returned)
  - `"random-item" site:github.com/w3c/csswg-drafts OR site:github.com/whatwg` — *Locates standards discussions, spec issues, and developer debates within the CSS Working Group GitHub repository.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **3 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 7 result(s) found — **5 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 3 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5168050646155264)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5168050646155264)
- [Specification](https://drafts.csswg.org/css-values-5/#funcdef-random-item)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/537461414)
