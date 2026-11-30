# Deprecate and stop firing events during subframe removal

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** In developer trial (Behind a flag)

## Overview

Stop synchronously firing pagehide, visibilitychange, and unload events when a subframe that has script access to an ancestor frame's DOM is removed from the DOM. Per the HTML Standard, destroying a child navigable on DOM removal does not fire these events, and firing them synchronously enables ancestor DOM re-entrancy during node removal.

### Motivation

We constantly have to face a stream of implementation/spec bugs related to events being fired on removal. Synchronous events on removal were already removed in the HTML standard for this reason. The motivation is to align with that and reduce that brittle part of the platform.

## Ecosystem Status

- **Momentum:** Moderate (+60 points since 2026-11-09; footprint 100 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Chromium is running a deprecation trial in Chrome 156 to stop synchronously firing pagehide, visibilitychange, and unload events when script-accessible subframes are removed from the DOM. This aligns engine behavior with the WHATWG HTML standard and resolves long-standing re-entrancy and architecture bugs caused by synchronous modification during node removal.

### Recommendations
- Actionable Advice: Development teams should audit applications for cleanup logic tied to pagehide, unload, or visibilitychange inside subframes, shifting toward explicit asynchronous teardown handshakes or modern primitives like fetchLater() for telemetry.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [gendn.dev](https://gendn.dev/llms.txt) *(gendn.dev)*
  > The Web Platform feature \*\*"Deprecate and stop firing events during subframe removal"\*\* (Chromium runtime flag: \`OmitSubframeDetachmentEventsOnRemoval\`) changes how browsers handle lifecycle events when subframes (\`&lt;iframe&gt;\`, \`&lt;frame&gt;\`, \`&lt;object&gt;\`, o...
- [Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](https://groups.google.com/a/chromium.org/g/blink-dev/c/Q-EjLk_ldZ8) *(groups.google.com)*
  > Historically, browsers synchronously fired \`pagehide\`, \`visibilitychange\` (and \`webkitvisibilitychange\`), and \`unload\` events inside a subframe when it was detached via methods like \`iframe.remove()\`, \`parentNode.removeChild()\`, or clearing a contain...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v156/deprecate-and-stop-firing-events-during-subframe-removal/reentrancy-hazard) *(chrome-platform-showcase.com)*
  > Historically, browsers synchronously fired \`pagehide\`, \`visibilitychange\` (and \`webkitvisibilitychange\`), and \`unload\` events inside a subframe when it was detached via methods like \`iframe.remove()\`, \`parentNode.removeChild()\`, or clearing a contain...
- [chromestatus.com](https://chromestatus.com/feature/5754395122860032/activity) *(chromestatus.com)*
  > Chromium launched Finch experiments (in Beta and 1% Stable) to confirm that suppressing these synchronous events causes no web-compatibility regressions in the wild before rolling it out broadly \*\*Replacing Implicit Teardown:\*\* Web developers are adv...
- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Mike...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Chromestatus...
- [\[Call for feedback\] Proposal to gradually skip unload events: already unreliable, top back/forward cache blocker, better alternatives available!](https://groups.google.com/a/chromium.org/g/blink-dev/c/oU1yt5cdGH8) *(groups.google.com · 2023-03-24T00:00:00)*
  > I will add more docs to our explainer but in brief you can listen for \`pagehide\` events and look at \`.persisted\` set to \`false\`. - &lt;strong&gt;If it&#x27;s set to \`false\`, then the subframe is being destroyed either as part of a main frame navigation or ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18046.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) Re: \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe re...
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal](http://www.mail-archive.com/blink-dev@chromium.org/msg18009.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5754395122860032`)*
  > \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Skip to site navigation (Press enter) \[blink-dev\] Request for Deprecation Trial: Deprecate and stop firing events during subframe removal Ch...

## 📚 Platform Documentation & Specifications

- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Weekly hardening 2026-11-08: demos for the 10 features that had none, critiques, and fixes for the bugs they found by PaulKinlan · Pull Request #28 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/28) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 56 result(s) found across 13 planned queries — **7 verified relevant**
  - `"chromestatus.com/feature/5754395122860032" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/whatwg/html/issues/10194" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"gist.github.com/noamr/f80676a616444de7efb5be671692e919" -site:gist.github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (3 returned)
  - `"html.spec.whatwg.org/multipage/document-sequences.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" API` — *Core feature API query* (6 returned)
  - `"Deprecate and stop firing events during subframe removal" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"re-entrancy" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"subframe removal" "unload" OR "pagehide" events deprecation` — *Search for blog posts and developer guides explaining why unload and pagehide events are no longer fired when removing an iframe or subframe.* (8 returned)
  - `"destroy a child navigable" "pagehide" OR "visibilitychange" OR "unload"` — *Search for technical spec references and API behavior code examples regarding child navigable destruction and lifecycle event suppression.* (8 returned)
  - `"Deprecate and stop firing events during subframe removal" OR "stop firing events during subframe"` — *Find official browser implementation announcements, Intent to Remove threads, and Chrome status updates regarding subframe event deprecation.* (7 returned)
  - `"iframe" "unload" OR "pagehide" re-entrancy "subframe removal" site:github.com OR site:bugs.chromium.org` — *Discover developer discussions, browser bug reports, and standard issue threads on DOM re-entrancy caused by synchronous events during subframe removal.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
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
