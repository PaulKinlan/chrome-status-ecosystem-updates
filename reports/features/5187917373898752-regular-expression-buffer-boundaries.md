# Regular Expression Buffer Boundaries

> **Report Week:** 2026-W51 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

A TC39 proposal introducing \`\\A\`, \`\\z\` and \`\\Z\` character escapes to Unicode-mode regular expressions as synonyms for \`(?-m:^)\`, \`(?-m:$)\` and \`(?=(?:\\r\\n\|\\n\|\\r\|\\u2028\|\\u2029)?(?-m:$))\`, respectively.

## Ecosystem Status

- **Momentum:** Moderate (+70 points since 2026-11-09; footprint 280 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Regular Expression Buffer Boundaries is a Stage 3 TC39 proposal that introduces \`\\A\`, \`\\z\`, and \`\\Z\` assertions to Unicode-mode regular expressions, providing reliable whole-input boundaries that remain unaffected by the multiline (\`m\`) flag. The feature is shipping enabled by default in Chrome 160, has shipped in Firefox, and has merged into WebKit's JavaScriptCore. Ecosystem consensus across standards bodies and engine maintainers is unified, treating these assertions as ergonomic aliases for RegExp pattern modifier constructs.

### Recommendations
- Actionable Advice: Do not use \`\\A\`, \`\\z\`, or \`\\Z\` in raw regex literals in production yet, as unsupported browsers will fail script evaluation with an unrecoverable early SyntaxError. Instead, either rely on standard ES2025 inline modifiers like \`(?-m:^)\` and \`(?-m:$)\`, construct patterns dynamically inside a \`try/catch\` using the \`RegExp\` constructor, and always verify that the \`u\` or \`v\` flag is enabled.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [tc39.es](https://tc39.es) *(tc39.es)*
  > The \*\*Regular Expression Buffer Boundaries\*\* proposal (championed by Ron Buckton at TC39) introduces explicit string boundary escapes—\`\\A\`, \`\\z\`, and \`\\Z\`—to JavaScript regular expressions
- [trade-assistance.com](https://trade-assistance.com/blog/regexp-buffer-boundaries-chrome-160) *(trade-assistance.com)*
  > \*\*\`\\A\` (Start of input):\*\* Matches the absolute beginning of the entire string (equivalent to \`(?-m:^)\`), ignoring the multiline \`m\` flag \*\*\`\\z\` (End of input):\*\* Matches the absolute end of the entire string (equivalent to \`(?-m:$)\`), regardless of ...
- [realjs.com](https://realjs.com/ref/javascript/regular-expressions/buffer-boundary-assertion) *(realjs.com)*
  > \*\*Requires Unicode Mode (\`u\` or \`v\` flag):\*\* In legacy, non-Unicode RegExp mode, ECMAScript Annex B rules parse \`\\A\`, \`\\z\`, and \`\\Z\` as identity escapes representing the literal characters \`"A"\`, \`"z"\`, and \`"Z"\` After initial testing behind experime...
- [chromestatus.com](https://chromestatus.com/feature/5187917373898752?gate=6115713719861248) *(chromestatus.com)*
  > \*\*Core Focus:\*\* Engine adoption and milestone tracking Chrome Platform Status scheduled full desktop and Android support for Chrome 160
- [nodejs.org](https://nodejs.org/en/blog/announcements/notable-v8-changes-from-node-js-26-to-27-alpha) *(nodejs.org)*
  > V8 implemented the assertions under the \`--js-regexp-buffer-boundaries\` flag before graduating to enabled-by-default in Chrome
- [googlesource.com](https://chromium.googlesource.com/v8/v8/+/ac4f2189322055121b1aec2ecf5ca014467dcf15) *(chromium.googlesource.com)*
  > V8 implemented the assertions under the \`--js-regexp-buffer-boundaries\` flag before graduating to enabled-by-default in Chrome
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
- [{ "javascript": { "regular\_expressions": { "backreference": {](https://raw.githubusercontent.com/mdn/browser-compat-data/main/javascript/regular_expressions.json) *(raw.githubusercontent.com)*
  > erence/Regular\_expressions/Bac... &quot;\_\_compat&quot;: { &quot;description&quot;: &quot;&lt;strong&gt;Buffer boundary&lt;/strong&gt; assertion: \`\\\\A\`, \`\\\\z\`, \`\\\\Z\`&quot;, &quot;spec\_url&quot;…
- [proposal-regexp-buffer-boundaries: An HTML repository from Ecma TC39 - Ecma TC39](https://43.135.153.188/tc39/proposal-regexp-buffer-boundaries) *(43.135.153.188)*
  > \\z — Matches the end of the input. \\Z — &lt;strong&gt;A zero-width assertion consisting of an optional newline at the end of the buffer&lt;/strong&gt;. Equivalent to (?=\\R?\\z).
- [Correctly Using Regular Expressions for Secure Input Validation - Rationale \| OpenSSF Best Practices Working Group](https://best.openssf.org/Correctly-Using-Regular-Expressions-Rationale.html) *(best.openssf.org)*
  > The proposal “Regular Expression Buffer Boundaries for ECMAScript” seeks to &lt;strong&gt;“introduce \\A and \\z character escapes to Unicode-mode regular expressions as synonyms for ^ and $ that are not&lt;/strong&gt;…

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
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > In this PR we support the Stage 3 proposal &lt;strong&gt;https://tc39.es/proposal-regexp-buffer-boundaries&lt;/strong&gt;/.
- [{ "javascript": { "regular\_expressions": { "backreference": {](https://raw.githubusercontent.com/mdn/browser-compat-data/main/javascript/regular_expressions.json) *(raw.githubusercontent.com)* *(Cites: `https://tc39.es/proposal-regexp-buffer-boundaries`)*
  > erence/Regular\_expressions/Bac... &quot;\_\_compat&quot;: { &quot;description&quot;: &quot;&lt;strong&gt;Buffer boundary&lt;/strong&gt; assertion: \`\\\\A\`, \`\\\\z\`, \`\\\\Z\`&quot;, &quot;spec\_url&quot;…

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/tc39/notes/blob/master/meetings/2021-12/dec-15.md) *(github.com)*
- [github.com](https://redirect.github.com/tc39/proposal-regexp-buffer-boundaries) *(redirect.github.com)*
- [Buffer boundary assertion: \\A, \\z, \\Z - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) *(developer.mozilla.org)*
- [2059792 - Ship regular expression buffer boundary](https://bugzilla.mozilla.org/show_bug.cgi?id=2059792) *(bugzilla.mozilla.org)*
- [github.com](https://github.com/tc39/proposal-regexp-buffer-boundaries/issues/8) *(github.com)*
- [Support buffer boundaries by JLHwung · Pull Request #166 · jviereck/regjsparser · GitHub](https://github.com/jviereck/regjsparser/pull/166) *(github.com)*
- [proposal-regexp-buffer-boundaries/README.md at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/README.md) *(github.com)*
- [Regular expression syntax cheat sheet - JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet) *(developer.mozilla.org)*
- [proposal-regexp-buffer-boundaries/package.json at main · tc39/proposal-regexp-buffer-boundaries · GitHub](https://github.com/tc39/proposal-regexp-buffer-boundaries/blob/main/package.json) *(github.com)*
- [Add tests for RegExp Buffer Boundaries by rbuckton · Pull Request #4975 · tc39/test262 · GitHub](https://github.com/tc39/test262/pull/4975) *(github.com)*
- [RegExp.prototype.multiline - JavaScript - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/multiline) *(developer.mozilla.org)*
- [2047706 - Implement Regular Expression Buffer Boundaries](https://bugzilla.mozilla.org/show_bug.cgi?id=2047706) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 48 result(s) found across 12 planned queries — **18 verified relevant**
  - `"chromestatus.com/feature/5187917373898752" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (7 returned)
  - `"github.com/tc39/proposal-regexp-buffer-boundaries" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"tc39.es/proposal-regexp-buffer-boundaries" -site:tc39.es` *(Reverse Citation)* — *Inbound citations linking to Specification* (7 returned)
  - `"Regular Expression Buffer Boundaries" API` — *Core feature API query* (8 returned)
  - `"Regular Expression Buffer Boundaries" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(?-m:^)" OR "(?-m:$)" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Regular Expression Buffer Boundaries" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Regular Expression Buffer Boundaries" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"proposal-regexp-buffer-boundaries" OR ("buffer boundaries" "RegExp" TC39)` — *Discovers explanatory articles, proposal overviews, and developer guides covering regular expression buffer boundaries.* (8 returned)
  - `"JavaScript" RegExp ("\A" OR "\z" OR "\Z") ("buffer boundaries" OR "multiline")` — *Locates real-world JavaScript code examples demonstrating the syntax and behavior of \\A, \\z, and \\Z escapes versus traditional anchors.* (8 returned)
  - `"Regular Expression Buffer Boundaries" (Stage OR Babel OR V8 OR Firefox OR Chrome OR WebKit)` — *Finds browser engine implementation tickets, transpiler plugin support announcements, and TC39 stage progression records.* (8 returned)
  - `("proposal-regexp-buffer-boundaries" OR "regexp buffer boundaries") (site:reddit.com OR site:news.ycombinator.com OR site:lobste.rs)` — *Surfaces community commentary, debates, and developer reactions across social news forums regarding the addition of string boundary escapes to ECMAScript.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **11 verified relevant**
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
- **Sources cited by the AI synthesis:** 5 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5187917373898752)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5187917373898752)
- [Specification](https://tc39.es/proposal-regexp-buffer-boundaries)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/517575874)
