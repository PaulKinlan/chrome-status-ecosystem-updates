# Regular Expression Buffer Boundaries

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

A TC39 proposal introducing \`\\A\`, \`\\z\` and \`\\Z\` character escapes to Unicode-mode regular expressions as synonyms for \`(?-m:^)\`, \`(?-m:$)\` and \`(?=(?:\\r\\n\|\\n\|\\r\|\\u2028\|\\u2029)?(?-m:$))\`, respectively.

## Ecosystem Status

- **Momentum:** Moderate (+50 points since 2026-11-09; footprint 260 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The Regular Expression Buffer Boundaries TC39 proposal introduces \`\\A\`, \`\\z\`, and \`\\Z\` assertions to Unicode-mode regular expressions, filling a long-standing JavaScript regex limitation when matching absolute string boundaries alongside multiline (\`m\`) flag rules. The feature enjoys strong cross-engine momentum, having enabled by default in Chrome while actively progressing through Mozilla Gecko and Safari Technology Preview builds. Developers welcome the addition for bringing ECMAScript regular expressions into parity with backend languages like Python, Ruby, and C#.

### Recommendations
- Actionable Advice: Development teams can begin using \`\\A\`, \`\\z\`, and \`\\Z\` in modern Node.js and Chromium targets, making sure regular expressions explicitly use the \`u\` or \`v\` Unicode flag. For broad cross-browser production code, teams should maintain fallback logic or regex polyfilling until stable Firefox and Safari updates complete rollout.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [itnext.io](https://itnext.io/engine-inside-engine-how-javascript-really-executes-regular-expressions-23fcd6f6aa6b) *(itnext.io)*
  > Previously in JavaScript, when multiline mode (\`m\`) was enabled, \`^\` and \`$\` switched from matching string boundaries to matching line boundaries If a developer needed to match both line boundaries and the absolute start/end of the string within the ...
- [Feature: Buffer Boundaries \| regexp-features](https://rbuckton.github.io/regexp-features/features/buffer-boundaries.html) *(rbuckton.github.io)*
  > NET, and Python Developers frequently port regular expressions from back-end languages (such as Python, Ruby, or C#), where \`\\A\` and \`\\z\` are standard
- [webkit.org](https://webkit.org/blog/18194/release-notes-for-safari-technology-preview-251) *(webkit.org)*
  > \*\*Resource:\*\* \*WebKit — Release Notes for Safari Technology Preview 251\* \*\*Discussion:\*\* WebKit announced experimental support for the TC39 RegExp Buffer Boundaries proposal in Safari Technology Preview
- [nodejs.org](https://nodejs.org/en/blog/release/v27.0.0-alpha.0.0.0) *(nodejs.org)*
  > \*\*Resource:\*\* \*Node.js Release Announcements / Tech Reports\* \*\*Discussion:\*\* Coverage of Node.js 27 Alpha / V8 15.6 updates notes that the feature is available under the V8 runtime flag \`--js-regexp-buffer-boundaries\`
- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 04:14:10 -0800 Hi, Thanks for t...
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:54:55 -0800 \*&gt; Will this fea...
- [Tracking bug: Regular Expression Buffer Boundaries for ECMAScript \[517575874\] - Chromium](https://issues.chromium.org/issues/517575874) *(issues.chromium.org)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:38:02 -0800 LGTM2 /Daniel On 20...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18042.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Vladimir Levin Wed, 18 Nov 2026 07:42:45 -0800 LGTM3 On Monday, No...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18022.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Mike Taylor Mon, 16 Nov 2026 04:14:42 -0800 Thanks - LGTM1 On 11/1...
- [\[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/dev-platform@mozilla.org/msg01913.html) *(mail-archive.com)*
  > \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries 'Daniel Minor' via \[email&#160;protected\] Wed, 2...
- [113th Meeting of TC39 - HackMD](https://hackmd.io/@tc39-chairs/Sk6AqpkUWe) *(hackmd.io)*
  > k (15 minutes) ### 11:45–13:00 ...edarray-concat) for Stage 2 (\[slides\](https://github.com/tc39/proposal-typedarray-concat/blob/tc39-plenary-march-2026/slides-export.pdf)) (30m, James M Snell) - ⌛️ \[RegExp Buffer Boundaries\](https://github.com/tc39/p...
- [\[1003.1(2024)/Issue8 0001919\]: Add \\A and \\z to regular expressions (at least EREs)](https://www.mail-archive.com/austin-group-l@opengroup.org/msg13774.html) *(mail-archive.com)*
  > Some use \\z as end-of-string and don&#x27;t assign a meaning to \\Z. This includes RE2 &lt;https://github.com/google/re2/wiki/Syntax&gt; widely used by Go and Rust crate regex widely used by Rust. JavaScript doesn&#x27;t currently support \\A and \\z, b...
- [{ "javascript": { "regular\_expressions": { "backreference": {](https://raw.githubusercontent.com/mdn/browser-compat-data/main/javascript/regular_expressions.json) *(raw.githubusercontent.com)*
  > erence/Regular\_expressions/Bac... &quot;\_\_compat&quot;: { &quot;description&quot;: &quot;Buffer boundary assertion: \`\\\\A\`, \`\\\\z\`, \`\\\\Z\`&quot;, &quot;spec\_url&quot;: &quot;&lt;strong&gt;https://tc39.es/proposal-regexp-buffer-boundaries/#sec-patterns&lt;/strong...
- [proposal-regexp-buffer-boundaries: An HTML repository from Ecma TC39 - Ecma TC39](https://43.135.153.188/tc39/proposal-regexp-buffer-boundaries) *(43.135.153.188)*
  > &lt;strong&gt;This proposal seeks to introduce \\A and \\z character escapes to Unicode-mode regular expressions as synonyms for ^ and $ that are not affected by the m (multiline) flag&lt;/strong&gt;.
- [Correctly Using Regular Expressions for Secure Input Validation - Rationale \| OpenSSF Best Practices Working Group](https://best.openssf.org/Correctly-Using-Regular-Expressions-Rationale.html) *(best.openssf.org)*
  > The proposal “Regular Expression Buffer Boundaries for ECMAScript” seeks to “&lt;strong&gt;introduce \\A and \\z character escapes to Unicode-mode regular expressions as synonyms for ^ and $ that are not affected by the m (multiline) flag&lt;/strong&gt;.”
- [rbuckton/proposal-regexp-buffer-boundaries: Regular Expression Buffer Boundaries for ECMAScript](https://gitee.com/mirrors_rbuckton/proposal-regexp-buffer-boundaries) *(gitee.com)*
  > rbuckton/proposal-regexp-buffer-boundaries: Regular Expression Buffer Boundaries for ECMAScript

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact emails \[email&#160;...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 04:14:10 -0800 Hi, Th...
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:54:55 -0800 \*&gt; Wil...
- [Tracking bug: Regular Expression Buffer Boundaries for ECMAScript \[517575874\] - Chromium](https://issues.chromium.org/issues/517575874) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Chromium Sign in
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:38:02 -0800 LGTM2 /Da...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18042.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Vladimir Levin Wed, 18 Nov 2026 07:42:45 -0800 LGTM3 On ...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18022.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Mike Taylor Mon, 16 Nov 2026 04:14:42 -0800 Thanks - LGT...
- [\[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/dev-platform@mozilla.org/msg01913.html) *(mail-archive.com)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries 'Daniel Minor' via \[email&#160;protect...
- [113th Meeting of TC39 - HackMD](https://hackmd.io/@tc39-chairs/Sk6AqpkUWe) *(hackmd.io)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > k (15 minutes) ### 11:45–13:00 ...edarray-concat) for Stage 2 (\[slides\](https://github.com/tc39/proposal-typedarray-concat/blob/tc39-plenary-march-2026/slides-export.pdf)) (30m, James M Snell) - ⌛️ \[RegExp Buffer Boundaries\](https://github....
- [\[1003.1(2024)/Issue8 0001919\]: Add \\A and \\z to regular expressions (at least EREs)](https://www.mail-archive.com/austin-group-l@opengroup.org/msg13774.html) *(mail-archive.com)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > Some use \\z as end-of-string and don&#x27;t assign a meaning to \\Z. This includes RE2 &lt;https://github.com/google/re2/wiki/Syntax&gt; widely used by Go and Rust crate regex widely used by Rust. JavaScript doesn&#x27;t currently support \\A...
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > babel:support-buffer-boundariesbabel/regjsparser:support-buffer-boundariesCopy head branch name to clipboard ... In this PR we support the Stage 3 proposal https://&lt;strong&gt;tc39.es/proposal-regexp-buffer-boundaries&lt;/strong&gt;/. This PR is base...
- [{ "javascript": { "regular\_expressions": { "backreference": {](https://raw.githubusercontent.com/mdn/browser-compat-data/main/javascript/regular_expressions.json) *(raw.githubusercontent.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > erence/Regular\_expressions/Bac... &quot;\_\_compat&quot;: { &quot;description&quot;: &quot;Buffer boundary assertion: \`\\\\A\`, \`\\\\z\`, \`\\\\Z\`&quot;, &quot;spec\_url&quot;: &quot;&lt;strong&gt;https://tc39.es/proposal-regexp-buffer-boundaries/#sec-patter...

## 📚 Platform Documentation & Specifications

- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [github.com](https://github.com/tc39/proposals) *(github.com)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*
- [proposal-regexp-buffer-boundaries/README.md at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/README.md) *(github.com)*
- [Input boundary assertion: ^, $ - JavaScript - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Input_boundary_assertion) *(developer.mozilla.org)*
- [GitHub - slevithan/awesome-regex: 🦉 A curated collection of regex tools, tutorials, libraries, etc. · GitHub](https://github.com/slevithan/awesome-regex) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5187917373898752" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/tc39/proposal-regexp-buffer-boundaries" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"tc39.es/proposal-regexp-buffer-boundaries" -site:tc39.es` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Regular Expression Buffer Boundaries" API` — *Core feature API query* (8 returned)
  - `"Regular Expression Buffer Boundaries" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(?-m:^)" OR "(?-m:$)" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Regular Expression Buffer Boundaries" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Regular Expression Buffer Boundaries" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Regular Expression Buffer Boundaries" OR "proposal-regexp-buffer-boundaries" javascript guide OR tutorial` — *Developer tutorials and blog posts explaining the TC39 regex buffer boundaries proposal.* (6 returned)
  - `javascript regex "\\A" "\\z" OR "\\Z" "buffer boundaries"` — *Code examples and API syntax demonstrating \\A, \\z, and \\Z regex anchor usage in JS.* (8 returned)
  - `"proposal-regexp-buffer-boundaries" V8 OR Babel OR Safari OR Chrome OR Firefox` — *Browser engine implementation progress, transpiler support, and web standards status.* (8 returned)
  - `"Buffer Boundaries" TC39 regex site:reddit.com OR site:news.ycombinator.com` — *Community feedback, discussions, and developer sentiment surrounding regex buffer boundary escapes.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 8 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 1 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5187917373898752)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5187917373898752)
- [Specification](https://tc39.es/proposal-regexp-buffer-boundaries)
- [Chromium Tracking Bug](https://g-issues.chromium.org/issues/517575874)
