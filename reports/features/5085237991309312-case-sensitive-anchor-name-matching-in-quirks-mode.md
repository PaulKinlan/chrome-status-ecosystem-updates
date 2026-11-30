# Case-sensitive anchor name matching in quirks mode

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Anchor name matching for fragment navigation will become case-sensitive in quirks mode, matching the behavior in standards mode. Previously, navigating to #Foo could match &lt;a name="foo"&gt; in quirks mode. This aligns Chromium with Safari, Firefox, and the HTML specification, which do not perform case-insensitive matching.

### Motivation

In quirks mode, Chromium performs case-insensitive anchor name matching for fragment navigation, while Safari and Firefox always use case-sensitive matching. This inconsistency creates an interop gap. Use counter data shows the case-insensitive fallback fires on ~0.0001% of page loads, confirming minimal compatibility risk.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 120 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** Chromium's implementation of case-sensitive anchor name matching in quirks mode resolves a long-standing interoperability gap in fragment navigation. By bringing Chromium into strict alignment with the HTML Living Standard algorithm for finding indicated elements, fragment navigations in quirks mode (\`BackCompat\`) no longer perform case-insensitive fallbacks like matching \`#Foo\` to \`&lt;a name="foo"&gt;\`. Chrome UseCounter telemetry confirmed that case-insensitive matching triggered on less than 0.00015% of page loads, indicating negligible web compatibility risk.

### Recommendations
- Actionable Advice: Development teams maintaining legacy web applications operating in quirks mode (without a modern \`&lt;!DOCTYPE&gt;\`) should verify that fragment URLs (\`href="#..."\`) match the exact letter case of target \`id\` or \`&lt;a name&gt;\` attributes. For enterprise sites experiencing unexpected deep-linking failures, engineers can audit anchor cases or temporarily rely on Chromium's \`CaseSensitiveAnchorMatching\` runtime flag during site remediation.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/case-sensitive-anchor-name-matching-in-quirks-mode/migration-auditor) *(chrome-platform-showcase.com)*
  > \*\*Previous Behavior:\*\* In quirks mode (\`BackCompat\`), navigating to a URL fragment such as \`#Foo\` in Chromium browsers would fall back to a case-insensitive match (e.g., matching \`&lt;a name="foo"&gt;\` or \`&lt;a id="foo"&gt;\`) if an exact case match wasn't found...
- [gendn.dev](http://gendn.dev/v160/case-sensitive-anchor-name-matching-in-quirks-mode/critique) *(gendn.dev)*
  > \*\*Browser Alignment:\*\* Shipped in \*\*Chrome 160\*\* (and Microsoft Edge 160) Points to the normative HTML Living Standard algorithm
- [appspot.com](https://img544-dot-cr-status.appspot.com/feature/5085237991309312/activity) *(img544-dot-cr-status.appspot.com)*
  > Both Safari and Firefox already performed case-sensitive anchor name matching regardless of document mode Telemetry (Chrome UseCounters) indicated case-insensitive fallback triggers occurred on ~0.0001% of page loads
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > \*\*Source:\*\* \*Chrome Platform Status & Chrome 160 Release Notes\* (Lead Engineers: Stephanie Zhang, Leo Lee / Microsoft)
- [googlesource.com](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/third_party/blink/renderer/platform/runtime_enabled_features.json5) *(chromium.googlesource.com)*
  > Confirms the inclusion of a runtime kill-switch flag (\`CaseSensitiveAnchorMatching\`) in Blink for enterprise or legacy web app rollbacks if needed
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v150/case-sensitive-anchor-name-matching-in-quirks-mode/conformance) *(chrome-platform-showcase.com)*
  > \*\*Source:\*\* \*Chrome Platform Showcase / Developer Audits\* Highlights how parallel DOM APIs—such as \`document.getElementsByName()\` and CSS ID selectors (\`querySelector('#id')\`)—were already strictly case-sensitive in quirks mode
- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestatus Tue, 20 Oct 2026 09:34:42 -...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;Anchor name matching for fragment navigation will become case-sensitive in quirks mode&lt;/strong&gt;, matching the behavior in standards mode. Previously, navigating to #Foo could match &lt;a name=&quot;foo&quot;&gt; in quirks mode. This aligns Ch...
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > &lt;strong&gt;Anchor name matching for fragment navigation will become case-sensitive in quirks mode, matching the behavior in standards mode&lt;/strong&gt;. Previously, navigating to #Foo could match &lt;a name=&quot;foo&quot;&gt; in quirks mode.
- [13335 – html page anchor not always working (case sensitive problem)](https://bugs.webkit.org/show_bug.cgi?id=13335) *(bugs.webkit.org · 2008-03-07T00:00:00)*
  > WebKit Bugzilla · Browse · Search+ · Log In · Top of Page · Format For Printing · Clone This Bug · Reports

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode](http://www.mail-archive.com/blink-dev@chromium.org/msg17803.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: Case-sensitive anchor name matching in quirks mode Chromestatus Tue, 20 Oct 2026 ...
- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com · 2026-11-09T08:06:34)* *(Cites: `https://chromestatus.com/feature/5085237991309312`)*
  > Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window...

## 📚 Platform Documentation & Specifications

- [Case-sensitive anchor name matching in quirks mode (Chrome) · Issue #53 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/53) *(github.com)*
- [80784 - WRMB: #top named anchor doesn't work of no &lt;a name="top"&gt; present](https://bugzilla.mozilla.org/show_bug.cgi?id=80784) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 63 result(s) found across 11 planned queries — **7 verified relevant**
  - `"chromestatus.com/feature/5085237991309312" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"html.spec.whatwg.org/multipage/browsing-the-web.html" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Case-sensitive anchor name matching in quirks mode" API` — *Core feature API query* (6 returned)
  - `"Case-sensitive anchor name matching in quirks mode" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"0.0001" OR "case-sensitive" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Case-sensitive anchor name matching in quirks mode" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Case-sensitive anchor name matching in quirks mode" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"quirks mode" "anchor name" OR "fragment navigation" case-sensitive` — *Developer guides and articles explaining case-sensitive anchor name matching changes in quirks mode.* (8 returned)
  - `"find a potential indicated element" "quirks mode" OR "case-sensitive"` — *HTML specification rules and web IDL algorithm references for fragment navigation indicated element matching.* (8 returned)
  - `"case-sensitive anchor name" OR "anchor name matching" quirks mode` — *Chromium intent to ship, web platform tests, and browser engine alignment trackers for anchor matching.* (4 returned)
  - `"quirks mode" "fragment navigation" case-insensitive site:github.com OR site:bugs.chromium.org` — *Community bug reports and spec discussions on case sensitivity inconsistencies in quirks mode fragment navigation.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5085237991309312)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5085237991309312)
- [Specification](https://html.spec.whatwg.org/multipage/browsing-the-web.html#find-a-potential-indicated-element)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/40829784)
