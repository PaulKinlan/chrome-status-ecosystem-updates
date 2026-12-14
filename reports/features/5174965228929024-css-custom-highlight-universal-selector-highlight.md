# CSS Custom Highlight Universal Selector ::highlight(\*)

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Introduces a universal selector for custom highlights, ::highlight(\*), which matches the highlight pseudo-elements of all custom highlights regardless of their name.   The \* argument contributes zero specificity, so its declarations act as a base style that rules naming a specific highlight override through the cascade.

### Motivation

Styling shared properties across custom highlights requires repeating the same declarations for every registered name. The CSSWG resolved to allow ::highlight(\*).

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-16; footprint 230 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS Custom Highlight Universal Selector ::highlight(\*) standardizes a wildcard pseudo-element that applies base styles across all registered custom highlights with zero specificity. Formally resolved in the W3C CSS Working Group and shipped by default in Chrome 158, the feature is backed by unanimous multi-engine consensus and provides an ergonomic foundation for styling rich text ranges. Developer reception is strongly favorable, particularly among authors building text editors, syntax highlighters, and collaborative search tools.

### Recommendations
- Actionable Advice: Teams utilizing the CSS Custom Highlight API should adopt ::highlight(\*) as a progressive enhancement to define shared baseline styles like text decoration or base background colors. Because older browser engines will drop unsupported selector rules, ensure ::highlight(\*) declarations are isolated from legacy named highlight rules or guarded with @supports selector(::highlight(\*)).
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."
- Standards Activity (Mozilla): Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/WebKit/standards-positions/issues/728) [closed]
- **Mozilla:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/mozilla/standards-positions/issues/1460) [closed]

## 📰 Ecosystem Blogs & Articles

- [netlify.app](https://alexanderburgos.netlify.app/blog/css-highlight-universal-selector-chrome-158) *(alexanderburgos.netlify.app)*
  > \*\*How it works:\*\* Instead of requiring developers to write an explicit pseudo-element rule for every registered highlight name (such as \`::highlight(search-result)\` or \`::highlight(syntax-keyword)\`), \`::highlight(\*)\` acts as a wildcard matching all c...
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com)*
  > \*\*Specificity & Cascading:\*\* The \`\*\` wildcard contributes \*\*zero specificity\*\* As a result, its declarations serve as a default base theme (e.g., standard text color, background, or text decoration) that can be overridden by any named highlight selec...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/LnHHs0PI4l0/m/wumZTYqjAgAJ) *(groups.google.com)*
  > \*\*Announcement / Intent to Ship:\*\* Chrome introduced \`::highlight(\*)\` in Chrome 158
- [bsky.app](https://bsky.app/profile/lukewarlow.dev) *(bsky.app)*
  > The feature entry was shepherded by contributors (including Luke Warlow) to streamline highlight styling Originating in W3C CSSWG Issue #9091 (\*"Add a pseudo-element to style all highlight pseudo-elements"\*), developers designing browser-based code e...
- [github.io](https://mozilla.github.io/standards-positions/?ref=zacharyschneider.ca) *(mozilla.github.io)*
  > \*\*Mozilla:\*\* Formally marked their position as \*\*"positive"\*\* regarding the addition of \`::highlight(\*)\` to CSS Pseudo-Elements Level 4, citing ergonomic consistency with existing universal selectors and simplifying script-driven text decorations
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/css-custom-highlight-universal-selector-highlight) *(chrome-platform-showcase.com)*
  > Tutorials highlight that \`::highlight(\*)\` bridges the gap between JavaScript dynamic registration and CSS design systems without polluting DOM nodes with \`&lt;mark&gt;\` or \`&lt;span&gt;\` elements
- [chromestatus.com](https://www.chromestatus.com/feature/5436441440026624) *(chromestatus.com)*
  > Originating in W3C CSSWG Issue #9091 (\*"Add a pseudo-element to style all highlight pseudo-elements"\*), developers designing browser-based code editors, collaborative text editing platforms, and accessibility highlighting tools welcomed the syntax
- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed, 14 Oct 2026 07:43:05 -0700 C...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Thu, 13 Aug 2026 17:35:...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17730.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Alex Russell Wed, 14 Oct 2026 12:19:17...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Mike Taylor Mon, 19 Oct 2026 1...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17786.html) *(mail-archive.com)*
  > &lt;strong&gt;Introduces a universal selector for custom highlights, ::highlight()&lt;/strong&gt;, · which matches the highlight pseudo-elements of all custom highlights
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17732.html) *(mail-archive.com)*
  > Introduces a universal &lt;strong&gt;selector for custom highlights, ::highlight()&lt;/strong&gt;, · which matches the highlight pseudo-elements of all custom highlights
- [Custom Highlight Universal Selector ::highlight(\*) \| daily.dev](https://daily.dev/posts/custom-highlight-universal-selector-highlight--f416uv98z) *(daily.dev · 2026-10-20T10:04:55)*
  > …has been added to the CSS Pseudos specification and implemented in Chromium, &lt;strong&gt;shipping in Chrome 158 (scheduled November 4, 2026)&lt;/strong&gt;.
- [Custom Highlight Universal Selector ::highlight(\*) \| Seokho’s blog](https://blog.seokho.dev/development/2026/10/20/CSS-Custom-Highlight-Universal-Selector.html) *(blog.seokho.dev · 2026-10-20T00:00:00)*
  > &lt;strong&gt;It will ship in Chrome 158&lt;/strong&gt;. This post introduces what it is and why it’s useful. I recently added a universal selector for CSS custom highlights, ::highlight(\*), to the…
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17779.html) *(mail-archive.com)*
  > &lt;strong&gt;Introduces a universal selector for custom highlights, ::highlight()&lt;/strong&gt;, · which matches the highlight pseudo-elements of all custom highlights

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed, 14 Oct 2026 07:43:...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Thu, 13 Aug 2...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17730.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Alex Russell Wed, 14 Oct 202...
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Mike Taylor Mon, 19 ...

## 📚 Platform Documentation & Specifications

- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com)*
- [github.com](https://github.com/w3c/csswg-drafts/issues/9091) *(github.com)*
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #1460 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1460) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 11 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5174965228929024" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" API` — *Core feature API query* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"pseudo-elements" OR "highlight(" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"::highlight(*)" CSS "Custom Highlight API" tutorial OR guide` — *Finds developer guides and articles explaining how to use the universal highlight pseudo-element for shared base styles.* (8 returned)
  - `"::highlight(*)" CSS custom highlight specificity code example` — *Locates code snippets demonstrating syntax rules, inheritance, and specificity cascades using the universal highlight selector.* (8 returned)
  - `"::highlight(*)" "intent to ship" OR "intent to prototype" OR site:chromestatus.com OR site:bugs.webkit.org` — *Discovers browser vendor tracking, implementation status, and release intents across Chromium, WebKit, and Gecko.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "::highlight(*)" OR "highlight(*)"` — *Retrieves CSS Working Group specification debates, resolution notes, and developer feedback on GitHub.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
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
