# CSS random() function

> **Report Week:** 2026-W49 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

The random() function brings generative randomness to CSS, allowing web authors to generate a random numeric value within a specified range.  For example, web authors can use random() to scatter elements randomly within their container: .dot {   /\* Position each dot randomly \*/   position: absolute;   top: random(0%, 100%);   left: random(0%, 100%); }  This feature also includes caching controls. By default, each random() function resolves to a new, distinct value. Web authors can override this default by passing a &lt;random-key&gt; value as the function's first argument to control how random values are shared across properties and elements.

### Motivation

The CSS random() function provides a native way to generate random values directly in CSS without relying on JavaScript, reducing code complexity while making it easier for developers to create varied and dynamic designs.

## Ecosystem Status

- **Momentum:** Moderate (+88 points since 2026-11-02; footprint 495 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Positive
- **Executive Take:** The CSS \`random()\` function (CSS Values and Units Module Level 5) is achieving rapid multi-engine adoption, having shipped in Safari and Chrome 156, with Firefox 161 completing near-universal engine availability. Front-end developers widely celebrate native generative randomness as an elegant replacement for heavy JavaScript scripts and static, compile-time preprocessor loops. Backed by solid CSS Working Group consensus and built-in caching control options, the feature establishes declarative presentational randomness directly in the browser styling layer.

### Recommendations
- Actionable Advice: Development teams should start adopting \`random()\` today for non-critical, decorative variations by wrapping rules in \`@supports\` feature queries. Ensure deterministic fallback values for unsupported browsers and pair visually randomized elements with accessible markup.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Yeah the thing the WG settled on was a lot saner than the initial proposal :)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X" (0 points, 0 comments).

## Standards Positions

- **Mozilla:** [CSS Values 5: random()](https://github.com/mozilla/standards-positions/issues/809) [closed]

## Web-features Group

*group-level data: web-features [`random-function`](https://webstatus.dev/features/random-function)*

- Share of tests passing in the web-features group `random-function` on [wpt.fyi](https://wpt.fyi/results?q=feature:random-function) (via webstatus.dev) — stable: Chrome 16.7% · Edge 16.7% · Firefox 16.7% · Safari 25%; experimental: Chrome 25% · Edge 16.7% · Firefox 91.7% · Safari 66.7%

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X](https://x.com/webkit/status/1958608369134280951) — *by @webkit, 0 likes/RTs, 0 replies*

## Packages & Polyfills

- [@csstools/postcss-random-function](https://www.npmjs.com/package/@csstools/postcss-random-function) `v4.0.6` — Use the random function in CSS
- [@kingoftac/postcss-plugin-random](https://www.npmjs.com/package/@kingoftac/postcss-plugin-random) `v0.1.3` — A PostCSS plugin for the upcoming CSS random() function.

## 📰 Ecosystem Blogs & Articles

- [imasters.com](https://imasters.com/design-ux/css-random-function-makes-javascript-and-sass-unnecessary-for-random-effects) *(imasters.com)*
  > The CSS \`random()\` function (part of the \*\*CSS Values and Units Module Level 5\*\* specification) introduces native generative randomness directly into stylesheets \*\*No JavaScript or Preprocessors Required:\*\* Eliminates the need for bulky JavaScript ra...
- [Understanding CSS random() - Piccalilli](https://piccalil.li/blog/understanding-css-random) *(piccalil.li)*
  > It allows web authors to define a range (minimum and maximum values) alongside an optional step, letting the browser compute random numbers, dimensions, percentages, or turns natively \*\*Flexible Syntax:\*\* \`random(min, max)\` or \`random(min, max, step)...
- [medium.com](https://medium.com/@arnoldgunter/why-i-love-to-use-the-new-css-random-function-2a7a0cb56500) *(medium.com)*
  > It allows web authors to define a range (minimum and maximum values) alongside an optional step, letting the browser compute random numbers, dimensions, percentages, or turns natively \*\*Flexible Syntax:\*\* \`random(min, max)\` or \`random(min, max, step)...
- [Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine](https://www.smashingmagazine.com/2026/10/embracing-playful-imperfection-css-random-function) *(smashingmagazine.com)*
  > \*\*No JavaScript or Preprocessors Required:\*\* Eliminates the need for bulky JavaScript randomizers or repetitive Sass/Less loops that output massive static stylesheets The article uses playful demos—organic typography, wobbling cards, and varied marqu...
- [web-standards.dev](https://web-standards.dev/news/2026/10/playful-imperfection-css-random) *(web-standards.dev)*
  > \*\*Caching & Scoping Controls:\*\* By default, every instance resolves to a unique value, but authors can pass a \`&lt;random-key&gt;\` as a first argument (e.g., element-scoped or custom keys) to share or lock random values across specific properties and eleme...
- [youtube.com](https://www.youtube.com/shorts/g_AimCV807I) *(youtube.com)*
  > Recent updates document that \`random()\` has transitioned into major engine releases (such as Safari and Chrome/Edge 156), marking a massive milestone for native CSS capabilities
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| CSS-Tricks](https://css-tricks.com/css-random-function-polyfill) *(css-tricks.com)*
  > CSS-Tricks highlights early explorations (inspired by initial Safari WebKit rollouts) and walks through recreating organic effects like scattered starfields with random fade-in intervals and tilted angles
- [Experimenting with the new pure CSS random() function \| Polypane](https://polypane.app/blog/experimenting-with-the-new-pure-css-random-function) *(polypane.app)*
  > Valkhof put the function through its paces by building seven complex visual demos (including bokeh lighting effects, falling petals, a stack of interactive polaroids, and an aurora simulation) The piece discusses creative possibilities alongside desi...
- [\[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17310.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS random() function 'Munira Tursunova' via blink-dev Wed, 26 Aug 2026 12:48:09 -0700 \*Contact emails\* \[email&#160;protected\] \*Explai...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17344.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Yoav Weiss (@Shopify) Wed, 02 Sep 2026 08:13:20 -0700 LGTM2 On Wed, Sep 2, 2026 at 5:12 PM Rick Byers &lt; ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17343.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Rick Byers Wed, 02 Sep 2026 08:12:47 -0700 LGTM1 On Wed, Aug 26, 2026 at 3:47 PM 'Munira Tursunova' via ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17350.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Daniel Bratell Wed, 02 Sep 2026 10:43:42 -0700 LGTM3 /Daniel On 2026-09-02 17:12, Yoav Weiss (@Shopify) ...
- [CSS Random() Snow](https://codepen.io/DenDionigi/pen/ogxJdqr) *(codepen.io)*
  > &lt;!-- The Content --&gt; &lt;section class=&quot;main&quot;&gt; &lt;div class=&quot;intro&quot;&gt; &lt;h1&gt;Winter has come&lt;/h1&gt; &lt;h2&gt;Just relax and enjoy life.&lt;/h2&gt; &lt;p&gt;This demo has also a new CSS feature called random(), ...
- [Jon Davis (@jondavis@mastodon.social) - Mastodon](https://mastodon.social/@jondavis) *(mastodon.social)*
  > Learn more from the WebKit team.&lt;/p&gt;&lt;p&gt;&lt;a href=&quot;https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/&quot; target=&quot;\_blank&quot; rel=&quot;nofollow noopener&quot; translate=&quot;no&quot;&gt;&lt;spa...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17357.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Vladimir Levin Wed, 02 Sep 2026 13:03:37 -0700 LGTM3 On Wednesday, September 2, 2026 at 11:13:19 AM UTC-...
- [FrontEnd Development – Telegram](https://t.me/s/fedevelopment/9807) *(t.me)*
  > Rolling the Dice with CSS random() ... will let you &lt;strong&gt;create a random animation delay, layout content at a random place on the screen, create a random color, or anything you want — all without any JavaScript&lt;/strong&gt;....
- [r/css on Reddit: New features and functions introduced in the CSS Values and Units Module Level 5](https://www.reddit.com/r/css/comments/1fp41lo/new_features_and_functions_introduced_in_the_css) *(reddit.com · 2024-09-25T13:09:07)*
  > For reference, this is a link to the W3C Working Draft: https://&lt;strong&gt;www.w3.org/TR/css-values-5&lt;/strong&gt;/ I also wrote an article with a little bit more information than those slides (and less technical than the specs): https://alvaromontoro.com/b...
- [Rolling the dice with CSS random() \| Hacker News](https://news.ycombinator.com/item?id=44977833) *(news.ycombinator.com · 2025-08-25T04:14:08)*
  > https://www.sitepoint.com/the-cicada-principle-and-why-it-ma · https://lea.verou.me/blog/2020/07/the-cicada-principle-revis
- [A polyfill for CSS random(), while the browsers catch up — HTML & CSS News](https://news.html.to/css-random-polyfill-preview) *(news.html.to · 2026-09-09T00:00:00)*
  > That keyword is the part of the API worth memorizing. The units and the step are easy; the caching model is what will decide whether your layout reads as scattered or as suspiciously uniform. Meyer notes Safari 26.2 was the first browser to ship rand...
- [The CSS random() function](https://sandeep.ramgolam.com/blog/css-random-function-guide) *(sandeep.ramgolam.com)*
  > // Set random CSS variables document.querySelectorAll(&#x27;.random-item&#x27;).forEach(el =&gt; { el.style.setProperty(&#x27;--random-x&#x27;, Math.random() \* 100 + &#x27;%&#x27;); });
- [Exploring the CSS random() Function](https://blog.openreplay.com/css-random-function) *(blog.openreplay.com · 2026-03-17T00:00:00)*
  > The CSS random() function &lt;strong&gt;generates native numeric values in stylesheets&lt;/strong&gt;, replacing JavaScript for visual variation using syntax, caching keys, and fallbacks.
- [Random Numbers in CSS: From Workarounds to Native Support \| Digital Thrive US](https://digitalthriveai.com/en-us/resources/web-development/random-numbers-css) *(digitalthriveai.com)*
  > Named idents provide a mechanism for sharing a random value across multiple random() calls within the same element. By prefixing an ident with -- (similar to CSS custom properties) and using that ident in multiple random() function calls, all instanc...
- [CSS random() Function for Per-Element Random Values](https://modern-css.com/random-values-without-javascript) *(modern-css.com · 2026-04-17T09:30:00)*
  > &lt;strong&gt;The random(min, max) function takes a minimum and maximum value and returns a random number in that range&lt;/strong&gt;. Both values must use the same unit, so random(-15deg, 15deg) gives back an angle, and random(0s, 2s) gives back a time.
- [Very Early Playing with random() in CSS – Master.dev Blog](https://frontendmasters.com/blog/very-early-playing-with-random-in-css) *(frontendmasters.com · 2025-08-25T00:00:00)*
  > animation-delay: calc(random(0s, 10s) / 40);Code language: CSS (css) And it works great! The feature does have a spec, and I’m pleased that it has covered many things that I hadn’t considered before but are clearly good ideas. The blog post covers th...
- [CSS random() remembers its roll, and the cache key decides when - DEV Community](https://dev.to/leobaniak/css-random-remembers-its-roll-and-the-cache-key-decides-when-197h) *(dev.to · 2026-11-21T16:07:30)*
  > His example: random(0px, 10px, 5px) resolves to 0, 5 or 10. Each call generates a seed between 0 and 1 and computes its value from that. Two calculations built on the same seed always give the same result. Whether two calls share a seed comes down to...
- [CSS math-random() in Production: Native Randomness Without JavaScript](https://www.sitepoint.com/css-mathrandom-in-production-native-randomness-without-javascript) *(sitepoint.com · 2026-05-10T09:49:59)*
  > &lt;strong&gt;As of mid-2025, the specification has reached a point where developers can build against it&lt;/strong&gt;. Chromium has signaled intent to implement, while Firefox and Safari are tracking the feature.
- [Throwing Confetti with CSS Random - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/throwing-confetti-with-css-random) *(schalkneethling.com · 2026-07-13T00:00:00)*
  > Which brings us to the state of the feature. &lt;strong&gt;random() is new enough that the specification moved while the first implementation was shipping, and new enough that the two engines that have it do not agree on all of it&lt;/strong&gt;.
- [Issue #706: Rolling the dice with random CSS — Frontend Focus](https://frontendfoc.us/issues/706) *(frontendfoc.us · 2025-08-27T00:00:00)*
  > Frontend Focus Issue #706: Rolling the dice with random CSS
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| daily.dev](https://daily.dev/posts/let-s-use-the-emergent-css-random-function-in-all-the-browsers-yi8ggjuka) *(daily.dev · 2026-09-13T19:59:16)*
  > Safari became the first browser to support the CSS random() spec, shipping it in &lt;strong&gt;late 2025&lt;/strong&gt; as part of an update focused on solving common UI use cases with HTML and CSS alone, reducing reliance on JavaScript or third-party frameworks...
- [Creating natural variation with the CSS random() function - ICS MEDIA](https://ics.media/en/entry/261001) *(ics.media · 2026-09-30T15:00:00)*
  > Since it is used as a CSS value, you can work directly with units appropriate to each property, including lengths, angles, times, and percentages. The following example &lt;strong&gt;selects a value between 100px and 300px&lt;/strong&gt;.
- [CSS Indexes](https://drafts.csswg.org/indexes) *(drafts.csswg.org · 2026-08-11T00:00:00)*
  > in css-values-5, for random(), random-item(), &lt;random-key&gt; in css-view-transitions-2, for @view-transition/navigation · in css-will-change-1, for will-change · in css2, for &lt;top&gt;, &lt;right&gt;, &lt;bottom&gt;, &lt;left&gt; in css2, for c...
- [CSS Expressive Generalizations and Gadgetry Level 1](https://drafts.csswg.org/css-egg) *(drafts.csswg.org · 2023-02-21T00:00:00)*
  > \[CSS-VALUES-5\] &lt;strong&gt;introduces random() to generate random values&lt;/strong&gt;.
- [\[dev-platform\] Intent to Prototype: CSS random() math function](http://www.mail-archive.com/dev-platform@mozilla.org/msg01893.html) *(mail-archive.com)*
  > \*Summary\*: The CSS \*random()\* ... math function allows authors to &lt;strong&gt;introduce randomness into their styles, generating a random value in a given range (with an optional increment) that is usable anywhere that math functions can be specified&lt;/st...
- [Let’s Use the Emergent CSS random() Function in all the Browsers – Ohh Rex Dino Design](https://o-rex.com/lets-use-the-emergent-css-random-function-in-all-the-browsers) *(o-rex.com · 2026-08-31T15:12:19)*
  > I don’t feel like complicating the polyfill to support a CSS syntax that isn’t implemented in any browser — evidently I only give myself permission to do that once a year. But now that we have a version of CSS random() in Chromium which also supports...
- [Rolling the Dice with CSS random() : r/webdev](https://www.reddit.com/r/webdev/comments/1mzm945/rolling_the_dice_with_css_random) *(reddit.com)*
  > A community dedicated to all things web development: both front-end and back-end. For more design-related questions, try /r/web\_design.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17310.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: CSS random() function 'Munira Tursunova' via blink-dev Wed, 26 Aug 2026 12:48:09 -0700 \*Contact emails\* \[email&#160;protecte...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17344.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Yoav Weiss (@Shopify) Wed, 02 Sep 2026 08:13:20 -0700 LGTM2 On Wed, Sep 2, 2026 at 5:12 PM Ric...
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > css.types.random (https://&lt;strong&gt;chromestatus.com/feature/5324559251275776&lt;/strong&gt;)
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17343.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Rick Byers Wed, 02 Sep 2026 08:12:47 -0700 LGTM1 On Wed, Aug 26, 2026 at 3:47 PM 'Munira Tursu...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17350.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5324559251275776`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Daniel Bratell Wed, 02 Sep 2026 10:43:42 -0700 LGTM3 /Daniel On 2026-09-02 17:12, Yoav Weiss (...
- [CSS Random() Snow](https://codepen.io/DenDionigi/pen/ogxJdqr) *(codepen.io)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > &lt;!-- The Content --&gt; &lt;section class=&quot;main&quot;&gt; &lt;div class=&quot;intro&quot;&gt; &lt;h1&gt;Winter has come&lt;/h1&gt; &lt;h2&gt;Just relax and enjoy life.&lt;/h2&gt; &lt;p&gt;This demo has also a new CSS feature called ...
- [Jon Davis (@jondavis@mastodon.social) - Mastodon](https://mastodon.social/@jondavis) *(mastodon.social)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Learn more from the WebKit team.&lt;/p&gt;&lt;p&gt;&lt;a href=&quot;https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/&quot; target=&quot;\_blank&quot; rel=&quot;nofollow noopener&quot; translate=&quot;no&quot;&...
- [2071165 - \[css-random\] Implement CSS random() behind pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2071165) *(bugzilla.mozilla.org)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/
- [CSS value random() · Issue #7349 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/issues/7349) *(github.com · 2025-07-23T06:10:52)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Seems to be supported in Safari 26: https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/ jensimmons · on Jan 5, 2026 · Contributor · More actions · We shipped support for random() in Safari 26.2. release notes \| ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17357.html) *(mail-archive.com)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Vladimir Levin Wed, 02 Sep 2026 13:03:37 -0700 LGTM3 On Wednesday, September 2, 2026 at 11:13:...
- [FrontEnd Development – Telegram](https://t.me/s/fedevelopment/9807) *(t.me)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Rolling the Dice with CSS random() ... will let you &lt;strong&gt;create a random animation delay, layout content at a random place on the screen, create a random color, or anything you want — all without any JavaScript&lt;/strong&gt;....
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com · 2025-08-24T12:16:41)* *(Cites: `https://css-tricks.com/almanac/functions/r/random`)*
  > CSS random() function · Issue #715 · mdn/mdn · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out in another t...
- [Synchronize with BCD v8.1.5 by OnkarRuikar · Pull Request #46068 · mdn/content · GitHub](https://github.com/mdn/content/pull/46068) *(github.com)* *(Cites: `https://css-tricks.com/almanac/functions/r/random`)*
  > URL: /en-US/docs/Web/CSS/Reference/Values/random Title: random() CSS function · https://&lt;strong&gt;css-tricks.com/almanac/functions/r/random&lt;/strong&gt;/ (1 time) https://drafts.csswg.org/css-values-4/ (1 time) https://drafts.csswg.org/css-values...
- [r/css on Reddit: New features and functions introduced in the CSS Values and Units Module Level 5](https://www.reddit.com/r/css/comments/1fp41lo/new_features_and_functions_introduced_in_the_css) *(reddit.com · 2024-09-25T13:09:07)* *(Cites: `https://www.w3.org/TR/css-values-5/#random`)*
  > For reference, this is a link to the W3C Working Draft: https://&lt;strong&gt;www.w3.org/TR/css-values-5&lt;/strong&gt;/ I also wrote an article with a little bit more information than those slides (and less technical than the specs): https://alvaromon...
- [Rolling the dice with CSS random() \| Hacker News](https://news.ycombinator.com/item?id=44977833) *(news.ycombinator.com · 2025-08-25T04:14:08)* *(Cites: `https://www.w3.org/TR/css-values-5/#random`)*
  > https://www.sitepoint.com/the-cicada-principle-and-why-it-ma · https://lea.verou.me/blog/2020/07/the-cicada-principle-revis

## 📚 Platform Documentation & Specifications

- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [2071165 - \[css-random\] Implement CSS random() behind pref](https://bugzilla.mozilla.org/show_bug.cgi?id=2071165) *(bugzilla.mozilla.org)*
- [CSS value random() · Issue #7349 · Fyrd/caniuse · GitHub](https://github.com/Fyrd/caniuse/issues/7349) *(github.com)*
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com)*
- [Synchronize with BCD v8.1.5 by OnkarRuikar · Pull Request #46068 · mdn/content · GitHub](https://github.com/mdn/content/pull/46068) *(github.com)*
- [&lt;random-key&gt; CSS type - CSS \| MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random-key) *(developer.mozilla.org)*
- [CSS Values and Units Module Level 5](https://www.w3.org/TR/2024/WD-css-values-5-20240913) *(w3.org)*
- [CSS WG Blog – Introducing CSS Values and Units Level 5!](https://www.w3.org/blog/CSS/2024/09/13/css-values-5-fpwd) *(w3.org)*
- [Re: \[csswg-drafts\] \[css-values\] random() function (#2826) from Tab Atkins Jr. via GitHub on 2023-01-25 (public-css-archive@w3.org from January 2023)](https://lists.w3.org/Archives/Public/public-css-archive/2023Jan/0779.html) *(lists.w3.org)*
- [IRC log of css on 2025-03-19](https://www.w3.org/2025/03/19-css-irc) *(w3.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 68 result(s) found across 13 planned queries — **42 verified relevant**
  - `"chromestatus.com/feature/5324559251275776" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"webkit.org/blog/17285/rolling-the-dice-with-css-random" -site:webkit.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"css-tricks.com/almanac/functions/r/random" -site:css-tricks.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"www.w3.org/TR/css-values-5" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS random() function" API` — *Core feature API query* (8 returned)
  - `"CSS random() function" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"random-key" OR "random()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS random() function" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS random() function" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSS random function" OR "css random()" tutorial examples` — *Practical developer tutorials and articles on using the CSS random() function for generative styling.* (8 returned)
  - `"random()" "css-values-5" OR "random-key" site:w3.org OR site:drafts.csswg.org` — *Technical specification details and formal syntax for CSS random() and caching keys.* (8 returned)
  - `"CSS random" OR "random()" engine support OR webkit OR chromium "intent to"` — *Tracking browser engine implementations, WebKit announcements, and intent-to-ship threads.* (8 returned)
  - `"CSS random()" OR "rolling the dice with CSS random" site:news.ycombinator.com OR site:reddit.com/r/webdev` — *Community discussions, hacker news threads, and developer sentiment around native CSS random functionality.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **1 verified relevant**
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
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5324559251275776)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5324559251275776)
- [Specification](https://www.w3.org/TR/css-values-5/#random)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/413385732)
