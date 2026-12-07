# Renewed HTML insertion&streaming methods

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an existing document.  - Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument, effectively replacing insertAdjacentHTML. - Streaming methods (stream{Append}HTML{Unsafe}) which return a WritableStream, receiving text as input and parsing HMHL. - Passing {runScripts} as part of SetHTMLUnsafeOptions, mimicking createContextualFragment behavior. - Supporting createParserOptions in trusted types, allowing trusted types to override scripting mode and sanitizer.

### Motivation

Updating HTML dynamically from script has multiple disjointed API, each with its own subtle differences. Developers can partially update an element using insertAdjacentHTML, use sanitizer with setHTML, execute scripts with createContextualFragment, stream with detached documents.   This can be confusing and frustrating to web developers, as well as create bugs or security issues if the differences are not well understood.  This change replaces those with a coherent set of methods and arguments, that use the same settings (sanitizer/runScripts) with different variants (where to insert the HTML, stream/one-shot, safe/unsafe) as well as the same support in trusted types.

## Ecosystem Status

- **Momentum:** Moderate (+60 points since 2026-11-09; footprint 440 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The Renewed HTML Insertion & Streaming Methods feature—part of the broader Declarative Partial Updates initiative—consolidates dynamic markup manipulation into a single, orthogonal suite of static and streaming DOM APIs (including \`appendHTML\`, \`beforeHTML\`, \`streamAppendHTML\`, and unsafe/sanitized variants). By replacing legacy, disjointed mechanisms like \`insertAdjacentHTML\` and \`innerHTML\` with native WritableStreams, explicit script execution options, and Trusted Types support, it streamlines client-side DOM updating. While shipped and enabled by default in Chrome 157, the feature is progressing through the WHATWG HTML specification process with strong cross-vendor backing.

### Recommendations
- Actionable Advice: Development teams building server-driven or stream-heavy web apps should begin adopting these APIs through progressive enhancement, using feature detection (\`'streamAppendHTML' in Element.prototype\`) alongside available polyfills. Teams should test positional methods in Chrome 157 while keeping production fallbacks active until stable Safari and Firefox releases ship native support.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [HTML streaming & revamped DOM parsing](https://github.com/WebKit/standards-positions/issues/629) [open]
- **Mozilla:** [HTML streaming & revamped DOM parsing](https://github.com/mozilla/standards-positions/issues/1370) [closed]

## Web-features Group

*group-level data: web-features [`domparser`](https://webstatus.dev/features/domparser)*

- Share of tests passing in the web-features group `domparser` on [wpt.fyi](https://wpt.fyi/results?q=feature:domparser) (via webstatus.dev) — stable: Chrome 90.9% · Edge 90.9% · Firefox 95.5% · Safari 77.3%; experimental: Chrome 90.9% · Edge 90.9% · Firefox 95.5% · Safari 86.4%

## 📰 Ecosystem Blogs & Articles

- [daily.dev](https://daily.dev/posts/declarative-partial-updates-5buxplifg) *(daily.dev)*
  > The \*\*Renewed HTML Insertion & Streaming Methods\*\* feature (part of the browser Web Platform \*\*Declarative Partial Updates\*\* initiative) addresses long-standing fragmentation in dynamic DOM manipulation Emphasizes the reduction in framework overhead:...
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/declarative-partial-updates) *(developer.chrome.com)*
  > The \*\*Renewed HTML Insertion & Streaming Methods\*\* feature (part of the browser Web Platform \*\*Declarative Partial Updates\*\* initiative) addresses long-standing fragmentation in dynamic DOM manipulation Effectively modernizes and replaces legacy patt...
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/FAqz78iLGdc/m/2jaxSFYWAwAJ) *(groups.google.com)*
  > Previously, developers had to navigate disjointed APIs—such as \`innerHTML\`, \`outerHTML\`, \`insertAdjacentHTML\`, \`createContextualFragment\`, and \`setHTML\`/\`setHTMLUnsafe\`—each carrying inconsistent behaviors regarding sanitization, script execution, an...
- [Out-of-Order (OOO) HTML Streaming  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/performance/out-of-order-html-streaming) *(developer.chrome.com)*
  > This feature consolidates dynamic markup insertion into a unified, orthogonal suite of \*\*24 methods\*\* This feature consolidates dynamic markup insertion into a unified, orthogonal suite of \*\*24 methods\*\* covering static strings and Web Streams, safe ...
- [sakupi01.com](https://studio.sakupi01.com/whatwg/declarative-partial-updates/renewed-html-insertion-and-streaming-methods) *(studio.sakupi01.com)*
  > This feature consolidates dynamic markup insertion into a unified, orthogonal suite of \*\*24 methods\*\* covering static strings and Web Streams, safe (sanitized) and unsafe operations, and specific DOM positions \*\*Positional Static Methods\*\*
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v152/renewed-html-insertion-streaming-methods/streaming-html) *(chrome-platform-showcase.com)*
  > Developers can pipe network text streams (e.g., via \`fetch()\` or \`Response.textStream()\`) directly into target DOM nodes without manually buffering string chunks Offers practical code samples demonstrating \`response.body.pipeTo(element.streamAppendHT...
- [How Declarative Partial Updates Work in HTML](https://www.freecodecamp.org/news/how-declarative-partial-updates-work-in-html) *(freecodecamp.org)*
  > \*\*freeCodeCamp – "How Declarative Partial Updates Work in HTML"\*\* Explores how server-side rendering (SSR) frameworks (like Next.js, Astro, or Remix) can leverage native stream writers instead of shipping large JavaScript hydration client runtimes
- [JavaScript Gets a New Set of HTML Insertion APIs — Amit Merchant — A blog on PHP, JavaScript, and more](https://www.amitmerchant.com/javascript-gets-a-new-set-of-html-insertion-apis) *(amitmerchant.com)*
  > \*\*Amit Merchant – "JavaScript Gets a New Set of HTML Insertion APIs"\*\*
- [chrome-platform-showcase.com](http://chrome-platform-showcase.com/v152/renewed-html-insertion-streaming-methods/server-stream-lab) *(chrome-platform-showcase.com)*
  > \*\*Chrome Platform Showcase & Code Demos\*\*
- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, 24 Mar 2026 04:52:00 -0700 Con...
- [04 · home](https://declarative-partial-updates.paulkinlan-ea.deno.net/04) *(declarative-partial-updates.paulkinlan-ea.deno.net)*
  > 04 · home &larr; back to index 04. Navigation API + DPU Links inside this demo are intercepted by navigation.addEventListener('navigate') , fetched as fragments, and streamed into #content via streamHTMLUnsafe() . URL and history both behave correctl...
- [02 · Streaming fetch](https://declarative-partial-updates.paulkinlan-ea.deno.net/02) *(declarative-partial-updates.paulkinlan-ea.deno.net)*
  > 02 · Streaming fetch &larr; back to index 02. streamHTML into an element A static page loads first. A button kicks off a fetch() whose body is piped into a target element via streamHTMLUnsafe() . Tokens appear as they arrive on the wire. stream into ...
- [03 · HTMX emulation](https://declarative-partial-updates.paulkinlan-ea.deno.net/03) *(declarative-partial-updates.paulkinlan-ea.deno.net)*
  > 03 · HTMX emulation &larr; back to index 03. htmx-style attributes, in 40 lines A tiny client (~40 lines) wires data-get , data-target and data-swap to streamed partial updates. No library. Add data-get="/path" to any element and it works. load news ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17089.html) *(mail-archive.com)*
  > …the PRs are still marked as draft and so not &lt;strong&gt;officially requesting&lt;/strong&gt; review yet, right? We&#x27;re worried that may mean people don&#x27;t realize that their window for providing feedback may be…
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument&lt;/strong&gt;, effectively replacing insertAdjacentHTML.
- [RE: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17049.html) *(mail-archive.com)*
  > On top of them there are going to be two PRs. · &lt;strong&gt;Draft versions of both exist&lt;/strong&gt; in · -- Dan From: Noam Rosenthal &lt;\[email ... to Ship: Renewed HTML insertion&amp;streaming methods On Mon, Jul 20…
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17088.html) *(mail-archive.com)*
  > …PR landing in HTML, it looks like the PRs are &lt;strong&gt;still marked as draft and so not officially requesting review yet&lt;/strong&gt;, right?
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17005.html) *(mail-archive.com)*
  > On Mon, Jul 20, 2026 at 8:03 PM ... to make this into a consistent &lt;strong&gt;API&lt;/strong&gt; surface! &gt; &gt; This seems like something the TAG should have a chance to look at, would you mind filing a TAG review?
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Renewed HTML insertion&amp;streaming methods: &lt;strong&gt;Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument&lt;/strong&gt;, effectively replacing insertAdjacentHTML.
- [Declarative Partial Updates: Streaming HTML Where It Matters Most - DEV Community](https://dev.to/shidhincr/declarative-partial-updates-streaming-html-where-it-matters-most-3aho) *(dev.to · 2026-09-25T12:31:48)*
  > &lt;strong&gt;The first one needs no JavaScript at all&lt;/strong&gt;. The second one fills the gap for content that can&#x27;t come from the initial HTML response.
- [Streaming HTML Out of Order Without JavaScript (2026)](https://umesh-malik.com/blog/streaming-html-out-of-order-without-javascript) *(umesh-malik.com · 2026-07-13T18:30:00)*
  > Use the declarative techniques for the initial render; &lt;strong&gt;layer the JS streamHTML methods on top only for genuinely post-load updates&lt;/strong&gt;.
- [Less JS, more platform: A hands-on test of Declarative Partial Updates \| Amanda Vilela \| Frontend Specialist](https://amandavilela.me/blog/declarative-partial-updates-hands-on-test) *(amandavilela.me · 2026-08-20T00:00:00)*
  > While JavaScript already offers ways to inject &lt;strong&gt;HTML&lt;/strong&gt; such as setHTML, setHTMLUnsafe, innerHTML, outerHTML, createContextualFragment, and…
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17148.html) *(mail-archive.com)*
  > Update: Using the new Github stacked PR feature, we now have a stack of non-draft PRs at https://github.com/whatwg/&lt;strong&gt;html&lt;/strong&gt;/pull/12758 in the last week.
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17090.html) *(mail-archive.com)*
  > On top of them there are going to be two PRs. Draft versions of both · &lt;strong&gt;exist in isolation but they would all need to be rebased on top&lt;/strong&gt; of the
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17149.html) *(mail-archive.com)*
  > …later in August as folks are on OOO. I am &lt;strong&gt;suggesting again to ship this in M154&lt;/strong&gt; (branching at end of August), allowing spec reviewers ample time to raise objections or make additional…
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17190.html) *(mail-archive.com)*
  > LGTM2 On Wed, Aug 12, 2026 at 11:06 AM &#x27;Dan Clark&#x27; via blink-dev &lt; \[email protected\]&gt; wrote: That plan sounds good. &lt;strong&gt;LGTM1 to ship in 154&lt;/strong&gt;, provided we continue to address any concerns or…
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/blog/declarative-partial-updates) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > Learn about new out-of-order streaming capabilities and the renewed &lt;strong&gt;HTML insertion&lt;/strong&gt; and streaming methods available in Chrome.
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/blog/declarative-partial-updates?hl=en) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > Add the HTML as the last child of the element · appendHTMLUnsafe(html, options); · &lt;strong&gt;streamAppendHTMLUnsafe&lt;/strong&gt;(options);
- [Intent to Prototype: Declarative Document Patching](https://groups.google.com/a/chromium.org/g/blink-dev/c/fdsXPaSLWZs/m/RvVFbvtxCAAJ) *(groups.google.com · 2025-07-11T00:00:00)*
  > Stream HTML content out of order, and &lt;strong&gt;update&lt;/strong&gt; an existing document with a stream of encoded &quot;patches&quot; that modify its existing content · On its own, this provides a performance…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700 Contact emails \[ema...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, 24 Mar 2026 04:52:00...
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > …Chrome Status: &lt;strong&gt;https://chromestatus.com/feature/5054329641893888&lt;/strong&gt; Spec PR: whatwg/html#12753
- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com · 2026-06-17T18:03:04)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refres...
- [04 · home](https://declarative-partial-updates.paulkinlan-ea.deno.net/04) *(declarative-partial-updates.paulkinlan-ea.deno.net)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md`)*
  > 04 · home &larr; back to index 04. Navigation API + DPU Links inside this demo are intercepted by navigation.addEventListener('navigate') , fetched as fragments, and streamed into #content via streamHTMLUnsafe() . URL and history both behav...
- [02 · Streaming fetch](https://declarative-partial-updates.paulkinlan-ea.deno.net/02) *(declarative-partial-updates.paulkinlan-ea.deno.net)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md`)*
  > 02 · Streaming fetch &larr; back to index 02. streamHTML into an element A static page loads first. A button kicks off a fetch() whose body is piped into a target element via streamHTMLUnsafe() . Tokens appear as they arrive on the wire. st...
- [03 · HTMX emulation](https://declarative-partial-updates.paulkinlan-ea.deno.net/03) *(declarative-partial-updates.paulkinlan-ea.deno.net)* *(Cites: `https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md`)*
  > 03 · HTMX emulation &larr; back to index 03. htmx-style attributes, in 40 lines A tiny client (~40 lines) wires data-get , data-target and data-swap to streamed partial updates. No library. Add data-get="/path" to any element and it works. ...

## 📚 Platform Documentation & Specifications

- [Coherent story for HTML-setting methods · Issue #11669 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11669) *(github.com)*
- [8.4 Dynamic markup insertion](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [Element: setHTMLUnsafe() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/setHTMLUnsafe) *(developer.mozilla.org)*
- [Element: appendHTMLUnsafe() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/appendHTMLUnsafe) *(developer.mozilla.org)*
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)*
- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/performance/out-of-order-html-streaming.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/performance/out-of-order-html-streaming.md) *(github.com)*
- [modern-web-guidance-src/guides/performance/out-of-order-html-streaming/guide.md at main · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/blob/main/guides/performance/out-of-order-html-streaming/guide.md) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [ShadowRoot: appendHTMLUnsafe() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot/appendHTMLUnsafe) *(developer.mozilla.org)*
- [GitHub - WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 11 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/5054329641893888" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (5 returned)
  - `"Renewed HTML insertion&streaming methods" API` — *Core feature API query* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"one-shot" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"appendHTML" OR "streamAppendHTMLUnsafe" OR "dynamic markup revamped" HTML insertion tutorial` — *Find developer blog posts and guides explaining the renewed HTML insertion and streaming methods.* (8 returned)
  - `"SetHTMLUnsafeOptions" OR "streamAppendHTMLUnsafe" OR "createParserOptions" code example WebIDL` — *Search for precise WebIDL definitions and JavaScript usage examples for streaming and positional HTML methods.* (8 returned)
  - `"declarative-partial-updates" OR "dynamic-markup-revamped" "Intent to" OR "Chromium"` — *Discover browser vendor intent-to-prototype or intent-to-ship threads regarding dynamic markup revamped APIs.* (8 returned)
  - `site:github.com "dynamic-markup-revamped-explainer.md" OR "Renewed HTML insertion"` — *Locate Web standard spec discussions, issues, and developer feedback around new HTML insertion and streaming APIs.* (1 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **13 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "domparser", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "domparser": Chrome 90.9% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 6 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5054329641893888)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5054329641893888)
- [Specification](https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md#resulting-api)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/491743369)
