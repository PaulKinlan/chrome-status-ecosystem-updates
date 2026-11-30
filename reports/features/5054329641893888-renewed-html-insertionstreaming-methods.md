# Renewed HTML insertion&streaming methods

> **Report Week:** 2026-W49 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an existing document.  - Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument, effectively replacing insertAdjacentHTML. - Streaming methods (stream{Append}HTML{Unsafe}) which return a WritableStream, receiving text as input and parsing HMHL. - Passing {runScripts} as part of SetHTMLUnsafeOptions, mimicking createContextualFragment behavior. - Supporting createParserOptions in trusted types, allowing trusted types to override scripting mode and sanitizer.

### Motivation

Updating HTML dynamically from script has multiple disjointed API, each with its own subtle differences. Developers can partially update an element using insertAdjacentHTML, use sanitizer with setHTML, execute scripts with createContextualFragment, stream with detached documents.   This can be confusing and frustrating to web developers, as well as create bugs or security issues if the differences are not well understood.  This change replaces those with a coherent set of methods and arguments, that use the same settings (sanitizer/runScripts) with different variants (where to insert the HTML, stream/one-shot, safe/unsafe) as well as the same support in trusted types.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-02; footprint 430 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The Renewed HTML Insertion & Streaming API modernizes dynamic DOM updates by replacing fragmented, legacy methods like \`insertAdjacentHTML\` and \`createContextualFragment\` with clean positional helpers (\`appendHTML\`, \`prependHTML\`, \`beforeHTML\`, \`afterHTML\`) and native \`WritableStream\`-backed streaming setters (\`streamHTML\`, \`streamAppendHTML\`). Led by Chromium's rollout, the feature unifies sanitization, script execution controls, and Trusted Types integration into a coherent developer experience.

### Recommendations
- Actionable Advice: Web teams can start experimenting with these APIs for progressive enhancement—such as piping streamed network responses directly into DOM elements—while utilizing feature detection (\`'appendHTML' in Element.prototype\`) and available polyfills to gracefully fall back to \`insertAdjacentHTML\` or manual stream handling in browsers where implementation is still underway.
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

- [loaiamr.com](https://www.loaiamr.com/blog/appendhtml-streamappendhtml) *(loaiamr.com)*
  > The \*\*"Renewed HTML insertion & streaming methods"\*\* initiative (part of the broader \*Declarative Partial Updates\* web platform push) solves a long-standing developer pain point: updating existing documents dynamically with markup has historically re...
- [Renewed HTML insertion&streaming methods — Chrome 152 — chrome platform showcase](https://chrome-platform-showcase.com/v152/renewed-html-insertion-streaming-methods) *(chrome-platform-showcase.com)*
  > Renewed HTML insertion&streaming methods — Chrome 152 — chrome platform showcase Shipped in Chrome 154 · listed in Chrome 148, 151 and 152 ChromeStatus records a desktop ship in Chrome 154, which has no page for this feature. It was listed against Ch...
- [Streaming HTML - Ollie Williams](https://olliewilliams.xyz/blog/streaming-html) *(olliewilliams.xyz)*
  > This allows developers to pipe network responses (such as a \`fetch()\` call processed via \`TextDecoderStream\`) straight into a DOM node so content parses and paints progressively as chunks arrive
- [daily.dev](https://daily.dev/posts/declarative-partial-updates-5buxplifg) *(daily.dev)*
  > They emphasize how the combination of declarative out-of-order placeholders (\`&lt;template for&gt;\`) and imperative streaming setters reduces the need to rely on heavy JavaScript client-side frameworks for basic partial page updates and island architecture...
- [livecast.co.jp](https://www.livecast.co.jp/magazine/html-insertion-api-streaming-trusted-types) *(livecast.co.jp)*
  > Because dynamic markup insertion is a classic vector for DOM-based XSS, analysts examine how \`createParserOptions\` allows Trusted Types policies to vet options directly rather than forcing developers to manually string-sanitize chunks or rely on thir...
- [\[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16984.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Renewed HTML insertion&streaming methods Chromestatus Thu, 16 Jul 2026 08:40:50 -0700 Contact emails \[email&#160;pr...
- [\[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg16159.html) *(mail-archive.com)*
  > \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Skip to site navigation (Press enter) \[blink-dev\] Ready for Developer Testing: Renewed HTML insertion&streaming methods Chromestatus Tue, 24 Mar 2026 04:52:00 -0700 Con...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > &lt;strong&gt;Positional methods (before/after/append/prepend/replaceWith) that take HTML as argument, effectively replacing insertAdjacentHTML&lt;/strong&gt;. Streaming methods (stream{Append}HTML{Unsafe}) which return a WritableStream, receiving text as input ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17089.html) *(mail-archive.com)*
  > &gt;&gt; &gt;&gt; &gt;&gt; &gt;&gt; -- Dan &gt;&gt; &gt;&gt; &gt;&gt; &gt;&gt; ... to Ship: Renewed HTML &gt;&gt; insertion&amp;streaming methods &gt;&gt; &gt;&gt; &gt;&gt; &gt;&gt; &gt;&gt; &gt;&gt; On Mon, Jul 20, 2026 at 8:03 PM &#x27;Dan Clark&#x...
- [RE: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17049.html) *(mail-archive.com)*
  > Draft versions of both exist in isolation but they would all need to be rebased on top of the stack: https://github.com/whatwg/html/pull/12528 (positional methods to replace insertAdjacentHTML) https://github.com/whatwg/html/pull/11631 (streamHTML\*) ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17088.html) *(mail-archive.com)*
  > &gt; &gt; &gt; &gt; -- Dan &gt; &gt; &gt; &gt; \*From:\* ... Intent to Ship: Renewed HTML &gt; insertion&amp;streaming methods &gt; &gt; &gt; &gt; &gt; &gt; On Mon, Jul 20, 2026 at 8:03 PM &#x27;Dan Clark&#x27; via blink-dev &lt; &gt; \[email protected\]...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17005.html) *(mail-archive.com)*
  > Draft versions of both exist in isolation but they would all need to be rebased on top of the stack: https://github.com/whatwg/html/pull/12528 (positional methods to replace insertAdjacentHTML) https://github.com/whatwg/html/pull/11631 (streamHTML\*) ...
- [Chrome Release 157](https://chromestatuslite.com/?version=157) *(chromestatuslite.com)*
  > Add \`styleDuration\` and ... Frame API, enabling developers to distinguish style and layout times. # This feature was specified in this Spec. Expose multiple HTML setting methods that provide a coherent story for dynamically inserting markup into an e...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17148.html) *(mail-archive.com)*
  > Update: Using the new Github stacked PR feature, we now have a stack of non-draft PRs at &lt;strong&gt;https://github.com/whatwg/html/pull/12758&lt;/strong&gt; in the last week. It is being reviewed by Mozilla folks. We&#x27;ve found a few issues and fixed them ...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17149.html) *(mail-archive.com)*
  > That plan sounds good. LGTM1 to ship in 154, provided we continue to address any concerns or feedback that come in up to that point · On Wednesday, August 12, 2026 at 3:04:40 AM UTC-7 \[email protected\] wrote: &gt; Update: &gt; Using the new Github st...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17151.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&amp;streaming methods · Rick Byers Wed, 12 Aug 2026 08:09:52 -0700 · LGTM2 On Wed, Aug 12, 2026 at 11:06 AM &#x27;Dan Clark&#x27; via blink-dev &lt; \[e...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17190.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&amp;streaming methods · Alex Russell Mon, 17 Aug 2026 11:39:18 -0700 · LGTM3; very excited to see these landing. On Wednesday, August 12, 2026 at 8:09:...
- [Re: \[blink-dev\] Re: Intent to Ship: Renewed HTML insertion&streaming methods](http://www.mail-archive.com/blink-dev@chromium.org/msg17103.html) *(mail-archive.com)*
  > Thanks Noam! I saw this news that might be helpful here: https://github.blog/changelog/2026-07-30-stacked-pull-requests-are-now-in-public-preview/ · On Wednesday, July 29, 2026 at 2:02:34 PM UTC-7 \[email protected\] wrote: &gt; &gt;&gt; &gt; &gt;&gt; ...
- [Chrome Declarative Partial Updates: Native HTML Streaming in 148 \| byteiota](https://byteiota.com/chrome-declarative-partial-updates-native-html-streaming-in-148) *(byteiota.com · 2026-06-04T05:07:53)*
  > Chrome is shipping something the web platform has needed for twenty years: &lt;strong&gt;a native way to stream HTML into specific DOM slots as server data resolves — no JavaScript library required&lt;/strong&gt;.
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/blog/declarative-partial-updates) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > See the explainer for more details ... in many ways, including &lt;strong&gt;processing &lt;template for&gt; instructions as they are added to the main document and deferring defer scripts until the end of the stream&lt;/strong&gt;....
- [JavaScript Gets a New Set of HTML Insertion APIs — Amit Merchant — A blog on PHP, JavaScript, and more](https://www.amitmerchant.com/javascript-gets-a-new-set-of-html-insertion-apis) *(amitmerchant.com · 2026-11-24T04:18:54)*
  > There’s also a streaming Unsafe variant, such as streamAppendHTMLUnsafe(), when you need the behaviour provided by the unsafe insertion methods.
- [How Declarative Partial Updates Work in HTML](https://www.freecodecamp.org/news/how-declarative-partial-updates-work-in-html) *(freecodecamp.org · 2026-05-29T20:20:47)*
  > That means &lt;strong&gt;declarative patching applies inside that parsed fragment&lt;/strong&gt;. It doesn&#x27;t automatically search the whole existing document and update old placeholders outside the fragment. This distinction matters because document streami...
- [Microsoft Edge 157 web platform release notes (Nov. 5, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/157) *(learn.microsoft.com · 2026-11-19T08:58:25)*
  > Additionally, you can set the runScripts option to true when calling any of the unsafe HTML insertion or streaming methods, to allow the method to run scripts in a similar fashion to createContextualFragment(). Trusted Types policies can also overrid...
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/blog/declarative-partial-updates?hl=en) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > Integration of streaming with the Trusted Types API requires using a new createParserOptions method which allows injecting a sanitizer to any HTML setting operation.
- [Trusted Types](https://w3c.github.io/trusted-types/dist/spec) *(w3c.github.io · 2024-05-14T00:00:00)*
  > Note: When enforcing Trusted Types on HTML injection sinks that parse markup (such as setHTMLUnsafe() or innerHTML), a TrustedHTMLParserOptions object (obtained from createParserOptions or provided by a default policy) allows raw strings to be parsed...
- [HTML Standard — Dynamic markup insertion, DOM parsing and serialization APIs, HTML sanitization（日本語訳）](https://triple-underscore.github.io/HTML-dynamic-markup-insertion-ja.html) *(triple-underscore.github.io)*
  > \`TRUSTED-TYPES$r は施行され， %options は \`TrustedHTMLParserOptions$I ~objでない 【したがって \`SetHTMLUnsafeOptions$I 辞書である】下では、 次に挙げる場合に \`TypeError$E が投出される · ある\`既定の施策$が \`createParserOptions$c ~callbackを定義...
- [Declarative partial updates  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/declarative-partial-updates) *(developer.chrome.com · 2026-09-08T00:00:00)*
  > These &quot;unsafe&quot; methods switch off the sanitizer by default, and you can specify a custom sanitizer if you want. These methods also allow scripts to be run with an optional runScripts option—which defaults to false. Like setHTML, setHTMLUnsa...
- [Declarative Partial Updates: Out-of-Order HTML Streaming Without a Framework - DEV Community](https://dev.to/grimicorn/declarative-partial-updates-out-of-order-html-streaming-without-a-framework-1086) *(dev.to · 2026-08-22T08:06:02)*
  > Every one has an Unsafe twin. The naming is the whole point: &lt;strong&gt;the plain versions sanitize by default, the Unsafe versions do not and additionally accept runScripts: true if you actually want scripts to execute&lt;/strong&gt;.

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

- [HTML enhanced setter and streaming methods · Issue #4117 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4117) *(github.com)*
- [New HTML setters by tunetheweb · Pull Request #46127 · mdn/content · GitHub](https://github.com/mdn/content/pull/46127) *(github.com)*
- [Move TrustedParserOptions to TrustedHTMLParserOptions by tunetheweb · Pull Request #30463 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30463) *(github.com)*
- [8.4 Dynamic markup insertion](https://html.spec.whatwg.org/multipage/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [declarative-partial-updates/patching-explainer.md at main · WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates/blob/main/patching-explainer.md) *(github.com)*
- [HTML Standard, Edition for Web Developers](https://html.spec.whatwg.org/dev/dynamic-markup-insertion.html) *(html.spec.whatwg.org)*
- [\[Sanitizer API\] Implement streamHTML and streamAppendHTML by hjanuschka · Pull Request #82617 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/82617) *(github.com)*
- [Coherent story for HTML-setting methods · Issue #11669 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11669) *(github.com)*
- [GitHub - WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates) *(github.com)*
- [GitHub - foolip/declarative-partial-updates · GitHub](https://github.com/foolip/declarative-partial-updates) *(github.com)*
- [declarative-partial-updates/fragment-include-explainer.md at main · WICG/declarative-partial-updates · GitHub](https://github.com/WICG/declarative-partial-updates/blob/main/fragment-include-explainer.md) *(github.com)*
- [GitHub - shuta13/web-standards-spa: SPA with Web Standards · GitHub](https://github.com/shuta13/web-standards-spa) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 11 planned queries — **36 verified relevant**
  - `"chromestatus.com/feature/5054329641893888" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (2 returned)
  - `"Renewed HTML insertion&streaming methods" API` — *Core feature API query* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"one-shot" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Renewed HTML insertion&streaming methods" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"dynamic markup revamp" OR "streamAppendHTMLUnsafe" html insertion tutorial explainer` — *Find developer tutorials and blog posts explaining the new HTML insertion and streaming APIs.* (8 returned)
  - `"streamAppendHTMLUnsafe" OR "SetHTMLUnsafeOptions" OR "createParserOptions" WebIDL code example` — *Search for code samples, API syntax, and WebIDL definitions for new HTML insertion and streaming methods.* (8 returned)
  - `"declarative-partial-updates" OR "dynamic-markup-revamped-explainer" site:github.com OR site:chromestatus.com` — *Track browser vendor adoption, specification drafts, and Intent to Prototype announcements on GitHub and ChromeStatus.* (8 returned)
  - `"insertAdjacentHTML" ("streamAppendHTML" OR "setHTMLUnsafe" OR "runScripts") community discussion` — *Discover developer reactions and comparisons between legacy insertAdjacentHTML and the proposed HTML insertion/streaming methods.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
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
