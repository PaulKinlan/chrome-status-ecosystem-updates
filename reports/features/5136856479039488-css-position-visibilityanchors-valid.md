# CSS position-visibility:anchor{s}-valid

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

The \`anchors-valid\` value was implemented as part of https://crbug.com/329703412 but subsequently reverted, due to spec questions about the exact definition of the value. Since that time, the value has been renamed to \`anchor-valid\` (see https://chromestatus.com/feature/5136123851571200) and also better defined to be clear that only the default anchor matters, resolving a lot of ambiguity, and making this value shippable.

## Ecosystem Status

- **Momentum:** Quiet (-20 points since 2026-11-16; footprint 295 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The \`position-visibility: anchor-valid\` property (formerly the plural \`anchors-valid\`) resolves a critical edge case in CSS Anchor Positioning by strongly hiding anchored targets when their default anchor cannot be found or resolved in the DOM. Following W3C CSS Working Group resolutions that clarified the rule evaluates only the default anchor, the feature has achieved broad consensus and is shipping enabled by default in Chromium alongside existing WebKit support. With updated MDN documentation and positive engine positions, the feature stabilizes anchor positioning as an essential primitive for native floating UI.

### Recommendations
- Actionable Advice: Teams should adopt \`position-visibility: anchor-valid\` for popovers, tooltips, and floating menus using progressive enhancement and \`@supports (position-visibility: anchor-valid)\`. Authors should standardize immediately on the singular syntax rather than deprecated plural variants (\`anchors-valid\`) to future-proof stylesheets across modern browser releases.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Suggest positive...."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **Mozilla:** [\`position-visibility: anchor-valid\`](https://github.com/mozilla/standards-positions/issues/1457) [closed]

## Web-features Group

*group-level data: web-features [`anchor-positioning`](https://webstatus.dev/features/anchor-positioning), shared with 8 other ChromeStatus features*

- Share of tests passing in the web-features group `anchor-positioning` on [wpt.fyi](https://wpt.fyi/results?q=feature:anchor-positioning) (via webstatus.dev) — stable: Chrome 96.5% · Edge 96.5% · Firefox 82.7% · Safari 92.2%; experimental: Chrome 97.2% · Edge 97.4% · Firefox 100% · Safari 0%
- **Chrome usage:** 0.11% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/97))
- **Mozilla:** positive ([standards position](https://github.com/mozilla/standards-positions/issues/794))
- **WebKit:** support ([standards position](https://github.com/WebKit/standards-positions/issues/167))

## 📰 Ecosystem Blogs & Articles

- [position-visibility \| CSS-Tricks](https://css-tricks.com/almanac/properties/p/position-visibility) *(css-tricks.com)*
  > \*\*Initial Ambiguity & Reversion:\*\* The feature originally debuted in drafts as the plural \`anchors-valid\` (alongside \`anchors-visible\`) However, an element can theoretically reference multiple anchors across different inset properties via the \`anchor...
- [chromestatus.com](https://chromestatus.com/feature/5136123851571200) *(chromestatus.com)*
  > \*\*Initial Ambiguity & Reversion:\*\* The feature originally debuted in drafts as the plural \`anchors-valid\` (alongside \`anchors-visible\`) \*\*Clarification and Singular Renaming:\*\* The W3C CSS Working Group (CSSWG) resolved the ambiguity by specifying th...
- [Scoping and Visibility \| Anchor Positioning in Space](https://anchor-positioning-in-space.schalkneethling.com/parts/scoping-visibility) *(anchor-positioning-in-space.schalkneethling.com)*
  > \*\*Clarification and Singular Renaming:\*\* The W3C CSS Working Group (CSSWG) resolved the ambiguity by specifying that \*\*only the default anchor\*\* (defined via \`position-anchor\` or implicit anchoring like popovers) matters for this check \*\*Behavior:\*\* ...
- [caniuse.com](https://caniuse.com/wf-anchor-positioning-position-visibility-plurals) *(caniuse.com)*
  > Consequently, both \`anchors-valid\` and \`anchors-visible\` were renamed to singular keywords: \*\*\`anchor-valid\`\*\* and \*\*\`anchor-visible\`\*\* (with the plural variants retained as temporary aliases for backward compatibility)
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/2NYLp-Jcff0/m/Gv91XwvoCAAJ) *(groups.google.com)*
  > WebKit already supported this behavior, and Mozilla/Gecko recorded positive standardization consensus (Issue #1457)
- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17586.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mike Taylor Tue, 29 Sep 2026 15:13:57 -0700 LGTM3 On 9/29/26 10:26 a...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)*
  > Chromium Sign in
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17581.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep 2026 10:27:16 -0700 Oops, I me...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Thu, 24 Sep 2026 17:07:07 -0700 Could you file a Moz...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Sep 2026 07:48:03 -0700 On Monda...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17558.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Fri, 25 Sep 2026 13:24:19 -0700 On Fri, Sep 25, 2026 at ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17566.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Mon, 28 Sep 2026 11:32:48 -0700 \*&gt; Is this...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17556.html) *(mail-archive.com)*
  > &lt;strong&gt;This is new support for a value for position-visibility&lt;/strong&gt; so it should · not create compat risks. Shipping this value will improve interop - WebKit
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17557.html) *(mail-archive.com)*
  > &lt;strong&gt;The anchors-valid value was implemented as part&lt;/strong&gt; of · https://crbug.com/329703412 but subsequently reverted, due to spec
- [CSS Anchor Positioning Not Working? Causes and Fixes](https://cssdna.com/blog/css-anchor-positioning-not-working) *(cssdna.com · 2026-10-02T00:00:00)*
  > Old name in tutorials: &lt;strong&gt;position-visibility: anchors-valid&lt;/strong&gt;; Current name: position-visibility: anchor-valid
- [\[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17540.html) *(mail-archive.com)*
  > Specification https://drafts.csswg.org/css-anchor-position-1/#position-visibility Summary &lt;strong&gt;The CSSWG resolved to rename anchors-valid --&gt; anchor-valid and anchors-visible --&gt; anchor-visible&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17543.html) *(mail-archive.com)*
  > &lt;strong&gt;Will ship enabled for all users&lt;/strong&gt; · To accomplish this, we&#x27;ll rename the properties to the singular variants, and add aliases from the plural versions to the singular versions.
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17560.html) *(mail-archive.com)*
  > This is new support for a value for position-visibility so it should · not create compat risks. &lt;strong&gt;Shipping this value will improve interop - WebKit&lt;/strong&gt;
- [Implement position-visibility: anchor-valid \[333421963\] - Chromium](https://issues.chromium.org/issues/333421963) *(issues.chromium.org)*
  > Rename position-visibility:anchors-visible to anchor-visible &lt;strong&gt;The CSSWG renamed the position-visibility property values anchors-visible and anchors-valid to the singular anchor-visible and&lt;/strong&gt;…
- [anchors-valid and anchors-visible - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/anchor-positioning-position-visibility-plurals) *(web-platform-dx.github.io)*
  > The position-visibility: &lt;strong&gt;anchors-valid and position-visibility&lt;/strong&gt;: &lt;strong&gt;anchors-visible CSS&lt;/strong&gt; declarations are aliases for anchor-valid and anchor-visible.
- [Re: \[blink-dev\] Intent to Ship: Ship anchor-visible and anchor-valid, and deprecate the plural versions](http://www.mail-archive.com/blink-dev@chromium.org/msg17544.html) *(mail-archive.com)*
  > anchor-valid &lt;https://chromestatus.com/features#tags:anchor-valid&gt; · Skip to site navigation (Press enter) · Re: \[blink-dev\] &lt;strong&gt;Intent to Ship&lt;/strong&gt;: &lt;strong&gt;Ship anchor-visible and anchor-valid&lt;/strong&gt;, and…
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/CAM%3DNeDgQ_W7-2FxYgaXc4-r7-vuaq1rexfHn4w4YEEW-Cz0%2BSA%40mail.gmail.com) *(groups.google.com)*
  > Intent to Ship: CSS position-visibility:anchor{s}-valid Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: CSS position-visibility...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17542.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Wed, 23 Sep 2026 15:56:11 -0700 \*Contact emails\* \[emai...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17586.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mike Taylor Tue, 29 Sep 2026 15:13:57 -0700 LGTM3 On 9/29/...
- [\`anchor-visible\` and \`anchor-valid\` are missing \[526682332\] - Chromium](https://issues.chromium.org/issues/526682332) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17581.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Tue, 29 Sep 2026 10:27:16 -0700 ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17551.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Chris Harrelson Thu, 24 Sep 2026 17:07:07 -0700 Could you ...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17578.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Mason Freed' via blink-dev Tue, 29 Sep 2026 07:48:03 -070...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17558.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Mason Freed Fri, 25 Sep 2026 13:24:19 -0700 On Fri, Sep 25...
- [Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid](http://www.mail-archive.com/blink-dev@chromium.org/msg17566.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5136856479039488`)*
  > Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS position-visibility:anchor{s}-valid 'Dan Clark' via blink-dev Mon, 28 Sep 2026 11:32:48 -0700 ...

## 📚 Platform Documentation & Specifications

- [CSS Anchor Positioning Module Level 1](https://www.w3.org/TR/css-anchor-position-1) *(w3.org)*
- [position-visibility CSS property - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning/Using) *(developer.mozilla.org)*
- [\[css-anchor-position\] Details on "anchors-valid" · Issue #10201 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/10201) *(github.com)*
- [\[css-anchor-position-1\] position-visibility: anchor-valid should only check the default anchor by tuankiet65 · Pull Request #81824 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/81824) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 11 planned queries — **23 verified relevant**
  - `"chromestatus.com/feature/5136856479039488" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"drafts.csswg.org/css-anchor-position-1" -site:drafts.csswg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS position-visibility:anchor{s}-valid" API` — *Core feature API query* (7 returned)
  - `"CSS position-visibility:anchor{s}-valid" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"anchors-valid" OR "anchor-valid" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS position-visibility:anchor{s}-valid" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS position-visibility:anchor{s}-valid" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"position-visibility" ("anchor-valid" OR "anchors-valid") tutorial OR guide OR example` — *Find developer guides, practical tutorials, and introductory blog posts covering the anchor-valid value of position-visibility.* (8 returned)
  - `"position-visibility: anchor-valid" OR "position-visibility: anchors-valid" CSS anchor positioning` — *Locate real-world CSS code examples and syntax usage demonstrating anchor-valid in anchored element styling.* (8 returned)
  - `"position-visibility" "anchor-valid" ("intent to ship" OR chromestatus OR "Chrome" OR "WebKit" OR "Firefox")` — *Track browser vendor announcements, release notes, and intent-to-ship signals regarding position-visibility support.* (8 returned)
  - `site:github.com/w3c/csswg-drafts "position-visibility" ("anchor-valid" OR "anchors-valid")` — *Discover CSS Working Group specification debates, renaming discussions, and rationale behind changing anchors-valid to anchor-valid.* (3 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *newly*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "anchor-positioning", shared with 8 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "anchor-positioning": Chrome 96.5% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5136856479039488)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5136856479039488)
- [Specification](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)
- [Chromium Tracking Bug](https://crbug.com/333421963)
