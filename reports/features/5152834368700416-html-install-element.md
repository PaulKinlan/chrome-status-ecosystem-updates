# HTML install element

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Chrome can now trigger a request for the browser to install a web app, given a manifest URL and optional manifest ID. The \`&lt;install&gt;\` element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling \`beforeinstallprompt\` events. The element is launching in parallel with \[Web Install API\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5183481574850560), specifically the \`navigator.install()\` method, the imperative entry point to the same installation capability.   Admins can control this feature in either of two ways: 1. With enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), admins can disable user web app installs in general, including installs initiated via \`navigator.install()\` and &lt;install&gt;.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), admins can allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

### Motivation

The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to discover.  This capability lets developers distribute web apps across the web without proprietary protocols or platform-specific stores. It brings web app distribution closer to the reach developers expect from other application models while preserving browser-controlled safeguards and explicit user choice.

## Ecosystem Status

- **Momentum:** Moderate (+90 points since 2026-11-09; footprint 626 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The HTML \`&lt;install&gt;\` element and accompanying Web Install API (\`navigator.install()\`), co-developed by Google Chrome and Microsoft Edge, launched enabled by default in Chrome 158 to offer a browser-managed, declarative trigger for web app installation across same-origin and cross-origin manifests. While Chromium engines position it to streamline web app distribution and simplify enterprise app hubs without relying on \`beforeinstallprompt\` JavaScript ceremonies, cross-browser interoperability remains non-existent \[7d19f1547058eb94\]. WebKit formally opposes the specification, while Gecko has not signaled support, keeping the feature confined to Chromium platforms.

### Recommendations
- Actionable Advice: Development teams should implement the \`&lt;install&gt;\` element strictly as a progressive enhancement for Chromium desktop browsers or managed enterprise environments. For public web applications, teams must continue providing traditional ambient installation fallbacks to ensure compatibility across Firefox and Safari.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @marcoscaceres: "Closed via https://github.com/WebKit/standards-positions/issues/619..."
- Standards Activity (Mozilla): Latest discussion from @saschanaz: ""install capability" is not very specific topic, should we close this in favor of #1371, #1387, and #1388?..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Install web apps with the new HTML install element" (32 points, 14 comments).

## Standards Positions

- **WebKit:** [Web Install API](https://github.com/WebKit/standards-positions/issues/463) [closed]
- **Mozilla:** [Web Install capability](https://github.com/mozilla/standards-positions/issues/1179) [open]

## Web-features Group

*group-level data: web-features [`install`](https://webstatus.dev/features/install)*

- **Chrome usage:** 0.00036% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48360474) — *32 pts, 14 comments*
- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48125969) — *3 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Install web apps with the new HTML install element](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com · 2026-06-01T18:06:28Z)*
  > Not answered in TFA: What does it mean to &quot;install&quot; a web app in Chrome?
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > The \*\*HTML \`&lt;install&gt;\` element\*\* and the accompanying \*\*Web Install API (\`navigator.install()\`)\*\* mark a shift in how Progressive Web Apps (PWAs) are acquired on the web Historically, prompting users to install a PWA required handling the \`beforeinst...
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > \*\*Imperative JavaScript (\`navigator.install()\`):\*\* Provides programmatic control for developers who require fully customized UI elements or dynamic triggers \*\*\`&lt;install&gt;\`:\*\* Trustworthy UI, no JS required, but limited CSS customization and anti-spam ...
- [windows.com](https://blogs.windows.com/msedgedev/2025/11/24/the-web-install-api-is-ready-for-testing) *(blogs.windows.com)*
  > \*\*Article:\*\* \*"The Web Install API is ready for testing"\* (by Diego Gonzalez) Emphasizes the enterprise and ecosystem value: enabling multi-app platforms, suite launchers, and web-based app hubs without routing through native platform app stores
- [appspot.com](https://cr-status.appspot.com/feature/5152834368700416) *(cr-status.appspot.com)*
  > Emphasizes the enterprise and ecosystem value: enabling multi-app platforms, suite launchers, and web-based app hubs without routing through native platform app stores Heavily championed by Google and Microsoft
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > \*\*Article:\*\* \*"Chrome 158 Ships the Web Install API: A Native Install Button in Plain HTML"\* (Swrice / OpenPWA) \*\*Opposed:\*\* WebKit developers have publicly opposed the Web Install API and \`&lt;install&gt;\` element
- [swrice.com](https://swrice.com/web-install-api) *(swrice.com)*
  > Explains \*\*Chrome DevTools integration\*\*: DevTools now flags manifest syntax errors, missing IDs, or fetch failures specifically for \`&lt;install&gt;\` and \`navigator.install()\` in the Issues panel Recommends defensive fallbacks using \`'HTMLInstallElement' ...
- [reddit.com](https://www.reddit.com/r/PWA/comments/1xzcm4d/chrome_158s_new_install_element_works_across) *(reddit.com)*
  > \*\*Criticisms / Concerns:\*\* Some developers express frustration over UI styling limitations on the \`&lt;install&gt;\` tag, while others note browser rate-limits (designed to prevent spam/clickjacking) that restrict displaying large catalogs of \`&lt;install&gt;\` bu...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[email&#160...
- [\[WebInstall\] Surface Inspector Issue in Devtools for same origin manfiests \[553428200\] - Chromium](https://issues.chromium.org/issues/553428200) *(issues.chromium.org)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)*
  > WICG proposal - https://aka.ms/InstallElement &lt;strong&gt;Chromestatus&lt;/strong&gt; - https://chromestatus.com/&lt;strong&gt;feature/5152834368700416&lt;/strong&gt; Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef…
- [RE: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17686.html) *(mail-archive.com)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google.com/a/chro...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mailto: \[email...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16320.html) *(mail-archive.com)*
  > &gt; &gt; - Draft spec (early draft is ... of Chrome T&amp;S feedback, we expanded the web install &gt; API effort by publishing a new explainer &gt; https://aka.ms/&lt;strong&gt;InstallElement&lt;/strong&gt; which starts…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://github.com...
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)*
  > …web install API effort by publishing a new explainer &lt;strong&gt;https://aka.ms/InstallElement which starts experimentation in m153&lt;/strong&gt; (chrome status&lt;https://chromestatus.com/feature/5152834368700416&gt;).
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experiment M148-...
- [&lt;install&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/install) *(web-platform-dx.github.io)*
  > Specifications: https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;install-element&lt;/strong&gt;/ · The HTML element represents a button that, upon activation, prompts the user to choose…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17772.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 19 Oct 2026 10:27:42 -0700 Hi Dan! Thanks for the feedback. We've complet...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Dan Clark' via blink-dev Wed, 07 Oct 2026 08:17:44 -0700 Looking through https://wicg.github.io/install-e...
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17774.html) *(mail-archive.com)*
  > Triggers a request for the browser to &lt;strong&gt;install&lt;/strong&gt; a web app, given a manifest · &gt; &gt; &gt; &gt; \*From:\* Philip Jägenstedt ... this is &gt; important &lt;https://aka.ms/LearnAboutSenderIdentification&gt; &gt; &gt;…
- [Web Install API: navigator.install and the HTML install Element](https://pwastore.io/web-install-api) *(pwastore.io)*
  > A current guide to the experimental Web &lt;strong&gt;Install API&lt;/strong&gt;, navigator.install(), the &lt;strong&gt;HTML install element&lt;/strong&gt;, origin trials, feature detection, and fallbacks.
- [The Future of Web Apps: Why the New HTML Install Element Changes Everything \| NameOcean](https://nameocean.net/article/the-future-of-web-apps-why-the-new-html-install-element-changes-everything) *(nameocean.net · 2026-05-13T00:00:00)*
  > &lt;strong&gt;The install element integrates with your existing web app manifest&lt;/strong&gt;, which means all that metadata you&#x27;ve already defined (app name…
- [Patrick - Install web apps with the new HTML install element](https://patrickbrosset.com/articles/2026-05-13-install-web-apps-with-the-new-html-install-element) *(patrickbrosset.com)*
  > Read the article at https://developer.chrome.com/&lt;strong&gt;blog/install-element&lt;/strong&gt;-ot · May 13, 2026 A blue rounded button with the text &#x27;Install&#x27; and a download…
- [Install web apps with the new HTML install element Stay organized with collections Save and categorize content based on your preferences. \| Vuink.com](https://vuink.com/post/qrirybcre-d-dpuebzr-d-dpbz/blog/install-element-ot) *(vuink.com · 2026-05-13T19:00:07)*
  > The new &lt;install&gt; element changes that: &lt;strong&gt;drop a single HTML element into your page and the browser renders a trusted install button for&lt;/strong&gt;…
- [web install API - navigator.install \| Demos](https://microsoftedge.github.io/Demos/pwa-web-install-api) *(microsoftedge.github.io)*
  > install()Requirements: &lt;strong&gt;The current document must link to a manifest file&lt;/strong&gt;. · The manifest file must have an id field defined.
- [Install web apps with the new HTML install element  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/install-element-ot?hl=en) *(developer.chrome.com)*
  > …with the Web Install API &lt;strong&gt;(navigator.install()), which is an imperative JavaScript API&lt;/strong&gt; that also lets your site trigger installation of…
- [Adactio: Journal—Installing web apps](https://adactio.com/journal/22278) *(adactio.com)*
  > Right now it’s a &lt;strong&gt;JavaScript API called navigator.install&lt;/strong&gt;, but there’s talk of having a declarative version too.
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > &lt;strong&gt;The navigator.install() method enables cross-origin web app installation&lt;/strong&gt; and provides a better developer experience than handling…
- [Installation — What PWA Can Do Today](https://whatpwacando.today/installation) *(whatpwacando.today)*
  > This enables installing web apps from app stores for example. To install the current web app, &lt;strong&gt;use navigator.install()&lt;/strong&gt;;
- [The PWA install API shipped in Chrome 158. - DEV Community](https://dev.to/zainulcain/the-pwa-install-api-shipped-in-chrome-158-here-is-what-actually-works-51hk) *(dev.to · 2026-11-29T09:35:49)*
  > There is also an &lt;install&gt; element. &lt;strong&gt;We use navigator.install() for grids and leave the element for later&lt;/strong&gt;.
- [Install A PWA With Any Browser On Android 17 With TWA Installer](https://modernwebweekly.substack.com/p/install-a-pwa-with-any-browser-on) *(modernwebweekly.substack.com · 2026-11-26T15:02:16)*
  > The &lt;&lt;strong&gt;install&lt;/strong&gt;&gt; &lt;strong&gt;element and navigator&lt;/strong&gt;.install() are now enabled by default in Chrome 158.
- [Web Install Sample](https://kbhlee2121.github.io/pwa/web-install-manifest-url/index.html) *(kbhlee2121.github.io)*
  > A test app and debugging tool for the Web &lt;strong&gt;Install API, navigator&lt;/strong&gt;.install(). See this test page Requires --enable-features=InstallElement (or about://flags/#web-app-install-element) OR an…
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/resources/release-notes/?ver=158&amp=&featId=5152834368700416) *(chromeenterprise.google)*
  > &lt;strong&gt;With the enterprise policy, WebAppInstallByUserEnabled, to disable user web app installs in general&lt;/strong&gt;, including installs initiated via…
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > Administrators can control this feature in two ways: &lt;strong&gt;The WebAppInstallByUserEnabled policy can disable web app installation by users&lt;/strong&gt;…
- [PWA Install Prompts: beforeinstallprompt & Custom UI - Progressive Web Apps](https://progressivewebapps.com/installation/install-prompts) *(progressivewebapps.com · 2026-09-25T00:00:00)*
  > It&#x27;s behind flags or trials. Always check &quot;install&quot; in navigator and &lt;strong&gt;keep the beforeinstallprompt path&lt;/strong&gt;.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[...
- [\[WebInstall\] Surface Inspector Issue in Devtools for same origin manfiests \[553428200\] - Chromium](https://issues.chromium.org/issues/553428200) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement &lt;strong&gt;Chromestatus&lt;/strong&gt; - https://chromestatus.com/&lt;strong&gt;feature/5152834368700416&lt;/strong&gt; Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef…
- [RE: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17686.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [\[pull\] main from ChromeDevTools:main by pull\[bot\] · Pull Request #1893 · A-Archives-and-Forks/devtools-frontend · GitHub](https://github.com/A-Archives-and-Forks/devtools-frontend/pull/1893) *(github.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google....
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mail...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16320.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > &gt; &gt; - Draft spec (early draft is ... of Chrome T&amp;S feedback, we expanded the web install &gt; API effort by publishing a new explainer &gt; https://aka.ms/&lt;strong&gt;InstallElement&lt;/strong&gt; which starts…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://...
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > …web install API effort by publishing a new explainer &lt;strong&gt;https://aka.ms/InstallElement which starts experimentation in m153&lt;/strong&gt; (chrome status&lt;https://chromestatus.com/feature/5152834368700416&gt;).
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experi...
- [&lt;install&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/install) *(web-platform-dx.github.io)* *(Cites: `https://wicg.github.io/install-element`)*
  > Specifications: https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;install-element&lt;/strong&gt;/ · The HTML element represents a button that, upon activation, prompts the user to choose…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17772.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 19 Oct 2026 10:27:42 -0700 Hi Dan! Thanks for the feedback. We'...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Dan Clark' via blink-dev Wed, 07 Oct 2026 08:17:44 -0700 Looking through https://wicg.github.io...
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com · 2026-09-22T14:52:52)* *(Cites: `https://wicg.github.io/install-element`)*
  > The &lt;&lt;strong&gt;install&lt;/strong&gt;&gt; HTML &lt;strong&gt;element&lt;/strong&gt; is a browser-provided button which, when clicked, prompts the user to choose whether to install a progressive…
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17774.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > Triggers a request for the browser to &lt;strong&gt;install&lt;/strong&gt; a web app, given a manifest · &gt; &gt; &gt; &gt; \*From:\* Philip Jägenstedt ... this is &gt; important &lt;https://aka.ms/LearnAboutSenderIdentification&gt; &gt; &gt;…

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/install-element/blob/main/README.md) *(github.com)*
- [w3.org](https://www.w3.org/2024/Talks/TPAC/breakouts/web-install-api.pdf) *(w3.org)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [\[pull\] main from ChromeDevTools:main by pull\[bot\] · Pull Request #1893 · A-Archives-and-Forks/devtools-frontend · GitHub](https://github.com/A-Archives-and-Forks/devtools-frontend/pull/1893) *(github.com)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/pwa/install-web-app.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/pwa/install-web-app.md) *(github.com)*
- [Demos/pwa-install-element/README.md at main · MicrosoftEdge/Demos · GitHub](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-element/README.md) *(github.com)*
- [Demos/pwa-install-element at main · MicrosoftEdge/Demos · GitHub](https://github.com/MicrosoftEdge/Demos/tree/main/pwa-install-element) *(github.com)*
- [MSEdgeExplainers/WebInstall/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/WebInstall/explainer.md) *(github.com)*
- [GitHub - khmyznikov/pwa-install: Installation dialog for Progressive Web Application. Provides a more convenient user experience and fixes the lack of native dialogs in some browsers. · GitHub](https://github.com/khmyznikov/pwa-install) *(github.com)*
- [Question: Review manifest-first Web Install API · Issue #1245 · w3ctag/design-reviews · GitHub](https://github.com/w3ctag/design-reviews/issues/1245) *(github.com)*
- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 12 planned queries — **41 verified relevant**
  - `"chromestatus.com/feature/5152834368700416" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"aka.ms/installelement" -site:aka.ms` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/install-element" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"HTML install element" API` — *Core feature API query* (8 returned)
  - `"HTML install element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.install()" OR "install()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"HTML install element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"HTML install element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"HTML install element" OR "navigator.install" PWA tutorial` — *Search for developer tutorials and blog posts on using the HTML install element and Web Install API for web apps.* (8 returned)
  - `"<install manifest=" OR "navigator.install(" "web-app-installation"` — *Look up code examples, WebIDL spec, and permissions policy configuration for the install element.* (8 returned)
  - `"HTML install element" OR "Web Install API" "WebAppInstallByUserEnabled" Chrome` — *Track browser support, enterprise policies, and Chrome adoption of the Web Install API and HTML install element.* (8 returned)
  - `"HTML install element" OR "navigator.install" "beforeinstallprompt"` — *Find community discussions and developer sentiment comparing the new install element with the legacy beforeinstallprompt event.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **9 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **2 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "install", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "install" has no test results*
- **Sources cited by the AI synthesis:** 7 result(s) found — **4 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 12 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5152834368700416)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5152834368700416)
- [Specification](https://wicg.github.io/install-element)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/454827186)
