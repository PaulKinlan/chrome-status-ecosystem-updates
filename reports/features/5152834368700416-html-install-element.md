# HTML install element

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Chrome can now trigger a request for the browser to install a web app, given a manifest URL and optional manifest ID. The \`&lt;install&gt;\` element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling \`beforeinstallprompt\` events. The element is launching in parallel with \[Web Install API\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5183481574850560), specifically the \`navigator.install()\` method, the imperative entry point to the same installation capability.   Admins can control this feature in either of two ways: 1. With enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), admins can disable user web app installs in general, including installs initiated via \`navigator.install()\` and &lt;install&gt;.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), admins can allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

### Motivation

The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to discover.  This capability lets developers distribute web apps across the web without proprietary protocols or platform-specific stores. It brings web app distribution closer to the reach developers expect from other application models while preserving browser-controlled safeguards and explicit user choice.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-11-16; footprint 576 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The declarative HTML &lt;install&gt; element, co-developed by Google and Microsoft within the WICG and shipped enabled by default in Chrome and Edge 158, provides a standardized, browser-managed UI element for triggering both same-origin and cross-origin Progressive Web App installations. Built on the browser's Permission Element security architecture, it aims to eliminate clunky beforeinstallprompt handling and enable web-based app directories without direct JavaScript installation prompts. However, the feature faces stark cross-engine division, remaining exclusive to the Chromium ecosystem while lacking broader multi-vendor backing.

### Recommendations
- Actionable Advice: Teams should treat the &lt;install&gt; element strictly as an optional progressive enhancement for Chromium users rather than a primary distribution path. Production apps must continue providing standard in-page guidance, fallback installation affordances, or conventional beforeinstallprompt handling to accommodate Safari and Firefox users.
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

- **Chrome usage:** 0.0004% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48360474) — *32 pts, 14 comments*
- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48125969) — *3 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Install web apps with the new HTML install element](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com · 2026-06-01T18:06:28Z)*
  > Not answered in TFA: What does it mean to &quot;install&quot; a web app in Chrome?
- [Making the web a better place to discover and install apps - Microsoft Edge Blog](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps) *(blogs.windows.com)*
  > Chromium-based browsers (led by collaboration between Google Chrome and Microsoft Edge) introduced the declarative \`&lt;install&gt;\` element alongside the imperative \`navigator.install()\` method Admins can disable user installations entirely using the \`Web...
- [Edge and Chrome 158 Add Web Install API for In-Page and Cross-Site PWA Installs](https://windowsforum.com/news/edge-and-chrome-158-add-web-install-api-for-in-page-and-cross-site-pwa-installs.456310) *(windowsforum.com)*
  > Chromium-based browsers (led by collaboration between Google Chrome and Microsoft Edge) introduced the declarative \`&lt;install&gt;\` element alongside the imperative \`navigator.install()\` method \*\*The Pitch:\*\* Microsoft highlights that discovering and inst...
- [web.dev](https://web.dev/blog/web-platform-10-2026) *(web.dev)*
  > \*\*Permission Element Architecture:\*\* \`&lt;install&gt;\` is part of the browser's "Permission Elements" family (alongside \`&lt;camera&gt;\`, \`&lt;microphone&gt;\`, and \`&lt;geolocation&gt;\`)
- [chromestatus.com](https://chromestatus.com/feature/5183481574850560) *(chromestatus.com)*
  > Admins can disable user installations entirely using the \`WebAppInstallByUserEnabled\` enterprise policy Sites and administrators can restrict usage across origins and embedded \`&lt;iframe&gt;\` environments using the \`web-app-installation\` Permissions Polic...
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > Sites and administrators can restrict usage across origins and embedded \`&lt;iframe&gt;\` environments using the \`web-app-installation\` Permissions Policy \*\*Administrative Impact:\*\* Coverage in enterprise blogs focuses on how IT departments should audit the...
- [Edge and Chrome add Web Install API support for installing web apps](https://helpdeskgeek.com/edge-chrome-web-install-api-install-web-apps) *(helpdeskgeek.com)*
  > With Edge and Chrome, websites (particularly web app directories, intranets, and catalogs) can finally host one-click installs for themselves and third parties \*\*Key Detail:\*\* Clarifies the duality between \`&lt;install&gt;\` (declarative, zero-JS, browser-r...
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > \*\*Author/Context:\*\* Detailed by Chromium contributors (e.g., Patrick Brosset) and modern web guidance documentation The \`&lt;install&gt;\` element requires \*\*no JavaScript\*\* and initiates installation directly via a browser confirmation dialog without requi...
- [chrome.com](https://developer.chrome.com/blog/install-element-ot?hl=zh_cn) *(developer.chrome.com)*
  > \*\*Author/Context:\*\* Detailed by Chromium contributors (e.g., Patrick Brosset) and modern web guidance documentation
- [windowsforum.com](https://windowsforum.com/news/edge-and-chrome-158-add-web-install-api-for-in-page-and-cross-site-pwa-installs.456310/latest) *(windowsforum.com)*
  > The \`&lt;install&gt;\` element requires \*\*no JavaScript\*\* and initiates installation directly via a browser confirmation dialog without requiring an extra intermediate permission prompt
- [reddit.com](https://www.reddit.com/r/PWA/comments/1xzcm4d/chrome_158s_new_install_element_works_across) *(reddit.com)*
  > Anti-spam constraints limit the total number of \`&lt;install&gt;\` permission elements allowed on a single DOM tree (around 24 elements), meaning high-density app stores may need to paginate or rely on \`navigator.install()\`
- [kbytechnologies.com](https://www.kbytechnologies.com/news-platforms/web-install-api-edge-chrome-158-install-element-webappinstallbyuserenabled-policy) *(kbytechnologies.com)*
  > \*\*Administrative Impact:\*\* Coverage in enterprise blogs focuses on how IT departments should audit the \`WebAppInstallByUserEnabled\` policy and \`web-app-installation\` iframe headers to prevent rogue intranet side-loading
- [daily.dev](https://daily.dev/posts/installing-pwa-just-became-way-easier-oqzab6pv8) *(daily.dev)*
  > Developers building web stores, intranets, or curated app lists have strongly praised the capability
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[email&#160...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)*
  > WICG proposal - https://aka.ms/InstallElement &lt;strong&gt;Chromestatus&lt;/strong&gt; - https://chromestatus.com/&lt;strong&gt;feature/5152834368700416&lt;/strong&gt; Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef…
- [\[WebInstall\] Surface Inspector Issue in Devtools for same origin manfiests \[553428200\] - Chromium](https://issues.chromium.org/issues/553428200) *(issues.chromium.org)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [Intent to Ship: HTML install element](https://groups.google.com/a/chromium.org/g/blink-dev/c/nrQTNUDm3QI) *(groups.google.com)*
  > Intent to Ship: HTML install element Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: HTML install element 471 views Skip to fir...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mailto: \[email...
- [Intent to Ship: HTML install element](https://groups.google.com/a/chromium.org/g/blink-dev/c/nrQTNUDm3QI/m/k0tV21tBCgAJ) *(groups.google.com)*
  > Intent to Ship: HTML install element Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: HTML install element 471 views Skip to fir...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://github.com...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google.com/a/chro...
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)*
  > …web install API effort by publishing a new explainer &lt;strong&gt;https://aka.ms/InstallElement which starts experimentation in m153&lt;/strong&gt; (chrome status&lt;https://chromestatus.com/feature/5152834368700416&gt;).
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experiment M148-...
- [&lt;install&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/install) *(web-platform-dx.github.io)*
  > Specifications: https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;install-element&lt;/strong&gt;/ · The HTML element represents a button that, upon activation, prompts the user to choose…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17772.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &lt;&lt;strong&gt;install&lt;/strong&gt;&gt; ... on &lt;strong&gt;element&lt;/strong&gt; styling/sizing &gt;&gt;&gt;&gt;&gt; (eg. it cannot be fully transparent, and it has a minimum and max...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)*
  > Looking through https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;install-element&lt;/strong&gt; I see 36 Issues noted in the spec. Do any of these need to be followed up on before this should ship?
- [Install web apps with the new HTML install element  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/install-element-ot?hl=en) *(developer.chrome.com)*
  > Previously, we experimented with the &lt;strong&gt;Web Install API (navigator.install())&lt;/strong&gt;, which is an imperative JavaScript API that also lets your site trigger…
- [Installing PWA just became way easier news update \| Tech Bytes](https://techbytes.app/posts/installing-pwa-just-became-way-easier) *(techbytes.app · 2026-12-13T02:30:00)*
  > Developer Options: &lt;strong&gt;HTML element&lt;/strong&gt;, navigator.install() · Enterprise Policy: WebAppInstallByUserEnabled
- [Web Install API: navigator.install and the HTML install Element](https://pwastore.io/web-install-api) *(pwastore.io)*
  > A current guide to the experimental Web &lt;strong&gt;Install API&lt;/strong&gt;, navigator.install(), the &lt;strong&gt;HTML install element&lt;/strong&gt;, origin trials, feature detection, and fallbacks.
- [Chrome Web Install API: How App Installs Work \| NeoTeo](https://www.neoteo.com/en/chrome-web-install-api-lets-websites-start-web-app-installs) *(neoteo.com · 2026-12-11T18:10:40)*
  > Microsoft’s explanation of the API · &lt;strong&gt;Developers can use a browser-rendered HTML &lt;install&gt; element&lt;/strong&gt; or call JavaScript’s navigator.install().
- [The Future of Web Apps: Why the New HTML Install Element Changes Everything \| NameOcean](https://nameocean.net/article/the-future-of-web-apps-why-the-new-html-install-element-changes-everything) *(nameocean.net · 2026-05-13T00:00:00)*
  > Chrome&#x27;s new &lt;strong&gt;HTML install element&lt;/strong&gt; is a game-changer because it puts the installation experience directly in your hands as a &lt;strong&gt;developer&lt;/strong&gt;.
- [Microsoft makes installing web apps easier with a new Edge feature](https://www.howtogeek.com/microsoft-edge-web-app-install-button) *(howtogeek.com · 2026-12-12T15:03:54)*
  > &lt;strong&gt;They can use the HTML install element, which creates a browser-managed install button&lt;/strong&gt;, or the navigator.install() JavaScript API, which…
- [Chrome 158 PWA Catalogs: What Developers and Users Should Know Before Installing \| OJapp Tips](https://tips.ojapp.app/en/chrome-158-pwa-install-catalog-safety) *(tips.ojapp.app · 2026-11-23T00:00:00)*
  > The published guidance gives developers important rules: use &lt;install&gt; thoughtfully, &lt;strong&gt;consider navigator.install()&lt;/strong&gt; for large catalogs…
- [A new install tag for web apps arrives in Chrome and Edge](https://pasqualepillitteri.it/en/news/42443/chrome-edge-install-tag-web-apps) *(pasqualepillitteri.it · 2026-12-13T14:16:54)*
  > &lt;strong&gt;Chrome&lt;/strong&gt; and Edge 158 recognize the &lt;strong&gt;HTML install&lt;/strong&gt; tag, which puts a browser-drawn button on a page to install web apps on Windows, macOS…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > the &lt;install&gt; element, a declarative entry point to the same installation capability: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416&lt;/strong&gt;.
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement &lt;strong&gt;Chromestatus&lt;/strong&gt; - https://chromestatus.com/&lt;strong&gt;feature/5152834368700416&lt;/strong&gt; Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef…
- [\[WebInstall\] Surface Inspector Issue in Devtools for same origin manfiests \[553428200\] - Chromium](https://issues.chromium.org/issues/553428200) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > …- Discussion: &lt;strong&gt;https://chromestatus.com/feature/5152834368700416?gate=5937069945913344&lt;/strong&gt; - Debuggability design doc…
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...
- [Intent to Ship: HTML install element](https://groups.google.com/a/chromium.org/g/blink-dev/c/nrQTNUDm3QI) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Intent to Ship: HTML install element Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: HTML install element 471 views S...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mail...
- [Intent to Ship: HTML install element](https://groups.google.com/a/chromium.org/g/blink-dev/c/nrQTNUDm3QI/m/k0tV21tBCgAJ) *(groups.google.com)* *(Cites: `https://aka.ms/installelement`)*
  > Intent to Ship: HTML install element Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: HTML install element 471 views S...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google....
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > …web install API effort by publishing a new explainer &lt;strong&gt;https://aka.ms/InstallElement which starts experimentation in m153&lt;/strong&gt; (chrome status&lt;https://chromestatus.com/feature/5152834368700416&gt;).
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experi...
- [&lt;install&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/install) *(web-platform-dx.github.io)* *(Cites: `https://wicg.github.io/install-element`)*
  > Specifications: https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;install-element&lt;/strong&gt;/ · The HTML element represents a button that, upon activation, prompts the user to choose…
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17772.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; &lt;&lt;strong&gt;install&lt;/strong&gt;&gt; ... on &lt;strong&gt;element&lt;/strong&gt; styling/sizing &gt;&gt;&gt;&gt;&gt; (eg. it cannot be fully transparent, and it has a minim...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > Looking through https://&lt;strong&gt;wicg&lt;/strong&gt;.github.io/&lt;strong&gt;install-element&lt;/strong&gt; I see 36 Issues noted in the spec. Do any of these need to be followed up on before this should ship?

## 📚 Platform Documentation & Specifications

- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element) *(github.com)*
- [install-element/explainer-manifest-url.md at main · WICG/install-element · GitHub](https://github.com/WICG/install-element/blob/main/explainer-manifest-url.md) *(github.com)*
- [&lt;install&gt; HTML install element - HTML \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/install) *(developer.mozilla.org)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/pwa/install-web-app.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/pwa/install-web-app.md) *(github.com)*
- [Editorial review: Document install() API and &lt;install&gt; element by chrisdavidmills · Pull Request #45461 · mdn/content · GitHub](https://github.com/mdn/content/pull/45461) *(github.com)*
- [Making PWAs installable - Progressive web apps \| MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable) *(developer.mozilla.org)*
- [Browser web app installation concepts - Progressive web apps \| MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Installing) *(developer.mozilla.org)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*
- [\`&lt;install&gt;\` element · Issue #1388 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1388) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 12 planned queries — **35 verified relevant**
  - `"chromestatus.com/feature/5152834368700416" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"aka.ms/installelement" -site:aka.ms` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/install-element" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"HTML install element" API` — *Core feature API query* (8 returned)
  - `"HTML install element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.install()" OR "install()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"HTML install element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"HTML install element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (6 returned)
  - `"HTML install element" OR "<install>" "PWA" tutorial OR guide` — *Finds developer blog posts and guides detailing how to use the HTML install element for declarative web app installations.* (8 returned)
  - `"<install" manifest "navigator.install" OR "web-app-installation"` — *Discovers code examples, attribute syntax, and permissions policy configurations for the install element and its imperative counterpart.* (8 returned)
  - `"HTML install element" OR "Web Install API" Chrome announcement OR status OR intent` — *Tracks official browser vendor updates, Chromium intent to ship/prototype threads, and feature rollout status.* (8 returned)
  - `"HTML install element" OR "navigator.install" site:github.com OR site:news.ycombinator.com OR site:reddit.com` — *Surfaces community feedback, developer discourse, and standards debates around cross-origin app installs on social news and repository issue trackers.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 16 result(s) found — **15 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **2 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "install", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "install" has no test results*
- **Sources cited by the AI synthesis:** 8 result(s) found — **5 verified relevant**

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
