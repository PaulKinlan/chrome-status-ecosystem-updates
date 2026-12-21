# Regular Expression Buffer Boundaries

> **Report Week:** 2026-W52 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

A TC39 proposal introducing \`\\A\`, \`\\z\` and \`\\Z\` character escapes to Unicode-mode regular expressions as synonyms for \`(?-m:^)\`, \`(?-m:$)\` and \`(?=(?:\\r\\n\|\\n\|\\r\|\\u2028\|\\u2029)?(?-m:$))\`, respectively.

## Ecosystem Status

- **Momentum:** Emerging (+10 points since 2026-11-30; footprint 270 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Regular Expression Buffer Boundaries have advanced to Stage 3 at TC39 and have shipped enabled by default in Chrome 160, aligning JavaScript with PCRE, Python, and Ruby regex mechanics. The feature introduces whole-string anchors that operate independently of the multiline flag, fixing persistent security and input validation pitfalls. Browser engine consensus is solid, with Firefox implementing the proposal behind a Nightly preference and WebKit landing support in JavaScriptCore.

### Recommendations
- Actionable Advice: Do not use buffer boundary literals directly in production browser code yet, as engines lacking support will fail at script parse time with an early SyntaxError in Unicode mode. If whole-string boundary guarantees are required immediately across all engines, rely on pattern modifier groups or guard usage behind dynamic RegExp try-catch feature detection.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/regexp-buffer-boundaries-chrome-160) *(trade-assistance.com)*
  > Unlike the traditional \`^\` and \`$\` anchors, \*\*buffer boundary assertions are unaffected by the \`m\` (multiline) flag\*\* They guarantee matching at the true beginning or end of the entire input rather than individual lines
- [chromestatus.com](https://chromestatus.com/feature/5187917373898752?gate=6115713719861248) *(chromestatus.com)*
  > \*\*Announcement:\*\* \*"Regular Expression Buffer Boundaries"\* (Chrome Platform Status / Chrome 160 Release) The platform notes detail that it ships behind Blink's JavaScript regexp engine (V8) and conforms to the Stage 3 TC39 specification, extending th...
- [chromestatus.com](https://chromestatus.com) *(chromestatus.com)*
  > \*\*Announcement:\*\* \*"Regular Expression Buffer Boundaries"\* (Chrome Platform Status / Chrome 160 Release) \*\*Coverage:\*\* Chrome enabled this feature by default in Chrome 160
- [firefox.com](https://www.firefox.com/en-US/firefox/162.0a1/releasenotes) *(firefox.com)*
  > \*\*Firefox / Gecko:\*\* Mozilla implemented buffer boundaries in Firefox Nightly (tracked in Bugzilla bug 2047706 / 2059792)
- [webkit.org](https://bugs.webkit.org/show_bug.cgi?id=315887) *(bugs.webkit.org)*
  > \*\*WebKit / Safari:\*\* JavaScriptCore resolved implementation for the proposal (WebKit Bugzilla #315887)
- [nodejs.org](https://nodejs.org/en/blog/announcements/notable-v8-changes-from-node-js-26-to-27-alpha) *(nodejs.org)*
  > \*\*Node.js / V8:\*\* Node.js 26/27 (Alpha) integrated the experimental V8 flag \`--js-regexp-buffer-boundaries\`, paving the way for backend JavaScript runtimes to adopt the feature natively
- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact emails \[email&#160;protected\]...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:38:02 -0800 LGTM2 /Daniel On 20...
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
- [proposal-regexp-buffer-boundaries: An HTML repository from Ecma TC39 - Ecma TC39](https://43.135.153.188/tc39/proposal-regexp-buffer-boundaries) *(43.135.153.188)*
  > \\z — Matches the end of the input. \\&lt;strong&gt;Z — A zero-width assertion consisting of an optional newline at the end of the buffer&lt;/strong&gt;. Equivalent to (?=\\R?\\z).
- [Microsoft Edge 160 web platform release notes (Jan. 7, 2027) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/160) *(learn.microsoft.com)*
  > \\Z matches the end of the input, or the position before a final line terminator.
- [test262.fyi](https://test262.fyi) *(test262.fyi)*
  > Regular Expression &lt;strong&gt;Buffer Boundaries&lt;/strong&gt; for ECMAScriptStage 4 · An API to expose information of locale, such as week data ( first day of a week, weekend start, weekend end), hour cycle…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg17969.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Regular Expression Buffer Boundaries Chromestatus Mon, 09 Nov 2026 10:31:06 -0800 Contact emails \[email&#160;...
- [Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries](http://www.mail-archive.com/blink-dev@chromium.org/msg18024.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5187917373898752`)*
  > Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Regular Expression Buffer Boundaries Daniel Bratell Mon, 16 Nov 2026 06:38:02 -0800 LGTM2 /Da...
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
- [2059792 - Ship regular expression buffer boundary](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > 2059792 - Ship regular expression buffer boundary Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Reports Documentation Please en...
- [113th Meeting of TC39 - HackMD](https://hackmd.io/@tc39-chairs/Sk6AqpkUWe) *(hackmd.io)* *(Cites: `https://github.com/tc39/proposal-regexp-buffer-boundaries`)*
  > …(30m, James M Snell) - ⌛️ \[RegExp Buffer Boundaries\](&lt;strong&gt;https://github.com/tc39/proposal-regexp-buff&lt;/strong&gt;…
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > In this PR we support the Stage 3 proposal &lt;strong&gt;https://tc39.es/proposal-regexp-buffer-boundaries&lt;/strong&gt;/.

## 📚 Platform Documentation & Specifications

- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [mozilla.org](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*
- [2059792 - Ship regular expression buffer boundary](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*
- [GitHub - tc39/proposal-regexp-buffer-boundaries: Regular Expression ...](https://github.com/tc39/proposal-regexp-buffer-boundaries/branches) *(github.com)*
- [proposal-regexp-buffer-boundaries/README.md at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/README.md) *(github.com)*
- [Regular expression syntax cheat sheet - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet) *(developer.mozilla.org)*
- [GitHub - rbuckton/proposal-regexp-features: Proposal to investigate additional language features for ECMAScript Regular Expressions · GitHub](https://github.com/rbuckton/proposal-regexp-features) *(github.com)*
- [feat: support buffer boundaries by JLHwung · Pull Request #45 · bnjmnt4n/regjsgen · GitHub](https://github.com/bnjmnt4n/regjsgen/pull/45) *(github.com)*
- [Add tests for RegExp Buffer Boundaries by rbuckton · Pull Request #4975 · tc39/test262 · GitHub](https://github.com/tc39/test262/pull/4975) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 12 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5187917373898752" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/tc39/proposal-regexp-buffer-boundaries" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"tc39.es/proposal-regexp-buffer-boundaries" -site:tc39.es` *(Reverse Citation)* — *Inbound citations linking to Specification* (6 returned)
  - `"Regular Expression Buffer Boundaries" API` — *Core feature API query* (8 returned)
  - `"Regular Expression Buffer Boundaries" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(?-m:^)" OR "(?-m:$)" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Regular Expression Buffer Boundaries" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Regular Expression Buffer Boundaries" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `("regexp buffer boundaries" OR "regular expression buffer boundaries") javascript (tutorial OR guide OR explainer)` — *Finds developer guides and articles explaining JavaScript buffer boundary regex escapes like \\A, \\z, and \\Z.* (8 returned)
  - `"proposal-regexp-buffer-boundaries" ("\A" OR "\z" OR "\Z") code example` — *Discovers syntax examples, test cases, and code patterns applying buffer boundary anchors in JavaScript regexes.* (8 returned)
  - `"proposal-regexp-buffer-boundaries" (Stage OR Babel OR V8 OR SpiderMonkey OR "JavaScriptCore")` — *Tracks TC39 stage progression, transpile support, and browser engine implementation status.* (8 returned)
  - `site:news.ycombinator.com OR site:reddit.com/r/javascript "regexp buffer boundaries" OR "proposal-regexp-buffer-boundaries"` — *Surfaces community opinions, developer discussions, and debates around adding Perl-style buffer anchors to ECMAScript.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 8 result(s) found — **8 verified relevant**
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
- **Sources cited by the AI synthesis:** 6 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 10 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5187917373898752)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5187917373898752)
- [Specification](https://tc39.es/proposal-regexp-buffer-boundaries)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/517575874)
