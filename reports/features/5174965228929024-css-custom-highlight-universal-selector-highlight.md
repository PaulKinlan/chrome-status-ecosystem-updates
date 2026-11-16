# CSS Custom Highlight Universal Selector ::highlight(\*)

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Introduces a universal selector for custom highlights, ::highlight(\*), which matches the highlight pseudo-elements of all custom highlights regardless of their name.   The \* argument contributes zero specificity, so its declarations act as a base style that rules naming a specific highlight override through the cascade.

### Motivation

Styling shared properties across custom highlights requires repeating the same declarations for every registered name. The CSSWG resolved to allow ::highlight(\*).

## Ecosystem Status

- **Momentum:** Moderate (+84 points since 2026-10-26; footprint 230 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The \`::highlight(\*)\` universal selector is a streamlined addition to the CSS Custom Highlight API, enabling developers to define baseline styles across all registered highlight layers without repeating named selector rules. Supported by a CSS Working Group resolution, the feature shipped in Chromium 158 with zero specificity for base rules. Engine alignment is solid across the board, with both WebKit and Gecko endorsing the proposal and WebKit already committing implementation work.

### Recommendations
- Actionable Advice: Development teams can begin using \`::highlight(\*)\` as a progressive enhancement to set baseline custom highlight properties, while retaining named \`::highlight(name)\` selectors for specific overrides. For legacy browsers lacking universal wildcard support, keeping fallback named selectors ensures complete baseline styling.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."
- Standards Activity (Mozilla): Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/WebKit/standards-positions/issues/728) [closed]
- **Mozilla:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/mozilla/standards-positions/issues/1460) [closed]

## 📰 Ecosystem Blogs & Articles

- [Custom Highlight Universal Selector ::highlight(\*) \| daily.dev](https://daily.dev/posts/custom-highlight-universal-selector-highlight--f416uv98z) *(daily.dev)*
  > The \*\*\`::highlight(\*)\` universal selector\*\* extends the CSS Custom Highlight API and CSS Pseudo-Elements Module Level 4 specifications \*\*Chromium / Chrome Release Announcements:\*\* Chromium shipped \`::highlight(\*)\` starting in \*\*Chrome 158\*\*
- [css-tricks.com](https://css-tricks.com/css-custom-highlight-api-early-look) *(css-tricks.com)*
  > \*\*Universal Target:\*\* Matches any custom highlight defined via JavaScript's \`CSS.highlights\` registry \*\*Elimination of Boilerplate:\*\* Developer tutorials (such as coverage on \*CSS-Tricks\*, \*daily.dev\*, and tech blogs) note that prior to \`::highlight(...
- [freecodecamp.org](https://www.freecodecamp.org/news/how-to-programmatically-highlight-text-with-the-css-custom-highlight-api) *(freecodecamp.org)*
  > \*\*Custom Highlight API Guides:\*\* MDN highlights how combining \`::highlight(\*)\` with specific custom selectors simplifies managing complex document states without adding wrapping HTML tags (\`&lt;span&gt;\`, \`&lt;mark&gt;\`)
- [plainenglish.io](https://javascript.plainenglish.io/css-native-highlight-the-hack-every-developer-should-know-a422dd2109d2) *(javascript.plainenglish.io)*
  > \*\*Performance & Theme Management:\*\* Articles highlight how \`::highlight(\*)\` interacts seamlessly with CSS custom properties (variables), allowing design systems to define global highlight themes across complex web applications effortlessly
- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed, 14 Oct 2026 07:43:05 -0700 C...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Thu, 13 Aug 2026 17:35:...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17732.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Seokho Song Wed, 14 Oct 2026 17:52:30 ...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Mike Taylor Mon, 19 Oct 2026 1...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17730.html) *(mail-archive.com)*
  > On Wednesday, October 14, 2026 ... a universal selector for custom highlights, ::highlight(\*), &gt; which &lt;strong&gt;matches the highlight pseudo-elements of all custom highlights &gt; regardless of their name&lt;/strong&gt;....
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17786.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; On Wednesday, October 14, ... a universal selector for custom highlights, ::highlight(\*), &gt;&gt;&gt;&gt; which &lt;strong&gt;matches the highlight pseudo-elements of all custom highlights &gt;&gt;&gt;&gt; regardless of their nam...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17779.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; On Wednesday, October 14, ... a universal selector for custom highlights, ::highlight(\*), &gt;&gt;&gt; which &lt;strong&gt;matches the highlight pseudo-elements of all custom highlights &gt;&gt;&gt; regardless of their name&lt;/strong&gt;....
- [Custom Highlight Universal Selector ::highlight(\*) \| Seokho’s blog](https://blog.seokho.dev/development/2026/10/20/CSS-Custom-Highlight-Universal-Selector.html) *(blog.seokho.dev · 2026-10-20T00:00:00)*
  > I recently added a universal selector for CSS custom highlights, ::highlight(\*), to the relevant CSS Specifications (the bulk of it is actually in CSS Pseudos not CSS Custom Highlights) and implemented it in Chromium. &lt;strong&gt;It will ship in Chrome 1...
- [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo) *(drafts.csswg.org)*
  > &lt;strong&gt;The specificity of a ::highlight() selector with a \* argument is zero&lt;/strong&gt;. See \[CSS-HIGHLIGHT-API-1\] for details. The highlight pseudo-elements do not necessarily fit into the element tree, and can arbitrarily cross element boundaries wi...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed, 14 Oct 2026 07:43:...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Thu, 13 Aug 2...
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17732.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Seokho Song Wed, 14 Oct 2026...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Mike Taylor Mon, 19 ...
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1312 · MarcelRaschke/wpt · GitHub](https://github.com/MarcelRaschke/wpt/pull/1312) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[1\] w3c/csswg-drafts#9091 Spec PR: w3c/csswg-drafts#14301 Intent to Prototype: https://groups.google.com/a/chromium.org/g/blink-dev/c/hEy4cr4iowU/m/ZW5l\_bikAwAJ Feature Entry: https://&lt;strong&gt;chromestatus.com/feature/5174965228929024&lt;/stron...

## 📚 Platform Documentation & Specifications

- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com)*
- [CSS custom highlight API - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Custom_highlight_API) *(developer.mozilla.org)*
- [github.com](https://github.com/web-platform-dx/web-features/issues/4242) *(github.com)*
- [highlight() CSS pseudo-element - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::highlight) *(developer.mozilla.org)*
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)*
- [\[pull\] master from web-platform-tests:master by pull\[bot\] · Pull Request #1312 · MarcelRaschke/wpt · GitHub](https://github.com/MarcelRaschke/wpt/pull/1312) *(github.com)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #1460 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1460) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 11 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5174965228929024" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" API` — *Core feature API query* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"pseudo-elements" OR "highlight(" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"::highlight(*)" "CSS Custom Highlight API" tutorial OR guide` — *Discovers developer guides, tutorials, and blog posts explaining the usage of the universal highlight selector.* (8 returned)
  - `"::highlight(*)" CSS specificity pseudo-element example` — *Searches for code snippets, CSS rules, and syntax usage involving ::highlight(\*) and specificity.* (8 returned)
  - `"::highlight(*)" site:chromestatus.com OR site:caniuse.com OR "intent to ship"` — *Tracks browser engine implementation progress, intent to ship notices, and support availability.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "::highlight(*)" OR "universal selector"` — *Finds CSS Working Group specification issues, resolutions, and standard discussions.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 7 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5174965228929024)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5174965228929024)
- [Specification](https://drafts.csswg.org/css-pseudo-4/#selectordef-highlight-highlight-name-selector)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/408003366)
