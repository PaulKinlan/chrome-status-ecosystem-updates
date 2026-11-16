# CSS random() function

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Enabled by default

## Overview

The random() function brings generative randomness to CSS, allowing web authors to generate a random numeric value within a specified range.  For example, web authors can use random() to scatter elements randomly within their container: .dot {   /\* Position each dot randomly \*/   position: absolute;   top: random(0%, 100%);   left: random(0%, 100%); }  This feature also includes caching controls. By default, each random() function resolves to a new, distinct value. Web authors can override this default by passing a &lt;random-key&gt; value as the function's first argument to control how random values are shared across properties and elements.

### Motivation

The CSS random() function provides a native way to generate random values directly in CSS without relying on JavaScript, reducing code complexity while making it easier for developers to create varied and dynamic designs.

## Ecosystem Status

- **Momentum:** High (+195 points since 2026-10-19; footprint 530 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** The CSS \`random()\` function brings native, declarative randomness to web stylesheets, eliminating the traditional reliance on JavaScript (\`Math.random()\`), inline styles, or bulky preprocessor loops. Having shipped in WebKit/Safari and now enabled by default in Chrome 156, the feature is rapidly approaching cross-browser interoperability with active implementation underway in Firefox.

### Recommendations
- Actionable Advice: Web teams can safely adopt \`random()\` today as a progressive enhancement for non-critical visual flair—such as rotational offsets or transition delays—by wrapping declarations in \`@supports\` feature queries or utilizing PostCSS build-step polyfills.
- Shipping enabled by default in Chrome 156. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @emilio: "Yeah the thing the WG settled on was a lot saner than the initial proposal :)..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine https://t.co/LitJov7Pfl" (0 points, 0 comments).

## Standards Positions

- **Mozilla:** [CSS Values 5: random()](https://github.com/mozilla/standards-positions/issues/809) [closed]

## Web-features Group

*group-level data: web-features [`random-function`](https://webstatus.dev/features/random-function)*

- Share of tests passing in the web-features group `random-function` on [wpt.fyi](https://wpt.fyi/results?q=feature:random-function) (via webstatus.dev) — stable: Chrome 25% · Edge 25% · Firefox 12.5% · Safari 37.5%; experimental: Chrome 25% · Edge 25% · Firefox 100% · Safari 100%

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine https://t.co/LitJov7Pfl](https://twitter.com/ricky_codes/status/2121342720350277774) — *by @ricky\_codes, 0 likes/RTs, 0 replies*
- 🐦 **Twitter / X:** [In my recent project, I used the CSS random() function to add some fun. When you refresh the page, the logo items change](https://twitter.com/shadeed9/status/2120198414956646439) — *by @shadeed9, 27 likes/RTs, 1 replies*
- 🐦 **Twitter / X:** [WebKit on X: "Learn about the new CSS random() function, now available to experiment with in Safari Technology Preview. There are lots of amazing ways to use random values in CSS. Learn more in "Rolling the Dice with CSS random()": https://t.co/JdFtXP3qTm" / X](https://x.com/webkit/status/1958608369134280951) — *by @webkit, 0 likes/RTs, 0 replies*

## Packages & Polyfills

- [@csstools/postcss-random-function](https://www.npmjs.com/package/@csstools/postcss-random-function) `v4.0.5` — Use the random function in CSS
- [@kingoftac/postcss-plugin-random](https://www.npmjs.com/package/@kingoftac/postcss-plugin-random) `v0.1.3` — A PostCSS plugin for the upcoming CSS random() function.

## 📰 Ecosystem Blogs & Articles

- [Exploring the CSS random() Function](https://blog.openreplay.com/css-random-function) *(blog.openreplay.com)*
  > The \*\*CSS \`random()\` function\*\*—standardized under the \*\*CSS Values and Units Module Level 5\*\* specification—brings native, declarative randomness directly into CSS It eliminates the long-standing need for JavaScript (\`Math.random()\`), heavy inline s...
- [swrice.com](https://swrice.com/css-random-function) *(swrice.com)*
  > It eliminates the long-standing need for JavaScript (\`Math.random()\`), heavy inline styles, or bulky SCSS loops with \`@for\` and \`:nth-child()\` rules to create visual variation It generates a pseudo-random value within a specified numeric range, optio...
- [Embracing Playful Imperfection With The CSS random() Function — Smashing Magazine](https://www.smashingmagazine.com/2026/10/embracing-playful-imperfection-css-random-function) *(smashingmagazine.com)*
  > \*\*Basic Syntax:\*\* \`random(&lt;random-key&gt;?, &lt;min&gt;, &lt;max&gt;, &lt;step&gt;?)\` Authors can pass key options such as \`element-scoped\`, \`property-scoped\`, custom \`&lt;dashed-ident&gt;\` keys (e.g., \`--my-key\`), or \`fixed()\` values to dictate whether random seeds are shared...
- [medium.com](https://medium.com/@arnoldgunter/why-i-love-to-use-the-new-css-random-function-2a7a0cb56500) *(medium.com)*
  > \*\*Supported Units:\*\* Works across lengths (\`px\`, \`em\`, \`rem\`), angles (\`deg\`, \`turn\`), time (\`s\`, \`ms\`), percentages (\`%\`), numbers, and integers All numeric arguments within a single call must share the same unit type
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| CSS-Tricks](https://css-tricks.com/css-random-function-polyfill) *(css-tricks.com)*
  > \*\*Browser Support:\*\* First introduced natively in Safari/WebKit Later CSS-Tricks pieces cover cross-browser fallback strategies using \`@supports\` and JavaScript polyfills while non-Chromium/WebKit browsers complete their rollouts
- [web-standards.dev](https://web-standards.dev/news/2026/10/playful-imperfection-css-random) *(web-standards.dev)*
  > \*\*Key Takeaways:\*\* Demonstrates practical design-system applications, such as organic typography, tilted card stacks, scattered marquee rows, and subtle layout imperfections
- [css3clickchart.com](https://css3clickchart.com/news/css-random-function-safari-chrome-156) *(css3clickchart.com)*
  > De Ruyte argues that physical prints have natural imperfections (ink bleed, paper grain), and \`random()\` allows digital design systems to feel organic without turning UI behavior into unpredictable bugs
- [css-tricks.com](https://css-tricks.com/the-importance-of-native-randomness-in-css) *(css-tricks.com)*
  > \*\*Overview:\*\* Traces the evolution of web randomness from early JavaScript hacks and Sass build scripts to native browser implementations \*\*Key Takeaways:\*\* Outlines the conflict between CSS being declarative/deterministic and the desire for dynamic ...
- [Experimenting with the new pure CSS random() function \| Polypane](https://polypane.app/blog/experimenting-with-the-new-pure-css-random-function) *(polypane.app)*
  > \*\*Overview:\*\* Focuses on creative visual demos and edge-case testing for frontend engineers \*\*Key Takeaways:\*\* Showcases interactive visual effects—including bokeh fields, falling petals, shaky grid layouts, and aurora gradients
- [youtube.com](https://www.youtube.com/watch?v=USVg7anrS24) *(youtube.com)*
  > The article highlights subtle gotchas with default keys when toggling pseudo-classes (like \`:hover\` or class updates) and how to manage seed recalculations \*\*Progressive Enhancement:\*\* Because browser support is reaching full availability across majo...
- [CSS random(): function skips JS for random effects \| iMasters](https://imasters.com/design-ux/css-random-function-makes-javascript-and-sass-unnecessary-for-random-effects) *(imasters.com)*
  > \*\*Reduced JS Dependency:\*\* Frontend developers overwhelmingly welcome the move away from script-generated inline styles and heavy CSS preprocessor boilerplate for simple visual variance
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
- [FrontEnd Development – Telegram](https://t.me/s/fedevelopment/9807) *(t.me)*
  > Rolling the Dice with CSS random() ... will let you &lt;strong&gt;create a random animation delay, layout content at a random place on the screen, create a random color, or anything you want — all without any JavaScript&lt;/strong&gt;....
- [Note: graphe de rado et nombres univers - TOPISTO Bookmarks](https://topisto.net/bookmarks/doc/html/Static%20analysis?iiquNw=) *(topisto.net)*
  > https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/ August 24, 2025 at 1:13:27 AM GMT+2 · permalien · · · https://youtu.be/cdAMq2KcF4w?si=eAQyruhJIutc-0a2 · Bridge web site to the fediverse · August 22, 2025 at 1:16:41 PM...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17357.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Vladimir Levin Wed, 02 Sep 2026 13:03:37 -0700 LGTM3 On Wednesday, September 2, 2026 at 11:13:19 AM UTC-...
- [Rolling the dice with CSS random() \| Hacker News](https://news.ycombinator.com/item?id=44977833) *(news.ycombinator.com · 2025-08-25T04:14:08)*
  > https://www.sitepoint.com/the-cicada-principle-and-why-it-ma · https://lea.verou.me/blog/2020/07/the-cicada-principle-revis
- [The CSS random() function](https://sandeep.ramgolam.com/blog/css-random-function-guide) *(sandeep.ramgolam.com)*
  > // Set random CSS variables document.querySelectorAll(&#x27;.random-item&#x27;).forEach(el =&gt; { el.style.setProperty(&#x27;--random-x&#x27;, Math.random() \* 100 + &#x27;%&#x27;); });
- [Random Numbers in CSS: From Workarounds to Native Support \| Digital Thrive US](https://digitalthriveai.com/en-us/resources/web-development/random-numbers-css) *(digitalthriveai.com)*
  > Named idents provide a mechanism for sharing a random value across multiple random() calls within the same element. By prefixing an ident with -- (similar to CSS custom properties) and using that ident in multiple random() function calls, all instanc...
- [CSS random() Function for Per-Element Random Values](https://modern-css.com/random-values-without-javascript) *(modern-css.com · 2026-04-17T09:30:00)*
  > &lt;strong&gt;The random(min, max) function takes a minimum and maximum value and returns a random number in that range&lt;/strong&gt;. Both values must use the same unit, so random(-15deg, 15deg) gives back an angle, and random(0s, 2s) gives back a time.
- [Very Early Playing with random() in CSS – Master.dev Blog](https://frontendmasters.com/blog/very-early-playing-with-random-in-css) *(frontendmasters.com · 2025-08-25T00:00:00)*
  > animation-delay: calc(random(0s, 10s) / 40);Code language: CSS (css) And it works great! The feature does have a spec, and I’m pleased that it has covered many things that I hadn’t considered before but are clearly good ideas. The blog post covers th...
- [CSS random() Is Finally Available](https://www.wearedevelopers.com/magazine/800-css-random-is-finally-available) *(wearedevelopers.com · 2026-11-16T10:00:07)*
  > You can now generate random values in plain CSS. The random() function, from the CSS Values and Units Level 5 spec, has been in Safari since 26.2 and is roll...
- [Throwing Confetti with CSS Random - Schalk Neethling - Open Web Engineer](https://schalkneethling.com/posts/throwing-confetti-with-css-random) *(schalkneethling.com · 2026-07-13T00:00:00)*
  > Which brings us to the state of the feature. &lt;strong&gt;random() is new enough that the specification moved while the first implementation was shipping, and new enough that the two engines that have it do not agree on all of it&lt;/strong&gt;.
- [CSS math-random() in Production: Native Randomness Without JavaScript](https://www.sitepoint.com/css-mathrandom-in-production-native-randomness-without-javascript) *(sitepoint.com · 2026-05-10T09:49:59)*
  > &lt;strong&gt;As of mid-2025, the specification has reached a point where developers can build against it&lt;/strong&gt;. Chromium has signaled intent to implement, while Firefox and Safari are tracking the feature.
- [Let’s Use the Emergent CSS random() Function in all the Browsers \| daily.dev](https://daily.dev/posts/let-s-use-the-emergent-css-random-function-in-all-the-browsers-yi8ggjuka) *(daily.dev · 2026-09-13T19:59:16)*
  > Safari became the first browser to support the CSS random() spec, shipping it in &lt;strong&gt;late 2025&lt;/strong&gt; as part of an update focused on solving common UI use cases with HTML and CSS alone, reducing reliance on JavaScript or third-party frameworks...
- [Creating natural variation with the CSS random() function - ICS MEDIA](https://ics.media/en/entry/261001) *(ics.media · 2026-09-30T15:00:00)*
  > The random() function &lt;strong&gt;returns a random value within a specified range&lt;/strong&gt;. Since it is used as a CSS value, you can work directly with units appropriate to each property, including lengths, angles, times, and percentages.
- [\[webkit-changes\] \[WebKit/WebKit\] b3ba78: Implement CSS Values 5 random()](https://www.mail-archive.com/webkit-changes@lists.webkit.org/msg224753.html) *(mail-archive.com)*
  > Changed paths: A LayoutTests/i... Implements CSS Values 5 random() math function behind a new feature flag, CSSRandomFunctionEnabled. random() &lt;strong&gt;requires maintaining state on a per-document basis for random values based on a &quot;random cache ...
- [\[dev-platform\] Intent to Prototype: CSS random() math function](http://www.mail-archive.com/dev-platform@mozilla.org/msg01893.html) *(mail-archive.com)*
  > All tiles will have the same random \* opacity (due to the single --global key). \*/ \* .tile\* \*{\* \*width\*: \*random\*(--size element-scoped, 40px, 80px); \*height\*: \*random\*(--size element-scoped, 40px, 80px); \*opacity\*: \*random\*(--global, 0.5, 1.0); \* }\*...
- [WebKit Features for Safari 26.2 \| WebKit](https://webkit.org/blog/17640/webkit-features-for-safari-26-2) *(webkit.org · 2026-02-04T21:58:19)*
  > For example, &lt;strong&gt;random(0, 100, 2) will choose an even number between 0 and 100, while random(0turn, 1turn) will be a fraction of a turn&lt;/strong&gt; — basically, any decimal between 0 and 360 degrees.
- [CSS](https://webkit.org/blog/category/css) *(webkit.org)*
  > Rolling the Dice with CSS random() Random functions in programming languages are amazing. Read more · A gentle introduction to anchor positioning · Anchor positioning allows you to place an element on the page based on where another element is. Read ...
- [Chrome 156 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/156) *(chromestatus.com · 2026-10-20T00:00:00)*
  > &lt;strong&gt;The random() function brings generative randomness to CSS, allowing web authors to generate a random numeric value within a specified range&lt;/strong&gt;.
- [Blog \| WebKit](https://webkit.org/blog-/page/5) *(webkit.org)*
  > Rolling the Dice with CSS random() Random functions in programming languages are amazing. Read more · Release Notes for Safari Technology Preview 226 · Safari Technology Preview Release 226 is now available for download for macOS Tahoe and macOS Sequ...
- [WebKit Features for Safari 26.5 \| WebKit](https://webkit.org/blog/17938/webkit-features-for-safari-26-5) *(webkit.org · 2026-05-11T18:20:26)*
  > We were proud to be the first browser ... values work. &lt;strong&gt;Using a named value in the syntax, like random(--size, 100px, 200px), now creates a global result, instead of something scoped to each individual element&lt;/strong&gt;....
- [CSS random() puts a little deliberate mess back into your layout - DEV Community](https://dev.to/leobaniak/css-random-puts-a-little-deliberate-mess-back-into-your-layout-43on) *(dev.to · 2026-10-20T16:08:13)*
  > Brecht De Ruyte&#x27;s new piece in Smashing Magazine is about what replaces it: the native random() function from the CSS Values and Units Level 5 spec. According to his article, Safari landed it first, Chrome 156 is rolling it out right now, and Mo...
- [Native Random Values in CSS - DEV Community](https://dev.to/alvaromontoro/native-random-values-in-css-a7e) *(dev.to · 2026-02-26T17:07:20)*
  > CSS includes properties with discrete values that cannot be expressed as a range. In those cases, random() is not particularly helpful. Instead, we need a function that takes a list of possible values and randomly selects one...
- [Random Transforms Using CSS Variables - DEV Community](https://dev.to/gobeli/random-transforms-using-css-variables-oph) *(dev.to · 2020-05-12T13:16:26)*
  > Using CSS variables we can not only set variables at the root of our page but deeper down the DOM tree. We could for instance set variables on the heading class: ... If we put all of this inside a reusable component, in our example using Svelte, we c...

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
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com · 2025-08-24T12:16:41)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > CSS random() function · Issue #715 · mdn/mdn · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out in another t...
- [FrontEnd Development – Telegram](https://t.me/s/fedevelopment/9807) *(t.me)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Rolling the Dice with CSS random() ... will let you &lt;strong&gt;create a random animation delay, layout content at a random place on the screen, create a random color, or anything you want — all without any JavaScript&lt;/strong&gt;....
- [Note: graphe de rado et nombres univers - TOPISTO Bookmarks](https://topisto.net/bookmarks/doc/html/Static%20analysis?iiquNw=) *(topisto.net)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/ August 24, 2025 at 1:13:27 AM GMT+2 · permalien · · · https://youtu.be/cdAMq2KcF4w?si=eAQyruhJIutc-0a2 · Bridge web site to the fediverse · August 22, 2025 at ...
- [Re: \[blink-dev\] Intent to Ship: CSS random() function](http://www.mail-archive.com/blink-dev@chromium.org/msg17357.html) *(mail-archive.com)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Re: \[blink-dev\] Intent to Ship: CSS random() function Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: CSS random() function Vladimir Levin Wed, 02 Sep 2026 13:03:37 -0700 LGTM3 On Wednesday, September 2, 2026 at 11:13:...
- [CSS random() · Issue #1354 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1354) *(github.com · 2026-09-03T21:08:06)* *(Cites: `https://webkit.org/blog/17285/rolling-the-dice-with-css-random`)*
  > Safari: already in stable 26.2 https://webkit.org/blog/17640/webkit-features-for-safari-26-2/#css-calc-functions https://&lt;strong&gt;webkit.org/blog/17285/rolling-the-dice-with-css-random&lt;/strong&gt;/ already moving on to random-item()
- [Synchronize with BCD v8.1.5 by OnkarRuikar · Pull Request #46068 · mdn/content · GitHub](https://github.com/mdn/content/pull/46068) *(github.com)* *(Cites: `https://css-tricks.com/almanac/functions/r/random`)*
  > URL: /en-US/docs/Web/CSS/Reference/Values/random Title: random() CSS function · https://&lt;strong&gt;css-tricks.com/almanac/functions/r/random&lt;/strong&gt;/ (1 time) https://drafts.csswg.org/css-values-4/ (1 time) https://drafts.csswg.org/css-values...
- [Rolling the dice with CSS random() \| Hacker News](https://news.ycombinator.com/item?id=44977833) *(news.ycombinator.com · 2025-08-25T04:14:08)* *(Cites: `https://www.w3.org/TR/css-values-5/#random`)*
  > https://www.sitepoint.com/the-cicada-principle-and-why-it-ma · https://lea.verou.me/blog/2020/07/the-cicada-principle-revis

## 📚 Platform Documentation & Specifications

- [random() CSS function - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) *(developer.mozilla.org)*
- [Updates for Chrome 156 beta by Elchi3 · Pull Request #30754 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30754) *(github.com)*
- [CSS random() function · Issue #715 · mdn/mdn · GitHub](https://github.com/mdn/mdn/issues/715) *(github.com)*
- [CSS random() · Issue #1354 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1354) *(github.com)*
- [Synchronize with BCD v8.1.5 by OnkarRuikar · Pull Request #46068 · mdn/content · GitHub](https://github.com/mdn/content/pull/46068) *(github.com)*
- [docs(css): update random() to new random-key syntax by BHUVANSH855 · Pull Request #45729 · mdn/content · GitHub](https://github.com/mdn/content/pull/45729) *(github.com)*
- [\[css-values-5\] Make specifying limits more convenient in random function · Issue #13457 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/13457) *(github.com)*
- [\[css-values-5\] Does \`random()\` simplify to a value at specified value time for a \`fixed &lt;number&gt;\` key? · Issue #14478 · w3c/csswg-drafts · GitHub](https://github.com/w3c/csswg-drafts/issues/14478) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 66 result(s) found across 13 planned queries — **42 verified relevant**
  - `"chromestatus.com/feature/5324559251275776" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (6 returned)
  - `"webkit.org/blog/17285/rolling-the-dice-with-css-random" -site:webkit.org` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"css-tricks.com/almanac/functions/r/random" -site:css-tricks.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"www.w3.org/TR/css-values-5" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"CSS random() function" API` — *Core feature API query* (8 returned)
  - `"CSS random() function" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"random-key" OR "random()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"CSS random() function" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"CSS random() function" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"CSS random function" OR "CSS random()" tutorial OR guide` — *Find developer blogs, tutorials, and practical guides on using the CSS random() function for dynamic layouts.* (8 returned)
  - `"css-values-5" "random()" OR "<random-key>" syntax` — *Locate official specification details, syntax rules, and caching key parameters for the CSS random() function.* (8 returned)
  - `"CSS random" OR "rolling the dice with css random" site:webkit.org OR site:developer.mozilla.org OR site:chromestatus.com` — *Track browser vendor announcements, release notes, and feature implementation status across WebKit, Chrome, and Firefox.* (8 returned)
  - `"CSS random()" OR "CSS random function" site:news.ycombinator.com OR site:reddit.com/r/webdev OR site:dev.to` — *Discover developer sentiment, feedback, and open discussions about native CSS randomness on developer platforms.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *found 2 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **1 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **3 verified relevant**
- **Hacker News Algolia:** 7 result(s) found — **0 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 4 result(s) found — **2 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 8 result(s) found — **2 verified relevant**
- **web-features mapping:** *group "random-function", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "random-function": Chrome 25% passing (stable)*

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
