# HTML install element

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Chrome can now trigger a request for the browser to install a web app, given a manifest URL and optional manifest ID. The \`&lt;install&gt;\` element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling \`beforeinstallprompt\` events. The element is launching in parallel with \[Web Install API\](https://chromeenterprise.google/resources/release-notes/?ver=158&featId=5183481574850560), specifically the \`navigator.install()\` method, the imperative entry point to the same installation capability.   Admins can control this feature in either of two ways: 1. With enterprise policy, \[WebAppInstallByUserEnabled\](https://chromeenterprise.google/policies/#WebAppInstallByUserEnabled), admins can disable user web app installs in general, including installs initiated via \`navigator.install()\` and &lt;install&gt;.   2. With permissions policy, \[web-app-installation\](https://www.w3.org/TR/permissions-policy/), admins can allow or disallow use of this feature on origins that the enterprise controls (for example, internal sites or iframes).

### Motivation

The web currently lacks the ability for a site to offer installation of a web app identified by a cross-origin manifest. Limited support exists for eligible same-origin web apps via ambient installation affordances and the beforeinstallprompt event. However, the existent browser-provided entry points are difficult for developers to use and users to discover.  This capability lets developers distribute web apps across the web without proprietary protocols or platform-specific stores. It brings web app distribution closer to the reach developers expect from other application models while preserving browser-controlled safeguards and explicit user choice.

## Ecosystem Status

- **Momentum:** High (+150 points since 2026-11-02; footprint 616 points)
- **Standards Alignment:** Contested / Concerns Raised
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** The \`&lt;install&gt;\` element, shipping alongside the \`navigator.install()\` Web Install API in Chrome 158, introduces a declarative, browser-controlled UI element for installing same-origin and cross-origin web applications without JavaScript. Co-developed by Google and Microsoft within Chromium, it relies on restricted permission-element styling to prevent spoofing. However, because the feature is unsupported outside Chromium, its broader web platform presence remains severely single-vendor.

### Recommendations
- Actionable Advice: Teams should adopt the \`&lt;install&gt;\` element strictly as a progressive enhancement for Chromium-based browsers, while maintaining traditional PWA installation flows and same-origin entry points for Safari and Firefox users. Avoid relying on cross-origin installation as a primary user flow until multi-vendor consensus is established.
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

- **Chrome usage:** 0.00046% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/424))

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48360474) — *32 pts, 14 comments*
- 💬 **Hacker News:** [Install web apps with the new HTML install element](https://news.ycombinator.com/item?id=48125969) — *3 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Install web apps with the new HTML install element](https://developer.chrome.com/blog/install-element-ot) *(developer.chrome.com · 2026-06-01T18:06:28Z)*
  > Not answered in TFA: What does it mean to &quot;install&quot; a web app in Chrome?
- [Web Install API (navigator.install) \| OpenPWA](https://openpwa.net/reference/installation/navigator-install) *(openpwa.net)*
  > With the launch of desktop Chrome 158 (November 2026), developers can trigger web application installations using either a declarative HTML element (\`&lt;install&gt;\`) or an imperative JavaScript API (\`navigator.install()\`) \*\*Loai Amr / OpenPWA / Swrice Gu...
- [chromestatus.com](https://chromestatus.com/feature/5183481574850560) *(chromestatus.com)*
  > With the launch of desktop Chrome 158 (November 2026), developers can trigger web application installations using either a declarative HTML element (\`&lt;install&gt;\`) or an imperative JavaScript API (\`navigator.install()\`) \*\*Cross-Origin App Acquisition:\*...
- [trade-assistance.com](https://trade-assistance.com/blog/web-install-api-install-element-chrome-158) *(trade-assistance.com)*
  > With the launch of desktop Chrome 158 (November 2026), developers can trigger web application installations using either a declarative HTML element (\`&lt;install&gt;\`) or an imperative JavaScript API (\`navigator.install()\`) \*\*Cross-Origin App Acquisition:\*...
- [loaiamr.com](https://www.loaiamr.com/blog/chrome-158-install-element-navigator-install) *(loaiamr.com)*
  > \*\*Cross-Origin App Acquisition:\*\* A website can offer to install an application hosted on a different domain given a target manifest URL and optional manifest ID This unlocks web-based app stores, directory listings, and suite launchers
- [reddit.com](https://www.reddit.com/r/PWA/comments/1oub6ml/web_install_api_a_glimmer_of_hope) *(reddit.com)*
  > This unlocks web-based app stores, directory listings, and suite launchers Highlights how the feature democratizes PWA distribution by allowing single-click installations without proprietary platform app stores
- [swrice.com](https://swrice.com/web-install-api) *(swrice.com)*
  > \*\*Replaces \`beforeinstallprompt\`:\*\* Provides a predictable, explicit user affordance rather than relying on fragile browser heuristics or ambient address-bar icons \*\*Loai Amr / OpenPWA / Swrice Guides:\*\* \*"Chrome 158’s \`&lt;install&gt;\` element in practice...
- [Installing web applications  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app) *(developer.chrome.com)*
  > Because the browser controls the visual appearance, label text, and interaction security of the button, user interaction guarantees a high-confidence signal of intent without triggering extra permission pop-ups \*\*"Installing web applications"\*\* \*(Mod...
- [daily.dev](https://daily.dev/posts/a-first-look-at-the-web-install-api-frontend-masters-blog-934hhpx97) *(daily.dev)*
  > \*\*Frontend Masters / InfoQ Articles:\*\* \*"A first look at the Web Install API"\* Highlights how the feature democratizes PWA distribution by allowing single-click installations without proprietary platform app stores
- [Web Install API: navigator.install and the HTML install Element](https://pwastore.io/web-install-api) *(pwastore.io)*
  > HTML fallback content placed inside \`&lt;install&gt;\` tags (e.g., \`&lt;install manifest="..."&gt; &lt;a href="..."&gt;Open App&lt;/a&gt; &lt;/install&gt;\`) renders seamlessly on unsupported browsers While engineers admire the clean HTML developer experience, many caution that unt...
- [ycombinator.com](https://news.ycombinator.com/item?id=48360474) *(news.ycombinator.com)*
  > \*\*Community Skepticism:\*\* Community discussions on \*Hacker News\* and \*Reddit\* reflect mixed feelings While engineers admire the clean HTML developer experience, many caution that until Safari supports the feature, developers will still need to mainta...
- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarative entry ...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[email&#160...
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)*
  > WICG proposal - https://aka.ms/InstallElement Chromestatus - https://chromestatus.com/feature/5152834368700416 &lt;strong&gt;Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef&lt;/strong&gt; Reviewed-on: https://chromium-review.googles...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mailto: \[email...
- [RE: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17686.html) *(mail-archive.com)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarative entry ...
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16320.html) *(mail-archive.com)*
  > &gt; &gt; - Draft spec (early draft is ... of Chrome T&amp;S feedback, we expanded the web install &gt; API effort by publishing a new explainer &gt; https://aka.ms/InstallElement which starts experimentation in m153 &gt; (chrome &gt; status &lt;http...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://github.com...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google.com/a/chro...
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)*
  > \* Draft spec (early draft is ok, but must be spec-like and associated with the appropriate standardization venue, or WICG) \* We have a draft spec https://github.com/w3c/manifest/pull/1175, however it has not changed since the original OT was requeste...
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experiment M148-...
- [&lt;install&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/install) *(web-platform-dx.github.io)*
  > https://&lt;strong&gt;wicg.github.io/install-element&lt;/strong&gt;/ ~0.049% of page loads. More data at chromestatus.com.
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17772.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 19 Oct 2026 10:27:42 -0700 Hi Dan! Thanks for the feedback. We've complet...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Rick &gt;&gt;&gt; &gt;&gt;&gt; On Mon, Sep ...tmx19oox759l#heading=h.j3tt49hqiuck &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &lt;strong&gt;Triggers a request for the browser to install a web app,...
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17774.html) *(mail-archive.com)*
  > &gt; &gt; &gt; &gt; Rick &gt; &gt; &gt; &gt; &gt; &gt; &gt; &gt; On ...8mW0gWZ\_yjlXfrV8r9gwJliVt4WVa-209-KA/edit?tab=t.0 &gt; &gt; \*Summary\* &gt; &gt; &lt;strong&gt;Triggers a request for the browser to install a web app, given a manifest &gt; URL and opti...
- [Patrick - Install web apps with the new HTML install element](https://patrickbrosset.com/articles/2026-05-13-install-web-apps-with-the-new-html-install-element) *(patrickbrosset.com)*
  > Read the article at https://developer.chrome.com/blog/install-element-ot
- [Install web apps with the new HTML install element Stay organized with collections Save and categorize content based on your preferences. \| Vuink.com](https://vuink.com/post/qrirybcre-d-dpuebzr-d-dpbz/blog/install-element-ot) *(vuink.com · 2026-05-13T19:00:07)*
  > When you use the beforeinstallprompt ... element changes that: &lt;strong&gt;drop a single HTML element into your page and the browser renders a trusted install button for you, with no JavaScript required&lt;/strong&gt;....
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > The &lt;install&gt; element enables cross-origin web app installation without JavaScript and provides a better developer experience than handling beforeinstallprompt events. The element is launching in parallel with Web Install API, specifically the ...
- [Install web apps with the new HTML install element  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/install-element-ot?hl=en) *(developer.chrome.com)*
  > Previously, we experimented with the Web Install API (navigator.install()), which is &lt;strong&gt;an imperative JavaScript API that also lets your site trigger installation of same-origin or cross-origin web apps&lt;/strong&gt;.
- [Adactio: Journal—Installing web apps](https://adactio.com/journal/22278) *(adactio.com)*
  > I’ve been eagerly watching the proposal for a Web Install API. This would allow authors to put a button on a page that, when clicked, would trigger the installation process (the user would still need to confirm this, of course). Right now it’s a Java...
- [web install API - navigator.install \| Demos](https://microsoftedge.github.io/Demos/pwa-web-install-api) *(microsoftedge.github.io)*
  > /\* Current Document: 0-param Signature\*/ const installApp = async () =&gt; { if (!navigator.install) return; // api not supported try { await navigator.install(); } catch(err) { switch(err.name){ case &#x27;AbortError&#x27;: /\* Operation was aborted\*...
- [The Future of Web Apps: Why the New HTML Install Element Changes Everything \| NameOcean](https://nameocean.net/article/the-future-of-web-apps-why-the-new-html-install-element-changes-everything) *(nameocean.net · 2026-05-13T00:00:00)*
  > We&#x27;ve all seen the statistics—most people don&#x27;t even know what a PWA is, and even fewer know how to install one. &lt;strong&gt;Chrome&#x27;s new HTML install element is a game-changer because it puts the installation experience directly in your h...
- [Installation — What PWA Can Do Today](https://whatpwacando.today/installation) *(whatpwacando.today)*
  > To install the current web app, &lt;strong&gt;use navigator.install();&lt;/strong&gt;
- [The PWA install API shipped in Chrome 158. - DEV Community](https://dev.to/zainulcain/the-pwa-install-api-shipped-in-chrome-158-here-is-what-actually-works-51hk) *(dev.to · 2026-11-29T09:35:49)*
  > Do not open a tutorial modal because someone changed their mind. Leave the button alone and let them come back. There is also an &lt;install&gt; element. It skips the extra cross-origin prompt and the browser draws the button itself. That is nice on ...
- [Install A PWA With Any Browser On Android 17 With TWA Installer](https://modernwebweekly.substack.com/p/install-a-pwa-with-any-browser-on) *(modernwebweekly.substack.com · 2026-11-26T15:02:16)*
  > To use the minimize(), maximize(), and setResizable() methods, install the PWA through Chrome 160 with the Desktop PWA Additional Windowing Controls flag enabled (chrome://flags/#enable-desktop-pwas-additional-windowing-controls) enabled. The &lt;ins...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17617.html) *(mail-archive.com)*
  > I took another look and it looks like the reflected attributes can return null: https://github.com/web-platform-tests/wpt/blob/1b81534c42533f63bf293db633598f9ff9ab6aba/html/semantics/permission-element/install/install-element-url-attributes.tentative...
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17615.html) *(mail-archive.com)*
  > LGTM2 Regarding https://wicg.github.io/install-element/#testing and testing in WPT, this should be testable with testdriver.js given a WebDriver classic endpoint or WebDriver BiDi command in the spec.
- [PWA Install Prompts: beforeinstallprompt & Custom UI - Progressive Web Apps](https://progressivewebapps.com/installation/install-prompts) *(progressivewebapps.com · 2026-09-25T00:00:00)*
  > navigator.&lt;strong&gt;install() and &lt;install&gt; can install the current app or another origin&#x27;s app&lt;/strong&gt;. Both are experimental: the origin trials have ended, Chrome Platform Status lists intents to ship on desktop in Chrome 156 (stable sche...
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > &lt;strong&gt;The &lt;install&gt; HTML element is a browser-rendered control that lets users install a web app, without you having to write JavaScript&lt;/strong&gt;. Because the browser renders the &lt;install&gt; control, the browser receives a stronger signal...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17503.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarat...
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com · 2026-07-29T21:39:54)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your...
- [\[blink-dev\] Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16195.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Web app HTML install element 'Lia Hiscock' via blink-dev Wed, 25 Mar 2026 16:47:00 -0700 Contact emails \[...
- [\[&lt;install&gt; Element\] Enable Declarative installation of Web Apps from Web Content \[454827186\] - Issue Tracker](https://issuetracker.google.com/issues/454827186) *(issuetracker.google.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > WICG proposal - https://aka.ms/InstallElement Chromestatus - https://chromestatus.com/feature/5152834368700416 &lt;strong&gt;Bug: 479161962,454827186 Change-Id: I8bd76ce59d422f8e3d67d91f1e12f0f2e69ee6ef&lt;/strong&gt; Reviewed-on: https://chromium-revi...
- [\[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17504.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 21 Sep 2026 11:38:00 -0700 Contact emails \[email&#160;protected\] &lt; mail...
- [RE: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17686.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > The navigator.install() method enables cross-origin web app installation and provides a better developer experience than handling beforeinstallprompt events. This API is proposed to ship together with the &lt;install&gt; element, a declarat...
- [Updates for Chrome 158 release by Elchi3 · Pull Request #31245 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31245) *(github.com)* *(Cites: `https://chromestatus.com/feature/5152834368700416`)*
  > Install element: https://&lt;strong&gt;chromestatus.com/feature/5152834368700416&lt;/strong&gt; Router timing: https://chromestatus.com/feature/5172259800088576
- [Re: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16320.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > &gt; &gt; - Draft spec (early draft is ... of Chrome T&amp;S feedback, we expanded the web install &gt; API effort by publishing a new explainer &gt; https://aka.ms/InstallElement which starts experimentation in m153 &gt; (chrome &gt; statu...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17614.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Philip Jägenstedt Wed, 30 Sep 2026 08:51:30 -0700 LGTM2 Can you please file an issue on https://...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17597.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element Rick Byers Wed, 30 Sep 2026 08:03:43 -0700 LGTM1 As for the install API &lt; https://groups.google....
- [RE: \[EXTERNAL\] Re: \[blink-dev\] Intent to Extend Experiment: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg16296.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \* Draft spec (early draft is ok, but must be spec-like and associated with the appropriate standardization venue, or WICG) \* We have a draft spec https://github.com/w3c/manifest/pull/1175, however it has not changed since the original OT wa...
- [\[blink-dev\] Re: Intent to Experiment: Web app HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg16233.html) *(mail-archive.com)* *(Cites: `https://aka.ms/installelement`)*
  > \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Experiment: Web app HTML install element Yoav Weiss (@Shopify) Wed, 01 Apr 2026 08:08:28 -0700 LGTM to experi...
- [&lt;install&gt; - Web platform features explorer](https://web-platform-dx.github.io/web-features-explorer/features/install) *(web-platform-dx.github.io)* *(Cites: `https://wicg.github.io/install-element`)*
  > https://&lt;strong&gt;wicg.github.io/install-element&lt;/strong&gt;/ ~0.049% of page loads. More data at chromestatus.com.
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17772.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > Re: \[blink-dev\] Intent to Ship: HTML install element Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: HTML install element 'Lia Hiscock' via blink-dev Mon, 19 Oct 2026 10:27:42 -0700 Hi Dan! Thanks for the feedback. We'...
- [Re: \[blink-dev\] Intent to Ship: HTML install element](http://www.mail-archive.com/blink-dev@chromium.org/msg17665.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > &gt;&gt;&gt; &gt;&gt;&gt; Rick &gt;&gt;&gt; &gt;&gt;&gt; On Mon, Sep ...tmx19oox759l#heading=h.j3tt49hqiuck &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; \*Summary\* &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &lt;strong&gt;Triggers a request for the browser to install ...
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com · 2026-09-22T14:52:52)* *(Cites: `https://wicg.github.io/install-element`)*
  > The &lt;install&gt; HTML element is &lt;strong&gt;a browser-provided button which, when clicked, prompts the user to choose whether to install a progressive web app&lt;/strong&gt; (either the current app, or a cross-origin app, by defining the link to ...
- [Re: \[blink-dev\] Intent to Ship: Web Install API](http://www.mail-archive.com/blink-dev@chromium.org/msg17774.html) *(mail-archive.com)* *(Cites: `https://wicg.github.io/install-element`)*
  > &gt; &gt; &gt; &gt; Rick &gt; &gt; &gt; &gt; &gt; &gt; &gt; &gt; On ...8mW0gWZ\_yjlXfrV8r9gwJliVt4WVa-209-KA/edit?tab=t.0 &gt; &gt; \*Summary\* &gt; &gt; &lt;strong&gt;Triggers a request for the browser to install a web app, given a manifest &gt; UR...

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/install-element/blob/main/README.md) *(github.com)*
- [github.com](https://github.com/WICG/install-element/blob/main/explainer-manifest-url.md) *(github.com)*
- [Web app HTML install element · Issue #1083 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1083) *(github.com)*
- [Updates for Chrome 158 release by Elchi3 · Pull Request #31245 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/31245) *(github.com)*
- [Web app installation · Issue #1430 · web-platform-tests/interop · GitHub](https://github.com/web-platform-tests/interop/issues/1430) *(github.com)*
- [modern-web-guidance/skills/modern-web-guidance/guides/pwa/install-web-app.md at main · GoogleChrome/modern-web-guidance · GitHub](https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/pwa/install-web-app.md) *(github.com)*
- [Demos/pwa-install-element at main · MicrosoftEdge/Demos · GitHub](https://github.com/MicrosoftEdge/Demos/tree/main/pwa-install-element) *(github.com)*
- [Editorial review: Document install() API and &lt;install&gt; element by chrisdavidmills · Pull Request #45461 · mdn/content · GitHub](https://github.com/mdn/content/pull/45461) *(github.com)*
- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element?tab=readme-ov-file) *(github.com)*
- [GitHub - WICG/install-element: An \`&lt;install&gt;\` element might be nice. · GitHub](https://github.com/WICG/install-element) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 12 planned queries — **38 verified relevant**
  - `"chromestatus.com/feature/5152834368700416" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"aka.ms/installelement" -site:aka.ms` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/install-element" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"HTML install element" API` — *Core feature API query* (8 returned)
  - `"HTML install element" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.install()" OR "install()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"HTML install element" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"HTML install element" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"HTML install element" OR "navigator.install" tutorial PWA guide` — *Finds developer tutorials, blog posts, and practical guides explaining how to use the HTML install element and Web Install API.* (8 returned)
  - `"<install manifest=" OR "HTMLInstallElement" "navigator.install" code example` — *Searches for code snippets, HTML element usage, WebIDL interfaces, and JavaScript API syntax for HTML install element.* (8 returned)
  - `"HTML install element" OR "Web Install API" "intent to ship" OR "intent to prototype"` — *Tracks browser implementation status, Chrome announcements, and web platform adoption milestones.* (8 returned)
  - `"HTML install element" OR "navigator.install" "beforeinstallprompt" web app installation` — *Discovers web developer community discussions comparing the HTML install element to the legacy beforeinstallprompt event.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **12 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 4 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **2 verified relevant**
- **Standards Positions:** 2 result(s) found — **2 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "install", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "install" has no test results*
- **Sources cited by the AI synthesis:** 3 result(s) found — **3 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5152834368700416)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5152834368700416)
- [Specification](https://wicg.github.io/install-element)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/454827186)
