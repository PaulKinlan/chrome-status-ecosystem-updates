# Global Privacy Control in Chrome

> **Report Week:** 2026-W50 | **Milestone:** Chrome 157 | **Category:** Enabled by default

## Overview

Starting in Chrome 157, eligible users now have a new privacy setting in Chrome to send an opt-out request to websites regarding the use of their data. When the setting is enabled by a user, Chrome appends the  Sec-GPC: 1  HTTP header to outgoing network requests and sets the  navigator.globalPrivacyControl = true  to client-side scripts. This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

### Motivation

This enables websites to programmatically read and detect the user's opt-out request using standard Global Privacy Control (GPC) specifications.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 663 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Global Privacy Control (GPC) has achieved broad web platform adoption as a standardized mechanism for users to convey data opt-out preferences via the Sec-GPC header and navigator.globalPrivacyControl DOM property. Standardized within the W3C Privacy Working Group and backed by state privacy regulations like California's CCPA/CPRA, GPC succeeds where Do Not Track failed by establishing clear legal enforceability. With Chrome joining Firefox and WebKit in offering native engine support, GPC has established strong consensus across all major browser vendors.

### Recommendations
- Actionable Advice: Web development and data privacy teams should audit server-side request pipelines for the Sec-GPC header and inspect navigator.globalPrivacyControl on the client side. CMPs and advertising tags should be configured to automatically treat an active GPC signal as a binding opt-out request regarding data sales and cross-context targeted advertising.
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
- [Chrome 157 Global Privacy Control: What Website Owners Should Do](https://stevemengelkoch.com/blog/chrome-global-privacy-control-websites) *(stevemengelkoch.com)*
  > Starting in \*\*Chrome 157\*\*, Chrome introduces native support for the \*\*Global Privacy Control (GPC)\*\* setting Appends the \`Sec-GPC: 1\` HTTP header to outgoing network requests
- [dastra.eu](https://www.dastra.eu/en/blog/what-is-the-global-privacy-control-gpc-mechanism/59909) *(dastra.eu)*
  > Unlike its predecessor, \*Do Not Track (DNT)\*—which relied on voluntary compliance and failed to gain enforcement momentum—GPC carries explicit legal weight The documentation emphasizes that while DNT failed due to a lack of regulatory backing, GPC wa...
- [uniconsent.com](https://www.uniconsent.com/global-privacy-control) *(uniconsent.com)*
  > In various US jurisdictions (such as California under CCPA/CPRA, Colorado, and Connecticut), honoring a GPC opt-out signal is legally binding for covered entities \*\*Discussion:\*\* MDN highlights GPC’s path through the \*\*W3C Privacy Working Group\*\*
- [onetrust.com](https://www.onetrust.com/glossary/global-privacy-control-gpc) *(onetrust.com)*
  > MDN outlines the JavaScript DOM interface (\`navigator.globalPrivacyControl\`), explaining that client-side scripts can read this boolean property to adjust tracking behavior dynamically without requiring users to manually interact with consent banners
- [What Is Global Privacy Control (GPC)? \| Trackstars](https://gettrackstars.com/blog/what-is-global-privacy-control) *(gettrackstars.com)*
  > \*\*Server-Side:\*\* Inspect the incoming \`Sec-GPC\` header on initial HTTP requests to avoid initializing server-side ad logging or tracking pixels \*\*Key Focus:\*\* Architectural mechanics and CMP integration
- [reddit.com](https://www.reddit.com/r/webdev/comments/1e0bmis/global_privacy_control_gpc_implementation) *(reddit.com)*
  > \*\*Declaration:\*\* Deploying a \`/.well-known/gpc.json\` file to explicitly declare that the domain honors GPC requests \*\*Key Focus:\*\* Practical debugging, testing workflows, and plugin integration
- [google.com](https://chromewebstore.google.com/detail/global-privacy-control-gp/niiahgnkkalkindhghjcaojcpbkhfbbp?hl=en) *(chromewebstore.google.com)*
  > \*\*Key Focus:\*\* Practical debugging, testing workflows, and plugin integration Developers frequently point to Chrome DevTools (Network tab filtering for \`Sec-GPC\`) and dedicated tools like the \*\*GPC Inspector Extension\*\* to audit whether site scripts,...
- [r/privacy on Reddit: Turned on Global Privacy Control? Here's how to check whether sites actually honor it](https://www.reddit.com/r/privacy/comments/1ya70d6/turned_on_global_privacy_control_heres_how_to) *(reddit.com)*
  > Developers frequently point to Chrome DevTools (Network tab filtering for \`Sec-GPC\`) and dedicated tools like the \*\*GPC Inspector Extension\*\* to audit whether site scripts, Google Tag Manager, or WordPress consent plugins are respecting the browser p...
- [wikipedia.org](https://en.wikipedia.org/wiki/Global_Privacy_Control) *(en.wikipedia.org)*
  > If \`Sec-GPC\` equals \`1\`, suppress server-side tracking and data sharing
- [\[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18106.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Global Privacy Control Chromestatus Thu, 03 Dec 2026 13:24:53 -0800 Contact emails \[email&#160;protected\] , \[email&#160;protected\] , ...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18116.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control Torne (Richard Coles) Fri, 04 Dec 2026 17:47:50 -0800 On Thu, 3 Dec 2026 at 16:24, Chromestatus &lt; \[ema...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18115.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control 'Ari Chivukula' via blink-dev Fri, 04 Dec 2026 07:54:17 -0800 Updated language to (also includes @Phil...
- [Intent to Prototype: Global Privacy Control](https://groups.google.com/a/chromium.org/g/blink-dev/c/ztV1otnl_NQ/m/rvvLFkrdBQAJ) *(groups.google.com)*
  > Intent to Prototype: Global Privacy Control Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Global Privacy Control 679 vie...
- [Proposal of web facing feature about Sec-GPC implementation](https://groups.google.com/a/chromium.org/g/blink-dev/c/7jlJJRRZjfk/m/_xZf0klHAAAJ) *(groups.google.com)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/gpc/blob/main/explainer&lt;/strong&gt;.md · Hello, I would be happy to pick up the implementation of Sec-GPC. Can I continue in this thread or should I start a new one?
- [\[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15521.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 10:49:44 -0800 CL with initial implementation: https://chr...
- [\[blink-dev\] Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15518.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 07:38:36 -0800 \*Contact emails\* \[email&#160;protected\] \*Specificat...
- [Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15543.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Sun, 11 Jan 2026 04:28:31 -0800 Hello, Thank you for your input! I’...
- [\[dev-platform\] Firefox Security & Privacy Newsletter Q4 2025](http://www.mail-archive.com/dev-platform@mozilla.org/msg01715.html) *(mail-archive.com)*
  > browser to do this, Thunderbird has also now replaced the legacy “Do Not · Track” (DNT) in favor of &lt;strong&gt;Global Privacy Control (GPC)&lt;/strong&gt;
- [Global Privacy Control](https://grokipedia.com/page/global_privacy_control) *(grokipedia.com)*
  > Global Privacy Control — Grokipedia ⌘K Suggest edit Sign in Contents Global Privacy Control Ara Eve Leo Sal 1x Fact-checked by Grok · 11 months ago Global Privacy Control (GPC) is a technical specification that enables web users to transmit a standar...
- [Chrome 157 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/157) *(chromestatus.com · 2026-11-03T00:00:00)*
  > …the Sec-GPC: 1 HTTP header to outgoing network requests and &lt;strong&gt;sets the navigator.globalPrivacyControl = true to client-side scripts&lt;/strong&gt;.
- [Google Tests Built-In Opt-Out in Chrome for Data Sharing and Sales](https://hackread.com/google-tests-opt-out-chrome-data-sharing-sales) *(hackread.com · 2026-08-20T11:25:16)*
  > Windows Report found that users must also enable a second experimental flag, called Force &lt;strong&gt;Global Privacy Control&lt;/strong&gt; signal, for &lt;strong&gt;Chrome&lt;/strong&gt; to…
- [How to Enable Global Privacy Control (GPC) in Every Browser](https://www.fdaytalk.com/enable-global-privacy-control) *(fdaytalk.com · 2026-10-16T20:15:52)*
  > When GPC is active, your browser adds the HTTP header Sec-GPC: 1 to every request and sets the JavaScript property…
- [Chrome Canary now supports Global Privacy Control](https://windowsreport.com/chrome-canary-now-supports-global-privacy-control) *(windowsreport.com · 2026-07-24T09:18:48)*
  > …detected the signal, and the &lt;strong&gt;browser exposed the navigator.globalPrivacyControl JavaScript property used by websites to recognize the&lt;/strong&gt;…
- [Global Privacy Control: What GPC Does and How to Use It](https://www.lawyersgeek.com/en-us/privacy-technology/global-privacy-control) *(lawyersgeek.com · 2026-11-26T13:30:00)*
  > …built-in toggle yet; install an &lt;strong&gt;extension such as EFF’s Privacy Badger, Disconnect&lt;/strong&gt; or OptMeowt.
- [How to enable Global Privacy Control in every browser](https://www.croma.com/unboxed/how-to-enable-global-privacy-control-in-every-browser) *(croma.com · 2026-11-08T07:30:02)*
  > Open the &lt;strong&gt;Chrome Web Store&lt;/strong&gt; and search for DuckDuckGo Privacy Essentials. · Check the publisher and permissions, then select Add to Chrome.
- [Global Privacy Control for Beginners: Browser Opt-Out Signal](https://nhimg.org/global-privacy-control-and-opt-out-signals-beginners-guide) *(nhimg.org · 2026-11-28T19:18:28)*
  > Global Privacy Control, or GPC, works the same way for websites. &lt;strong&gt;You switch it on once in your browser&lt;/strong&gt;.
- [Global Privacy Control — what it is and how to turn it on — ConsentTheater Handbook](https://consenttheater.org/handbook/global-privacy-control) *(consenttheater.org · 2026-05-09T00:00:00)*
  > Chrome / Edge / Opera: &lt;strong&gt;Privacy Badger extension (from EFF) sets GPC automatically&lt;/strong&gt;. · DuckDuckGo Privacy Essentials extension does the same.
- [All You Need to Know about Global Privacy Control](https://cookie-script.com/blog/all-you-need-to-know-about-global-privacy-control/amp) *(cookie-script.com · 2026-09-08T12:23:22)*
  > To enable Global Privacy Control in a browser that doesn&#x27;t support it natively (Chrome and Chromium-based browsers), &lt;strong&gt;you can simulate it by adding a custom HTTP header to your&lt;/strong&gt;…
- [Global Privacy Control: Purpose, Fines, and How to Test It](https://www.enzuzo.com/blog/global-privacy-control) *(enzuzo.com · 2026-09-30T00:00:00)*
  > People using Chrome can send the signal by installing an extension such as Privacy &lt;strong&gt;Badger or the DuckDuckGo&lt;/strong&gt; extension.
- [What is Global Privacy Control?](https://cookie-script.com/blog/all-you-need-to-know-about-global-privacy-control) *(cookie-script.com · 2026-01-14T11:37:38)*
  > To enable Global Privacy Control in a browser that doesn&#x27;t support it natively (Chrome and Chromium-based browsers), &lt;strong&gt;you can simulate it by adding a custom HTTP header to your&lt;/strong&gt;…
- [Global Privacy Control (GPC): Which Laws Require It, \| CookieChimp](https://cookiechimp.com/blog/global-privacy-control-gpc) *(cookiechimp.com · 2026-07-21T00:00:00)*
  > Technically it&#x27;s two artifacts: an HTTP request header (Sec-GPC: 1) and a &lt;strong&gt;JavaScript property (navigator.globalPrivacyControl === true)&lt;/strong&gt;.
- [Global Privacy Control (GPC) in 2026: The Complete Compliance and Implementation Guide \| Consenteo](https://www.consenteo.com/knowledge-hub/consent/what_is_global_privacy_control_and_universal_opt_out) *(consenteo.com · 2026-04-17T00:00:00)*
  > &lt;strong&gt;The JavaScript DOM property navigator.globalPrivacyControl&lt;/strong&gt;. Returns a boolean.
- [Global Privacy Control (GPC) Legal and Implementation Considerations Guide \| gpc](https://w3c.github.io/gpc/explainer) *(w3c.github.io)*
  > Generally website developers should consider &lt;strong&gt;GPC signals to be identical to a user flipping the opt out switch on their website&lt;/strong&gt; and take action accordingly.
- [Global Privacy Control (GPC): Complete Implementation Guide for Businesses (2025) \| PrivacyForge.ai \| PrivacyForge.ai](https://www.privacyforge.ai/blog/global-privacy-control-gpc-complete-implementation-guide-2025) *(privacyforge.ai · 2026-01-11T09:34:27)*
  > Here&#x27;s the technical definition: GPC is transmitted as an HTTP header (Sec-GPC: 1) and &lt;strong&gt;exposed as a JavaScript property&lt;/strong&gt;…
- [What Is Global Privacy Control (GPC)? How the Opt-Out Signal Works](https://userguard.io/blog/global-privacy-control) *(userguard.io · 2026-10-08T00:00:00)*
  > In the page, the same preference is available to JavaScript as &lt;strong&gt;navigator.globalPrivacyControl, which reads true&lt;/strong&gt;.
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18112.html) *(mail-archive.com)*
  > …&gt; &gt; Estimated milestones &gt; &lt;strong&gt;Shipping on desktop 157 &gt; Shipping on Android 157 &gt; Shipping&lt;/strong&gt; on iOS 157 &gt; &gt; Anticipated spec changes &gt; &gt; Open questions about a feature may…
- [Google Chrome Begins Preparing Global Privacy Control Support](https://windowsreport.com/google-chrome-catches-up-on-global-privacy-control) *(windowsreport.com · 2025-12-23T04:38:14)*
  > …Platform Status page labels this work as “Chromium catches up.” There are no flags, no Canary versions, and &lt;strong&gt;no shipping target listed&lt;/strong&gt;.
- [Global Privacy Control — Interacting With The GPC Signal](https://global-privacy-control.vercel.app) *(global-privacy-control.vercel.app)*
  > Learn how to detect the “Global Privacy Control” (&lt;strong&gt;GPC&lt;/strong&gt;) signal, a proposed specification backed by over a dozen organizations.
- [Global Privacy Control (GPC)](https://w3c.github.io/gpc) *(w3c.github.io · 2026-09-24T00:00:00)*
  > The {{&lt;strong&gt;GlobalPrivacyControl/globalPrivacyControl&lt;/strong&gt;}} property enables a client-side script to determine what \[=Sec-&lt;strong&gt;GPC&lt;/strong&gt;=\] header field value was sent when loading the \[=top-level…
- [Sec-GPC - Expert Guide to HTTP headers](https://http.dev/sec-gpc) *(http.dev · 2026-09-21T12:00:00)*
  > Sec-&lt;strong&gt;GPC&lt;/strong&gt; and DNT signals the preference through both the modern and legacy mechanisms. ...
- [Implementing Global Privacy Control: A Developer's Guide — Jeff Shumate](https://jeffshumate.com/posts/implementing-global-privacy-control) *(jeffshumate.com)*
  > &lt;strong&gt;GPC&lt;/strong&gt; is the modern replacement for Do Not Track, with actual legal teeth. Here&#x27;s what you need to know to &lt;strong&gt;implement&lt;/strong&gt; it.
- [Global Privacy Control (GPC) implementer reference — Anders Elmgren](https://aelmgren.com/guides/privacy-consent/gpc-global-privacy-control-reference) *(aelmgren.com · 2026-07-20T00:00:00)*
  > …attribute boolean globalPrivacyControl; }; &lt;strong&gt;Navigator includes GlobalPrivacyControl&lt;/strong&gt;; WorkerNavigator includes GlobalPrivacyControl;
- [Honour GPC Signals: Technical Implementation Guide \| Kukie.io](https://kukie.io/blog/how-to-honour-gpc-signals) *(kukie.io · 2026-03-20T08:04:57)*
  > This &lt;strong&gt;guide&lt;/strong&gt; covers how to detect the Sec-&lt;strong&gt;GPC&lt;/strong&gt; header server-side, read the navigator.globalPrivacyControl property client-side, and…
- [Implementing GPC in Your Cookie Banner (Technical)](https://cookiebeam.com/guides/implementing-gpc-consent-banner-technical-2026) *(cookiebeam.com · 2026-09-06T10:46:50)*
  > A technical guide to honoring Global Privacy Control: &lt;strong&gt;detect the signal via navigator.globalPrivacyControl and the Sec-GPC header&lt;/strong&gt;…
- [Global Privacy Control Technical Implementation 2026 \| CookieNox](https://cookienox.com/en/blog/global-privacy-control-technical) *(cookienox.com)*
  > Your Consent Management Platform (CMP) script must &lt;strong&gt;check navigator.globalPrivacyControl during initialization&lt;/strong&gt;.
- [IAB TCF and Global Privacy Control (GPC) Signals Guide](https://nhimg.org/tcf-and-gpc-consent-signals-guide) *(nhimg.org · 2026-10-27T12:55:44)*
  > &lt;strong&gt;Check navigator.globalPrivacyControl in the browser and the Sec-GPC header on the server&lt;/strong&gt;, and record the opt-out against the browser…
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18110.html) *(mail-archive.com)*
  > What can you say about the timing of this I2S? This feature hit stable · a month ago in &lt;strong&gt;M157&lt;/strong&gt;, right? I understand this feature is all about
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18109.html) *(mail-archive.com)*
  > I understand this feature is all about non-technical complexity and likely wouldn&#x27;t benefit much from API owner review anyway.
- [r/CCPA on Reddit: What consent solutions actually support Global Privacy Control (GPC) correctly?](https://www.reddit.com/r/CCPA/comments/1sl3n3i/what_consent_solutions_actually_support_global) *(reddit.com · 2026-04-14T09:27:24)*
  > A solid setup should: detect the GPC signal automatically · &lt;strong&gt;treat it as an opt-out for sale/share or targeted advertising where applicable&lt;/strong&gt;
- [Implications of Global Privacy Control \| Hacker News](https://news.ycombinator.com/item?id=43377867) *(news.ycombinator.com · 2025-03-20T10:53:58)*
  > The system is solely based on trusting the site to comply. &lt;strong&gt;CCPA only applies in Europe&lt;/strong&gt;.
- [r/technology on Reddit: Websites break California privacy law at ‘industrial scale,’ survey finds – The Markup](https://www.reddit.com/r/technology/comments/1svnasx/websites_break_california_privacy_law_at) *(reddit.com · 2026-04-25T20:39:51)*
  > The signal in the study is the &lt;strong&gt;Global Privacy Control (GPC)&lt;/strong&gt;. It&#x27;s a setting your browser or an extension sends automatically that tells…
- [uBlock Origin already has this. Enable the "Cookie notices" and "Annoyances" fil... \| Hacker News](https://news.ycombinator.com/item?id=43832081) *(news.ycombinator.com · 2025-04-30T18:39:30)*
  > Global Privacy Control (GPC) is the modern alternative, and the &lt;strong&gt;mechanism by which California&#x27;s privacy legislation / CCPA is largely handled from a technical perspective&lt;/strong&gt;.
- [r/privacy on Reddit: Safari/Global Privacy Control Question](https://www.reddit.com/r/privacy/comments/1eaj9ew/safariglobal_privacy_control_question) *(reddit.com · 2024-07-23T21:12:22)*
  > The difference between the two is that the &lt;strong&gt;GPC already has legal backing under the California Consumer Privacy Act (CCPA)&lt;/strong&gt;.
- [r/chrome on Reddit: Chrome Canary now has a dedicated flag to force the Global Privacy Control signal](https://www.reddit.com/r/chrome/comments/1vmcawy/chrome_canary_now_has_a_dedicated_flag_to_force) *(reddit.com · 2026-08-12T12:08:40)*
  > &lt;strong&gt;Chrome Canary now has a dedicated flag for enabling Global Privacy Control (GPC)&lt;/strong&gt;, allowing users to send the privacy signal to websites.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18106.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Global Privacy Control Chromestatus Thu, 03 Dec 2026 13:24:53 -0800 Contact emails \[email&#160;protected\] , \[email&#160;pro...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18116.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control Torne (Richard Coles) Fri, 04 Dec 2026 17:47:50 -0800 On Thu, 3 Dec 2026 at 16:24, Chromesta...
- [Re: \[blink-dev\] Intent to Ship: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg18115.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/6471593202155520`)*
  > Re: \[blink-dev\] Intent to Ship: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Global Privacy Control 'Ari Chivukula' via blink-dev Fri, 04 Dec 2026 07:54:17 -0800 Updated language to (also incl...
- [Intent to Prototype: Global Privacy Control](https://groups.google.com/a/chromium.org/g/blink-dev/c/ztV1otnl_NQ/m/rvvLFkrdBQAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Intent to Prototype: Global Privacy Control Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Global Privacy Contr...
- [Proposal of web facing feature about Sec-GPC implementation](https://groups.google.com/a/chromium.org/g/blink-dev/c/7jlJJRRZjfk/m/_xZf0klHAAAJ) *(groups.google.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Explainer https://&lt;strong&gt;github&lt;/strong&gt;.com/&lt;strong&gt;w3c/gpc/blob/main/explainer&lt;/strong&gt;.md · Hello, I would be happy to pick up the implementation of Sec-GPC. Can I continue in this thread or should I start a new one?
- [\[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15521.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 10:49:44 -0800 CL with initial implementation: h...
- [\[blink-dev\] Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15518.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > \[blink-dev\] Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) \[blink-dev\] Intent to Prototype: Global Privacy Control Maciej Czarnecki Tue, 06 Jan 2026 07:38:36 -0800 \*Contact emails\* \[email&#160;protected\] \*...
- [Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control](http://www.mail-archive.com/blink-dev@chromium.org/msg15543.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Prototype: Global Privacy Control Maciej Czarnecki Sun, 11 Jan 2026 04:28:31 -0800 Hello, Thank you for your...
- [\[dev-platform\] Firefox Security & Privacy Newsletter Q4 2025](http://www.mail-archive.com/dev-platform@mozilla.org/msg01715.html) *(mail-archive.com)* *(Cites: `https://github.com/w3c/gpc/blob/main/explainer.md`)*
  > browser to do this, Thunderbird has also now replaced the legacy “Do Not · Track” (DNT) in favor of &lt;strong&gt;Global Privacy Control (GPC)&lt;/strong&gt;
- [GitHub - w3c/gpc: Global Privacy Control Specification · GitHub](https://github.com/w3c/gpc) *(github.com)* *(Cites: `https://www.w3.org/TR/gpc`)*
  > About: Global Privacy Control Specification · &lt;strong&gt;www.w3.org/TR/gpc&lt;/strong&gt;/ · This draft specification can be viewed via GitHub Pages.
- [GitHub - telefonastan3-dotcom/gpc: Global Privacy Control Specification · GitHub](https://github.com/telefonastan3-dotcom/gpc) *(github.com)* *(Cites: `https://www.w3.org/TR/gpc`)*
  > About: Global Privacy Control Specification · &lt;strong&gt;www.w3.org/TR/gpc&lt;/strong&gt;/ · This draft specification can be viewed via GitHub Pages.
- [Global Privacy Control](https://grokipedia.com/page/global_privacy_control) *(grokipedia.com)* *(Cites: `https://www.w3.org/TR/gpc`)*
  > Global Privacy Control — Grokipedia ⌘K Suggest edit Sign in Contents Global Privacy Control Ara Eve Leo Sal 1x Fact-checked by Grok · 11 months ago Global Privacy Control (GPC) is a technical specification that enables web users to transmit...
- [Global Privacy Control 2026-09-26 2026-12-26 · Issue #157 · w3c/security-request · GitHub](https://github.com/w3c/security-request/issues/157) *(github.com · 2026-09-26T15:22:01)* *(Cites: `https://www.w3.org/TR/gpc`)*
  > Description: name of spec to be reviewed: Global Privacy Control (GPC) · URL of spec: &lt;strong&gt;https://www.w3.org/TR/gpc&lt;/strong&gt;/

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/blog/global-privacy-control) *(developer.mozilla.org)*
- [Navigator: globalPrivacyControl property - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/globalPrivacyControl) *(developer.mozilla.org)*
- [GitHub - w3c/gpc: Global Privacy Control Specification · GitHub](https://github.com/w3c/gpc) *(github.com)*
- [GitHub - telefonastan3-dotcom/gpc: Global Privacy Control Specification · GitHub](https://github.com/telefonastan3-dotcom/gpc) *(github.com)*
- [Global Privacy Control 2026-09-26 2026-12-26 · Issue #157 · w3c/security-request · GitHub](https://github.com/w3c/security-request/issues/157) *(github.com)*
- [Global Privacy Control in Chrome · Issue #48 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/48) *(github.com)*
- [Sec-GPC header - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-GPC) *(developer.mozilla.org)*
- [WorkerNavigator: globalPrivacyControl property](https://developer.mozilla.org/en-US/docs/Web/API/WorkerNavigator/globalPrivacyControl) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 69 result(s) found across 12 planned queries — **54 verified relevant**
  - `"chromestatus.com/feature/6471593202155520" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (3 returned)
  - `"github.com/w3c/gpc/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"www.w3.org/TR/gpc" -site:www.w3.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Global Privacy Control in Chrome" API` — *Core feature API query* (6 returned)
  - `"Global Privacy Control in Chrome" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"navigator.globalprivacycontrol" OR "opt-out" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Global Privacy Control in Chrome" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Global Privacy Control in Chrome" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `navigator.globalPrivacyControl ("Sec-GPC" OR "globalPrivacyControl") code example` — *Searches for practical JavaScript snippets and code implementations checking the navigator.globalPrivacyControl property.* (8 returned)
  - `"Global Privacy Control" ("how to implement" OR "developer guide" OR tutorial) ("Sec-GPC" OR navigator)` — *Finds step-by-step developer guides and blog posts explaining how to respect GPC signals on web platforms.* (8 returned)
  - `"Chrome" "Global Privacy Control" (shipping OR "intent to ship" OR "Chrome 157" OR release)` — *Discovers Chrome platform announcements, timeline updates, and vendor readiness for native GPC support.* (8 returned)
  - `"Global Privacy Control" Chrome (CCPA OR "ad tech" OR privacy) (site:news.ycombinator.com OR site:reddit.com)` — *Tracks developer and industry sentiment, community debates, and legal implications of Chrome supporting GPC.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 11 result(s) found — **11 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 3 result(s) found — **1 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 3 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 7 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "gpc", shared with 0 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "gpc": Chrome 100% passing (stable)*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 1 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/6471593202155520)
- [ChromeStatusLite](https://chromestatuslite.com/feature/6471593202155520)
- [Specification](https://www.w3.org/TR/gpc)
- [Chromium Tracking Bug](https://crbug.com/40745270)
