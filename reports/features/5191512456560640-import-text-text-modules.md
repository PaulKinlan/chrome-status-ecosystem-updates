# Import Text (Text Modules)

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

A TC39 proposal to add module \`import … with { type: "text" }\` statements to JavaScript. The import attribute loads text data as a string value.

## Ecosystem Status

- **Momentum:** Moderate (+120 points since 2026-10-19; footprint 250 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The Import Text proposal (text modules) allows developers to import plain-text files directly as string values using import attributes (\`with { type: "text" }\`). Chrome has implemented support natively by milestone 155, following early adoption across alternative runtimes like Bun and Deno, while server-side runtimes like Node.js have introduced experimental flags.

### Recommendations
- Actionable Advice: Development teams targeting the modern web or server-side runtimes can experiment with text modules behind flags, but production applications should rely on established build-tool loaders or fallback logic until cross-browser baseline status matures.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Strong multi-vendor alignment across Chromium, Gecko, and WebKit indicating high likelihood of eventual web baseline.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X" (0 points, 0 comments).

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Chrome for Developers on X: "Chrome 155 beta is here, read the full blog below 👇 https://t.co/1bOV3c3Pxh" / X](https://x.com/ChromiumDev/status/2105325011116646507) — *by @ChromiumDev, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [azeemhassni.com](https://azeemhassni.com/blog/wire-chrome-155-text-module-imports) *(azeemhassni.com)*
  > The \*\*Import Text\*\* feature is a TC39 Stage 3 proposal (championed by Eemeli Aro) The \*\*Import Text\*\* feature is a TC39 Stage 3 proposal (championed by Eemeli Aro) that extends JavaScript’s import attributes mechanism (\`with { type: "..." }\`)
- [syedtasavour.com](https://syedtasavour.com/journal/javascript-text-modules-import-with-type-text) *(syedtasavour.com)*
  > Developers can fetch, decode (as UTF-8), and bind external plain-text files—such as Markdown snippets, HTML templates, SQL queries, WebGL shaders, or LLM system prompts—straight into JavaScript modules without writing \`fetch().then()\` boilerplate or ...
- [Text imports](https://olliewilliams.xyz/blog/text-imports) *(olliewilliams.xyz)*
  > Common use cases highlighted across developer tutorials include loading AI prompt templates for RAG pipelines, maintaining \`.sql\` files for syntax highlighting in editors, importing WebGL/WebGPU shaders (.frag/.vert), and embedding lightweight HTML o...
- [v8.dev](https://v8.dev/features/import-attributes) *(v8.dev)*
  > Technical overviews trace the evolution from older "import assertions" (\`assert { type: "json" }\`) to the modern "import attributes" syntax (\`with { type: "text" }\`) Ecosystem explanations (such as breakdowns of V8 changes) point out that \`with\` allo...
- [medium.com](https://medium.com/@divyanshu.1810/node-js-just-added-native-text-file-imports-8f6120676665) *(medium.com)*
  > \*\*Server Runtimes & Tooling:\*\* Bun and Deno adopted text module capabilities early Node.js integrated native support behind an experimental flag (\`--experimental-import-text\`)
- [rolldown.rs](https://rolldown.rs/in-depth/import-attributes) *(rolldown.rs)*
  > Bundlers like Rolldown have also incorporated built-in \`type: 'text'\` handling into their core configurations
- [\[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17364.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Import Text (Text Modules) Nikolaos Papaspyrou Thu, 03 Sep 2026 12:54:19 -0700 \*Contact emails\* \[email&#160;protected\] , \[email&#...
- [Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17403.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Daniel Bratell Wed, 09 Sep 2026 07:34:24 -0700 LGTM1 (Stage 3 TC39, shipped in Mozilla) /Danie...
- [Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17420.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Vladimir Levin Wed, 09 Sep 2026 09:19:55 -0700 LGTM3 On Wednesday, September 9, 2026 at 10:43:...
- [\[dev-platform\] Intent to protoype: Importing text modules](http://www.mail-archive.com/dev-platform@mozilla.org/msg01760.html) *(mail-archive.com)*
  > \[dev-platform\] Intent to protoype: Importing text modules Skip to site navigation (Press enter) \[dev-platform\] Intent to protoype: Importing text modules 'Eemeli Aro' via \[email&#160;protected\] Wed, 15 Apr 2026 07:41:48 -0700 Summary: Add a new 'text...
- [Esbuild Latest Version v0.28.2 — Release Notes & Changelog \| GitWatchman](https://www.gitwatchman.com/track/evanw/esbuild) *(gitwatchman.com · 2026-08-08T19:58:58)*
  > \* Add support for \`with { type: ... text\](https://github.com/tc39/proposal-import-text) &lt;strong&gt;proposal has reached stage 3 in the TC39 process, which means that it&#x27;s recommended for implementation&lt;/strong&gt;....
- [\[dev-platform\] Intent to Ship: Importing text modules](http://www.mail-archive.com/dev-platform@mozilla.org/msg01801.html) *(mail-archive.com)*
  > - Blink: In progress &lt;https://issues.chromium.org/issues/494350643&gt; - WebKit: Not yet implemented &lt;https://bugs.webkit.org/show\_bug.cgi?id=310340&gt; Bug to turn on by default: https://bugzilla.mozilla.org/show\_bug.cgi?id=2039881 Standards: ...
- [Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17405.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Mike Taylor Wed, 09 Sep 2026 07:44:44 -0700 LGTM2 On 9/9/26 10:33 a.m., Daniel Bratell wrote: ...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta) *(developer.chrome.com · 2026-09-16T00:00:00)*
  > A TC39 proposal to add module import … with { type: &quot;text&quot; } statements to JavaScript.
- [Chrome 155 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2105325011116646507) *(x.com · 2026-09-30T15:48:01)*
  > A TC39 proposal to add module import … with { type: &quot;text&quot; } statements to JavaScript.
- [Chrome 155 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/155) *(chromestatus.com · 2026-10-06T00:00:00)*
  > A TC39 proposal to add module import … with { type: &quot;text&quot; } statements to JavaScript.
- [Google Chrome 155 stable version released, now supports JPEG XL and enables quantum-resistant cryptography. - GIGAZINE](https://gigazine.net/gsc_news/en/20261007-google-chrome-155) *(gigazine.net · 2026-10-07T00:00:00)*
  > This prevents hidden embedded content ... introduced support for &#x27;Import Text (Text Modules)&#x27; in JavaScript, which &lt;strong&gt;allows you to import text files as modules&lt;/strong&gt;....
- [Import text files as strings in JavaScript — intternet.dev](https://intternet.dev/import-javascript-as-a-string) *(intternet.dev)*
  > Use fetch() instead when the file is remote, changes independently of the build, or should only be loaded in response to user input. The modern syntax uses a type: &quot;text&quot; import attribute: &lt;strong&gt;import template from &#x27;./template.&lt;/str...
- [TC39 Module Proposals and the ES Modules Stage Process](https://esmodules.com/proposals) *(esmodules.com · 2026-10-28T02:13:20)*
  > Read against that frame, the proposals on this page stop looking like a list and start looking like one design: Import attributes define how the host is told to interpret a resource, which is the extension point every type modifier hangs off. Import ...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17364.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191512456560640`)*
  > \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Import Text (Text Modules) Nikolaos Papaspyrou Thu, 03 Sep 2026 12:54:19 -0700 \*Contact emails\* \[email&#160;protected\] ...
- [Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17403.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191512456560640`)*
  > Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Daniel Bratell Wed, 09 Sep 2026 07:34:24 -0700 LGTM1 (Stage 3 TC39, shipped in Mozil...
- [Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30575) *(github.com)* *(Cites: `https://chromestatus.com/feature/5191512456560640`)*
  > import text modules, https://&lt;strong&gt;chromestatus.com/feature/5191512456560640&lt;/strong&gt;
- [Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17420.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191512456560640`)*
  > Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Vladimir Levin Wed, 09 Sep 2026 09:19:55 -0700 LGTM3 On Wednesday, September 9, 2026...
- [\[dev-platform\] Intent to protoype: Importing text modules](http://www.mail-archive.com/dev-platform@mozilla.org/msg01760.html) *(mail-archive.com)* *(Cites: `https://github.com/tc39/proposal-import-text`)*
  > \[dev-platform\] Intent to protoype: Importing text modules Skip to site navigation (Press enter) \[dev-platform\] Intent to protoype: Importing text modules 'Eemeli Aro' via \[email&#160;protected\] Wed, 15 Apr 2026 07:41:48 -0700 Summary: Add a...
- [Esbuild Latest Version v0.28.2 — Release Notes & Changelog \| GitWatchman](https://www.gitwatchman.com/track/evanw/esbuild) *(gitwatchman.com · 2026-08-08T19:58:58)* *(Cites: `https://github.com/tc39/proposal-import-text`)*
  > \* Add support for \`with { type: ... text\](https://github.com/tc39/proposal-import-text) &lt;strong&gt;proposal has reached stage 3 in the TC39 process, which means that it&#x27;s recommended for implementation&lt;/strong&gt;....
- [\[dev-platform\] Intent to Ship: Importing text modules](http://www.mail-archive.com/dev-platform@mozilla.org/msg01801.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11933`)*
  > - Blink: In progress &lt;https://issues.chromium.org/issues/494350643&gt; - WebKit: Not yet implemented &lt;https://bugs.webkit.org/show\_bug.cgi?id=310340&gt; Bug to turn on by default: https://bugzilla.mozilla.org/show\_bug.cgi?id=2039881 S...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-03-30 (public-html@w3.org from March 2026)](https://lists.w3.org/Archives/Public/public-html/2026Mar/0004.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11933`)*
  > (1 by mikewest) https://github... workers\] - #12151 Add controls attribute to img (1 by annevk) https://github.com/whatwg/html/pull/12151 \[addition/proposal\] \[topic: img\] - #11933 &lt;strong&gt;Add text imports&lt;/strong&gt; (3 by eemeli, noamr) https...
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-03-23 (public-html@w3.org from March 2026)](https://lists.w3.org/Archives/Public/public-html/2026Mar/0003.html) *(lists.w3.org)* *(Cites: `https://github.com/whatwg/html/pull/11933`)*
  > y keithamus) https://github.co... - #11965 Move the allow declarative shadow roots flag to the parser (1 by foolip) https://github.com/whatwg/html/pull/11965 - #11933 &lt;strong&gt;Add text imports&lt;/strong&gt; (3 by annevk, eemeli) https://github.co...
- [Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules)](http://www.mail-archive.com/blink-dev@chromium.org/msg17405.html) *(mail-archive.com)* *(Cites: `https://github.com/whatwg/html/pull/11933`)*
  > Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Import Text (Text Modules) Mike Taylor Wed, 09 Sep 2026 07:44:44 -0700 LGTM2 On 9/9/26 10:33 a.m., Daniel Brate...
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #729 · Twixx178/Sirrium · GitHub](https://github.com/Twixx178/Sirrium/pull/729) *(github.com)* *(Cites: `https://tc39.es/proposal-import-text`)*
  > Move JavaScriptImportText from experimental to stable, to ship the TC39 Import Text proposal. Spec: https://&lt;strong&gt;tc39.es/proposal-import-text&lt;/strong&gt; Intent to Ship: https://groups.google.com/a/chromium.org/g/blink-dev/c/IU3\_midsrS4/m/2...

## 📚 Platform Documentation & Specifications

- [JavaScript modules - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) *(developer.mozilla.org)*
- [Updates for Chrome 155 beta by Elchi3 · Pull Request #30575 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30575) *(github.com)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-03-30 (public-html@w3.org from March 2026)](https://lists.w3.org/Archives/Public/public-html/2026Mar/0004.html) *(lists.w3.org)*
- [Weekly github digest (HTML specs) from W3C Webmaster via GitHub API on 2026-03-23 (public-html@w3.org from March 2026)](https://lists.w3.org/Archives/Public/public-html/2026Mar/0003.html) *(lists.w3.org)*
- [\[pull\] main from chromium:main by pull\[bot\] · Pull Request #729 · Twixx178/Sirrium · GitHub](https://github.com/Twixx178/Sirrium/pull/729) *(github.com)*
- [Import attributes - JavaScript - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import/with) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 14 planned queries — **20 verified relevant**
  - `"chromestatus.com/feature/5191512456560640" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (4 returned)
  - `"github.com/tc39/proposal-import-text" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"github.com/whatwg/html/pull/11933" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"github.com/w3c/webappsec-csp/pull/794" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"tc39.es/proposal-import-text" -site:tc39.es` *(Reverse Citation)* — *Inbound citations linking to Specification* (5 returned)
  - `"Import Text (Text Modules)" API` — *Core feature API query* (7 returned)
  - `"Import Text (Text Modules)" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"(text" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Import Text (Text Modules)" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Import Text (Text Modules)" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"import" text module javascript with type text tutorial` — *Finds developer guides and community blog posts explaining how to use text modules.* (8 returned)
  - `javascript import attribute type text example code WebIDL` — *Discovers real-world code snippets, syntax examples, and API usage.* (8 returned)
  - `tc39 proposal import text adoption sentiment javascript` — *Surfaces announcements, ecosystem sentiment, and status updates regarding the TC39 proposal.* (8 returned)
  - `"proposal-import-text" github discussion security csp html` — *Locates technical discussions, specifications, and issues on GitHub regarding integration with HTML and CSP.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 7 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "text-modules", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "text-modules" has no test results*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 3 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5191512456560640)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5191512456560640)
- [Specification](https://tc39.es/proposal-import-text)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/494350643)
