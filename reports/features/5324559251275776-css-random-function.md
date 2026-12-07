# CSS random() function

> **Report Week:** 2026-W50 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

The random() function brings generative randomness to CSS, allowing web authors to generate a random numeric value within a specified range.  For example, web authors can use random() to scatter elements randomly within their container: .dot {   /\* Position each dot randomly \*/   position: absolute;   top: random(0%, 100%);   left: random(0%, 100%); }  This feature also includes caching controls. By default, each random() function resolves to a new, distinct value. Web authors can override this default by passing a &lt;random-key&gt; value as the function's first argument to control how random values are shared across properties and elements.

### Motivation

The CSS random() function provides a native way to generate random values directly in CSS without relying on JavaScript, reducing code complexity while making it easier for developers to create varied and dynamic designs.

## Ecosystem Status

- **Momentum:** Moderate (+98 points since 2026-11-02; footprint 505 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS random() function from the CSS Values and Units Module Level 5 brings native numeric randomness directly into stylesheets, eliminating the need for JavaScript Math.random() inline style mutations or preprocessor build scripts. Following WebKit's early implementation, Chrome 156 enabled the feature by default, with Firefox 161 completing cross-browser availability across major engines. Browser vendors have reached full consensus on the syntax, per-element default scoping, and key-based caching controls.

### Recommendations
- Actionable Advice: Web teams can immediately adopt CSS random() for non-critical UI flourishes, micro-animations, and organic layout variations using progressive enhancement wrapped in @supports (rotate: random(-5deg, 5deg)) queries. For critical layouts requiring backwards compatibility with legacy browser versions, build-time tools like PostCSS random function plugins or fallback script loops should be retained.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Yeah the thing the WG settled on was a lot saner than the initial proposal :)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X" (0 points, 0 comments).

## Standards Positions

- **Mozilla:** [CSS Values 5: random()](https://github.com/mozilla/standards-positions/issues/809) [closed]

## Web-features Group

*group-level data: web-features [`random-function`](https://webstatus.dev/features/random-function)*

- Share of tests passing in the web-features group `random-function` on [wpt.fyi](https://wpt.fyi/results?q=feature:random-function) (via webstatus.dev) — stable: Chrome 16.7% · Edge 16.7% · Firefox 16.7% · Safari 25%; experimental: Chrome 25% · Edge 25% · Firefox 91.7% · Safari 66.7%

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X](https://x.com/webkit/status/1958608369134280951) — *by @webkit, 0 likes/RTs, 0 replies*

## Packages & Polyfills

- [@csstools/postcss-random-function](https://www.npmjs.com/package/@csstools/postcss-random-function) `v4.0.6` — Use the random function in CSS
- [@kingoftac/postcss-plugin-random](https://www.npmjs.com/package/@kingoftac/postcss-plugin-random) `v0.1.3` — A PostCSS plugin for the upcoming CSS random() function.

## 📰 Ecosystem Blogs & Articles

- [Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine](https://www.smashingmagazine.com/2026/10/embracing-playful-imperfection-css-random-function) *(smashingmagazine.com)*
  > It eliminates the need for JavaScript \`Math.random()\` loops, preprocessor generator scripts, or ugly inline-style mutations to create dynamic, organic, or varied layouts De Ruyte explores how design systems—traditionally built on strict consistency a...
- [CSS random() Function for Per-Element Random Values](https://modern-css.com/random-values-without-javascript) *(modern-css.com)*
  > It eliminates the need for JavaScript \`Math.random()\` loops, preprocessor generator scripts, or ugly inline-style mutations to create dynamic, organic, or varied layouts It highlights practical UI touches like scattering confetti, staggering staggere...
- [CSS random() \| Erik Runyon](https://erikrunyon.com/2025/10/css-random) *(erikrunyon.com)*
  > \*\*Basic Syntax:\*\* \`random(\[&lt;random-key&gt;\]?, min, max \[, step\]?)\` \*\*Current Community Critiques:\*\* Developers note that while numeric and dimension randomness is covered well, current limitations prevent \`random()\` from being used directly inside strin...
- [medium.com](https://medium.com/@arnoldgunter/why-i-love-to-use-the-new-css-random-function-2a7a0cb56500) *(medium.com)*
  > \*\*Unit Support:\*\* Works across length, time, angle, and percentage dimensions (\`px\`, \`rem\`, \`%\`, \`deg\`, \`s\`, \`turn\`), as long as the minimum and maximum parameters share matching units \*\*Top Real-World Use Cases:\*\* Random starfields, dynamic \`rotate(...
- [google.com](https://groups.google.com/a/mozilla.org/g/dev-platform/c/7vPYZGNHdvQ/m/Acsqc47bBQAJ) *(groups.google.com)*
  > Authors can override value generation using an optional \`&lt;random-key&gt;\` parameter (such as \`--my-seed\` or scope keywords like \`element-scoped\` or \`--global\`) to share random base values across properties or synchronize animations across related elemen...
- [CSS Values and Units Module Level 5](https://drafts.csswg.org/css-values-5) *(drafts.csswg.org)*
  > \*\*Companion Function (\`random-item()\`):\*\* Specified alongside \`random()\`, allowing authors to pick non-numeric values or tokens at random from a list (e.g., picking randomly between font stacks, colors, or CSS keywords)
- [Experimenting with the new pure CSS random() function \| Polypane](https://polypane.app/blog/experimenting-with-the-new-pure-css-random-function) *(polypane.app)*
  > \*\*Polypane:\*\* \*"Experimenting with the new pure CSS random() function"\* Provides an in-depth, hands-on look at seven creative visual demos including bokeh particle effects, falling petals, shaky grids, and aurora simulations
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| CSS-Tricks](https://css-tricks.com/css-random-function-polyfill) *(css-tricks.com)*
  > \*\*CSS-Tricks:\*\* \*"Let's Use the Emergent CSS random() Function in all the Browsers"\* & Reference Guides Discusses the architectural philosophy of moving randomness into CSS under the \*\*Rule of Least Power\*\* (using the simplest, least imperative langu...
- [\[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17310.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS random() function 'Munira Tursunova' via blink-dev Wed, 26 Aug 2026 12:48:09 -0700 \*Contact emails\* \[email&#160;protected\] \*Explai...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17344.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Yoav Weiss (@Shopify) Wed, 02 Sep 2026 08:13:20 -0700 LGTM2 On Wed, Sep 2, 2026 at 5:12 PM Rick Byers &lt; ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17343.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Rick Byers Wed, 02 Sep 2026 08:12:47 -0700 LGTM1 On Wed, Aug 26, 2026 at 3:47 PM 'Munira Tursunova' via ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17350.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Daniel Bratell Wed, 02 Sep 2026 10:43:42 -0700 LGTM3 /Daniel On 2026-09-02 17:12, Yoav Weiss (@Shopify) ...
- [CSS Random() Snow](https://codepen.io/DenDionigi/pen/ogxJdqr) *(codepen.io)*
  > …snow.&lt;/p&gt; &lt;a &lt;strong&gt;href=&quot;//webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/&quot; class=&quot;btn&quot; target=&quot;blank&quot; aria-label=&quot;discover…
- [Jon Davis (@jondavis@mastodon.social) - Mastodon](https://mastodon.social/@jondavis) *(mastodon.social)*
  > Jon Davis&lt;p&gt;The &lt;strong&gt;WebKit blog&lt;/strong&gt; talks about &quot;&lt;strong&gt;Rolling the Dice with CSS random&lt;/strong&gt;()&quot;. 97 Posts, 72 Following, 1.48K Followers · Web technologies evangelist…
- [Note: graphe de rado et nombres univers - TOPISTO Bookmarks](https://topisto.net/bookmarks/doc/html/Static%20analysis?iiquNw=) *(topisto.net)*
  > &lt;strong&gt;https://webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/ August 24, 2025 at 1:13:27 AM GMT+2 · permalien · · · https://youtu.be/cdAMq2KcF4w?si=eAQyruhJIutc-0a2 · Bridge web site to…
- [FrontEnd Development – Telegram](https://t.me/s/fedevelopment/9807) *(t.me)*
  > …create a random color, or anything you want — all without any JavaScript. - &lt;strong&gt;https://webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt; #css
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17357.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Vladimir Levin Wed, 02 Sep 2026 13:03:37 -0700 LGTM3 On Wednesday, September 2, 2026 at 11:13:19 AM UTC-...
- [Rolling the dice with CSS random() \| Hacker News](https://news.ycombinator.com/item?id=44977833) *(news.ycombinator.com · 2025-08-25T04:14:08)*
  > Spec: &lt;strong&gt;https://www.w3.org/TR/css-values-5/#randomness&lt;/strong&gt; · Only Safari supports it for now, it seems.
- [A polyfill for CSS random(), while the browsers catch up — HTML & CSS News](https://news.html.to/css-random-polyfill-preview) *(news.html.to · 2026-09-09T00:00:00)*
  > …is a JavaScript package that reads computed styles on page load and &lt;strong&gt;substitutes concrete values in for the random() calls&lt;/strong&gt;.
- [The CSS random() function](https://sandeep.ramgolam.com/blog/css-random-function-guide) *(sandeep.ramgolam.com)*
  > …heard about the CSS random() function? It&#x27;s an experimental feature that basically &lt;strong&gt;gives you Math.random() directly in your stylesheets&lt;/strong&gt;. No JS needed!
- [Exploring the CSS random() Function](https://blog.openreplay.com/css-random-function) *(blog.openreplay.com · 2026-03-17T00:00:00)*
  > The CSS random() function, part of the CSS Values and Units Module Level 5 specification, &lt;strong&gt;lets stylesheets generate random numeric values&lt;/strong&gt;…
- [Random Numbers in CSS: From Workarounds to Native Support \| Digital Thrive US](https://digitalthriveai.com/en-us/resources/web-development/random-numbers-css) *(digitalthriveai.com)*
  > Named idents provide a mechanism for sharing a &lt;strong&gt;random&lt;/strong&gt; value across multiple random() calls within the same element.
- [Very Early Playing with random() in CSS – Master.dev Blog](https://frontendmasters.com/blog/very-early-playing-with-random-in-css) *(frontendmasters.com · 2025-08-25T00:00:00)*
  > (Only Safari Technical Preview!) Awfully cool \`&lt;strong&gt;random&lt;/strong&gt;()\` is coming in &lt;strong&gt;CSS&lt;/strong&gt;. The design possibilities are quite cool.
- [CSS random() vs. the Math.random() custom property trick: what to keep now that Firefox ships it - DEV Community](https://dev.to/pouyamoradzad/css-random-vs-the-mathrandom-custom-property-trick-what-to-keep-now-that-firefox-ships-it-4i6a) *(dev.to · 2026-12-01T13:44:44)*
  > The first argument, the &lt;&lt;strong&gt;random-key&gt;, is what fixes this&lt;/strong&gt;. An unregistered custom property holding random() does not hold a number.
- [Understanding CSS random() - Piccalilli](https://piccalil.li/blog/understanding-css-random) *(piccalil.li · 2026-11-18T00:00:00)*
  > …it to calculate a value between -2.5deg and 2.5deg, and &lt;strong&gt;creates a cache key — an invisible identifier that represents the random seed&lt;/strong&gt;.
- [CSS random() remembers its roll, and the cache key decides when - DEV Community](https://dev.to/leobaniak/css-random-remembers-its-roll-and-the-cache-key-decides-when-197h) *(dev.to · 2026-11-21T16:07:30)*
  > Whether two calls share a seed comes down to the cache key, and Marquis says the &lt;strong&gt;default key is scoped to the element, the property name&lt;/strong&gt;…
- [Throwing Confetti with CSS Random - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/throwing-confetti-with-css-random) *(schalkneethling.com · 2026-07-13T00:00:00)*
  > &lt;strong&gt;Safari rejects property-scoped and property-index-scoped, and discards random() inside a registered custom property&lt;/strong&gt;, both of which…
- [CSS math-random() in Production: Native Randomness Without JavaScript](https://www.sitepoint.com/css-mathrandom-in-production-native-randomness-without-javascript) *(sitepoint.com · 2026-05-10T09:49:59)*
  > As of mid-2025, &lt;strong&gt;no browser ships random()&lt;/strong&gt; in its stable release channel.
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| daily.dev](https://daily.dev/posts/let-s-use-the-emergent-css-random-function-in-all-the-browsers-yi8ggjuka) *(daily.dev · 2026-09-13T19:59:16)*
  > Safari became the first browser to support the CSS random() spec, &lt;strong&gt;shipping it in late 2025&lt;/strong&gt; as part of an update focused on solving common…
- [CSS random() Polyfill Brings Native Randomness to Every Browser \| Art Direction Daily](https://artdirectiondaily.com/issues/2026-08-31-css-rolls-its-own-dice.html) *(artdirectiondaily.com · 2026-08-31T00:00:00)*
  > Lee Meyer&#x27;s &lt;strong&gt;css-random&lt;/strong&gt;-polyfill closes the gap: write the expression into a custom property and every other browser resolves it too…
- [\[webkit-changes\] \[WebKit/WebKit\] b3ba78: Implement CSS Values 5 random()](https://www.mail-archive.com/webkit-changes@lists.webkit.org/msg224753.html) *(mail-archive.com)*
  > A conservative approach was take ... we use the existence of any &lt;strong&gt;random&lt;/strong&gt; key map on an element as indicator that the element&#x27;s style should not be shared.
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > By default, each &lt;strong&gt;random&lt;/strong&gt;() &lt;strong&gt;function&lt;/strong&gt; resolves to a new, distinct value.
- [WebKit Features for Safari 26.5 \| WebKit](https://webkit.org/blog/17938/webkit-features-for-safari-26-5) *(webkit.org · 2026-05-11T18:20:26)*
  > We were proud to be the first browser to ship the new &lt;strong&gt;CSS random() function last December, in Safari 26.2&lt;/strong&gt;.
- [WebKit Features for Safari 26.2 \| WebKit](https://webkit.org/blog/17640/webkit-features-for-safari-26-2) *(webkit.org · 2026-02-04T21:58:19)*
  > Safari 26.2 brings &lt;strong&gt;three new functions — random()&lt;/strong&gt;, sibling-index() and sibling-count().

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17310.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS random() function 'Munira Tursunova' via blink-dev Wed, 26 Aug 2026 12:48:09 -0700 \*Contact emails\* \[email&#160;protecte...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17344.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Yoav Weiss (@Shopify) Wed, 02 Sep 2026 08:13:20 -0700 LGTM2 On Wed, Sep 2, 2026 at 5:12 PM Ric...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17343.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Rick Byers Wed, 02 Sep 2026 08:12:47 -0700 LGTM1 On Wed, Aug 26, 2026 at 3:47 PM 'Munira Tursu...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17350.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Daniel Bratell Wed, 02 Sep 2026 10:43:42 -0700 LGTM3 /Daniel On 2026-09-02 17:12, Yoav Weiss (...
- [CSS Random() Snow](https://codepen.io/DenDionigi/pen/ogxJdqr) *(codepen.io)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > …snow.&lt;/p&gt; &lt;a &lt;strong&gt;href=&quot;//webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/&quot; class=&quot;btn&quot; target=&quot;blank&quot; aria-label=&quot;discover…
- [Jon Davis (@jondavis@mastodon.social) - Mastodon](https://mastodon.social/@jondavis) *(mastodon.social)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Jon Davis&lt;p&gt;The &lt;strong&gt;WebKit blog&lt;/strong&gt; talks about &quot;&lt;strong&gt;Rolling the Dice with CSS random&lt;/strong&gt;()&quot;. 97 Posts, 72 Following, 1.48K Followers · Web technologies evangelist…
- [CSS value random() · Issue #7349 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/issues/7349) *(github.com · 2025-07-23T06:10:52)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > …Sep 15, 2025 Contributor More actions Seems to be supported in Safari 26: &lt;strong&gt;https://webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/
- [Note: graphe de rado et nombres univers - TOPISTO Bookmarks](https://topisto.net/bookmarks/doc/html/Static%20analysis?iiquNw=) *(topisto.net)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > &lt;strong&gt;https://webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/ August 24, 2025 at 1:13:27 AM GMT+2 · permalien · · · https://youtu.be/cdAMq2KcF4w?si=eAQyruhJIutc-0a2 · Bridge web site to…
- [2071165 - \[css-random\] Implement CSS random() behind pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2071165) *(bugzilla.mozilla.org)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > 2071165 - \[css-random\] Implement CSS random() behind pref Mozilla Home Privacy Cookies Legal Bugzilla Log In Log In with GitHub or Remember me Create an Account &middot; Forgot Password Browse Advanced Search New Bug Reports Documentation P...
- [FrontEnd Development – Telegram](https://t.me/s/fedevelopment/9807) *(t.me)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > …create a random color, or anything you want — all without any JavaScript. - &lt;strong&gt;https://webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt; #css
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com · 2025-08-24T12:16:41)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > CSS random() function · Issue #715 · mdn/mdn · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out in another t...
- [Synchronize with BCD v8.1.5 by OnkarRuikar · Pull Request #46068 · mdn/content · GitHub](https://github.com/mdn/content/pull/46068) *(github.com)* *(Cites: `https://css-tricks.com/almanac/functions/r/random`)*
  > URL: /en-US/docs/Web/CSS/Reference/Values/random Title: random() CSS function · &lt;strong&gt;https://css-tricks.com/almanac/functions/r/random/ (1 time)&lt;/strong&gt;…
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17357.html) *(mail-archive.com)* *(Cites: `https://css-tricks.com/almanac/functions/r/random`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Vladimir Levin Wed, 02 Sep 2026 13:03:37 -0700 LGTM3 On Wednesday, September 2, 2026 at 11:13:...
- [Rolling the dice with CSS random() \| Hacker News](https://news.ycombinator.com/item?id=44977833) *(news.ycombinator.com · 2025-08-25T04:14:08)* *(Cites: `https://www.w3.org/TR/css-values-5/#random`)*
  > Spec: &lt;strong&gt;https://www.w3.org/TR/css-values-5/#randomness&lt;/strong&gt; · Only Safari supports it for now, it seems.

## 📚 Platform Documentation & Specifications

- [&lt;random-key&gt; CSS type - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-key) *(developer.mozilla.org)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-item) *(developer.mozilla.org)*
- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [CSS value random() · Issue #7349 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/issues/7349) *(github.com)*
- [2071165 - \[css-random\] Implement CSS random() behind pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2071165) *(bugzilla.mozilla.org)*
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com)*
- [Synchronize with BCD v8.1.5 by OnkarRuikar · Pull Request #46068 · mdn/content · GitHub](https://github.com/mdn/content/pull/46068) *(github.com)*
- [CSS Values and Units Module Level 5](https://www.w3.org/TR/2024/WD-css-values-5-20240903) *(w3.org)*
- [CSS WG Blog – Introducing CSS Values and Units Level 5!](https://www.w3.org/blog/CSS/2024/09/13/css-values-5-fpwd) *(w3.org)*
- [2092915 - \[css-values\] Implement random-item() behind \`layout.css.random-item.enabled\` pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2092915) *(bugzilla.mozilla.org)*
- [\[css-values\] random() function · Issue #2826 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/2826) *(github.com)*
- [\[css-values-5\] Make specifying limits more convenient in random function · Issue #13457 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/13457) *(github.com)*
- [\[css-values-5\] Does \`random()\` simplify to a value at specified value time for a \`fixed &lt;number&gt;\` key? · Issue #14478 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14478) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 13 planned queries — **44 verified relevant**
  - `"chromestatus.com/feature/5324559251275776" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"webkit.org/blog/17285/rolling-the-dice-with-css-random" -site:webkit.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"css-tricks.com/almanac/functions/r/random" -site:css-tricks.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"www.w3.org/TR/css-values-5" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS random() function" API` — *Core feature API query* (8 returned)
  - `"CSS random() function" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"random-key" OR "random()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS random() function" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS random() function" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSS random() function" OR "rolling the dice with css random" tutorial guide` — *Discovers developer tutorials, practical guides, and blog posts demonstrating how to use the CSS random() function.* (8 returned)
  - `"random()" "css-values-5" OR "w3.org/TR/css-values" syntax spec` — *Searches for formal specification documents and API syntax details for CSS random() and random-key caching controls.* (8 returned)
  - `"CSS random() function" OR "css random" implementation status site:webkit.org OR site:chromestatus.com OR site:mozilla.org` — *Tracks browser engine support, implementation announcements, and platform adoption across WebKit, Chromium, and Gecko.* (8 returned)
  - `"CSS random" OR "CSS random function" site:news.ycombinator.com OR site:reddit.com/r/webdev OR site:github.com/w3c/csswg-drafts` — *Finds developer feedback, community debates, and CSS Working Group issue threads regarding the random() function proposal.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 13 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 6 result(s) found — **2 verified relevant**
- **Hacker News Algolia:** 7 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **2 verified relevant**
- **web-features mapping:** *group "random-function", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "random-function": Chrome 16.7% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 2 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5324559251275776)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5324559251275776)
- [Specification](https://www.w3.org/TR/css-values-5/#random)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/413385732)
