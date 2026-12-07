# Regular Expression Buffer Boundaries

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

A TC39 proposal introducing \`\\A\`, \`\\z\` and \`\\Z\` character escapes to Unicode-mode regular expressions as synonyms for \`(?-m:^)\`, \`(?-m:$)\` and \`(?=(?:\\r\\n\|\\n\|\\r\|\\u2028\|\\u2029)?(?-m:$))\`, respectively.

## Ecosystem Status

- **Momentum:** Moderate (+70 points since 2026-11-09; footprint 280 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The TC39 Stage 3 Regular Expression Buffer Boundaries proposal introduces \`\\A\`, \`\\z\`, and \`\\Z\` character escapes into Unicode-mode regular expressions, providing clean syntax to match absolute buffer boundaries regardless of the multiline (\`m\`) flag. Chromium and Firefox (Gecko/SpiderMonkey) are actively shipping or trailing experimental support in modern releases, while WebKit/Safari has not yet published an official position. The feature brings JavaScript regex functionality into parity with long-standing defaults in Python, Ruby, and .NET.

### Recommendations
- Actionable Advice: Development teams can begin testing \`\\A\`, \`\\z\`, and \`\\Z\` in modern Chromium releases and Firefox Nightly flags, but should avoid shipping un-transpiled patterns in production until Safari/WebKit signals implementation timelines. For immediate production code requiring multiline string boundary matching, continue using standard anchor assertions or build-step regular expression transformations.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [TC39 - Specifying JavaScript.](https://tc39.es) *(tc39.es)*
  > The \*\*Regular Expression Buffer Boundaries\*\* proposal (Stage 3 in TC39, authored/championed by Ron Buckton) introduces three new assertion escapes to JavaScript’s Unicode-mode (\`/u\` and \`/v\`) regular expressions: \`\\A\`, \`\\z\`, and \`\\Z\`
- [Feature: Buffer Boundaries \| regexp-features](https://rbuckton.github.io/regexp-features/features/buffer-boundaries.html) *(rbuckton.github.io)*
  > NET \*\*Link\*\*: \[Buffer Boundaries — RegExp Features Comparison\](https://rbuckton.github.io/regexp-features/features/buffer-boundaries.html)
- [chromestatus.com](https://chromestatus.com/feature/5187917373898752?gate=6115713719861248) *(chromestatus.com)*
  > \*\*Chromium\*\*: Implemented in Blink/V8 (shipping tracked in modern releases)
- [caniuse.com](https://caniuse.com/mdn-javascript_regular_expressions_buffer_boundary_assertion) *(caniuse.com)*
  > \*\*Firefox / SpiderMonkey\*\*: Implemented behind experimental flag \`javascript.options.experimental.regexp\_buffer\_boundaries\` in Firefox Nightly / Gecko
- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:38:02 -0800 LGTM2 /Daniel On 20...
- [Tracking bug: Regular Expression Buffer Boundaries for ECMAScript \[517575874\] - Chromium](https://issues.chromium.org/issues/517575874) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:54:55 -0800 \*&gt; Will this fea...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 04:14:10 -0800 Hi, Thanks for t...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18042.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Vladimir Levin Wed, 18 Nov 2026 07:42:45 -0800 LGTM3 On Monday, No...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18022.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Mike Taylor Mon, 16 Nov 2026 04:14:42 -0800 Thanks - LGTM1 On 11/1...
- [\[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/dev-platform@mozilla.org/msg01913.html) *(mail-archive.com)*
  > \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries 'Daniel Minor' via \[email&#160;protected\] Wed, 2...
- [113th Meeting of TC39 - HackMD](https://hackmd.io/@tc39-chairs/Sk6AqpkUWe) *(hackmd.io)*
  > …(30m, James M Snell) - ⌛️ \[RegExp Buffer Boundaries\](&lt;strong&gt;https://github.com/tc39/proposal-regexp-buff&lt;/strong&gt;…
- [\[1003.1(2024)/Issue8 0001919\]: Add \\A and \\z to regular expressions (at least EREs)](https://www.mail-archive.com/austin-group-l@opengroup.org/msg13774.html) *(mail-archive.com)*
  > for them (note that it does NOT use \\Z): &lt;strong&gt;https://github.com/tc39/proposal-regexp-buffer-boundaries&lt;/strong&gt; . · I know of no · proposal for supporting \\Z in JavaScript.
- [{ "javascript": { "regular\_expressions": { "backreference": {](https://raw.githubusercontent.com/mdn/browser-compat-data/main/javascript/regular_expressions.json) *(raw.githubusercontent.com)*
  > erence/Regular\_expressions/Bac... &quot;\_\_compat&quot;: { &quot;description&quot;: &quot;&lt;strong&gt;Buffer boundary&lt;/strong&gt; assertion: \`\\\\A\`, \`\\\\z\`, \`\\\\Z\`&quot;, &quot;spec\_url&quot;…
- [proposal-regexp-buffer-boundaries: An HTML repository from Ecma TC39 - Ecma TC39](https://43.135.153.188/tc39/proposal-regexp-buffer-boundaries) *(43.135.153.188)*
  > \\z — Matches the end of the input. · \\&lt;strong&gt;Z — A zero-width assertion consisting of an optional newline at the end of the buffer&lt;/strong&gt;. Equivalent to (?=\\R?\\z).
- [Correctly Using Regular Expressions for Secure Input Validation - Rationale \| OpenSSF Best Practices Working Group](https://best.openssf.org/Correctly-Using-Regular-Expressions-Rationale.html) *(best.openssf.org)*
  > The proposal “Regular Expression Buffer Boundaries for ECMAScript” seeks to &lt;strong&gt;“introduce \\A and \\z character escapes to Unicode-mode regular expressions as synonyms for ^ and $ that are not&lt;/strong&gt;…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact emails \[email&#160;...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:38:02 -0800 LGTM2 /Da...
- [Tracking bug: Regular Expression Buffer Boundaries for ECMAScript \[517575874\] - Chromium](https://issues.chromium.org/issues/517575874) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17978.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries 'Dan Clark' via blink-dev Mon, 09 Nov 2026 11:54:55 -0800 \*&gt; Wil...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18019.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Olivier Flückiger Mon, 16 Nov 2026 04:14:10 -0800 Hi, Th...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18042.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Vladimir Levin Wed, 18 Nov 2026 07:42:45 -0800 LGTM3 On ...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18022.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Mike Taylor Mon, 16 Nov 2026 04:14:42 -0800 Thanks - LGT...
- [\[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/dev-platform@mozilla.org/msg01913.html) *(mail-archive.com)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[dev-platform\] Intent to prototype and ship: Regular Expression Buffer Boundaries 'Daniel Minor' via \[email&#160;protect...
- [113th Meeting of TC39 - HackMD](https://hackmd.io/@tc39-chairs/Sk6AqpkUWe) *(hackmd.io)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > …(30m, James M Snell) - ⌛️ \[RegExp Buffer Boundaries\](&lt;strong&gt;https://github.com/tc39/proposal-regexp-buff&lt;/strong&gt;…
- [\[1003.1(2024)/Issue8 0001919\]: Add \\A and \\z to regular expressions (at least EREs)](https://www.mail-archive.com/austin-group-l@opengroup.org/msg13774.html) *(mail-archive.com)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > for them (note that it does NOT use \\Z): &lt;strong&gt;https://github.com/tc39/proposal-regexp-buffer-boundaries&lt;/strong&gt; . · I know of no · proposal for supporting \\Z in JavaScript.
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > In this PR we support the Stage 3 proposal &lt;strong&gt;https://tc39.es/proposal-regexp-buffer-boundaries&lt;/strong&gt;/.
- [{ "javascript": { "regular\_expressions": { "backreference": {](https://raw.githubusercontent.com/mdn/browser-compat-data/main/javascript/regular_expressions.json) *(raw.githubusercontent.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > erence/Regular\_expressions/Bac... &quot;\_\_compat&quot;: { &quot;description&quot;: &quot;&lt;strong&gt;Buffer boundary&lt;/strong&gt; assertion: \`\\\\A\`, \`\\\\z\`, \`\\\\Z\`&quot;, &quot;spec\_url&quot;…

## 📚 Platform Documentation & Specifications

- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*
- [proposal-regexp-buffer-boundaries/README.md at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/README.md) *(github.com)*
- [Regular expression syntax cheat sheet - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet) *(developer.mozilla.org)*
- [Regular expressions - JavaScript - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions) *(developer.mozilla.org)*
- [GitHub - slevithan/awesome-regex: 🦉 A curated collection of regex tools, tutorials, libraries, etc. · GitHub](https://github.com/slevithan/awesome-regex) *(github.com)*
- [proposal-regexp-buffer-boundaries/package.json at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/package.json) *(github.com)*
- [\`\\Z\` line terminator matching · Issue #20 · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/issues/20) *(github.com)*
- [Add tests for RegExp Buffer Boundaries by rbuckton · Pull Request #4975 · tc39/test262 · GitHub](https://github.com/tc39/test262/pull/4975) *(github.com)*
- [Meta: Stage 3 Checklist · Issue #16 · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/issues/16) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 12 planned queries — **25 verified relevant**
  - `"chromestatus.com/feature/5187917373898752" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/tc39/proposal-regexp-buffer-boundaries" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"tc39.es/proposal-regexp-buffer-boundaries" -site:tc39.es` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Regular Expression Buffer Boundaries" API` — *Core feature API query* (8 returned)
  - `"Regular Expression Buffer Boundaries" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(?-m:^)" OR "(?-m:$)" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Regular Expression Buffer Boundaries" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Regular Expression Buffer Boundaries" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Regular Expression Buffer Boundaries" OR "buffer boundaries" javascript regex tutorial` — *Searches for developer blog posts, tutorials, and practical guides explaining JS regex buffer boundaries.* (8 returned)
  - `"proposal-regexp-buffer-boundaries" OR ("\A" "\z" javascript regex unicode)` — *Searches for JavaScript syntax examples and technical specifications of \\A, \\z, and \\Z escapes.* (8 returned)
  - `("Regular Expression Buffer Boundaries" OR "proposal-regexp-buffer-boundaries") ("chrome" OR "v8" OR "firefox" OR "webkit" OR "status")` — *Tracks browser vendor implementations, V8 flag updates, and browser support status for the proposal.* (8 returned)
  - `"proposal-regexp-buffer-boundaries" OR "regexp buffer boundaries" site:github.com OR site:news.ycombinator.com` — *Finds TC39 GitHub issue discussions, design decisions, and developer community feedback.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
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
