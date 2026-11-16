# Renewed HTML insertion&streaming methods

> **Report Week:** 2026-W47 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an existing document.  - Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument, effectively replacing insertAdjacentHTML. - Streaming methods (stream{Append}HTML{Unsafe}) which return a WritableStream, receiving text as input and parsing HMHL. - Passing {runScripts} as part of SetHTMLUnsafeOptions, mimicking createContextualFragment behavior. - Supporting createParserOptions in trusted types, allowing trusted types to override scripting mode and sanitizer.

### Motivation

Updating HTML dynamically from script has multiple disjointed API, each with its own subtle differences. Developers can partially update an element using insertAdjacentHTML, use sanitizer with setHTML, execute scripts with createContextualFragment, stream with detached documents.   This can be confusing and frustrating to web developers, as well as create bugs or security issues if the differences are not well understood.  This change replaces those with a coherent set of methods and arguments, that use the same settings (sanitizer/runScripts) with different variants (where to insert the HTML, stream/one-shot, safe/unsafe) as well as the same support in trusted types.

## Ecosystem Status

- **Momentum:** Moderate (+80 points since 2026-10-19; footprint 430 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The renewed HTML insertion and streaming methods modernize legacy, fragmented DOM insertion APIs into a coherent suite of positional, streaming, and safe/unsafe methods. Shipping natively in Chromium (Chrome 157), the feature achieves strong engine consensus, backed by a positive position from Mozilla and active interest from WebKit. Web developers view the API as a major upgrade for server-driven UI architectures because it allows network streams to pipe directly into DOM elements without custom parsing.

### Recommendations
- Actionable Advice: Web development teams should begin adopting these new insertion and streaming APIs via progressive enhancement or polyfills. For production codebases, check for method availability on Element.prototype before calling streaming sinks like streamHTMLUnsafe() or positional methods, while preserving fallback paths for older browser engines.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @o-t-w: "This feature is due to ship in \[Chrome 154\](https://developer.chrome.com/blog/chrome-154-beta?hl=en#renewed\_html\_insertion\_and\_streaming\_methods). Moz..."
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "Generally we want 7 days to pass. This has happened here. 🙂..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [HTML streaming & revamped DOM parsing](https://github.com/WebKit/standards-positions/issues/629) [open]
- **Mozilla:** [HTML streaming & revamped DOM parsing](https://github.com/mozilla/standards-positions/issues/1370) [closed]

## Web-features Group

*group-level data: web-features [`domparser`](https://webstatus.dev/features/domparser)*

- Share of tests passing in the web-features group `domparser` on [wpt.fyi](https://wpt.fyi/results?q=feature:domparser) (via webstatus.dev) — stable: Chrome 90.5% · Edge 90.5% · Firefox 95.2% · Safari 81%; experimental: Chrome 90.5% · Edge 90.5% · Firefox 95.2% · Safari 90.5%

## 📰 Ecosystem Blogs & Articles

- [shwcs.net](https://www.shwcs.net/capability/html-streaming) *(shwcs.net)*
  > Replaces \`insertAdjacentHTML\` with descriptive, positional DOM methods: \`beforeHTML()\`, \`afterHTML()\`, \`prependHTML()\`, \`appendHTML()\`, and \`replaceWithHTML()\` (along with their \`Unsafe\` variants) Returns a native \`WritableStream\`, allowing developer...
- [Streaming HTML - Ollie Williams](https://olliewilliams.xyz/blog/streaming-html) *(olliewilliams.xyz)*
  > Replaces \`insertAdjacentHTML\` with descriptive, positional DOM methods: \`beforeHTML()\`, \`afterHTML()\`, \`prependHTML()\`, \`appendHTML()\`, and \`replaceWithHTML()\` (along with their \`Unsafe\` variants) Introduces methods like \`streamHTML()\`, \`streamAppend...
- [substack.com](https://modernwebweekly.substack.com/p/out-of-order-streaming-html-is-coming) *(modernwebweekly.substack.com)*
  > Returns a native \`WritableStream\`, allowing developers to directly pipe network streams (e.g., \`fetch().textStream()\`) straight into the DOM without buffering the whole payload \*\*Source:\*\* \*Ollie Williams ("Streaming HTML")\* & \*Modern Web Weekly ("Ou...
- [Out-of-Order (OOO) HTML Streaming  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/performance/out-of-order-html-streaming) *(developer.chrome.com)*
  > Passing \`{ runScripts: true }\` inside \`SetHTMLUnsafeOptions\` allows scripts within injected content to run (matching the behavior of \`createContextualFragment\`) \*\*Safe variants\*\* automatically sanitize markup by stripping \`&lt;script&gt;\` tags and risky ev...
- [chrome.com](https://developer.chrome.com/docs/web-platform/declarative-partial-updates) *(developer.chrome.com)*
  > \*\*Source:\*\* \*Chrome Platform Status ("Renewed HTML insertion & streaming methods")\* & \*Chrome for Developers ("Declarative partial updates / Out-of-Order HTML Streaming")\* Explores how imperative streaming methods (\`streamHTMLUnsafe\`) work hand-in-ha...
- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, 24 Mar 2026 04:52:00 -0700 Con...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument, effectively replacing insertAdjacentHTML&lt;/strong&gt;. Streaming methods (stream{Append}HTML{Unsafe}) which return a WritableStream, receiving text as input ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17089.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods Noam Rosenthal Wed, 29 Jul 2026 09:12:28 -0700 On Wed, Jul...
- [RE: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17049.html) *(mail-archive.com)*
  > -- Dan From: Noam Rosenthal &lt;\[email ... to Ship: Renewed HTML insertion&amp;streaming methods On Mon, Jul 20, 2026 at 8:03 PM &#x27;Dan Clark&#x27; via blink-dev &lt;\[email protected\]&lt;mailto:\[email protected\]&gt;&gt; wrote: &gt; &gt; Thanks for...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17005.html) *(mail-archive.com)*
  > Draft versions of both exist in isolation but they would all need to be rebased on top of the stack: https://github.com/whatwg/html/pull/12528 (positional methods to replace insertAdjacentHTML) https://github.com/whatwg/html/pull/11631 (streamHTML\*) ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17088.html) *(mail-archive.com)*
  > &gt; &gt; &gt; &gt; -- Dan &gt; &gt; &gt; &gt; \*From:\* ... Intent to Ship: Renewed HTML &gt; insertion&amp;streaming methods &gt; &gt; &gt; &gt; &gt; &gt; On Mon, Jul 20, 2026 at 8:03 PM &#x27;Dan Clark&#x27; via blink-dev &lt; &gt; \[email protected\]...
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Add \`styleDuration\` and ... Frame API, enabling developers to distinguish style and layout times. # This feature was specified in this Spec. Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an e...
- [Streaming HTML Out of Order Without JavaScript (2026)](https://umesh-malik.com/blog/streaming-html-out-of-order-without-javascript) *(umesh-malik.com · 2026-07-13T18:30:00)*
  > The second half of DPU modernizes DOM insertion for content that arrives after the initial page — think live dashboards or infinite scroll. It replaces the messy innerHTML / insertAdjacentHTML landscape with a consistent, sanitizer-aware, Streams-int...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17148.html) *(mail-archive.com)*
  > Update: Using the new Github stacked PR feature, we now have a stack of non-draft PRs at &lt;strong&gt;https://github.com/whatwg/html/pull/12758&lt;/strong&gt; in the last week. It is being reviewed by Mozilla folks. We&#x27;ve found a few issues and fixed them ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17190.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&amp;streaming methods · Alex Russell Mon, 17 Aug 2026 11:39:18 -0700 · LGTM3; very excited to see these landing. On Wednesday, August 12, 2026 at 8:09:...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17149.html) *(mail-archive.com)*
  > That plan sounds good. LGTM1 to ship in 154, provided we continue to address any concerns or feedback that come in up to that point · On Wednesday, August 12, 2026 at 3:04:40 AM UTC-7 \[email protected\] wrote: &gt; Update: &gt; Using the new Github st...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17151.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&amp;streaming methods · Rick Byers Wed, 12 Aug 2026 08:09:52 -0700 · LGTM2 On Wed, Aug 12, 2026 at 11:06 AM &#x27;Dan Clark&#x27; via blink-dev &lt; \[e...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17103.html) *(mail-archive.com)*
  > Thanks Noam! I saw this news that might be helpful here: https://github.blog/changelog/2026-07-30-stacked-pull-requests-are-now-in-public-preview/ · On Wednesday, July 29, 2026 at 2:02:34 PM UTC-7 \[email protected\] wrote: &gt; &gt;&gt; &gt; &gt;&gt; ...
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/blog/declarative-partial-updates) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > The first two new sets of APIs make it easier to deliver HTML in a less linear fashion, whether out-of-order in the HTML document itself, or through easier ways to dynamically insert HTML into existing documents using new JavaScript APIs.
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-05T00:00:00)*
  > Additionally, you can set the runScripts option to true when calling any of the unsafe HTML insertion or streaming methods, to allow the method to run scripts in a similar fashion to createContextualFragment(). Trusted Types policies can also overrid...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta) *(developer.chrome.com · 2026-09-16T00:00:00)*
  > Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an existing document: Positional methods (before(), after(), append(), prepend(), replaceWith()) that take HTML as argument, effectively replacin...
- [How Declarative Partial Updates Work in HTML](https://www.freecodecamp.org/news/how-declarative-partial-updates-work-in-html) *(freecodecamp.org · 2026-05-29T20:20:47)*
  > Some insert beside content. Some parse in a specific context. Some interact with sanitization and security rules differently. Chrome&#x27;s declarative partial updates work also includes a revamped set of HTML insertion and streaming APIs, aiming to ...
- [Chrome 154 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-154-beta) *(developer.chrome.com · 2026-09-02T00:00:00)*
  > &lt;strong&gt;Exposes multiple HTML setting methods that provide a coherent approach for dynamically inserting markup into an existing document&lt;/strong&gt;: Positional methods (before(), after(), append(), prepend(), and replaceWith()) that take HTML as an ar...
- [Chrome 155 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-155-beta?hl=en) *(developer.chrome.com)*
  > Streaming methods (streamAppendHTML(), streamAppendHTMLUnsafe(), etc.) which return a WritableStream. Passing {runScripts} as part of SetHTMLUnsafeOptions, mimicking createContextualFragment behavior.
- [Declarative partial updates \| declarative-partial-updates](https://wicg.github.io/declarative-partial-updates) *(wicg.github.io)*
  > HTML primitives for updating parts of a document without a full page refresh Addresses HTML streaming, and potentially sets the stage for client side includes · This is an living explainer. It is continuously updated as we receive more feedback and u...
- [Declarative Partial Updates experiments](https://declarative-partial-updates.paulkinlan-ea.deno.net) *(declarative-partial-updates.paulkinlan-ea.deno.net)*
  > WICG/declarative-partial-updates — Specification repo with explainers and issues. Patching explainer — &lt;?start&gt;/&lt;?end&gt; markers and &lt;template for&gt;. Dynamic-markup explainer — The new streamHTMLUnsafe() / append / prepend / replace me...
- [HTML's Biggest Update in a Decade: Declarative Partial Updates](https://pbxscience.com/htmls-biggest-update-in-a-decade-declarative-partial-updates) *(pbxscience.com · 2026-06-06T17:47:28)*
  > If the proposal achieves cross-browser adoption, the answer to “how do I show dynamic server content without a heavy JavaScript framework?” would become: you stream HTML, and the browser handles it. Full stop. That era is not here yet. But for the fi...
- [Declarative Partial Updates: Out-of-Order HTML Streaming Without a Framework \| Dan Holloran](https://danholloran.me/posts/declarative-partial-updates-out-of-order-html-streaming-without-a-framework) *(danholloran.me · 2026-08-20T07:07:27)*
  > Ask yourself, honestly, which of innerHTML, setHTML, setHTMLUnsafe, insertAdjacentHTML, and createContextualFragment sanitize their input, which run &lt;script&gt; tags, and which respect Trusted Types. Nobody remembers, because the answers were neve...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700 Contact emails \[ema...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, 24 Mar 2026 04:52:00...
- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com · 2026-06-17T18:03:04)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refres...
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You s...
- [Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30463) *(github.com)* *(Cites: `https://chromestatus.com/feature/5054329641893888`)*
  > Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab...

## 📚 Platform Documentation & Specifications

- [8.4 Dynamic markup insertion](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [github.com](https://github.com/GoogleChrome/modern-web-guidance-src/blob/main/guides/performance/out-of-order-html-streaming/guide.md) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Element/setHTMLUnsafe) *(developer.mozilla.org)*
- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com)*
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)*
- [Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30463) *(github.com)*
- [edge-developer/microsoft-edge/web-platform/release-notes/157.md at main · MicrosoftDocs/edge-developer · GitHub](https://github.com/MicrosoftDocs/edge-developer/blob/main/microsoft-edge/web-platform/release-notes/157.md) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [GitHub - WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates) *(github.com)*
- [declarative-partial-updates/patching-explainer.md at main · WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates/blob/main/patching-explainer.md) *(github.com)*
- [declarative-partial-updates/fragment-include-explainer.md at main · WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates/blob/main/fragment-include-explainer.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 11 planned queries — **35 verified relevant**
  - `"chromestatus.com/feature/5054329641893888" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (2 returned)
  - `"Renewed HTML insertion&streaming methods" API` — *Core feature API query* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"one-shot" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (4 returned)
  - `"dynamic markup revamped" OR "streamAppendHTMLUnsafe" html insertion` — *Searches for blog posts and developer guides explaining the renewed HTML insertion and streaming APIs.* (8 returned)
  - `"streamAppendHTMLUnsafe" OR "SetHTMLUnsafeOptions" "runScripts"` — *Discovers code examples, WebIDL signatures, and usage of the new positional and streaming HTML methods.* (8 returned)
  - `"declarative-partial-updates" "dynamic-markup-revamped" OR "WICG/declarative-partial-updates"` — *Tracks spec progress, browser engine implementations, and standardization status in WICG.* (8 returned)
  - `"insertAdjacentHTML" replacement OR alternative "streamAppendHTML" OR "runScripts"` — *Finds web developer discussions and feedback on replacing insertAdjacentHTML with unified HTML insertion methods.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 2 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *widely*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "domparser", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "domparser": Chrome 90.5% passing (stable)*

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
