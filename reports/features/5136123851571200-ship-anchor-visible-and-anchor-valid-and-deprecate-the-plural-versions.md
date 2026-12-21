# Ship anchor-visible and anchor-valid, and deprecate the plural versions

> **Report Week:** 2026-W52 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

The CSSWG resolved to rename \`anchors-valid\` --&gt; \`anchor-valid\` \[1\] and \`anchors-visible\` --&gt; \`anchor-visible\` \[2\]. To accomplish this, we'll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions. At a later date, we will remove the plural variants. This chromestatus is only about shipping the new versions, and deprecating the old ones (but not removing them).  \[1\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4180411971 \[2\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4390233490

### Motivation

CSSWG resolved to rename, and to maintain baseline status for anchor positioning, Chrome needs to ship the new names.

## Ecosystem Status

- **Momentum:** Quiet (-30 points since 2026-11-16; footprint 250 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The CSS Working Group resolved to simplify the \`position-visibility\` keywords from plural (\`anchors-valid\`, \`anchors-visible\`) to singular (\`anchor-valid\`, \`anchor-visible\`), matching the singular naming convention used across the CSS Anchor Positioning specification. Chromium 157 and Edge 157 shipped the singular variants while retaining the plural forms as deprecated aliases to avoid breaking existing web applications. Web standard documentation platforms, including MDN Web Docs and Can I Use, have updated reference material to reflect the updated standard while noting alias deprecation.

### Recommendations
- Actionable Advice: Web development teams should immediately adopt \`anchor-valid\` and \`anchor-visible\` for all new CSS Anchor Positioning rules and audit existing codebases to replace plural keywords. While the alias fallback ensures zero immediate web compatibility breakage, authoring singular syntax ensures long-term specification compliance across modern browsers.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 96.3% · Edge 96.3% · Firefox 82.5% · Safari 92.7%; experimental: Chrome 97.2% · Edge 97.2% · Firefox 88.3% · Safari 93.7%
- **Chrome usage:** 0.11% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

## 📰 Ecosystem Blogs & Articles

- [chromestatus.com](https://chromestatus.com/feature/5136856479039488) *(chromestatus.com)*
  > To support this standard, browser engines—led by Chromium starting in Chrome 157—shipped the singular variants while maintaining alias support for the plural variants The spec clarification notes that because an element's position visibility logic pr...
- [caniuse.com](https://caniuse.com/wf-anchor-positioning-position-visibility-plurals) *(caniuse.com)*
  > The plural versions are officially deprecated and flagged for eventual removal once developers transition to the singular syntax This allows current web applications using plural values to function while browser documentation marks the plural syntax ...
- [Introducing the CSS anchor positioning API  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/anchor-positioning-api) *(developer.chrome.com)*
  > However, nearly all other properties in the spec use singular descriptors (e.g., \`anchor-name\`, \`position-anchor\`, \`anchor-scope\`) Developers building modern popovers, tooltips, or dynamic menus using \`position-visibility\` are encouraged to update th...
- [caniuse.com](https://caniuse.com/mdn-css_properties_position-visibility_anchor-valid) *(caniuse.com)*
  > Updates:\*\* \*\`position-visibility: anchor-valid\` / \`anchors-valid\` tables\*
- [Anchor positioning  \|  web.dev](https://web.dev/learn/css/anchor-positioning) *(web.dev)*
  > \*\*Impact on Web Developers:\*\* Developer resources and tutorials on web platforms (such as \`web.dev\` and \`CSS-Tricks\`) are updating code snippets to use \`anchor-visible\` and \`anchor-valid\`
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17543.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Mike...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Mason Freed ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Thu, 24 Sep 2026 17:07:07 -0700 Could you file a Moz...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)*
  > &gt; LGTM2 &gt; On 9/23/26 5:30 p.m., ... --&gt; \`&lt;strong&gt;anchor-visible&lt;/strong&gt;\` \[2\]. To accomplish this, we&#x27;ll &gt;&gt; rename the properties to the singular variants, and add aliases from the &gt;&gt; &lt;strong&gt;plural versions&lt;/strong&gt; to…
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17541.html) *(mail-archive.com)*
  > &gt; \*Contact emails\* &gt; \[email protected\] ... --&gt; \`&lt;strong&gt;anchor-visible&lt;/strong&gt;\` \[2\]. To accomplish this, we&#x27;ll &gt; rename the properties to the singular variants, and add aliases from the &gt; &lt;strong&gt;plural versions&lt;/strong&gt;…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > The CSSWG resolved to rename &lt;strong&gt;anchors-valid --&gt; anchor-valid&lt;/strong&gt; and &lt;strong&gt;anchors-visible --&gt; anchor-visible&lt;/strong&gt; .
- [blink-dev](https://www.mail-archive.com/blink-dev@chromium.org) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: &lt;strong&gt;Ship anchor-visible and anchor-valid, and deprecate the plural versions&lt;/strong&gt; Mason Freed
- ["anchor" \| Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/?search=anchor) *(caniuse.com)*
  > css property: position-visibility: anchor-visible · &lt;strong&gt;css property: position-visibility: anchors-valid&lt;/strong&gt;

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[emai...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17543.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural ver...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Ma...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Thu, 24 Sep 2026 17:07:07 -0700 Could you ...
- [\[Bug\]: Sidebar logs a Chrome deprecation warning for \`position-visibility: anchors-visible\` · Issue #38358 · storybookjs/storybook · GitHub](https://github.com/storybookjs/storybook/issues/38358) *(github.com · 2026-12-17T03:22:51)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[Bug\]: Sidebar logs a Chrome deprecation warning for \`position-visibility: anchors-visible\` · Issue #38358 · storybookjs/storybook · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in w...

## 📚 Platform Documentation & Specifications

- [position-visibility CSS property - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1457) *(github.com)*
- [\[Bug\]: Sidebar logs a Chrome deprecation warning for \`position-visibility: anchors-visible\` · Issue #38358 · storybookjs/storybook · GitHub](https://github.com/storybookjs/storybook/issues/38358) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [fix(foundations): anchor positioning is not Baseline yet; use the renamed position-visibility value by jdevalk · Pull Request #329 · jdevalk/specification.website · GitHub](https://github.com/jdevalk/specification.website/pull/329) *(github.com)*
- [Release merge\_pr\_63021 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/releases/tag/merge_pr_63021) *(github.com)*
- [\[css-anchor-position-1\] Initial value of position-visibility should be anchor-visible by tuankiet65 · Pull Request #75580 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/75580) *(github.com)*
- [\`position-visibility: anchor-{valid,visible}\`: add Firefox Nightly support by ddbeck · Pull Request #31099 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31099) *(github.com)*
- [Rename position-visibility:anchors-visible to anchor-visible by chromium-wpt-export-bot · Pull Request #63021 · web-platform-tests/wpt · GitHub](https://github.com/web-platform-tests/wpt/pull/63021) *(github.com)*
- [\[css-anchor-position\] Details on "anchors-valid" · Issue #10201 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10201) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 71 result(s) found across 11 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/5136123851571200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-anchor-position-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" API` — *Core feature API query* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"anchors-valid" OR "anchor-valid" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"position-visibility" ("anchor-visible" OR "anchors-visible") (tutorial OR guide OR "anchor positioning")` — *Discovers developer tutorials and explainers covering anchor positioning and visibility controls.* (8 returned)
  - `"position-visibility: anchor-visible" OR "position-visibility: anchor-valid" (site:codepen.io OR site:github.com)` — *Finds real-world CSS code examples and demos using the singular anchor-visible/anchor-valid property values.* (8 returned)
  - `"anchor-visible" "anchors-visible" ("Chrome" OR "deprecation" OR "Intent to Ship")` — *Tracks browser engine release notes, Intent to Ship announcements, and deprecation schedules.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "position-visibility" ("anchor-visible" OR "anchors-visible")` — *Surfaces CSS Working Group issue discussions and developer feedback regarding the property renaming.* (6 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "anchor-positioning", shared with 8 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "anchor-positioning": Chrome 96.3% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136123851571200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136123851571200)
- [Specification](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/526682332)
