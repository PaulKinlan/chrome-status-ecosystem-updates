# Deprecate and remove XSLT

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Stepped rollout

## Overview

Extensible Stylesheet Language Transformations \[XSLT v1.0\](https://www.w3.org/TR/xslt-10/), which all browsers adhere to, was standardized in 1999. In the meantime, XSLT has evolved to v2.0 and v3.0, adding features, and growing apart from the old version frozen into browsers. This lack of advancement, coupled with the rise of JavaScript libraries and frameworks that offer more flexible and powerful DOM manipulation, has led to a significant decline in the use of client-side XSLT. Its role within the web browser has been largely superseded by JavaScript-based technologies, such as JSON and React.  Chromium uses the \*\*libxslt\*\* library to process these transformations, and \[libxslt was unmaintained\](https://discourse.gnome.org/t/stepping-down-as-libxslt-maintainer/27615) for ~6 months of 2025. Libxslt is a complex, aging C codebase of the type notoriously susceptible to memory safety vulnerabilities like buffer overflows, which can lead to arbitrary code execution. Because client-side XSLT is now a niche, rarely-used feature, these libraries receive far less maintenance and security scrutiny than core JavaScript engines, yet they represent a direct, potent attack surface for processing untrusted web content. Indeed, XSLT is the source of several recent high-profile security exploits that continue to put browser users at risk.   For these reasons, Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform. The modern web is powered by three major browser engines: \[Blink\](https://www.chromium.org/blink/) (Chromium), \[Gecko\](https://firefox-source-docs.mozilla.org/overview/gecko.html) (Firefox), and \[WebKit\](https://webkit.org/) (Safari). They interpret code to render pages.   For more details, see this \[Chrome for Developers article\](https://developer.chrome.com/docs/web-platform/deprecating-xslt).  From Chrome 158, XSLT will stop functioning on Stable releases.

### Motivation

Security risks for all users outweigh the very small usage of this feature on the open web.  Usage of XSLTProcessor (https://chromestatus.com/metrics/feature/timeline/popularity/79) is fairly volatile, registering somewhere between 0.01% and 0.1% of page loads, averaging around 0.05% over time. These numbers are above the typical 0.001% deprecation threshold. Again, we feel that the increased potential for breakage is balanced by the reduced security risk to 100% of Chromium users. And we are doing everything we can to mitigate this breakage and be proactive in reaching out to potentially affected sites and particularly libraries that might account for significant chunks of the overall usage. In addition, several sites we surveyed that use XSLTProcessor have feature detection code with fallbacks to JS libraries like Saxonica. Of the ~220 sites we've surveyed so far, roughly 72% of them are still functional even with XSLT disabled.  The usage of XSL Processing Instructions (https://chromestatus.com/metrics/feature/timeline/popularity/78) is significantly lower, around 0.001% for the last few years.

## Ecosystem Status

- **Momentum:** High (+210 points since 2026-11-09; footprint 1013 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Client-side XSLT v1.0, frozen in browsers since 1999, is being systematically removed across all major browser engines to eliminate high-risk memory safety attack surfaces in underlying libraries like libxslt. Chromium disabled native XSLT in Chrome 158, with Mozilla Firefox and Apple WebKit aligned on deprecation and planned removal. Although usage hovers between 0.01% and 0.05% of page loads, browser vendors reached consensus that eliminating the persistent security vulnerability outweighs the maintenance burden and niche web breakage.

### Recommendations
- Actionable Advice: Development teams should migrate client-side XSLT stylesheets immediately to server-side pre-rendering (transforming XML to HTML before delivery) or adopt WebAssembly-based XSLT polyfills. Organization administrators can temporarily leverage enterprise control policies or browser extension polyfills to maintain legacy intranet tools while completing site migrations.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

## Standards Positions

- **WebKit:** [Should we remove XSLT from the web platform?](https://github.com/whatwg/html/issues/11523) [open]

## Web-features Group

*group-level data: web-features [`xslt`](https://webstatus.dev/features/xslt), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 57.1% · Edge 76.2% · Firefox 85.7% · Safari 90.5%; experimental: Chrome 61.9% · Edge 57.1% · Firefox 85.7% · Safari 95.2%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Intent to Deprecate and Remove XSLT](https://news.ycombinator.com/item?id=45779261) — *87 pts, 149 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=45734849) — *3 pts, 1 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=6102357) — *2 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Intent to Deprecate and Remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ) *(groups.google.com · 2025-11-01T04:31:52Z)*
  > Good riddance. The web needs to shed all the old baggages like this to move forward. Looking forward to MCP becoming part of the browser.
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/forum) *(groups.google.com · 2013-07-25T13:40:31Z)*
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > Client-side XSLT v1.0 was standardized in 1999 While the spec evolved to v2.0 and v3.0 outside the browser, browser-native support remained frozen at v1.0
- [Chrome is removing XSLT on November 17, 2026: what breaks and what to do \| XSLT Playground](https://xsltplayground.com/blog/posts/chrome-removing-xslt-what-to-do) *(xsltplayground.com)*
  > The primary driver for removal is \*\*security\*\* Browser engines rely on complex C codebases—primarily \`libxslt\`—to parse transformations. \`libxslt\` went unmaintained for a period in 2025 and has a history of memory-safety vulnerabilities (e.g., buffer...
- [minervawebdevelopment.com](https://minervawebdevelopment.com/blog/chrome-xslt-removal-sitemap) *(minervawebdevelopment.com)*
  > The primary driver for removal is \*\*security\*\* Given that client-side XSLT accounts for only ~0.02% of page loads, maintaining this large attack surface in browser engines is no longer justified
- [browsers.to](https://browsers.to/news/chrome-xslt-removal-feeds) *(browsers.to)*
  > Chromium, Mozilla (Gecko), and Apple (WebKit) aligned on removing client-side XSLT \*\*Server-Side Transformation (Recommended):\*\* Transform XML into standard HTML using server-side runtimes (Node.js, Python, PHP, or Java) prior to sending content to t...
- [medium.com](https://medium.com/@tangweikun123/stop-shipping-client-side-xslt-chrome-158-turns-it-off-today-333f069d73dc) *(medium.com)*
  > Native XSLT support was phased out across pre-stable channels and reached hard end-of-life on Chrome 158 Stable (November 17, 2026) Enterprise policies (\`XSLTEnabled\`) and Origin Trials allow temporary extensions for enterprise systems until Chrome 1...
- [doctor-seo.net](https://doctor-seo.net/en/blog/news/chrome-edge-removing-xslt) *(doctor-seo.net)*
  > \*\*Chrome for Developers / web.dev\*\*: \*"Removing XSLT for a more secure browser"\* (by Mason Freed & Dominik Röttsches) \*\*SEO & WordPress Community (e.g., Doctor SEO)\*\*: \*"Chrome XSLT Removal: What It Means for Your WordPress Sitemap"\*
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-158-ends-xslt) *(stacklumen.com)*
  > \*\*What Remains:\*\* Raw XML rendering is untouched, CSS styling for XML (\`type="text/css"\`) continues to work, and Chromium is transitioning XML parsing itself to Rust to eliminate remaining memory-safety risks from \`libxml2\` He highlighted that the mo...
- [chromeenterprise.google](https://chromeenterprise.google/intl/en_ca/policies/xslt-enabled) *(chromeenterprise.google)*
  > Enterprise policies (\`XSLTEnabled\`) and Origin Trials allow temporary extensions for enterprise systems until Chrome 176 (August 2027)
- [simonwillison.net](https://simonwillison.net/2025/Nov/5/removing-xslt) *(simonwillison.net)*
  > \*\*Simon Willison’s Weblog\*\*: \*"Removing XSLT for a more secure browser"\* Discussed the tension between security hygiene and breaking low-traffic legacy infrastructure
- [nintex.com](https://community.nintex.com/nintex-automation-k2-3/xslt-deprecation-in-google-chrome-browser-74072) *(community.nintex.com)*
  > \*\*Enterprise & Public Sector Standards (OASIS, ISO, Nintex, HCL)\*\* Raised alarms over legacy XML ecosystems including Common Alerting Protocol (CAP) emergency alerts, clinical document architecture (HL7 CDA), ISO standard dataset previews (e.g., ISO ...
- [collab.cloud](https://docs.st.collab.cloud/help/chrome-2026) *(docs.st.collab.cloud)*
  > \*\*Enterprise & Public Sector Standards (OASIS, ISO, Nintex, HCL)\*\* Raised alarms over legacy XML ecosystems including Common Alerting Protocol (CAP) emergency alerts, clinical document architecture (HL7 CDA), ISO standard dataset previews (e.g., ISO ...
- [iso.org](https://committee.iso.org/sites/tc81/home/news/content-left-area/news-and-updates/news-12.html) *(committee.iso.org)*
  > \*\*Enterprise & Public Sector Standards (OASIS, ISO, Nintex, HCL)\*\* Raised alarms over legacy XML ecosystems including Common Alerting Protocol (CAP) emergency alerts, clinical document architecture (HL7 CDA), ISO standard dataset previews (e.g., ISO ...
- [oasis-open.org](https://groups.oasis-open.org/discussion/removal-of-xslt-from-browsers-on-november-16-2026) *(groups.oasis-open.org)*
  > \*\*Enterprise & Public Sector Standards (OASIS, ISO, Nintex, HCL)\*\* Raised alarms over legacy XML ecosystems including Common Alerting Protocol (CAP) emergency alerts, clinical document architecture (HL7 CDA), ISO standard dataset previews (e.g., ISO ...
- [georgejames.com](https://georgejames.com/news/xslt-removal) *(georgejames.com)*
  > Most vendor blogs advised admins to deploy the temporary \`XSLTEnabled\` group policy while updating underlying software
- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[email&#160;p...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09:29 -0700 I'm following up on ...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12:46 -0700 On Thu, Sep 3, 2026 ...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17612.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Wed, 30 Sep 2026 08:45:43 -0700 Thank you al...
- [Chromium base browsers removing support for XSLT view \| InterSystems DC](https://community.intersystems.com/post/chromium-base-browsers-removing-support-xslt-view) *(community.intersystems.com · 2026-09-28T00:00:00)*
  > Chromium base browsers removing support for XSLT view \| InterSystems DC Skip to main content Learning Documentation Community Open Exchange Ideas Portal Global Masters Certification Partner Directory Startup Hub Ask DC AI Language EN \| EN JP ES PT FR...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17587.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mike Taylor Tue, 29 Sep 2026 15:20:34 -0700 LGTM2. +1 - ...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA) *(groups.google.com · 2025-10-24T00:00:00)*
  > The proposed timeline for Chromium is to &lt;strong&gt;deprecate in M143, remove in M155&lt;/strong&gt; (except for Origin Trial and Enterprise Policy users), and discontinue the Origin Trial and…
- [Intent to Deprecate and Remove: XSLT](https://archive.is/Rtb9A) *(archive.is · 2025-11-10T12:13:18)*
  > …I plan to remove support gradually. My first step will be to remove the API entry points (&lt;strong&gt;i.e., the XSLT processing instruction&lt;/strong&gt; and the
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17376.html) *(mail-archive.com)*
  > …warning messages begin to show in the console and in lighthouse. &gt; &gt; - M148 (March 10, 2026 Canary): Canary, Dev, and Beta releases begin &gt; &lt;strong&gt;disabling XSLT by default&lt;/strong&gt;, as an early-warning.
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=152&featId=5148353408139264) *(chromeenterprise.google · 2026-11-04T13:09:25)*
  > &lt;strong&gt;Chrome has already begun to deprecate and remove XSLT&lt;/strong&gt;. DOMParser Web API. · Accessing responseXML of XMLHttpRequest.
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It \| Authon Blog](https://blog.authon.dev/chrome-removing-xslt-what-breaks-how-to-fix) *(blog.authon.dev · 2026-10-18T16:20:02)*
  > Set window.xsltUsePolyfillOnlyIfNeeded = true before it loads to skip it in browsers that still have native support.
- [Intent to Deprecate and Remove: Deprecate and remove XSLT \| Lobsters](https://lobste.rs/s/r3ckga/intent_deprecate_remove_deprecate) *(lobste.rs · 2025-10-31T00:00:00)*
  > 7 AndrewO 2025-11-01 18:27:52 The last time I used &lt;strong&gt;XSLT&lt;/strong&gt; was 2005, when the company I worked for had moved an entire reference book series…
- [Chrome is Removing XSLT: dates, impact and what to do](https://xmlvalidators.com/guides/chrome-is-removing-xslt) *(xmlvalidators.com)*
  > …JavaScript class and the &lt;?xml-stylesheet type=&quot;text/xsl&quot;?&gt; processing instruction, and &lt;strong&gt;both stop working on Chrome stable on 17 November 2026&lt;/strong&gt;.
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It - DEV Community](https://dev.to/alanwest/chrome-158-removes-xslt-on-nov-17-heres-what-breaks-and-how-to-fix-it-206c) *(dev.to · 2026-10-18T16:20:03)*
  > Most already have the data as front matter, so &lt;strong&gt;you can skip XSLT and render an HTML archive page from the same list of posts&lt;/strong&gt;.
- [Michael Tsai - Blog - Removing XSLT From the Web Platform](https://mjtsai.com/blog/2025/08/21/removing-xslt-from-the-web-platform) *(mjtsai.com · 2025-08-21T00:00:00)*
  > …the XML stylesheet processing instruction. &lt;strong&gt;We intend to remove support from version 155 (November 17, 2026)&lt;/strong&gt;.
- [Chrome XSLT deprecation: Your Fix Guide - CloudMinister](https://cloudminister.com/blog/chrome-xslt-deprecation-guide) *(cloudminister.com · 2026-11-03T07:51:49)*
  > This &lt;strong&gt;guide&lt;/strong&gt; covers Chrome &lt;strong&gt;XSLT removal&lt;/strong&gt; for website owners, developers and server admins: what changes, who is affected, how to check your own site, three ways to fix it and how…
- [The tangled web of XSLT browser support \[LWN.net\]](https://lwn.net/Articles/1034560) *(lwn.net · 2025-08-27T00:00:00)*
  > The Chrome Platform Status page for the &quot;feature&quot; to deprecate XSLT &lt;strong&gt;lists 2026 as the estimated shipping year&lt;/strong&gt;, though many of the details for the deprecation plan are still…
- [Chrome 153 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2093424350036660456) *(x.com · 2026-08-28T19:43:15)*
  > Chrome has &lt;strong&gt;already begun to deprecate and remove XSLT&lt;/strong&gt;. To improve browser security and protect users against memory-related…
- [Chrome XSLT removal: migrate before Chrome 158](https://ecorpit.com/chrome-xslt-removal-november-2026-migration-guide) *(ecorpit.com · 2026-08-03T00:00:00)*
  > …browser XSLT entry points go: the &lt;strong&gt;XSLTProcessor JavaScript class&lt;/strong&gt; and the &lt;?xml-stylesheet type=&quot;text/xsl&quot; ?&gt; processing instruction.
- [Chrome removes XSLT on November 17: how to audit your site and replace in-browser transforms \| Mintec Blog](https://mintec.co/blog/xslt-remocion-chrome-158) *(mintec.co · 2026-10-15T00:00:00)*
  > On November 17, 2026, with version 158, Chrome &lt;strong&gt;stops running XSLT: both the JavaScript XSLTProcessor API&lt;/strong&gt; and the &lt;?xml-stylesheet?&gt;…
- [Chrome XSLT Removal 2026 Explained: What Breaks, What to Do \| SevyDevy](https://www.sevydevy.com/learn/chrome-november-2026-xslt-removal-explained-migration) *(sevydevy.com · 2026-10-23T00:00:00)*
  > Two things go: the &lt;strong&gt;XSLTProcessor JavaScript class&lt;/strong&gt;, and the xml-stylesheet line at the top of an XML file that points to an XSLT file.
- [@tradik/xslt-processor: XSLT 1.0, 2.0 and 3.0 in JavaScript](https://xslt-processor.tradik.com) *(xslt-processor.tradik.com)*
  > This package provides a complete implementation of the W3C XSLTProcessor API that can be &lt;strong&gt;used as a drop-in replacement for the native browser&lt;/strong&gt;…
- [Chrome Removes XSLT: What Breaks and How to Detect It](https://ortamarco.me/en/blog/chrome-removes-xslt-what-breaks) *(ortamarco.me · 2026-09-13T00:00:00)*
  > …produced, so the seal cannot be verified · Server-side ext-xsl, &lt;strong&gt;xslt-polyfill with a flattened stylesheet, or SaxonJS&lt;/strong&gt; (details below)
- [Chrome 158 Drops XSLT on 17 November: Fix RSS and Sitemaps - DEV Community](https://dev.to/akaranjkar08/chrome-158-drops-xslt-on-17-november-fix-rss-and-sitemaps-4moc) *(dev.to · 2026-10-18T13:16:42)*
  > &lt;strong&gt;A WebAssembly-based polyfill, xslt-polyfill.min.js, that replaces XSLTProcessor&lt;/strong&gt; so existing code keeps working.
- [Chrome 152 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/152) *(chromestatus.com · 2026-08-25T00:00:00)*
  > For these reasons, Chromium (along with both other browser engines, Gecko and WebKit) &lt;strong&gt;plans to deprecate and remove XSLT from the web&lt;/strong&gt;…
- [Chrome 153 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/153) *(chromestatus.com · 2026-09-08T00:00:00)*
  > &lt;strong&gt;Chrome has already begun to deprecate and remove XSLT&lt;/strong&gt;. To improve browser security and protect users against memory-related…
- [As of the next version of Chrome, XSLT will be gated behind a flag. Google have ... \| Hacker News](https://news.ycombinator.com/item?id=44991280) *(news.ycombinator.com · 2025-08-27T02:52:27)*
  > …Show HN: JavaScript-free (X)HTML Includes As of the next version of Chrome, XSLT will be gated behind a flag. &lt;strong&gt;Google have also asked for it to be removed from the standard&lt;/strong&gt; .
- [I'm strongly against the removal of XSLT support from browsers—I use both the Ja... \| Hacker News](https://news.ycombinator.com/item?id=45873669) *(news.ycombinator.com · 2025-11-22T16:19:19)*
  > Fix any libxslt security issues immediately, instead of &lt;strong&gt;leaving it enabled for 18 months until it&#x27;s fully deprecated&lt;/strong&gt;.
- [Drop-in XSLT replacement for browsers (Chrome Beta broke native XSLT) \| Hacker News](https://news.ycombinator.com/item?id=46780863) *(news.ycombinator.com · 2026-01-27T14:59:57)*
  > &lt;strong&gt;Chrome is deprecating native XSLTProcessor&lt;/strong&gt; (warnings in 143+, full removal in 164/Aug 2027).
- [Chrome and Edge are removing XSLT: what breaks and what does not \| Hacker News](https://news.ycombinator.com/item?id=50134617) *(news.ycombinator.com · 2026-10-19T16:41:43)*
  > XSLT is not going away, &lt;strong&gt;it is only in-browser XSLT which is removed&lt;/strong&gt;. If you are happy with XSLT there is no need to abandon it. Just perform the transformation on the backend.
- [Death Comes for XSLT \| Hacker News](https://news.ycombinator.com/item?id=50371408) *(news.ycombinator.com · 2026-11-18T12:50:00)*
  > But there&#x27;s a 2.0 (vastly better!), a 3.0, and at the same time the &lt;strong&gt;browsers decided not to support xslt, a 4.0&lt;/strong&gt;.
- [Removing XSLT for a more secure browser \| Hacker News](https://news.ycombinator.com/item?id=45823059) *(news.ycombinator.com · 2025-11-07T23:04:05)*
  > comment: &lt;strong&gt;There are only two cross-platform libraries built for it: libxslt and Saxon&lt;/strong&gt;. Saxon seriously lacks ergonomics to say the least.
- [Removing XSLT from browsers was long overdue and I'm saying that as ex-maintaine... \| Hacker News](https://news.ycombinator.com/item?id=45955183) *(news.ycombinator.com · 2025-11-20T14:08:12)*
  > Hacker News new \| past \| comments \| ask \| show \| jobs \| submit login · Having flashbacks of “&lt;!--\[if IE 6\]&gt; &lt;script src=&quot;fix-ie6.js&quot;&gt;&lt;/script&gt; &lt;!\[endif\]--&gt;” · Not sure how you…
- [A few things to note: - This isn't Chrome doing this unilaterally. https://githu... \| Hacker News](https://news.ycombinator.com/item?id=44953117) *(news.ycombinator.com · 2025-08-29T12:36:44)*
  > Speaking from personal experience, working on &lt;strong&gt;libxslt&lt;/strong&gt;... · not easy for many reasons beyond the complexity of &lt;strong&gt;XSLT&lt;/strong&gt; itself.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[em...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09:29 -0700 I'm follow...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12:46 -0700 On Thu, Se...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17612.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Wed, 30 Sep 2026 08:45:43 -0700 Th...
- [Chromium base browsers removing support for XSLT view \| InterSystems DC](https://community.intersystems.com/post/chromium-base-browsers-removing-support-xslt-view) *(community.intersystems.com · 2026-09-28T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium base browsers removing support for XSLT view \| InterSystems DC Skip to main content Learning Documentation Community Open Exchange Ideas Portal Global Masters Certification Partner Directory Startup Hub Ask DC AI Language EN \| EN J...

## 📚 Platform Documentation & Specifications

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor/XSLTProcessor) *(developer.mozilla.org)*
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com)*
- [Re: Issue #11523 Removal of XSLT from the web platform · Issue #12103 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12103) *(github.com)*
- [1990759 - Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) *(bugzilla.mozilla.org)*
- [2025067 - (CVE-2026-6771) CSP strict-dynamic bypass: XSLT loads exempt from strict-dynamic enforcement, allowing same-origin stylesheet loading when host sources should be ignored](https://bugzilla.mozilla.org/show_bug.cgi?id=2025067) *(bugzilla.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 10 planned queries — **41 verified relevant**
  - `"chromestatus.com/feature/4709671889534976" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"Deprecate and remove XSLT" API` — *Core feature API query* (8 returned)
  - `"Deprecate and remove XSLT" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"v1.0" OR "www.w3" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove XSLT" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove XSLT" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `XSLT removal Chrome migration OR replace XSLTProcessor JavaScript` — *Searches for practical developer guides, tutorials, and migration strategies to replace client-side XSLT and XSLTProcessor with JavaScript libraries or backend rendering.* (8 returned)
  - `"XSLTProcessor" deprecation OR alternative JS polyfill OR SaxonJS code` — *Finds JavaScript code examples, polyfills, and WebIDL API usage for replacing legacy XSLTProcessor with modern JS XML transformation libraries.* (8 returned)
  - `"deprecate XSLT" OR "remove XSLT" site:chromestatus.com OR site:bugs.chromium.org OR site:bugzilla.mozilla.org` — *Tracks official browser engine intent to deprecate and remove XSLT across Blink, Gecko, and WebKit.* (8 returned)
  - `client side XSLT browser deprecation libxslt site:news.ycombinator.com OR site:reddit.com/r/javascript` — *Gathers developer community sentiment, security vulnerability debates, and web ecosystem discussions on client-side XSLT removal.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 16 result(s) found — **15 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **2 verified relevant**
- **Hacker News Algolia:** 3 result(s) found — **3 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 6 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xslt", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xslt": Chrome 57.1% passing (stable)*

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4709671889534976)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4709671889534976)
- [Chromium Tracking Bug](https://crbug.com/435623334)
