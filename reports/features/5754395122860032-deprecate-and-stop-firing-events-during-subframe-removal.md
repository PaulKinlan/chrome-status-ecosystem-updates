# Deprecate and stop firing events during subframe removal

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** In developer trial (Behind a flag)

## Overview

Stop synchronously firing pagehide, visibilitychange, and unload events when a subframe that has script access to an ancestor frame's DOM is removed from the DOM. Per the HTML Standard, destroying a child navigable on DOM removal does not fire these events, and firing them synchronously enables ancestor DOM re-entrancy during node removal.

### Motivation

We constantly have to face a stream of implementation/spec bugs related to events being fired on removal. Synchronous events on removal were already removed in the HTML standard for this reason. The motivation is to align with that and reduce that brittle part of the platform.

## Ecosystem Status

- **Momentum:** Moderate (+80 points since 2026-11-09; footprint 120 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium is actively aligning with the WHATWG HTML Standard by deprecating synchronous \`pagehide\`, \`visibilitychange\`, and \`unload\` events when subframes are detached from the DOM, guarded behind the \`OmitSubframeDetachmentEventsOnRemoval\` feature flag. This shift addresses long-standing platform brittleness and DOM re-entrancy vulnerabilities during node removal, with Chrome compatibility studies showing negligible user-facing impact. Formal cross-browser consensus is currently pending while Chromium gathers empirical web-compat telemetry from developer trials.

### Recommendations
- Actionable Advice: Development teams should audit iframe teardown code and avoid depending on \`unload\` or \`pagehide\` listeners executing during \`iframe.remove()\` DOM operations. Teams should test application behavior with Chrome's \`OmitSubframeDetachmentEventsOnRemoval\` flag enabled and shift subframe cleanup logic to explicit JavaScript method invocations prior to DOM removal.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5754395122860032) *(cr-status.appspot.com)*
  > The Web Platform feature \*\*"Deprecate and stop firing events during subframe removal"\*\* (tracked in Chromium under the flag \`OmitSubframeDetachmentEventsOnRemoval\`) stops the browser from synchronously firing \`pagehide\`, \`visibilitychange\` (including...
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/c779921d6c0c1bd7a447f6f770cf15e013c8cc42%5E%21) *(chromium.googlesource.com)*
  > The Web Platform feature \*\*"Deprecate and stop firing events during subframe removal"\*\* (tracked in Chromium under the flag \`OmitSubframeDetachmentEventsOnRemoval\`) stops the browser from synchronously firing \`pagehide\`, \`visibilitychange\` (including...
- [Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](https://groups.google.com/a/chromium.org/g/blink-dev/c/Q-EjLk_ldZ8) *(groups.google.com)*
  > \*\*HTML Spec Alignment:\*\* Per the HTML Living Standard (\[#destroy-a-child-navigable\](https://html.spec.whatwg.org/#destroy-a-child-navigable)), destroying a child navigable when a DOM node is removed should silently drop the subframe without firing th...
- [Chrome 162 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/162) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome Platform Status\* & Chrome 162 Release Notes / Developer Docs \*\*Key Insights:\*\* Chromium engineers (led by Noam Rosenthal) officially registered the feature entry and submitted a Request for Deprecation Trial (spanning Chrome 162 t...
- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Mike...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Chromestatus...
- [Re: \[blink-dev\] Intent to deprecate and remove: Stop sending blur events on element removal](http://www.mail-archive.com/blink-dev@chromium.org/msg17358.html) *(mail-archive.com)*
  > I think this is still worth pursuing, alongside &lt;strong&gt;deprecating pagehide/visibilitychange event on iframe removal&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe re...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Ch...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-02 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0000.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/issues/10194`)*
  > &lt;strong&gt;https://github.com/whatwg/html/issues/10194 \[removal/deprecation\]&lt;/strong&gt; #9644 Proposal: Allow sites to target navigations at split tabs (1 by mfreed7)

## 📚 Platform Documentation & Specifications

- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-11-02 (public-html@w3.org from November 2026)](https://lists.w3.org/Archives/Public/public-html/2026Nov/0000.html) *(lists.w3.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Spec for iframe removal from the document doesn't match browser behavior · Issue #4611 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/4611) *(github.com)*
- [Destroying a child navigable should detach its subtree synchronously · Issue #12966 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12966) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 60 result(s) found across 13 planned queries — **10 verified relevant**
  - `"chromestatus.com/feature/5754395122860032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/whatwg/html/issues/10194" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"gist.github.com/noamr/f80676a616444de7efb5be671692e919" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"html.spec.whatwg.org/multipage/document-sequences.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" API` — *Core feature API query* (7 returned)
  - `"Deprecate and stop firing events during subframe removal" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"re-entrancy" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"subframe removal" OR "iframe removal" "pagehide" OR "unload" events deprecation` — *Developer blog posts and practical guides discussing the deprecation of synchronous pagehide, unload, and visibilitychange events during subframe removal.* (8 returned)
  - `"destroy a child navigable" "pagehide" OR "unload" iframe DOM removal` — *Technical specifications and standard algorithms defining child navigable destruction behavior during subframe DOM removal.* (8 returned)
  - `"stop firing events during subframe removal" OR "Intent to Deprecate" iframe pagehide` — *Browser implementation tracking, Chrome status entries, and vendor announcements regarding subframe removal event deprecation.* (8 returned)
  - `site:github.com/whatwg/html/issues "10194" OR "destroy a child navigable"` — *Web standards discussions and issue threads on WHATWG HTML repository analyzing ancestor DOM re-entrancy during node removal.* (2 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5754395122860032)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5754395122860032)
- [Specification](https://html.spec.whatwg.org/multipage/document-sequences.html#destroy-a-child-navigable)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/552675453)
