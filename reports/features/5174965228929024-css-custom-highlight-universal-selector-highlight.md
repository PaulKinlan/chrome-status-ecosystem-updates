# CSS Custom Highlight Universal Selector ::highlight(\*)

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Introduces a universal selector for custom highlights, ::highlight(\*), which matches the highlight pseudo-elements of all custom highlights regardless of their name.   The \* argument contributes zero specificity, so its declarations act as a base style that rules naming a specific highlight override through the cascade.

### Motivation

Styling shared properties across custom highlights requires repeating the same declarations for every registered name. The CSSWG resolved to allow ::highlight(\*).

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-09; footprint 210 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The ::highlight(\*) universal selector extends the CSS Custom Highlight API by allowing developers to set global base styles across all registered highlights with zero specificity. Standardized in W3C CSS Pseudo-Elements Level 4 and shipping in Chrome 158, the feature enjoys strong multi-engine alignment across Chromium, WebKit, and Gecko. Developers view it as a major quality-of-life enhancement for building consistent design system defaults for search, spellcheck, and syntax highlights.

### Recommendations
- Actionable Advice: Teams leveraging the CSS Custom Highlight API should adopt ::highlight(\*) using progressive enhancement for global design system baselines. Because unsupporting or older browsers simply drop unrecognized pseudo-element rules, named highlight rules will continue to function as reliable fallbacks.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @nt1m: "This is implemented in WebKit: https://github.com/WebKit/WebKit/commit/5ed89fc0abf85e2613cd16c9c16ac66c6d64e17d..."
- Standards Activity (Mozilla): Latest discussion from @jnjaeschke: "Agreeing with @emilio, I think this is reasonable...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/WebKit/standards-positions/issues/728) [closed]
- **Mozilla:** [CSS Custom Highlight Universal Selector ::highlight(\*)](https://github.com/mozilla/standards-positions/issues/1460) [closed]

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v158/css-custom-highlight-universal-selector-highlight/start) *(chrome-platform-showcase.com)*
  > With \`::highlight(\*)\`, developers can define \*\*one base style\*\* that applies to \*\*all\*\* registered custom highlights \*\*Zero Specificity:\*\* The \`\*\` argument contributes \*\*zero specificity\*\*
- [Custom Highlight Universal Selector ::highlight(\*) \| daily.dev](https://daily.dev/posts/custom-highlight-universal-selector-highlight--f416uv98z) *(daily.dev)*
  > With \`::highlight(\*)\`, developers can define \*\*one base style\*\* that applies to \*\*all\*\* registered custom highlights \*\*Zero Specificity:\*\* The \`\*\` argument contributes \*\*zero specificity\*\*
- [netlify.app](https://alexanderburgos.netlify.app/blog/css-highlight-universal-selector-chrome-158) *(alexanderburgos.netlify.app)*
  > \*\*Base Layer/Fallback:\*\* \`::highlight(\*)\` serves as a global design system base or fallback Any named highlight rule (like \`::highlight(error)\`) automatically overrides properties set in \`::highlight(\*)\` through standard cascade order without requiri...
- [bsky.app](https://bsky.app/profile/seokho.dev) *(bsky.app)*
  > \*\*Context:\*\* Authored by Seokho Song (funded by Bloomberg and implemented via Igalia), the feature was added to the \*\*W3C CSS Pseudo-Elements Level 4\*\* spec and shipped in \*\*Chrome 158\*\* \*\*Core Discussion:\*\* Song’s announcement emphasizes reducing du...
- [chrome.com](https://developer.chrome.com/blog/new-in-devtools-december-2026) *(developer.chrome.com)*
  > \*\*DevTools Integration:\*\* \*"New in DevTools - December 2026"\* Details how the Chrome DevTools \*\*Styles\*\* tab officially supports \`::highlight(\*)\`, displaying universal custom highlight rules alongside named highlight declarations in the element inspe...
- [\[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17719.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Wed, 14 Oct 2026 07:43:05 -0700 C...
- [\[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17171.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: CSS Custom Highlight Universal Selector ::highlight(\*) Chromestatus Thu, 13 Aug 2026 17:35:...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17786.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) 'Dan Clark' via blink-dev Mon, 19 Oct ...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Mike Taylor Mon, 19 Oct 2026 1...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17730.html) *(mail-archive.com)*
  > As discussed at API OWNERS, it seems strange that we don&#x27;t have any developer interest for this. &lt;strong&gt;The CSSWG resolved to allow &gt; ::highlight()&lt;/strong&gt;.
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17732.html) *(mail-archive.com)*
  > Introduces a universal &lt;strong&gt;selector for custom highlights, ::highlight()&lt;/strong&gt;, · which matches the highlight pseudo-elements of all custom highlights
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
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com · 2026-09-30T07:20:33)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload ...
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Re...
- [\[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17786.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) 'Dan Clark' via blink-dev Mo...
- [Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*)](http://www.mail-archive.com/blink-dev@chromium.org/msg17797.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5174965228929024`)*
  > Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: CSS Custom Highlight Universal Selector ::highlight(\*) Mike Taylor Mon, 19 ...

## 📚 Platform Documentation & Specifications

- [CSS custom highlight API - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Custom_highlight_API) *(developer.mozilla.org)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #728 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/728) *(github.com)*
- [\[css-highlight-1\]\[css-pseudo-4\] Add ::highlight(\*) by DevSDK · Pull Request #14301 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/pull/14301) *(github.com)*
- [CSS Custom Highlight Universal Selector ::highlight(\*) · Issue #1460 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1460) *(github.com)*
- [CSS Custom Highlight Universal Selector \`::highlight(\*)\` · Issue #4242 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4242) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 11 planned queries — **13 verified relevant**
  - `"chromestatus.com/feature/5174965228929024" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-pseudo-4" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" API` — *Core feature API query* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"pseudo-elements" OR "highlight(" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS Custom Highlight Universal Selector ::highlight(*)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"::highlight(*)" "custom highlight" tutorial OR guide` — *Find blog posts and tutorials explaining how to use the CSS custom highlight universal selector.* (8 returned)
  - `"::highlight(*)" CSS syntax code example` — *Search for practical CSS code snippets demonstrating usage of the ::highlight(\*) pseudo-element.* (8 returned)
  - `"::highlight(*)" "intent to ship" OR chromestatus OR webkit` — *Track browser implementation status and intent to ship announcements for the universal highlight selector.* (8 returned)
  - `"::highlight(*)" site:github.com/w3c/csswg-drafts OR site:w3.org` — *Discover CSSWG spec discussions and standards feedback regarding universal highlight pseudo-element selection.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 6 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 1 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 4 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5174965228929024)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5174965228929024)
- [Specification](https://drafts.csswg.org/css-pseudo-4/#selectordef-highlight-highlight-name-selector)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/408003366)
