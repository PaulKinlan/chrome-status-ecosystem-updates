# Ship anchor-visible and anchor-valid, and deprecate the plural versions

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

The CSSWG resolved to rename \`anchors-valid\` --&gt; \`anchor-valid\` \[1\] and \`anchors-visible\` --&gt; \`anchor-visible\` \[2\]. To accomplish this, we'll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions. At a later date, we will remove the plural variants. This chromestatus is only about shipping the new versions, and deprecating the old ones (but not removing them).  \[1\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4180411971 \[2\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4390233490

### Motivation

CSSWG resolved to rename, and to maintain baseline status for anchor positioning, Chrome needs to ship the new names.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-11-02; footprint 200 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The CSS Working Group resolved to rename \`position-visibility\` keywords from plural forms (\`anchors-valid\`, \`anchors-visible\`) to singular keywords (\`anchor-valid\`, \`anchor-visible\`) to maintain consistency across the CSS Anchor Positioning specification. Browsers such as Chrome 157 and Safari 27 have adopted the singular syntax while retaining legacy plural aliases to avoid breaking existing web applications. Engine consensus is strong, reinforcing baseline interoperability as browsers transition to the updated spec standard.

### Recommendations
- Actionable Advice: Web development teams should update any existing anchor positioning styles to use \`anchor-valid\` and \`anchor-visible\`. Although browsers maintain backward-compatible aliases for legacy plural keywords, transitioning to the singular syntax now ensures future-proof adherence to the spec.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 95.1% · Edge 95.3% · Firefox 82.2% · Safari 92.3%; experimental: Chrome 97.4% · Edge 97.2% · Firefox 88.2% · Safari 92.9%
- **Chrome usage:** 0.1% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

## 📰 Ecosystem Blogs & Articles

- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GIJa0Rnq_XQ/m/UTos9WriCAAJ) *(groups.google.com)*
  > Browsers (starting with Chromium / Chrome) are shipping the singular variants (\`anchor-visible\`, \`anchor-valid\`) and mapping the existing plural versions as aliases Using aliases ensures zero immediate breaking changes for live web applications
- [position-visibility \| CSS-Tricks](https://css-tricks.com/almanac/properties/p/position-visibility) *(css-tricks.com)*
  > \*\*\`anchor-visible\`:\*\* Hides the anchored element (e.g., a tooltip or popover) if the anchor element itself completely overflows its scroll container or is obscured \*\*\`anchor-valid\`:\*\* Strongly hides the target element if any anchor references (\`posit...
- [stylescss.com](https://www.stylescss.com/v2-properties/position-visibility-en.php) *(stylescss.com)*
  > \*\*\`anchor-visible\`:\*\* Hides the anchored element (e.g., a tooltip or popover) if the anchor element itself completely overflows its scroll container or is obscured \*\*\`anchor-valid\`:\*\* Strongly hides the target element if any anchor references (\`posit...
- [youtube.com](https://www.youtube.com/watch?v=b8duTFBvH0o) *(youtube.com)*
  > Modern tooltips and dropdowns combine \`position-area\`, \`position-try-fallbacks\`, and \`position-visibility: anchor-visible\` to gracefully hide anchored popups when an anchor element is scrolled off-screen
- [youtube.com](https://www.youtube.com/watch?v=lXS2P3xtAUY) *(youtube.com)*
  > Transitioning to singular terms (\`anchor-valid\` / \`anchor-visible\`) makes keyword naming consistent across other anchor properties like \`anchor()\`, \`anchor-size()\`, \`anchor-name\`, \`anchor-scope\`, and \`position-anchor\`
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep 2026 10:26:13 -0700 Thanks Mas...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Sep 2026 07:48:03 -0700 On Monda...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Vlad...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Mason Freed ...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17543.html) *(mail-archive.com)*
  > To accomplish this, &lt;strong&gt;we&#x27;ll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17541.html) *(mail-archive.com)*
  > Contact emails &gt; \[email protected\] ... --&gt; anchor-visible . To accomplish this, we&#x27;ll &gt; &lt;strong&gt;rename the properties to the singular variants, and add aliases from the &gt; plural versions to the&lt;/strong&gt;…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > The CSSWG resolved to rename &lt;strong&gt;anchors-valid --&gt; anchor-valid&lt;/strong&gt; and &lt;strong&gt;anchors-visible --&gt; anchor-visible&lt;/strong&gt; .
- [blink-dev](https://www.mail-archive.com/blink-dev@chromium.org) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: &lt;strong&gt;Ship anchor-visible and anchor-valid, and deprecate the plural versions&lt;/strong&gt; Mason Freed
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)*
  > create compat risks. Shipping this value &lt;strong&gt;will improve interop&lt;/strong&gt; - WebKit · Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid ·…
- [CSS Anchor Positioning Is Baseline \| Wunderlandmedia](https://wunderlandmedia.com/css-anchor-positioning-replace-tooltip-library) *(wunderlandmedia.com · 2026-10-17T08:00:00)*
  > &lt;strong&gt;Safari 27 renamed it to anchor-valid and anchor-visible&lt;/strong&gt;, which Chrome and Firefox do not have. Use anchor-name and position-anchor in CSS.
- [Introducing the CSS anchor positioning API  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/anchor-positioning-api) *(developer.chrome.com)*
  > Note: This blog post covers the &lt;strong&gt;syntax&lt;/strong&gt; shipped in Chrome 125. Subsequently, the &lt;strong&gt;CSS&lt;/strong&gt; Working Group resolved two changes to the feature: renaming the…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Since that time, the value has been renamed to anchor-valid &lt;strong&gt;(see https://chromestatus.com/feature/5136123851571200)&lt;/strong&gt; and also better defined to be clear that only the default anchor…
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[emai...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep 2026 10:26:13 -0700 ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Sep 2026 07:48:03 -070...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural ver...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Ma...

## 📚 Platform Documentation & Specifications

- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [\[css-anchor-position\] Details on "anchors-valid" · Issue #10201 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10201) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 11 planned queries — **16 verified relevant**
  - `"chromestatus.com/feature/5136123851571200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-anchor-position-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" API` — *Core feature API query* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"anchors-valid" OR "anchor-valid" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"position-visibility" "anchor-visible" tutorial guide CSS anchor positioning` — *Searches for developer guides and blog posts explaining CSS anchor positioning visibility keywords.* (8 returned)
  - `"position-visibility" AND ("anchor-visible" OR "anchors-visible") CSS syntax` — *Finds code examples showing old plural versus new singular CSS syntax usage for anchor visibility.* (8 returned)
  - `"anchor-visible" "anchor-valid" ("intent to ship" OR deprecate) Chrome` — *Tracks Chrome browser intent to ship announcements, deprecation notices, and baseline compatibility status.* (8 returned)
  - `site:github.com/w3c/csswg-drafts 10201 OR "anchor-visible" "anchors-visible"` — *Discovers W3C CSS Working Group discussions and issues leading to the decision to rename the keywords.* (2 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "anchor-positioning", shared with 8 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "anchor-positioning": Chrome 95.1% passing (stable)*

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
