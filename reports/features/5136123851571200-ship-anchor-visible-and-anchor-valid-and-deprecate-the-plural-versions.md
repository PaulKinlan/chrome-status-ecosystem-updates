# Ship anchor-visible and anchor-valid, and deprecate the plural versions

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

The CSSWG resolved to rename \`anchors-valid\` --&gt; \`anchor-valid\` \[1\] and \`anchors-visible\` --&gt; \`anchor-visible\` \[2\]. To accomplish this, we'll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions. At a later date, we will remove the plural variants. This chromestatus is only about shipping the new versions, and deprecating the old ones (but not removing them).  \[1\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4180411971 \[2\] https://github.com/w3c/csswg-drafts/issues/10201#issuecomment-4390233490

### Motivation

CSSWG resolved to rename, and to maintain baseline status for anchor positioning, Chrome needs to ship the new names.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-10-19; footprint 280 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The CSS Working Group (CSSWG) resolved to rename the \`position-visibility\` property values from their legacy plural forms (\`anchors-valid\` and \`anchors-visible\`) to singular forms (\`anchor-valid\` and \`anchor-visible\`). This change reflects that visibility evaluations operate relative to a single default anchor element rather than multiple targets. Chromium is shipping the singular variants natively while maintaining backwards-compatible aliases for the deprecated plural forms to ensure a smooth ecosystem migration.

### Recommendations
- Actionable Advice: Development teams using CSS Anchor Positioning should transition their stylesheets to \`position-visibility: anchor-valid\` and \`position-visibility: anchor-visible\` immediately. Relying on the aliased plural variants should be avoided in new code to prevent future deprecation breakage.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 95.6% · Edge 95.4% · Firefox 83% · Safari 92.9%; experimental: Chrome 96.9% · Edge 96.6% · Firefox 85.9% · Safari 93.5%
- **Chrome usage:** 0.097% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

## 📰 Ecosystem Blogs & Articles

- [github.io](https://web-platform-dx.github.io/web-features-explorer/features/anchor-positioning-position-visibility-plurals) *(web-platform-dx.github.io)*
  > The CSS Working Group (CSSWG) resolved to rename the \`position-visibility\` property values from their original plural forms (\`anchors-valid\` and \`anchors-visible\`) to singular forms (\`anchor-valid\` and \`anchor-visible\`)
- [chromestatus.com](https://chromestatus.com/feature/5136856479039488) *(chromestatus.com)*
  > \*\*Rationale:\*\* The singular naming convention better reflects the specification mechanics, as these visibility rules evaluate positioning relative to a single primary target/default anchor element Mozilla formally supported the CSSWG resolution to ad...
- [caniuse.com](https://caniuse.com/wf-anchor-positioning-position-visibility-plurals) *(caniuse.com)*
  > \*\*Rationale:\*\* The singular naming convention better reflects the specification mechanics, as these visibility rules evaluate positioning relative to a single primary target/default anchor element \*Can I Use\* updated its feature tables to mark \`ancho...
- [The CSS anchor positioning API  \|  CSS and UI  \|  Chrome for Developers](https://developer.chrome.com/docs/css-ui/anchor-positioning-api) *(developer.chrome.com)*
  > In updated tutorials on \*Chrome for Developers\* (authored by developer advocates like Una Kravets), references to handling subscroller visibility and fallback anchors highlight \`position-visibility: anchor-visible\` These guides explain how \`anchor-vi...
- [Introducing the CSS anchor positioning API  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/anchor-positioning-api) *(developer.chrome.com)*
  > In updated tutorials on \*Chrome for Developers\* (authored by developer advocates like Una Kravets), references to handling subscroller visibility and fallback anchors highlight \`position-visibility: anchor-visible\`
- [keyholesoftware.com](https://keyholesoftware.com/navigating-css-anchor-positioning) *(keyholesoftware.com)*
  > These guides explain how \`anchor-visible\` strongly hides an anchored element (such as a tooltip or dropdown) once its reference anchor scrolls completely out of view In-depth guides covering CSS Anchor Positioning (such as CSS-Tricks' \`position-visib...
- [position-visibility \| CSS-Tricks](https://css-tricks.com/almanac/properties/p/position-visibility) *(css-tricks.com)*
  > \`anchor-valid\`: Strongly hides the anchored element if its \`position-anchor\` fails to resolve to a valid anchor element in the DOM In-depth guides covering CSS Anchor Positioning (such as CSS-Tricks' \`position-visibility\` breakdown) highlight how \`po...
- [caniuse.com](https://caniuse.com/mdn-css_properties_position-visibility_anchor-valid) *(caniuse.com)*
  > \*Can I Use\* updated its feature tables to mark \`anchors-valid\` and \`anchors-visible\` with a \*Deprecated\* flag, directing developers toward \`anchor-valid\` and \`anchor-visible\` for modern baseline compliance
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Sep 2026 07:48:03 -0700 On Monda...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep 2026 10:26:13 -0700 Thanks Mas...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Vlad...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Mason Freed ...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17543.html) *(mail-archive.com)*
  > On Wed, Sep 23, 2026, 2:12 PM Mason ... \`anchors-visible\` --&gt; \`anchor-visible\` \[2\]. To accomplish this, we&#x27;ll &lt;strong&gt;rename the properties to the singular variants, and add aliases from the plural versions to the singular versions&lt;/strong&gt;.....
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17541.html) *(mail-archive.com)*
  > &gt; \*Contact emails\* &gt; \[email protected\] ... --&gt; \`anchor-visible\` \[2\]. To accomplish this, we&#x27;ll &gt; &lt;strong&gt;rename the properties to the singular variants, and add aliases from the &gt; plural versions to the singular versions&lt;/strong&gt;....
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > The CSSWG resolved to rename anchors-valid --&gt; anchor-valid \[1\] and anchors-visible --&gt; anchor-visible \[2\]. To accomplish this, we&#x27;ll &lt;strong&gt;rename the properties to the singular variants, and add aliases from the plural versions to the s...
- [Search Conversations](https://groups.google.com/a/chromium.org/g/blink-dev/search?q=Intent+to+Ship) *(groups.google.com)*
  > Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid · Chris Harrelson Thu, 24 Sep 2026 17:07:07 -0700 · Could you file a Mozilla standards request? On Wed, Sep 23, 2026 at 3:56 PM Mason Free...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17558.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Gecko\*: No signal &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*WebKit\*: Shipped/Shipping &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Web developers\*: No signals &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Other signals\*: &gt;&gt;&gt;&gt; &gt;&...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17557.html) *(mail-archive.com)*
  > My thought is that, because Firefox doesn&#x27;t ship anchor-valid yet, it seems helpful to just file the positions request to encourage interop on this subfeature. Especially since this feature came a bit later than the others due to additional spec...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17581.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; \*Gecko\*: No signal &gt;&gt; &gt;&gt; \*WebKit\*: Shipped/Shipping &gt;&gt; &gt;&gt; \*Web developers\*: No signals &gt;&gt; &gt;&gt; \*Other signals\*: &gt;&gt; &gt;&gt; \*WebView application risks\* &gt;&gt; &gt;&gt; Does this intent depre...
- [position-visibility CSS property - CSS \| MDN](https://developer-mozilla-org.translate.goog/en-US/docs/Web/CSS/Reference/Properties/position-visibility?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(developer-mozilla-org.translate.goog)*
  > ... /\* Single values \*/ &lt;strong&gt;position-visibility: always; position-visibility: anchors-valid; position-visibility: anchors-visible; position-visibility: no-overflow;&lt;/strong&gt; /\* Global values \*/ position-visibility: inherit; position-visibility: i...
- [position-visibility - CSS: Cascading Style Sheets \| MDN](https://developer-mozilla-org.translate.goog/en-US/docs/Web/CSS/position-visibility?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(developer-mozilla-org.translate.goog)*
  > ... /\* Single values \*/ &lt;strong&gt;position-visibility: always; position-visibility: anchors-visible; position-visibility: no-overflow;&lt;/strong&gt; /\* Global values \*/ position-visibility: inherit; position-visibility: initial; position-visibility: revert;...
- [CSS Anchor Positioning: Replace Floating UI \| Whoooop Ltd](https://whoooop.co.uk/blog/css-anchor-positioning) *(whoooop.co.uk · 2026-08-25T19:29:08)*
  > position-visibility is still moving. &lt;strong&gt;Chrome, Firefox and Safari 26.2 all take always, anchors-visible and no-overflow, but anchors-valid is Firefox and Safari only, and Safari 27&lt;/strong&gt; renames both of those to the singular anchor-valid and...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[emai...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Sep 2026 07:48:03 -070...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17580.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep 2026 10:26:13 -0700 ...
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural ver...
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136123851571200`)*
  > \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions Ma...
- [csswg-drafts/css-anchor-position-1/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-anchor-position-1/Overview.bs) *(github.com)* *(Cites: `https://drafts.csswg.org/css-anchor-position-1/#position-visibility`)*
  > csswg-drafts/css-anchor-position-1/Overview.bs at main · w3c/csswg-drafts · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/mdn/browser-compat-data/issues/29950) *(github.com)*
- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1457) *(github.com)*
- [csswg-drafts/css-anchor-position-1/Overview.bs at main · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/blob/main/css-anchor-position-1/Overview.bs) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 73 result(s) found across 11 planned queries — **21 verified relevant**
  - `"chromestatus.com/feature/5136123851571200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-anchor-position-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" API` — *Core feature API query* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"anchors-valid" OR "anchor-valid" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Ship anchor-visible and anchor-valid, and deprecate the plural versions" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"anchor-visible" OR "anchor-valid" "CSS anchor positioning" tutorial guide` — *Find blog posts and developer guides explaining the updated singular anchor visibility names in CSS Anchor Positioning.* (8 returned)
  - `position-visibility "anchor-visible" OR "anchors-visible" css syntax` — *Locate code examples and syntax details for position-visibility using anchor-visible and its deprecated plural variant.* (8 returned)
  - `"anchor-visible" "anchors-visible" site:github.com/w3c/csswg-drafts OR site:issues.chromium.org` — *Search for CSSWG spec discussions and Chromium issue tracker threads regarding the property renaming.* (6 returned)
  - `"anchor-visible" OR "anchor-valid" "CSS Anchor Positioning" baseline OR chrome release` — *Track browser adoption, Web Platform Baseline status, and Chrome release announcements for the singular anchor properties.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 12 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "anchor-positioning", shared with 8 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "anchor-positioning": Chrome 95.6% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136123851571200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136123851571200)
- [Specification](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/526682332)
