# Deprecate and stop firing events during subframe removal

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** In developer trial (Behind a flag)

## Overview

Stop synchronously firing pagehide, visibilitychange, and unload events when a subframe that has script access to an ancestor frame's DOM is removed from the DOM. Per the HTML Standard, destroying a child navigable on DOM removal does not fire these events, and firing them synchronously enables ancestor DOM re-entrancy during node removal.

### Motivation

We constantly have to face a stream of implementation/spec bugs related to events being fired on removal. Synchronous events on removal were already removed in the HTML standard for this reason. The motivation is to align with that and reduce that brittle part of the platform.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 40 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium is actively progressing through developer and deprecation trials to cease firing synchronous lifecycle events (\`pagehide\`, \`visibilitychange\`, and \`unload\`) during subframe DOM removal. This change aligns browser behavior with the WHATWG HTML Standard's child navigable teardown algorithm, eliminating dangerous DOM re-entrancy where subframe scripts mutate ancestor documents mid-detachment. The platform shift removes a legacy source of implementation bugs and engine crashes, standardizing silent frame detachment.

### Recommendations
- Actionable Advice: Web development teams should audit codebases to ensure iframe teardown logic does not rely on \`pagehide\` or \`unload\` firing synchronously upon \`element.remove()\`. Teams should refactor cleanup operations into explicit pre-removal function calls and test applications under Chromium's \`OmitSubframeDetachmentEventsOnRemoval\` flag.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [appspot.com](https://cr-status.appspot.com/feature/5754395122860032?gate=6596716794085376) *(cr-status.appspot.com)*
  > Here is a summary and discussion of the key announcements, specification details, and ecosystem developments surrounding the Web Platform feature: \*\*"Deprecate and stop firing events during subframe removal"\*\* Modern web browsers are updating how sub...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Chromestatus...
- [Chrome Platform Status](https://chromestatus.com/feature/5754395122860032/activity) *(chromestatus.com)*
  > Chrome Platform Status

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Ch...

## 📚 Platform Documentation & Specifications

- [Spec for iframe removal from the document doesn't match browser behavior · Issue #4611 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/4611) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 13 planned queries — **2 verified relevant**
  - `"chromestatus.com/feature/5754395122860032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (1 returned)
  - `"github.com/whatwg/html/issues/10194" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"gist.github.com/noamr/f80676a616444de7efb5be671692e919" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (1 returned)
  - `"html.spec.whatwg.org/multipage/document-sequences.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" API` — *Core feature API query* (2 returned)
  - `"Deprecate and stop firing events during subframe removal" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"re-entrancy" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (7 returned)
  - `"subframe removal" OR "iframe removal" "pagehide" OR "unload" deprecation` — *Articles and developer guides explaining the deprecation of unload and pagehide events when removing subframes.* (8 returned)
  - `"destroy a child navigable" "pagehide" OR "unload" OR "visibilitychange"` — *Technical specification details and code behavior around destroying a child navigable without firing synchronous lifecycle events.* (8 returned)
  - `"stop firing events during subframe removal" OR "Intent to Deprecate" "subframe removal"` — *Browser vendor Intent to Deprecate/Ship announcements and implementation tracking for subframe removal event changes.* (2 returned)
  - `site:github.com/whatwg/html/issues "10194" OR "subframe" "re-entrancy"` — *GitHub discussions and issue threads debating synchronous events and DOM re-entrancy during iframe removal.* (1 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **1 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 2 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 6 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5754395122860032)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5754395122860032)
- [Specification](https://html.spec.whatwg.org/multipage/document-sequences.html#destroy-a-child-navigable)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/552675453)
