# HTML install element

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Chrome can now trigger a request for the browser to install a web app, given a manifest URL and optional manifest ID. The \`&lt;install&gt;\` element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling \`beforeinstallprompt\` events. The element is launching in parallel with \[Web Install API\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5183481574850560), specifically the \`navigator.install()\` method, the imperative entry point to the same installation capability.   Admins can control this feature in either of two ways: 1. With enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), admins can disable user web app installs in general, including installs initiated via \`navigator.install()\` and &lt;install&gt;.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), admins can allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

### Motivation

The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to discover.  This capability lets developers distribute web apps across the web without proprietary protocols or platform-specific stores. It brings web app distribution closer to the reach developers expect from other application models while preserving browser-controlled safeguards and explicit user choice.

## Ecosystem Status

- **Momentum:** Moderate (+140 points since 2026-10-26; footprint 576 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The HTML \`&lt;install&gt;\` element and imperative \`navigator.install()\` Web Install API ship enabled by default in Chromium engines (Chrome 158 and Edge 158), offering a declarative, browser-controlled affordance for same-origin and cross-origin PWA installation. Co-developed by Google and Microsoft under the WICG, the capability simplifies web app discovery and powers web-based app catalogs without reliance on the legacy \`beforeinstallprompt\` event. However, ecosystem consensus remains split due to explicit opposition from WebKit and lack of cross-browser interoperability.

### Recommendations
- Actionable Advice: Web teams should adopt the \`&lt;install&gt;\` element exclusively as a progressive enhancement by supplying HTML fallback content (such as explicit install instructions or fallback links) inside the element's child markup. Developers should feature-detect \`HTMLInstallElement\` in \`window\` or test \`navigator.install\` before adjusting custom PWA installation UI for users on non-Chromium browsers.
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

- **Chrome usage:** 0.00033% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48360474) — *32 pts, 14 comments*
- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48125969) — *3 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Install web apps with the new HTML install element](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com · 2026-06-01T18:06:28Z)*
  > Not answered in TFA: What does it mean to &quot;install&quot; a web app in Chrome?
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > The HTML \`&lt;install&gt;\` element (alongside the imperative \`navigator.install()\` Web Install API) is a major evolution in Progressive Web App (PWA) installation \*\*Browser-Controlled Security:\*\* As part of the \*Permission Element\* family (similar to UI co...
- [polaris7.io](https://www.polaris7.io/signals/new-html-element-enables-web-app-installs-signal) *(polaris7.io)*
  > The HTML \`&lt;install&gt;\` element (alongside the imperative \`navigator.install()\` Web Install API) is a major evolution in Progressive Web App (PWA) installation Jointly developed by Google Chrome and Microsoft Edge teams under the WICG, it introduces a d...
- [r/PWA on Reddit: Web Install API - A glimmer of hope](https://www.reddit.com/r/PWA/comments/1oub6ml/web_install_api_a_glimmer_of_hope) *(reddit.com)*
  > \*\*Cross-Origin Web App Installs:\*\* Websites (such as web-based app directories) can now trigger installation for apps hosted on different origins via a manifest URL/ID \*\*Web-Based App Stores & Decentralization:\*\* Communities on Reddit (\`r/PWA\`) and w...
- [ycombinator.com](https://news.ycombinator.com/item?id=48360474) *(news.ycombinator.com)*
  > \*\*Cross-Browser Concerns:\*\* A recurring theme on community boards (e.g., Hacker News) is multi-engine adoption Developers note that while Chromium support (Chrome and Edge) covers a huge share of desktop and Android users, widespread adoption hinges ...
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > Until then, developers recommend implementing standard fallbacks for non-Chromium browsers
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarative entry ...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[email&#160...
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)*
  > WICG proposal - https://aka.ms/InstallElement Chromestatus - https://chromestatus.com/feature/5152834368700416 &lt;strong&gt;Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef&lt;/strong&gt; Reviewed-on: https://chromium-review.googles...
- [RE: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17686.html) *(mail-archive.com)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarative entry ...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mailto: \[email...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google.com/a/chro...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://github.com...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16320.html) *(mail-archive.com)*
  > &gt; &gt; - Draft spec (early draft is ... of Chrome T&amp;S feedback, we expanded the web install &gt; API effort by publishing a new explainer &gt; https://aka.ms/InstallElement which starts experimentation in m153 &gt; (chrome &gt; status &lt;http...
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)*
  > \* Draft spec (early draft is ok, but must be spec-like and associated with the appropriate standardization venue, or WICG) \* We have a draft spec https://github.com/w3c/manifest/pull/1175, however it has not changed since the original OT was requeste...
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experiment M148-...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17773.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Dan Clark' via blink-dev Mon, 19 Oct 2026 10:45:16 -0700 Thank you for working through these! LGTM3 On Mo...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Rick &gt;&gt;&gt; &gt;&gt;&gt; On Mon, Sep ...tmx19oox759l#heading=h.j3tt49hqiuck &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &lt;strong&gt;Triggers a request for the browser to install a web app,...
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17774.html) *(mail-archive.com)*
  > &gt; &gt; &gt; &gt; Rick &gt; &gt; &gt; &gt; &gt; &gt; &gt; &gt; On ...8mW0gWZ\_yjlXfrV8r9gwJliVt4WVa-209-KA/edit?tab=t.0 &gt; &gt; \*Summary\* &gt; &gt; &lt;strong&gt;Triggers a request for the browser to install a web app, given a manifest &gt; URL and opti...
- [Web Install API: navigator.install and the HTML install Element](https://pwastore.io/web-install-api) *(pwastore.io)*
  > &lt;strong&gt;An imperative JavaScript API for fully custom install experiences&lt;/strong&gt;. It returns a promise and must be called from a user action. The evolving proposal accepts a manifest URL and, when needed, a manifest ID.
- [The Future of Web Apps: Why the New HTML Install Element Changes Everything \| NameOcean](https://nameocean.net/article/the-future-of-web-apps-why-the-new-html-install-element-changes-everything) *(nameocean.net · 2026-05-13T00:00:00)*
  > Graceful Degradation: Browsers that don&#x27;t support the install element simply treat it as a standard button element, so you&#x27;re not breaking anything for older users. The implementation is refreshingly straightforward. You&#x27;re not diving ...
- [Patrick - Install web apps with the new HTML install element](https://patrickbrosset.com/articles/2026-05-13-install-web-apps-with-the-new-html-install-element) *(patrickbrosset.com)*
  > Read the article at https://developer.chrome.com/blog/install-element-ot
- [Install web apps with the new HTML install element Stay organized with collections Save and categorize content based on your preferences. \| Vuink.com](https://vuink.com/post/qrirybcre-d-dpuebzr-d-dpbz/blog/install-element-ot) *(vuink.com · 2026-05-13T19:00:07)*
  > When you use the beforeinstallprompt ... element changes that: &lt;strong&gt;drop a single HTML element into your page and the browser renders a trusted install button for you, with no JavaScript required&lt;/strong&gt;....
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net · 2026-10-22T00:00:00)*
  > How navigator.install() &lt;strong&gt;installs the current document or a manifest URL, the activation and permission it needs, and the DOMException names it rejects with&lt;/strong&gt;.
- [Adactio: Journal—Installing web apps](https://adactio.com/journal/22278) *(adactio.com)*
  > I’ve been eagerly watching the proposal for a Web Install API. This would allow authors to put a button on a page that, when clicked, would trigger the installation process (the user would still need to confirm this, of course). Right now it’s a Java...
- [Install web apps with the new HTML install element  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/install-element-ot?hl=en) *(developer.chrome.com)*
  > Previously, we experimented with the Web Install API (navigator.install()), which is &lt;strong&gt;an imperative JavaScript API that also lets your site trigger installation of same-origin or cross-origin web apps&lt;/strong&gt;.
- [web install API - navigator.install \| Demos](https://microsoftedge.github.io/Demos/pwa-web-install-api) *(microsoftedge.github.io)*
  > /\* Current Document: 0-param Signature\*/ const installApp = async () =&gt; { if (!navigator.install) return; // api not supported try { await navigator.install(); } catch(err) { switch(err.name){ case &#x27;AbortError&#x27;: /\* Operation was aborted\*...
- [Chrome 158 Beta: Website Install Buttons and XSLT Removed - Chrome Geek](https://www.chromegeek.com/chrome-158-beta-web-install) *(chromegeek.com · 2026-11-04T07:05:21)*
  > In Chrome 158, according to Chrome ... manifest ID. Two ways to do it: &lt;strong&gt;sites can use a script method called navigator.install(), or a simple &lt;install&gt; element that works without JavaScript&lt;/strong&gt;....
- [Installation — What PWA Can Do Today](https://whatpwacando.today/installation) *(whatpwacando.today)*
  > If unspecified, the manifest.json file of the web app at installurl must have a custom id defined. If specified, it must match the computed id of the web app to be installed. &lt;strong&gt;Click the &lt;install&gt; element below to install the current web ...
- [Web Install Sample](https://kbhlee2121.github.io/pwa/web-install-manifest-url/index.html) *(kbhlee2121.github.io)*
  > &lt;strong&gt;navigator.install({ manifest: &quot;https://squoosh.app/manifest.json&quot;, manifestId: &quot;https://squoosh.app/?utm\_medium=PWA&amp;utm\_source=launcher&quot;, });&lt;/strong&gt; Install (manifest + manifestId)
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17595.html) *(mail-archive.com)*
  > &gt; &gt; &gt; &gt; Enterprises can control ... navigator.install() and &lt;install&gt;. Or (2) &gt; Permissions Policy, web-app-installation, &lt;strong&gt;can allow or disallow use of this &gt; feature on origins the enterprise controls&lt;/strong&gt; (for exa...
- [Web Install API: Add PWA Install Buttons in Chrome 158](https://swrice.com/web-install-api) *(swrice.com)*
  > Web Install API: Add PWA Install Buttons in Chrome 158 Skip to content Home Plugins WordPress Plugin Learndash Course Progress Collapsible Sections for LearnDash GamiPress LearnDash Trigger Integration Reaction Notification for Buddyboss Reactions Co...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarat...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[...
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...
- [Editorial review: Document install() API and &lt;install&gt; element by chrisdavidmills · Pull Request #45461 · mdn/content · GitHub](https://github.com/mdn/content/pull/45461) *(github.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > https://&lt;strong&gt;chromestatus.com/feature/5152834368700416&lt;/strong&gt; · These contain some useful demo links. Both are currently behind a pref. This PR adds documentation for: Navigator.install() &lt;install&gt; HTMLInstallElement · InstallRes...
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement Chromestatus - https://chromestatus.com/feature/5152834368700416 &lt;strong&gt;Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef&lt;/strong&gt; Reviewed-on: https://chromium-revi...
- [RE: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17686.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarat...
- [\[pull\] main from ChromeDevTools:main by pull\[bot\] · Pull Request #378 · Jahid11978/devtools-frontend · GitHub](https://github.com/Jahid11978/devtools-frontend/pull/378) *(github.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > - Feature flags: WebAppInstallation, InstallElement - Test site: https://kbhlee2121.github.io/pwa/web-install-issues/index.html - Discussion: https://&lt;strong&gt;chromestatus.com/feature/5152834368700416&lt;/strong&gt;?gate=5937069945913344 - Debugga...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mail...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google....
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16320.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > &gt; &gt; - Draft spec (early draft is ... of Chrome T&amp;S feedback, we expanded the web install &gt; API effort by publishing a new explainer &gt; https://aka.ms/InstallElement which starts experimentation in m153 &gt; (chrome &gt; statu...
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \* Draft spec (early draft is ok, but must be spec-like and associated with the appropriate standardization venue, or WICG) \* We have a draft spec https://github.com/w3c/manifest/pull/1175, however it has not changed since the original OT wa...
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experi...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17773.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Dan Clark' via blink-dev Mon, 19 Oct 2026 10:45:16 -0700 Thank you for working through these! L...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Rick &gt;&gt;&gt; &gt;&gt;&gt; On Mon, Sep ...tmx19oox759l#heading=h.j3tt49hqiuck &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &lt;strong&gt;Triggers a request for the browser to install ...
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17774.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > &gt; &gt; &gt; &gt; Rick &gt; &gt; &gt; &gt; &gt; &gt; &gt; &gt; On ...8mW0gWZ\_yjlXfrV8r9gwJliVt4WVa-209-KA/edit?tab=t.0 &gt; &gt; \*Summary\* &gt; &gt; &lt;strong&gt;Triggers a request for the browser to install a web app, given a manifest &gt; UR...
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com · 2026-09-22T14:52:52)* *(Cites: `https://wicg.github.io/install-element`)*
  > The &lt;install&gt; HTML element is &lt;strong&gt;a browser-provided button which, when clicked, prompts the user to choose whether to install a progressive web app&lt;/strong&gt; (either the current app, or a cross-origin app, by defining the link to ...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/install-element/blob/main/README.md) *(github.com)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [Editorial review: Document install() API and &lt;install&gt; element by chrisdavidmills · Pull Request #45461 · mdn/content · GitHub](https://github.com/mdn/content/pull/45461) *(github.com)*
- [\[pull\] main from ChromeDevTools:main by pull\[bot\] · Pull Request #378 · Jahid11978/devtools-frontend · GitHub](https://github.com/Jahid11978/devtools-frontend/pull/378) *(github.com)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*
- [Demos/pwa-install-element at main · MicrosoftEdge/Demos · GitHub](https://github.com/MicrosoftEdge/Demos/tree/main/pwa-install-element) *(github.com)*
- [install-element/explainer-manifest-url.md at main · WICG/install-element · GitHub](https://github.com/WICG/install-element/blob/main/explainer-manifest-url.md) *(github.com)*
- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element) *(github.com)*
- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element?tab=readme-ov-file) *(github.com)*
- [GitHub - LuHuangMSFT/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/LuHuangMSFT/install-element) *(github.com)*
- [MSEdgeExplainers/WebInstall/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/WebInstall/explainer.md) *(github.com)*
- [MSEdgeExplainers/WebInstall/explainer-background-doc.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/WebInstall/explainer-background-doc.md) *(github.com)*
- [MSEdgeExplainers/WebInstall/explainer.md at main · MicrosoftEdge/MSEdgeExplainers · GitHub](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/WebInstall%2Fexplainer.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 50 result(s) found across 12 planned queries — **38 verified relevant**
  - `"chromestatus.com/feature/5152834368700416" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"aka.ms/installelement" -site:aka.ms` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/install-element" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"HTML install element" API` — *Core feature API query* (8 returned)
  - `"HTML install element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.install()" OR "install()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"HTML install element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"HTML install element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (2 returned)
  - `"HTML install element" OR "<install>" web app manifest tutorial` — *Find blog posts and developer guides explaining how to use the HTML install element for PWA installation.* (8 returned)
  - `"navigator.install()" OR "install element" WebIDL syntax example` — *Search for code examples, API syntax, and WebIDL usage for navigator.install() and the HTML install element.* (8 returned)
  - `"HTML install element" OR "web-app-installation" permissions policy Chrome` — *Discover browser release notes, enterprise policy documentation, and ecosystem adoption of web app installation features.* (8 returned)
  - `site:discourse.wicg.io OR site:github.com "install-element" OR "Web Install API"` — *Locate community discussions, WICG proposals, and issue threads regarding the HTML install element.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **2 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "install", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "install" has no test results*
- **Sources cited by the AI synthesis:** 10 result(s) found — **7 verified relevant**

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
