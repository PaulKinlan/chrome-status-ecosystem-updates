# Global Privacy Control in Chrome

> **Report Week:** 2026-W51 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Starting in Chrome 157, eligible users now have a new privacy setting in Chrome to send an opt-out request to websites regarding the use of their data. When the setting is enabled by a user, Chrome appends the  Sec-GPC: 1  HTTP header to outgoing network requests and sets the  navigator.globalPrivacyControl = true  to client-side scripts. This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

### Motivation

This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 703 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Global Privacy Control (GPC) has shifted from a niche feature in privacy-centric browsers into a major cross-engine standard, propelled by legal mandates such as California's Opt Me Out Act. With Chrome rolling out native opt-out preference settings alongside Firefox's long-standing support and Safari's integration in iOS and macOS 27.3, the platform has achieved practical baseline alignment across all major engines. The specification cleanly pairs the server-bound \`Sec-GPC: 1\` request header with the client-facing \`navigator.globalPrivacyControl\` DOM property.

### Recommendations
- Actionable Advice: Evaluate incoming \`Sec-GPC: 1\` headers at the edge or server to suppress advertising scripts before initial document delivery, and query \`navigator.globalPrivacyControl === true\` within tag managers and consent management platforms. Be careful to treat \`undefined\` as unexpressed rather than an affirmative opt-in to prevent misinterpreting default user states.
- Shipping enabled by default in Chrome 157. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (Mozilla): Latest discussion from @zcorpan: "PR was #868..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Global Privacy Control Appears in Latest Chrome Canary Build" (2 points, 0 comments).

## Standards Positions

- **Mozilla:** [Global Privacy Control (GPC)](https://github.com/mozilla/standards-positions/issues/867) [closed]

## Web-features Group

*group-level data: web-features [`gpc`](https://webstatus.dev/features/gpc)*

- Share of tests passing in the web-features group `gpc` on [wpt.fyi](https://wpt.fyi/results?q=feature:gpc) (via webstatus.dev) — stable: Chrome 100% · Edge 0% · Firefox 100% · Safari 0%; experimental: Chrome 100% · Edge 100% · Firefox 100% · Safari 0%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Global Privacy Control Appears in Latest Chrome Canary Build](https://news.ycombinator.com/item?id=49272223) — *2 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Global Privacy Control Appears in Latest Chrome Canary Build](https://webiterate.dev/global-privacy-control-chrome-56) *(webiterate.dev · 2026-08-12T13:37:09Z)*
- [cookie-compliance.co](https://cookie-compliance.co/guides/global-privacy-control) *(cookie-compliance.co)*
  > Global Privacy Control (GPC) enables users to communicate a persistent, universal opt-out preference regarding the sale, sharing, and use of their personal data for targeted advertising \*\*Read early at the edge/server:\*\* Check incoming \`req.headers\['...
- [trustsuperset.com](https://www.trustsuperset.com/post/what-is-global-privacy-control-gpc) *(trustsuperset.com)*
  > Global Privacy Control (GPC) enables users to communicate a persistent, universal opt-out preference regarding the sale, sharing, and use of their personal data for targeted advertising \*\*Cross-Context / Account Syncing:\*\* Explains regulatory obligat...
- [google.com](https://support.google.com/chrome/answer/18797212?hl=En&co=GENIE.Platform%3DiOS) *(support.google.com)*
  > Native support in Google Chrome—surfaced as an \*\*"opt-out request"\*\* setting rolling out in eligible jurisdictions—means Chrome natively handles the two prongs of the W3C Global Privacy Control specification \*\*Article:\*\* \*Send an opt-out request rega...
- [Sec-GPC - Expert Guide to HTTP headers](https://http.dev/sec-gpc) *(http.dev)*
  > Native support in Google Chrome—surfaced as an \*\*"opt-out request"\*\* setting rolling out in eligible jurisdictions—means Chrome natively handles the two prongs of the W3C Global Privacy Control specification \*\*HTTP Request Header:\*\* Automatically app...
- [github.io](https://w3c.github.io/gpc/explainer.html) *(w3c.github.io)*
  > \*\*HTTP Request Header:\*\* Automatically appends \`Sec-GPC: 1\` to outgoing network requests \*\*DOM API Property:\*\* Exposes \`navigator.globalPrivacyControl = true\` to client-side JavaScript
- [enzuzo.com](https://www.enzuzo.com/blog/global-privacy-control) *(enzuzo.com)*
  > This brings GPC into the Chromium ecosystem without requiring third-party browser extensions \*\*Cross-Context / Account Syncing:\*\* Explains regulatory obligations where, if a visitor is authenticated or identifiable, receiving \`Sec-GPC: 1\` requires th...
- [Chrome 157 Global Privacy Control: What Website Owners Should Do](https://stevemengelkoch.com/blog/chrome-global-privacy-control-websites) *(stevemengelkoch.com)*
  > This brings GPC into the Chromium ecosystem without requiring third-party browser extensions \*\*Steve Mengelkoch Web Dev Blog:\*\* \*Chrome 157 Global Privacy Control: What Website Owners Should Do\*
- [The Global Privacy Control (GPC): one signal to rule them all](https://www.dastra.eu/en/blog/what-is-the-global-privacy-control-gpc-mechanism/59909) *(dastra.eu)*
  > \*\*Client-side Detection:\*\* Outlines how scripts (e.g., tag managers and consent management tools) inspect \`navigator.globalPrivacyControl\` to dynamically adjust tag execution Developers are instructed to check \`navigator.globalPrivacyControl\` before ...
- [turnofftracking.com](https://turnofftracking.com/chrome-do-not-track) *(turnofftracking.com)*
  > \*\*Native UI Setting:\*\* Located under \*Settings &gt; Privacy and security &gt; Third-party cookies & site data &gt; Site requests\* \*\*Clarifying GPC vs. DNT:\*\* Google clarifies that while Do Not Track was a non-binding request that most servers historically dis...
- [cellwall.io](https://cellwall.io/resources/blog/global-privacy-control-gpc-technical-guide) *(cellwall.io)*
  > \*\*Regional Targeting:\*\* Initial rollouts target jurisdictions with statutory Universal Opt-Out Mechanism (UOOM) requirements (such as California under the CCPA/CPRA, followed by states like Connecticut and Colorado) \*\*Superset & Captain Compliance:\*\*...
- [How to enable Global Privacy Control in every browser](https://www.croma.com/unboxed/how-to-enable-global-privacy-control-in-every-browser) *(croma.com)*
  > Unlike Firefox, Brave, and DuckDuckGo (which have had GPC support for years), Chrome's vast desktop and mobile footprint transforms GPC from a niche extension-driven flag into a mainstream protocol that web teams cannot ignore
- [captaincompliance.com](https://captaincompliance.com/education/global-privacy-control-state-law-opt-out-signal-requirements) *(captaincompliance.com)*
  > \*\*Superset & Captain Compliance:\*\* \*Global Privacy Control (GPC): Technical Guides to Automated Opt-Out Compliance\* Developers are instructed to check \`navigator.globalPrivacyControl\` before bootstrapping third-party pixels
- [reddit.com](https://www.reddit.com/r/privacy/comments/1ya70d6/turned_on_global_privacy_control_heres_how_to) *(reddit.com)*
  > \*\*Tag Management Refactoring:\*\* Highlights common pitfalls where frontend consent banners wait for user clicks while ad trackers (e.g., Google Ads, Meta Pixels) fire during the initial page load \*\*Regulatory Audits Accelerating:\*\* Developer attention...
- [\[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18106.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Global Privacy Control Chromestatus Thu, 03 Dec 2026 13:24:53 -0800 Contact emails \[email&#160;protected\] , \[email&#160;protected\] , ...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18116.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control Torne (Richard Coles) Fri, 04 Dec 2026 17:47:50 -0800 On Thu, 3 Dec 2026 at 16:24, Chromestatus &lt; \[ema...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18115.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control 'Ari Chivukula' via blink-dev Fri, 04 Dec 2026 07:54:17 -0800 Updated language to (also includes @Phil...
- [Proposal of web facing feature about Sec-GPC implementation](https://groups.google.com/a/chromium.org/g/blink-dev/c/7jlJJRRZjfk/m/_xZf0klHAAAJ) *(groups.google.com)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/gpc/blob/main/explainer&lt;/strong&gt;.md · Hello, I would be happy to pick up the implementation of Sec-GPC. Can I continue in this thread or should I start a new one?
- [Intent to Prototype: Global Privacy Control](https://groups.google.com/a/chromium.org/g/blink-dev/c/ztV1otnl_NQ/m/rvvLFkrdBQAJ) *(groups.google.com)*
  > Intent to Prototype: Global Privacy Control Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Global Privacy Control 681 vie...
- [Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15535.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control 'Shivan Sahib' via blink-dev Thu, 08 Jan 2026 14:02:08 -0800 Thanks for doing this! ...
- [\[blink-dev\] Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 07:38:36 -0800 \*Contact emails\* \[email&#160;protected\] \*Specificat...
- [Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15543.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Sun, 11 Jan 2026 04:28:31 -0800 Hello, Thank you for your input! I’...
- [\[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15521.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 10:49:44 -0800 CL with initial implementation: https://chr...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > …the Sec-GPC: 1 HTTP header to outgoing network requests and &lt;strong&gt;sets the navigator.globalPrivacyControl = true to client-side scripts&lt;/strong&gt;.
- [How to Enable Global Privacy Control (GPC) in Every Browser](https://www.fdaytalk.com/enable-global-privacy-control) *(fdaytalk.com · 2026-10-16T20:15:52)*
  > When GPC is active, your browser adds the HTTP header Sec-GPC: 1 to every request and sets the JavaScript property…
- [Chrome 157’s Global Privacy Control Uses Residency to Determine Who Can Opt Out · DevFeed](https://devfeed.tech/articles/chrome-157-s-global-privacy-control-uses-residency-to-determine-who-can-opt-out-172942) *(devfeed.tech · 2026-12-05T08:22:00)*
  > When enabled, &lt;strong&gt;GPC sends Sec-GPC: 1 and sets navigator.globalPrivacyControl to true&lt;/strong&gt;, including in Incognito; sites decide how to respond.
- [Chrome Canary now supports Global Privacy Control](https://windowsreport.com/chrome-canary-now-supports-global-privacy-control) *(windowsreport.com · 2026-07-24T09:18:48)*
  > …detected the signal, and the &lt;strong&gt;browser exposed the navigator.globalPrivacyControl JavaScript property used by websites to recognize the&lt;/strong&gt;…
- [Global Privacy Control: What GPC Does and How to Use It](https://www.lawyersgeek.com/en-us/privacy-technology/global-privacy-control) *(lawyersgeek.com · 2026-11-26T13:30:00)*
  > …GPC is on by default. &lt;strong&gt;Chrome and Edge: no built-in toggle yet; install an extension such as EFF’s Privacy Badger, Disconnect&lt;/strong&gt;…
- [Global Privacy Control (GPC): 2026 Guide — WebLegal.ai](https://weblegal.ai/en/blog/global-privacy-control-complete-guide) *(weblegal.ai · 2026-07-25T00:00:00)*
  > …in Brave, DuckDuckGo and Mullvad it is already on by default; in &lt;strong&gt;Chrome or Edge, install a GPC extension such as Privacy Badger&lt;/strong&gt;.
- [What is Global Privacy Control?](https://cookie-script.com/blog/all-you-need-to-know-about-global-privacy-control) *(cookie-script.com · 2026-01-14T11:37:38)*
  > To enable Global Privacy Control in a browser that doesn&#x27;t support it natively (Chrome and Chromium-based browsers), &lt;strong&gt;you can simulate it by adding a custom HTTP header to your&lt;/strong&gt;…
- [Global Privacy Control for Beginners: Browser Opt-Out Signal](https://nhimg.org/global-privacy-control-and-opt-out-signals-beginners-guide) *(nhimg.org · 2026-11-28T13:44:07)*
  > Global Privacy Control, or GPC, works the same way for websites. &lt;strong&gt;You switch it on once in your browser&lt;/strong&gt;.
- [How to Turn On Global Privacy Control on Any Web Browser \| Lifehacker](https://lifehacker.com/tech/how-to-enable-global-privacy-control-in-every-browser-and-why-you-should) *(lifehacker.com · 2026-10-15T22:00:01)*
  > On a technical level, GPC combines an HTTP header (Sec-GPC) with a &lt;strong&gt;JavaScript property (navigator.globalPrivacyControl)&lt;/strong&gt; that your browser…
- [What Is Global Privacy Control (GPC)? - Trackstars](https://gettrackstars.com/blog/what-is-global-privacy-control) *(gettrackstars.com · 2026-07-30T00:00:00)*
  > …running inside the page, it &lt;strong&gt;means navigator.globalPrivacyControl&lt;/strong&gt;. A JavaScript true with no header behind it is out of spec, but…
- [Global Privacy Control (GPC) in 2026: The Complete Compliance and Implementation Guide \| Consenteo](https://www.consenteo.com/knowledge-hub/consent/what_is_global_privacy_control_and_universal_opt_out) *(consenteo.com · 2026-04-17T00:00:00)*
  > &lt;strong&gt;The JavaScript DOM property navigator.globalPrivacyControl&lt;/strong&gt;. Returns a boolean.
- [What Is Global Privacy Control (GPC)? How the Opt-Out Signal Works](https://userguard.io/blog/global-privacy-control) *(userguard.io · 2026-10-08T00:00:00)*
  > In the page, the same preference is available to JavaScript as &lt;strong&gt;navigator.globalPrivacyControl, which reads true&lt;/strong&gt;.
- [Global Privacy Control (GPC) Legal and Implementation Considerations Guide \| gpc](https://w3c.github.io/gpc/explainer) *(w3c.github.io)*
  > Generally website developers should consider &lt;strong&gt;GPC signals to be identical to a user flipping the opt out switch on their website&lt;/strong&gt; and take action accordingly.
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18112.html) *(mail-archive.com)*
  > …&gt; &gt; Estimated milestones &gt; &lt;strong&gt;Shipping on desktop 157 &gt; Shipping on Android 157 &gt; Shipping&lt;/strong&gt; on iOS 157 &gt; &gt; Anticipated spec changes &gt; &gt; Open questions about a feature may…
- [Google Chrome Begins Preparing Global Privacy Control Support](https://windowsreport.com/google-chrome-catches-up-on-global-privacy-control) *(windowsreport.com · 2025-12-23T04:38:14)*
  > …Platform Status page labels this work as “Chromium catches up.” There are no flags, no Canary versions, and &lt;strong&gt;no shipping target listed&lt;/strong&gt;.
- [Global Privacy Control (@globalprivctrl) on X](https://twitter.com/globalprivctrl?lang=en) *(twitter.com · 2022-08-26T00:00:00)*
  > Governor Newsom has signed AB 566 ... opt-out &lt;strong&gt;controls&lt;/strong&gt; such as GPC. The law goes into effect January 1, 2027. Governor Newsom signs data &lt;strong&gt;privacy&lt;/strong&gt; bills to protect tech users \| Governor of California ... The state of C...
- [Global Privacy Control (GPC) implementer reference — Anders Elmgren](https://aelmgren.com/guides/privacy-consent/gpc-global-privacy-control-reference) *(aelmgren.com · 2026-07-20T00:00:00)*
  > &lt;strong&gt;const optOut = navigator.globalPrivacyControl === true&lt;/strong&gt;; // true -&gt; user explicitly refuses sale/share gpc-worker.js // The property is…
- [Global Privacy Control (GPC): Detect & Honor It by 2027](https://cookiepanda.app/blog/global-privacy-control-gpc-guide) *(cookiepanda.app · 2026-11-27T14:00:18)*
  > Detect the signal. &lt;strong&gt;Read navigator.globalPrivacyControl on the client and the Sec-GPC header on the server&lt;/strong&gt;.
- [GPC & Opt-Out Readiness Guide for 2027: Honor Global Privacy Control \| Captain Compliance](https://captaincompliance.com/education/opt-out-gpc-readiness-guide) *(captaincompliance.com · 2026-11-14T06:09:11)*
  > &lt;strong&gt;Check that navigator.globalPrivacyControl returns true&lt;/strong&gt;. In the Network tab, &lt;strong&gt;check a request header shows Sec-GPC: 1&lt;/strong&gt;.
- [Implementing GPC for Publishers. ...](https://globalprivacycontrol.org/Implementing%20GPC%20for%20Publishers.pdf) *(globalprivacycontrol.org)*
  > The effects of &lt;strong&gt;GPC&lt;/strong&gt; may be different in other jurisdictions ... business knows the identity of the user, the “Do Not Sell” applies to all uses of the person’s ...
- [Global Privacy Control (GPC)](https://w3c.github.io/gpc) *(w3c.github.io · 2026-09-24T00:00:00)*
  > The Sec-&lt;strong&gt;GPC&lt;/strong&gt; header field is a mechanism for expressing a person&#x27;s general universal \[=preference=\] for a \[=do-not-sell-or-share interaction=\] in HTTP requests (for any request…
- [Global Privacy Control (GPC): Compliance & Signal Audit Guide](https://secureprivacy.ai/blog/global-privacy-control-gpc-compliance-audit) *(secureprivacy.ai · 2026-05-13T00:00:00)*
  > Client-side detection via &lt;strong&gt;navigator&lt;/strong&gt;.&lt;strong&gt;globalPrivacyControl&lt;/strong&gt; must be implemented in a script that executes before the tag manager container…
- [Global Privacy Control - Wikipedia](https://en.wikipedia.org/wiki/Global_Privacy_Control) *(en.wikipedia.org · 2026-12-08T20:14:44)*
  > As of November 2026, &lt;strong&gt;enabling GPC has never been supported by Google Chrome&lt;/strong&gt; or Microsoft Edge, despite Chrome still allowing users to…
- [Chrome, Edge finally getting a key feature built-in which Firefox, Brave has had for years - Neowin](https://www.neowin.net/news/chrome-edge-finally-getting-a-key-feature-built-in-which-firefox-brave-has-had-for-years) *(neowin.net · 2026-10-24T20:24:02)*
  > &lt;strong&gt;It adds the Sec-GPC: 1 HTTP header and a navigator.globalPrivacyControl JavaScript property&lt;/strong&gt;, allowing websites to detect the user&#x27;s…
- [Chrome Enterprise Adds GPC Control \| The King of Search Intelligence](https://thekingofsearch.com/signals/chrome-enterprise-adds-gpc-control) *(thekingofsearch.com · 2026-11-13T10:47:46)*
  > When enabled, &lt;strong&gt;Chrome sends the Sec-GPC: 1 HTTP header on outgoing requests and exposes navigator.globalPrivacyControl&lt;/strong&gt; to client-side…
- [Chrome Gets a Global Privacy Control Setting to Opt Out of Data Sharing and Sales](https://windowsreport.com/chrome-tests-global-privacy-control-setting-to-opt-out-of-data-sharing) *(windowsreport.com · 2026-08-19T10:11:50)*
  > Chrome has supported GPC-related testing through experimental flags. &lt;strong&gt;Google has not yet made the feature available in stable Chrome&lt;/strong&gt;.
- [r/webflow on Reddit: How do I add the mandatory CCPA 'Global Privacy Control' to my site?](https://www.reddit.com/r/webflow/comments/1aydcmb/how_do_i_add_the_mandatory_ccpa_global_privacy) *(reddit.com · 2024-02-23T22:12:06)*
  > …hundreds, of letters asserting &lt;strong&gt;violations of the CCPA’s Do Not Sell requirement based on the failure to recognize signals from a new&lt;/strong&gt;…
- [r/privacy on Reddit: Do you bother about Global Privacy Controls?](https://www.reddit.com/r/privacy/comments/1g7pyus/do_you_bother_about_global_privacy_controls) *(reddit.com · 2024-10-20T07:41:17)*
  > No, &lt;strong&gt;CCPA&lt;/strong&gt; says you have to honor requests, it doesn&#x27;t say &lt;strong&gt;GPC&lt;/strong&gt; is legally binding.
- [The GPC spec does not say "no cookies will be set" \[1\], and does not mention coo... \| Hacker News](https://news.ycombinator.com/item?id=47767769) *(news.ycombinator.com · 2026-04-14T18:28:20)*
  > The CCPA &lt;strong&gt;also never explicitly mentions cookies or forbids them from being set&lt;/strong&gt;. The spec even says: &gt; In the absence of regulatory, legal, or other requirements, websites…
- [iOS 27.3 Safari Adds Global Privacy Control: How to Turn It On \| VPNRice](https://vpnrice.com/news/ios-27-3-safari-global-privacy-control-sec-gpc-guide) *(vpnrice.com)*
  > iOS 27.3 Safari Adds Global Privacy Control: How to Turn It On \| VPNRice Skip to content Language: English Tiếng Việt English 中文 Español हिन्दी Français Português Русский Deutsch 日本語 한국어 Italiano Bahasa Indonesia ไทย বাংলা ລາວ မြန်မာ العربية فارسی ار...
- [Global Privacy Control (GPC): What the GPC Signal Means & Laws](https://www.uniconsent.com/global-privacy-control) *(uniconsent.com)*
  > Global Privacy Control (GPC): What the GPC Signal Means & Laws UniConsent Open menu Global Privacy Control (GPC) The GPC signal tells websites not to sell or share a visitor&#x27;s personal data. Learn how it works, where the law requires it, and how...
- [Global Privacy Control: Why Ignoring the Signal Is Now a Violation \| Syrcha](https://syrcha.com/blog/global-privacy-control-compliance) *(syrcha.com)*
  > Global Privacy Control: Why Ignoring the Signal Is Now a Violation \| Syrcha Skip to main content Syrcha Log in Get started → Global Privacy Control: Why Ignoring the Signal Is Now a Violation 9 December 2026 · Syrcha · 7 min read Most privacy obligat...
- [Global Privacy Control (GPC) WebKit API \| WebKit](https://webkit.org/blog/18646/global-privacy-control-gpc-webkit-api) *(webkit.org)*
  > Global Privacy Control (GPC) WebKit API \| WebKit WebKit Global Privacy Control (GPC) WebKit API Nov 18, 2026 by John Wilander As of iOS, iPadOS, visionOS, and macOS 27, there is now a WebKit API to enable Global Privacy Control (GPC) , an emerging we...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Global Privacy Control Chromestatus Thu, 03 Dec 2026 13:24:53 -0800 Contact emails \[email&#160;protected\] , \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18116.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control Torne (Richard Coles) Fri, 04 Dec 2026 17:47:50 -0800 On Thu, 3 Dec 2026 at 16:24, Chromesta...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18115.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control 'Ari Chivukula' via blink-dev Fri, 04 Dec 2026 07:54:17 -0800 Updated language to (also incl...
- [Proposal of web facing feature about Sec-GPC implementation](https://groups.google.com/a/chromium.org/g/blink-dev/c/7jlJJRRZjfk/m/_xZf0klHAAAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/gpc/blob/main/explainer&lt;/strong&gt;.md · Hello, I would be happy to pick up the implementation of Sec-GPC. Can I continue in this thread or should I start a new one?
- [Intent to Prototype: Global Privacy Control](https://groups.google.com/a/chromium.org/g/blink-dev/c/ztV1otnl_NQ/m/rvvLFkrdBQAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Intent to Prototype: Global Privacy Control Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Global Privacy Contr...
- [Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15535.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control 'Shivan Sahib' via blink-dev Thu, 08 Jan 2026 14:02:08 -0800 Thanks for do...
- [\[blink-dev\] Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15518.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > \[blink-dev\] Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 07:38:36 -0800 \*Contact emails\* \[email&#160;protected\] \*...
- [Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15543.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Sun, 11 Jan 2026 04:28:31 -0800 Hello, Thank you for your...
- [\[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15521.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 10:49:44 -0800 CL with initial implementation: h...
- [GitHub - w3c/gpc: Global Privacy Control Specification · GitHub](https://github.com/w3c/gpc) *(github.com)* *(Cites: `https://www.w3.org/TR/gpc`)*
  > About: Global Privacy Control Specification · &lt;strong&gt;www.w3.org/TR/gpc&lt;/strong&gt;/ · This draft specification can be viewed via GitHub Pages.
- [Global Privacy Control 2026-09-26 2026-12-26 · Issue #157 · w3c/security-request · GitHub](https://github.com/w3c/security-request/issues/157) *(github.com · 2026-09-26T15:22:01)* *(Cites: `https://www.w3.org/TR/gpc`)*
  > Description: name of spec to be reviewed: Global Privacy Control (GPC) · URL of spec: &lt;strong&gt;https://www.w3.org/TR/gpc&lt;/strong&gt;/

## 📚 Platform Documentation & Specifications

- [Navigator: globalPrivacyControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/globalPrivacyControl) *(developer.mozilla.org)*
- [Sec-GPC header - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-GPC) *(developer.mozilla.org)*
- [Implications of Global Privacy Control - MDN Web Docs](https://developer.mozilla.org/en-US/blog/global-privacy-control) *(developer.mozilla.org)*
- [GitHub - w3c/gpc: Global Privacy Control Specification · GitHub](https://github.com/w3c/gpc) *(github.com)*
- [Global Privacy Control 2026-09-26 2026-12-26 · Issue #157 · w3c/security-request · GitHub](https://github.com/w3c/security-request/issues/157) *(github.com)*
- [Global Privacy Control in Chrome · Issue #48 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/48) *(github.com)*
- [content/files/en-us/web/api/navigator/globalprivacycontrol/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/api/navigator/globalprivacycontrol/index.md?plain=1) *(github.com)*
- [WorkerNavigator: globalPrivacyControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/WorkerNavigator/globalPrivacyControl) *(developer.mozilla.org)*
- [reference-server-express/views/index.ejs at main · globalprivacycontrol/reference-server-express · GitHub](https://github.com/globalprivacycontrol/reference-server-express/blob/main/views/index.ejs) *(github.com)*
- [Sec-GPC header - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-GPC) *(developer.mozilla.org)*
- [content/files/en-us/web/http/reference/headers/sec-gpc/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/reference/headers/sec-gpc/index.md) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 74 result(s) found across 12 planned queries — **53 verified relevant**
  - `"chromestatus.com/feature/6471593202155520" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/w3c/gpc/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"www.w3.org/TR/gpc" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Global Privacy Control in Chrome" API` — *Core feature API query* (6 returned)
  - `"Global Privacy Control in Chrome" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.globalprivacycontrol" OR "opt-out" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Global Privacy Control in Chrome" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Global Privacy Control in Chrome" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"navigator.globalPrivacyControl" OR "Sec-GPC" tutorial OR guide implement privacy opt-out` — *Practical developer guides and tutorials detailing how to read and respond to the GPC signal in client-side scripts and server headers.* (8 returned)
  - `"navigator.globalPrivacyControl" (example OR code OR snippet) site:github.com OR site:developer.mozilla.org` — *Concrete code examples and WebIDL property usage checking for the navigator.globalPrivacyControl boolean flag.* (8 returned)
  - `"Global Privacy Control" "Chrome" (support OR release OR rollout OR "Sec-GPC")` — *Industry announcements, tracking, and browser adoption updates regarding Chrome's native support for Global Privacy Control.* (8 returned)
  - `"Global Privacy Control" OR "Sec-GPC" (debate OR CCPA OR compliance OR tracking) site:news.ycombinator.com OR site:reddit.com` — *Developer community reactions, legal compliance feedback, and discussions surrounding browser-enforced opt-out headers.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 22 result(s) found — **16 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 3 result(s) found — **1 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "gpc", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "gpc": Chrome 100% passing (stable)*
- **Sources cited by the AI synthesis:** 10 result(s) found — **8 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 12 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6471593202155520)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6471593202155520)
- [Specification](https://www.w3.org/TR/gpc)
- [Chromium Tracking Bug](https://crbug.com/40745270)
