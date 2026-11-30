# Deprecate and remove XSLT

> **Report Week:** 2026-W49 | **Milestone:** Chrome 158 | **Category:** Stepped rollout

## Overview

Extensible Stylesheet Language Transformations \[XSLT v1.0\](https://www.w3.org/TR/xslt-10/), which all browsers adhere to, was standardized in 1999. In the meantime, XSLT has evolved to v2.0 and v3.0, adding features, and growing apart from the old version frozen into browsers. This lack of advancement, coupled with the rise of JavaScript libraries and frameworks that offer more flexible and powerful DOM manipulation, has led to a significant decline in the use of client-side XSLT. Its role within the web browser has been largely superseded by JavaScript-based technologies, such as JSON and React.  Chromium uses the \*\*libxslt\*\* library to process these transformations, and \[libxslt was unmaintained\](https://discourse.gnome.org/t/stepping-down-as-libxslt-maintainer/27615) for ~6 months of 2025. Libxslt is a complex, aging C codebase of the type notoriously susceptible to memory safety vulnerabilities like buffer overflows, which can lead to arbitrary code execution. Because client-side XSLT is now a niche, rarely-used feature, these libraries receive far less maintenance and security scrutiny than core JavaScript engines, yet they represent a direct, potent attack surface for processing untrusted web content. Indeed, XSLT is the source of several recent high-profile security exploits that continue to put browser users at risk.   For these reasons, Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform. The modern web is powered by three major browser engines: \[Blink\](https://www.chromium.org/blink/) (Chromium), \[Gecko\](https://firefox-source-docs.mozilla.org/overview/gecko.html) (Firefox), and \[WebKit\](https://webkit.org/) (Safari). They interpret code to render pages.   For more details, see this \[Chrome for Developers article\](https://developer.chrome.com/docs/web-platform/deprecating-xslt).  From Chrome 158, XSLT will stop functioning on Stable releases.

### Motivation

Security risks for all users outweigh the very small usage of this feature on the open web.  Usage of XSLTProcessor (https://chromestatus.com/metrics/feature/timeline/popularity/79) is fairly volatile, registering somewhere between 0.01% and 0.1% of page loads, averaging around 0.05% over time. These numbers are above the typical 0.001% deprecation threshold. Again, we feel that the increased potential for breakage is balanced by the reduced security risk to 100% of Chromium users. And we are doing everything we can to mitigate this breakage and be proactive in reaching out to potentially affected sites and particularly libraries that might account for significant chunks of the overall usage. In addition, several sites we surveyed that use XSLTProcessor have feature detection code with fallbacks to JS libraries like Saxonica. Of the ~220 sites we've surveyed so far, roughly 72% of them are still functional even with XSLT disabled.  The usage of XSL Processing Instructions (https://chromestatus.com/metrics/feature/timeline/popularity/78) is significantly lower, around 0.001% for the last few years.

## Ecosystem Status

- **Momentum:** Moderate (+120 points since 2026-11-02; footprint 973 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Client-side XSLT 1.0 (encompassing both the XSLTProcessor JavaScript API and XML stylesheet processing instructions) is being deprecated and removed across all major browser engines, starting with Chromium in Chrome 158. The removal is motivated by serious security vulnerabilities inherent to aging C/C++ libraries (such as libxslt) balanced against very low web usage (hovering around 0.02% to 0.05% of page loads). Browser vendors unanimously agree that mitigating high-severity memory safety risks outweighs the maintenance costs of legacy XML transformations.

### Recommendations
- Actionable Advice: Development teams should audit their sites for XSLTProcessor invocations and XML stylesheet processing instructions via DevTools deprecation warnings. Teams should immediately migrate to server-side transformation, build-time compilation, or client-side JavaScript polyfills, while leveraging browser enterprise policies for temporary extended testing.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

## Standards Positions

- **WebKit:** [Should we remove XSLT from the web platform?](https://github.com/whatwg/html/issues/11523) [open]

## Web-features Group

*group-level data: web-features [`xslt`](https://webstatus.dev/features/xslt), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 60% · Edge 80% · Firefox 90% · Safari 95%; experimental: Chrome 65% · Edge 60% · Firefox 90% · Safari 100%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Intent to Deprecate and Remove XSLT](https://news.ycombinator.com/item?id=45779261) — *87 pts, 149 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=45734849) — *3 pts, 1 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=6102357) — *2 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Intent to Deprecate and Remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ) *(groups.google.com · 2025-11-01T04:31:52Z)*
  > Good riddance. The web needs to shed all the old baggages like this to move forward. Looking forward to MCP becoming part of the browser.
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/forum) *(groups.google.com · 2013-07-25T13:40:31Z)*
- [stacklumen.com](https://www.stacklumen.com/blog/chrome-158-ends-xslt) *(stacklumen.com)*
  > Extensible Stylesheet Language Transformations (\*\*XSLT 1.0\*\*), standardized by the W3C in 1999, allowed browsers to transform XML documents into styled HTML directly on the client side \*\*Low Usage:\*\* Client-side XSLT accounts for roughly \*\*0.02% of p...
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > The deprecation and removal of XSLT across \*\*Chromium (Blink)\*\*, \*\*Firefox (Gecko)\*\*, and \*\*Safari (WebKit)\*\* is driven primarily by \*\*security risks\*\* and \*\*lack of maintenance\*\* \*\*Security & Attack Surface:\*\* Chromium relies on \`libxslt\` (a complex...
- [Chrome is removing XSLT on November 17, 2026: what breaks and what to do \| XSLT Playground](https://xsltplayground.com/blog/posts/chrome-removing-xslt-what-to-do) *(xsltplayground.com)*
  > Aging C libraries processing untrusted XML on the web are prone to memory-safety vulnerabilities (e.g., use-after-free, buffer overflows) \*\*Low Usage:\*\* Client-side XSLT accounts for roughly \*\*0.02% of page loads\*\* for JavaScript transformations and ...
- [tradik.com](https://xslt-processor.tradik.com/blog/chrome-is-turning-off-xslt) *(xslt-processor.tradik.com)*
  > \*\*What is \*not\* affected:\*\* Plain XML parsing (\`DOMParser\`, \`XMLSerializer\`), XPath (\`document.evaluate\`), XML styled with CSS (\`type="text/css"\`), or server-side XSLT (e.g., \`xsltproc\`, Saxon, PHP \`ext-xsl\`) \*\*August 17, 2027 (Chrome 176 / Firefox):...
- [iso.org](https://committee.iso.org/sites/tc81/home/news/content-left-area/news-and-updates/news-12.html) *(committee.iso.org)*
  > \*\*November 17, 2026 (Chrome 158):\*\* XSLT officially disabled by default on Stable releases for Chrome, Microsoft Edge, and Chromium-based browsers \*\*August 17, 2027 (Chrome 176 / Firefox):\*\* Final end-of-life date for all Enterprise Policy and Origin...
- [browsers.to](https://browsers.to/news/chrome-xslt-removal-feeds) *(browsers.to)*
  > \*\*November 17, 2026 (Chrome 158):\*\* XSLT officially disabled by default on Stable releases for Chrome, Microsoft Edge, and Chromium-based browsers WebKit (Safari) has also expressed support for removal
- [Removing XSLT from browsers was long overdue and I'm saying that as ex-maintaine... \| Hacker News](https://news.ycombinator.com/item?id=45955183) *(news.ycombinator.com)*
  > It details how Chromium is hardening its attack surface by removing \`libxslt\` and transitioning core XML parsing to Rust (\`xml-rs\`) Former \`libxslt\` maintainers and browser security engineers on Hacker News welcomed the move, noting that keeping a co...
- [intersystems.com](https://community.intersystems.com/post/test-your-site-against-chromes-xslt-removal-today) *(community.intersystems.com)*
  > Performing XSLT transformations on the server prior to sending HTML to the client Converting APIs to output JSON and rendering using client-side JavaScript
- [medium.com](https://medium.com/@tangweikun123/stop-shipping-client-side-xslt-chrome-158-turns-it-off-today-333f069d73dc) *(medium.com)*
  > \*"Stop Shipping Client-Side XSLT"\* (Medium / Neo Tang)
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It - DEV Community](https://dev.to/alanwest/chrome-158-removes-xslt-on-nov-17-heres-what-breaks-and-how-to-fix-it-206c) *(dev.to)*
  > \*\*Local Testing:\*\* Guides developers on testing their applications by turning off flags (\`chrome://flags/#xslt\`) or setting OS policy values (\`defaults write com.google.Chrome XSLTEnabled -bool false\`)
- [trade-assistance.com](https://trade-assistance.com/blog/chrome-158-removes-xslt-feeds-sitemaps-xsltprocessor) *(trade-assistance.com)*
  > \*\*Impact Analysis:\*\* Points out silent failures in the wild, such as human-readable XML sitemaps rendering as plain unformatted XML text, styled RSS/Atom feeds failing to display, and legacy intranet/reporting dashboards throwing uncaught \`ReferenceE...
- [microsoft.com](https://learn.microsoft.com/en-us/answers/questions/6020480/xslt-that-functionality-is-being-removed-browser-m) *(learn.microsoft.com)*
  > \*\*Vulnerable Platforms:\*\* Legacy enterprise systems (such as \*Aras Innovator\*, \*Nintex K2\*, \*HCL Connections\*, \*Microsoft Remote Desktop Web Access\*, and ISO Standard publication views) heavily relied on client-side XSLT to render UI data grids and d...
- [xlmsolutions.com](https://xlmsolutions.com/blog/chrome-is-removing-xslt-support-what-aras-innovator-customers-need-to-do-before-november-2026) *(xlmsolutions.com)*
  > \*\*Vulnerable Platforms:\*\* Legacy enterprise systems (such as \*Aras Innovator\*, \*Nintex K2\*, \*HCL Connections\*, \*Microsoft Remote Desktop Web Access\*, and ISO Standard publication views) heavily relied on client-side XSLT to render UI data grids and d...
- [brandlrainer.info](https://brandlrainer.info/2026/11/12/google-chrome-removes-xslt-support-and-the-impact-on-hcl-connections) *(brandlrainer.info)*
  > \*\*Vulnerable Platforms:\*\* Legacy enterprise systems (such as \*Aras Innovator\*, \*Nintex K2\*, \*HCL Connections\*, \*Microsoft Remote Desktop Web Access\*, and ISO Standard publication views) heavily relied on client-side XSLT to render UI data grids and d...
- [nintex.com](https://community.nintex.com/nintex-automation-k2-3/xslt-deprecation-in-google-chrome-browser-74072) *(community.nintex.com)*
  > \*\*Vendor Action:\*\* Vendors published urgent advisories directing enterprise administrators to deploy temporary Group Policies (\`XSLTEnabled\`) or update to hotfixed builds that render server-side or via JS polyfills before the late-2026/2027 hard cuto...
- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[email&#160;p...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12:46 -0700 On Thu, Sep 3, 2026 ...
- [Chromium base browsers removing support for XSLT view \| InterSystems DC](https://community.intersystems.com/post/chromium-base-browsers-removing-support-xslt-view) *(community.intersystems.com · 2026-09-28T00:00:00)*
  > Chromium base browsers removing support for XSLT view \| InterSystems DC Skip to main content Learning Documentation Community Open Exchange Ideas Portal Global Masters Certification Partner Directory Startup Hub Ask DC AI Language EN \| EN JP ES PT FR...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17587.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mike Taylor Tue, 29 Sep 2026 15:20:34 -0700 LGTM2. +1 - ...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ?pli=1) *(groups.google.com)*
  > Intent to Deprecate and Remove: Deprecate and remove XSLT Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Deprecate and Remove: Depre...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17584.html) *(mail-archive.com)*
  > &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; Deprecation/Removal Plan &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; The tentative deprecation/removal plan would be as follows: &gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt; - M142 (Oct 28, 2025): Early warning console m...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17376.html) *(mail-archive.com)*
  > &gt; &gt; &gt; Deprecation/Removal Plan &gt; &gt; The tentative deprecation/removal plan would be as follows: &gt; &gt; - M142 (Oct 28, 2025): Early warning console messages added to Chrome. &gt; &gt; - M143 (Dec 2, 2025): Official deprecation of the...
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/zIg2KC7PyH0/m/0p9roEs6eBEJ) *(groups.google.com)*
  > Web sites that rely on XSLT will break entirely without XSLT support in the browser and will need to be updated to perform their XSL transform on the server or to use a polyfill. To mitigate this risk, I plan to remove support gradually. My first ste...
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It \| Authon Blog](https://blog.authon.dev/chrome-removing-xslt-what-breaks-how-to-fix) *(blog.authon.dev · 2026-10-18T16:20:02)*
  > reg add &quot;HKLM\\SOFTWARE\\Policies\\Microsoft\\Edge&quot; /v XSLTEnabled /t REG\_DWORD /d 1 /f reg add &quot;HKLM\\SOFTWARE\\Policies\\Google\\Chrome&quot; /v XSLTEnabled /t REG\_DWORD /d 1 /f · That gets you roughly nine more months, so put the migration ...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT \| Lobsters](https://lobste.rs/s/r3ckga/intent_deprecate_remove_deprecate) *(lobste.rs · 2025-10-31T00:00:00)*
  > There are also ways to style Atom/RSS with CSS that don’t require all of xslt. ... There are many web standards and APIs that were deprecated in the past: just from the top of my head: Appcache, Mutation Events, orientation API.
- [Chrome XSLT deprecation: Your Fix Guide - CloudMinister](https://cloudminister.com/blog/chrome-xslt-deprecation-guide) *(cloudminister.com · 2026-11-03T07:51:49)*
  > Enterprise admins can use Chrome’s Legacy Technology Report to collect deprecated feature usage from managed browsers. Test in Chrome Canary, Dev or Beta, where Chrome says XSLT is disabled by default as an early warning. ... Keep a simple inventory ...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA) *(groups.google.com · 2025-10-24T00:00:00)*
  > I&#x27;ve added console warnings starting in M142 (Oct, 2025), and disabled XSLT completely in all pre-stable channels (Canary/Dev/Beta) starting in M145 (Dec, 2025). I also published a blog post, added XSLT to the enterprise release notes, and proac...
- [Chrome is Removing XSLT: dates, impact and what to do](https://xmlvalidators.com/guides/chrome-is-removing-xslt) *(xmlvalidators.com)*
  > Then open the affected pages in Chrome and read the console, where the warning has been printed since Chrome 142. To see the actual post-removal behaviour today, open them in Canary or Dev, where XSLT has been off by default since Chrome 145. Chrome&...
- [Michael Tsai - Blog - Removing XSLT From the Web Platform](https://mjtsai.com/blog/2025/08/21/removing-xslt-from-the-web-platform) *(mjtsai.com · 2025-08-21T00:00:00)*
  > &lt;strong&gt;Chromium has officially deprecated XSLT, including the XSLTProcessor JavaScript API and the XML stylesheet processing instruction&lt;/strong&gt;. We intend to remove support from version 155 (November 17, 2026). The Firefox and WebKit projects have...
- [Removing XSLT for a more secure browser](https://simonwillison.net/2025/Nov/5/removing-xslt) *(simonwillison.net · 2025-11-05T22:24:57)*
  > Sponsored by: Dynatrace — Your coding agent can read your code but can’t see how it runs in production. Read the blog to see how Dynatrace MCP closes that gap. ... Removing XSLT for a more secure browser (via) Previously discussed back in August, it ...
- [The tangled web of XSLT browser support \[LWN.net\]](https://lwn.net/Articles/1034560) *(lwn.net · 2025-08-27T00:00:00)*
  > Barring a sudden reversal, the Chrome team looks poised to ship that prototype before too long. &lt;strong&gt;The Chrome Platform Status page for the &quot;feature&quot; to deprecate XSLT lists 2026 as the estimated shipping year&lt;/strong&gt;, though many of t...
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=152&featId=5148353408139264) *(chromeenterprise.google · 2026-11-04T13:09:25)*
  > Indeed, XSLT is the source of several ... at risk. For these reasons, &lt;strong&gt;Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform&lt;/strong&gt;....
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)*
  > The plan &lt;https://chromestatus.com/feature/4709671889534976&gt; is to disable XSLT by default starting in M158, so I have flipped the API owners review bit for this removal. Here are some updates related to this deprecation: - XSLT was disabled by...
- [CVE-2026-125350: Inside the XSLT Pattern Cache and Chrome's Use-After-Free Flaw - Safe Security](https://safe.security/resources/blog/cve-2026-125350-inside-the-xslt-pattern-cache-and-chromes-use-after-free-flaw) *(safe.security · 2026-11-16T17:12:52)*
  > &lt;strong&gt;The vulnerable path only executes when a page performs an XSLT transform&lt;/strong&gt;. Google is actively deprecating XSLT (Chrome shows an in-browser deprecation banner), and Chrome for Testing builds already ship it disabled – only stable build...
- [Intent to Deprecate and Remove XSLT \| Hacker News](https://news.ycombinator.com/item?id=45779261) *(news.ycombinator.com · 2025-11-03T07:09:21)*
  > There have been other removals, but few of them were of even specified features, and I don’t think any of them have been universally available. One of the closest might be showModalDialog &lt;https://web.archive.org/web/20140401014356/http://dev.oper...
- [Google did not unilaterally decide to kill XSLT \| Hacker News](https://news.ycombinator.com/item?id=44987239) *(news.ycombinator.com · 2025-08-26T01:59:53)*
  > The second part was basically the author saying &quot;calm down guys, relax, there is a process.&quot; - and then speculating what that process might be · If there is an orderly, public process that is being followed here, that includes a time and pl...
- [Removing XSLT for a more secure browser \| Hacker News](https://news.ycombinator.com/item?id=45823059) *(news.ycombinator.com · 2025-11-07T23:04:05)*
  > I realize that not that many feeds are actually doing this, but that&#x27;s because feed authors are tech-savvy and know what to do with an RSS/Atom link · But someone who hasn&#x27;t seen/used an RSS reader will see a wall of plain-text gibberish (o...
- ["Remove mentions of XSLT from the html spec" \| Hacker News](https://news.ycombinator.com/item?id=44952185) *(news.ycombinator.com · 2025-08-29T12:36:44)*
  > It&#x27;s an issue open on the HTML spec for the HTML spec maintainers to consider. It was opened by a Chrome engineer after at least two meetings where a Mozilla engineer raised the topic, and where there was apparently vendor support for it · This ...
- [Chrome and Edge are removing XSLT: what breaks and what does not \| Hacker News](https://news.ycombinator.com/item?id=50134617) *(news.ycombinator.com · 2026-10-19T16:41:43)*
  > I lost any enthusiasm for XML after my experience with WDDX and XML-RPC, but as a foundation for HTML it was the best thing going. And maybe still is, given the absence of cross-toolchain contenders? Ditto for XSLT, at least if disregarding the choic...
- [I'm strongly against the removal of XSLT support from browsers—I use both the Ja... \| Hacker News](https://news.ycombinator.com/item?id=45873669) *(news.ycombinator.com · 2025-11-22T16:19:19)*
  > But I think that this website is being hyperbolic: I believe that Google&#x27;s stated security/maintenance justifications are genuine (but wildly misguided), and I certainly don&#x27;t believe that Google is paying Mozilla/Apple to drop XSLT support...
- [&gt; The lack of support of XSLT 2.0 in browsers is a major issue, ... for who? \| Hacker News](https://news.ycombinator.com/item?id=45782062) *(news.ycombinator.com · 2025-11-02T11:41:47)*
  > We might see real world usage of these technologies had browser vendors not frozen them out

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[em...
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12:46 -0700 On Thu, Se...
- [Chromium base browsers removing support for XSLT view \| InterSystems DC](https://community.intersystems.com/post/chromium-base-browsers-removing-support-xslt-view) *(community.intersystems.com · 2026-09-28T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium base browsers removing support for XSLT view \| InterSystems DC Skip to main content Learning Documentation Community Open Exchange Ideas Portal Global Masters Certification Partner Directory Startup Hub Ask DC AI Language EN \| EN J...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17587.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mike Taylor Tue, 29 Sep 2026 15:20:34 -0700 LG...

## 📚 Platform Documentation & Specifications

- [XSLTProcessor: XSLTProcessor() constructor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor/XSLTProcessor) *(developer.mozilla.org)*
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com)*
- [1990759 - Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) *(bugzilla.mozilla.org)*
- [XSLTProcessor - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor) *(developer.mozilla.org)*
- [Continuation of XSLT support in Firefox - Mozilla Connect](https://connect.mozilla.org/t5/ideas/continuation-of-xslt-support-in-firefox/idi-p/120838) *(connect.mozilla.org)*
- [XSLTProcessor: removeParameter() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor/removeParameter) *(developer.mozilla.org)*
- [Enterprise Firefox XSLT support timeline and planned removal \| Firefox Enterprise Support Forum \| Mozilla Support](https://support.mozilla.org/en-US/questions/1608248) *(support.mozilla.org)*
- [XSLTProcessor: clearParameters() method - Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/XSLTProcessor/clearParameters) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 10 planned queries — **39 verified relevant**
  - `"chromestatus.com/feature/4709671889534976" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"Deprecate and remove XSLT" API` — *Core feature API query* (8 returned)
  - `"Deprecate and remove XSLT" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"v1.0" OR "www.w3" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove XSLT" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove XSLT" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"deprecate" OR "remove" "XSLT" OR "XSLTProcessor" site:developer.chrome.com OR site:mozilla.org` — *Developer articles and migration guides on replacing browser XSLT rendering with modern JavaScript solutions.* (8 returned)
  - `"XSLTProcessor" feature detection fallback "Saxon-JS" OR "Saxonica"` — *Code patterns for detecting XSLTProcessor support and falling back to modern JS XSLT engines.* (8 returned)
  - `"libxslt" security vulnerability deprecate "XSLTProcessor" chromestatus` — *Telemetry, security rationale, and browser vendor status regarding the deprecation of XSLT and libxslt.* (8 returned)
  - `"remove XSLT" OR "deprecating XSLT" site:news.ycombinator.com OR site:reddit.com/r/javascript` — *Developer community reactions, debates, and impact discussions regarding browser removal of client-side XSLT.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 18 result(s) found — **16 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 0 result(s) found — **1 verified relevant**
- **Hacker News Algolia:** 3 result(s) found — **3 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 6 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xslt", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xslt": Chrome 60% passing (stable)*

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4709671889534976)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4709671889534976)
- [Chromium Tracking Bug](https://crbug.com/435623334)
