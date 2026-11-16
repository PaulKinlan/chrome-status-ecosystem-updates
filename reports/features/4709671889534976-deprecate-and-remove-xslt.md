# Deprecate and remove XSLT

> **Report Week:** 2026-W47 | **Milestone:** Chrome 158 | **Category:** Stepped rollout

## Overview

Extensible Stylesheet Language Transformations \[XSLT v1.0\](https://www.w3.org/TR/xslt-10/), which all browsers adhere to, was standardized in 1999. In the meantime, XSLT has evolved to v2.0 and v3.0, adding features, and growing apart from the old version frozen into browsers. This lack of advancement, coupled with the rise of JavaScript libraries and frameworks that offer more flexible and powerful DOM manipulation, has led to a significant decline in the use of client-side XSLT. Its role within the web browser has been largely superseded by JavaScript-based technologies, such as JSON and React.  Chromium uses the \*\*libxslt\*\* library to process these transformations, and \[libxslt was unmaintained\](https://discourse.gnome.org/t/stepping-down-as-libxslt-maintainer/27615) for ~6 months of 2025. Libxslt is a complex, aging C codebase of the type notoriously susceptible to memory safety vulnerabilities like buffer overflows, which can lead to arbitrary code execution. Because client-side XSLT is now a niche, rarely-used feature, these libraries receive far less maintenance and security scrutiny than core JavaScript engines, yet they represent a direct, potent attack surface for processing untrusted web content. Indeed, XSLT is the source of several recent high-profile security exploits that continue to put browser users at risk.   For these reasons, Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform. The modern web is powered by three major browser engines: \[Blink\](https://www.chromium.org/blink/) (Chromium), \[Gecko\](https://firefox-source-docs.mozilla.org/overview/gecko.html) (Firefox), and \[WebKit\](https://webkit.org/) (Safari). They interpret code to render pages.   For more details, see this \[Chrome for Developers article\](https://developer.chrome.com/docs/web-platform/deprecating-xslt).  From Chrome 158, XSLT will stop functioning on Stable releases.

### Motivation

Security risks for all users outweigh the very small usage of this feature on the open web.  Usage of XSLTProcessor (https://chromestatus.com/metrics/feature/timeline/popularity/79) is fairly volatile, registering somewhere between 0.01% and 0.1% of page loads, averaging around 0.05% over time. These numbers are above the typical 0.001% deprecation threshold. Again, we feel that the increased potential for breakage is balanced by the reduced security risk to 100% of Chromium users. And we are doing everything we can to mitigate this breakage and be proactive in reaching out to potentially affected sites and particularly libraries that might account for significant chunks of the overall usage. In addition, several sites we surveyed that use XSLTProcessor have feature detection code with fallbacks to JS libraries like Saxonica. Of the ~220 sites we've surveyed so far, roughly 72% of them are still functional even with XSLT disabled.  The usage of XSL Processing Instructions (https://chromestatus.com/metrics/feature/timeline/popularity/78) is significantly lower, around 0.001% for the last few years.

## Ecosystem Status

- **Momentum:** Emerging (+50 points since 2026-10-26; footprint 863 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Client-side XSLT v1.0 (encompassing the XSLTProcessor JavaScript API and XML stylesheet processing instructions) is scheduled for complete removal across major web browsers, led by Chromium targeting removal in version 158. The removal is primarily motivated by severe memory-safety security vulnerabilities in legacy unmaintained C code (libxslt), which outweigh its low open-web usage. Solid cross-browser consensus exists across Blink, Gecko, and WebKit to remove XSLT from the web platform standards to significantly reduce browser attack surfaces.

### Recommendations
- Actionable Advice: Web teams relying on client-side XSLT must immediately audit their systems and migrate toward WebAssembly-based XSLT polyfills, server-side stylesheet transformation, or JavaScript DOM rendering. Enterprise administrators requiring additional transition time should utilize temporary enterprise policies (such as XSLTEnabled) or Origin Trials before complete removal across all browser channels.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

## Standards Positions

- **WebKit:** [Should we remove XSLT from the web platform?](https://github.com/whatwg/html/issues/11523) [open]

## Web-features Group

*group-level data: web-features [`xslt`](https://webstatus.dev/features/xslt), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 63.2% · Edge 84.2% · Firefox 89.5% · Safari 89.5%; experimental: Chrome 63.2% · Edge 63.2% · Firefox 89.5% · Safari 100%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Intent to Deprecate and Remove XSLT](https://news.ycombinator.com/item?id=45779261) — *87 pts, 149 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=45734849) — *3 pts, 1 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=6102357) — *2 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Intent to Deprecate and Remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ) *(groups.google.com · 2025-11-01T04:31:52Z)*
  > Good riddance. The web needs to shed all the old baggages like this to move forward. Looking forward to MCP becoming part of the browser.
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/forum) *(groups.google.com · 2013-07-25T13:40:31Z)*
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > Client-side Extensible Stylesheet Language Transformations (XSLT v1.0)—first standardized in 1999—is being deprecated and permanently removed from major web browsers, led by Chromium (Chrome/Edge), Gecko (Firefox), and WebKit (Safari) \*\*Security Atta...
- [iso.org](https://committee.iso.org/sites/tc81/home/news/content-left-area/news-and-updates/news-12.html) *(committee.iso.org)*
  > Client-side Extensible Stylesheet Language Transformations (XSLT v1.0)—first standardized in 1999—is being deprecated and permanently removed from major web browsers, led by Chromium (Chrome/Edge), Gecko (Firefox), and WebKit (Safari) Tech commentato...
- [Chromium's Plan to Deprecate and Remove XSLT \| daily.dev](https://daily.dev/posts/chromium-s-plan-to-deprecate-and-remove-xslt-dhq8zbv55) *(daily.dev)*
  > Chromium&#x27;s Plan to Deprecate and Remove XSLT \| daily.dev Collection Subscribe Chromium&#x27;s Plan to Deprecate and Remove XSLT # webassembly # web-security # chromium Last updated Nov 05, 2025 • 2 sources 498 Impressions Comment Bookmark Copy S...
- [dev.to](https://dev.to/alanwest/chrome-158-removes-xslt-on-nov-17-heres-what-breaks-and-how-to-fix-it-206c) *(dev.to)*
  > \*\*The \`&lt;?xml-stylesheet type="text/xsl" ...?&gt;\` processing instruction\*\*, which automatically rendered XML files into HTML Common affected use cases include human-readable XML sitemaps (\`sitemap.xml\`), styled RSS/Atom feeds, legacy intranet portals, a...
- [Removing XSLT for a more secure browser](https://simonwillison.net/2025/Nov/5/removing-xslt) *(simonwillison.net)*
  > \*\*Simon Willison’s Weblog:\*\* Willison analyzed the announcement, noting that most modern developers only encounter client-side XSLT when styling RSS/Atom feeds or XML sitemaps He pointed out alternative approaches, such as Jake Archibald’s lightweigh...
- [xlmsolutions.com](https://xlmsolutions.com/blog/chrome-is-removing-xslt-support-what-aras-innovator-customers-need-to-do-before-november-2026) *(xlmsolutions.com)*
  > Tech commentators noted that while removing unsafe C code for a 0.02%–0.05% usage feature is the correct security move, it inevitably impacts abandoned government portals, legacy router UIs, and enterprise platforms (such as Microsoft RD Web Access, ...
- [xsltplayground.com](https://xsltplayground.com/blog/posts/chrome-removing-xslt-what-to-do) *(xsltplayground.com)*
  > \*\*Server-Side Transformation:\*\* Moving XML-to-HTML transformation upstream to server-side pipelines (Node.js, Python, Java, etc.), serving pre-rendered HTML or JSON directly to the client
- [nintex.com](https://community.nintex.com/nintex-automation-k2-3/xslt-deprecation-in-google-chrome-browser-74072) *(community.nintex.com)*
  > \*\*Temporary Enterprise Policy:\*\* System administrators can temporarily override the removal using the \`XSLTEnabled\` policy key in Chrome/Edge, providing a grace window to migrate legacy internal applications
- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09:29 -0700 I'm following up on ...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[email&#160;p...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12:46 -0700 On Thu, Sep 3, 2026 ...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/2vIj7qvjAwAJ) *(groups.google.com)*
  > Intent to Deprecate and Remove: Deprecate and remove XSLT Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Deprecate and Remove: Deprecate an...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17587.html) *(mail-archive.com)*
  > Deprecation/Removal Plan The tentative deprecation/removal plan would be as follows: - M142 (Oct 28, 2025): Early warning console messages added to Chrome. - M143 (Dec 2, 2025): Official deprecation of the API - deprecation warning messages begin to ...
- [Chrome is Removing XSLT: dates, impact and what to do](https://xmlvalidators.com/guides/chrome-is-removing-xslt) *(xmlvalidators.com)*
  > Neither has announced a removal or published a date, so XSLT keeps working in both after Chrome 158. Neither is defending it either. Mozilla has an open tracking bug, 1990759, and a recorded standards position that is positive with a compatibility co...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17376.html) *(mail-archive.com)*
  > &gt; &gt; &gt; Deprecation/Removal Plan &gt; &gt; The tentative deprecation/removal plan would be as follows: &gt; &gt; - M142 (Oct 28, 2025): Early warning console messages added to Chrome. &gt; &gt; - M143 (Dec 2, 2025): Official deprecation of the...
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/zIg2KC7PyH0) *(groups.google.com)*
  > Web sites that rely on XSLT will break entirely without XSLT support in the browser and will need to be updated to perform their XSL transform on the server or to use a polyfill. To mitigate this risk, I plan to remove support gradually. My first ste...
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It \| Authon Blog](https://blog.authon.dev/chrome-removing-xslt-what-breaks-how-to-fix) *(blog.authon.dev · 2026-10-18T16:20:02)*
  > reg add &quot;HKLM\\SOFTWARE\\Policies\\Microsoft\\Edge&quot; /v XSLTEnabled /t REG\_DWORD /d 1 /f reg add &quot;HKLM\\SOFTWARE\\Policies\\Google\\Chrome&quot; /v XSLTEnabled /t REG\_DWORD /d 1 /f · That gets you roughly nine more months, so put the migration ...
- [Chrome XSLT Removal 2026 Explained: What Breaks, What to Do \| SevyDevy](https://www.sevydevy.com/learn/chrome-november-2026-xslt-removal-explained-migration) *(sevydevy.com · 2026-10-23T00:00:00)*
  > Chrome Enterprise admins can use the Legacy Technology Report to find deprecated features used across managed browsers. This grep finds the common forms in a project folder, including PHP and TypeScript files. Drop the exclude-dir option to scan inst...
- [Michael Tsai - Blog - Removing XSLT From the Web Platform](https://mjtsai.com/blog/2025/08/21/removing-xslt-from-the-web-platform) *(mjtsai.com · 2025-08-21T00:00:00)*
  > &lt;strong&gt;Chromium has officially deprecated XSLT, including the XSLTProcessor JavaScript API and the XML stylesheet processing instruction&lt;/strong&gt;. We intend to remove support from version 155 (November 17, 2026). The Firefox and WebKit projects have...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA) *(groups.google.com · 2025-10-24T00:00:00)*
  > I&#x27;ve added console warnings starting in M142 (Oct, 2025), and disabled XSLT completely in all pre-stable channels (Canary/Dev/Beta) starting in M145 (Dec, 2025). I also published a blog post, added XSLT to the enterprise release notes, and proac...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT \| Lobsters](https://lobste.rs/s/r3ckga/intent_deprecate_remove_deprecate) *(lobste.rs · 2025-10-31T00:00:00)*
  > There are also ways to style Atom/RSS with CSS that don’t require all of xslt. ... There are many web standards and APIs that were deprecated in the past: just from the top of my head: Appcache, Mutation Events, orientation API.
- [Chrome XSLT deprecation: Your Fix Guide - CloudMinister](https://cloudminister.com/blog/chrome-xslt-deprecation-guide) *(cloudminister.com · 2026-11-03T07:51:49)*
  > Enterprise admins can use Chrome’s Legacy Technology Report to collect deprecated feature usage from managed browsers. Test in Chrome Canary, Dev or Beta, where Chrome says XSLT is disabled by default as an early warning. ... Keep a simple inventory ...
- [The tangled web of XSLT browser support \[LWN.net\]](https://lwn.net/Articles/1034560) *(lwn.net · 2025-08-27T00:00:00)*
  > Barring a sudden reversal, the Chrome team looks poised to ship that prototype before too long. &lt;strong&gt;The Chrome Platform Status page for the &quot;feature&quot; to deprecate XSLT lists 2026 as the estimated shipping year&lt;/strong&gt;, though many of t...
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=152&featId=5148353408139264) *(chromeenterprise.google · 2026-11-04T13:09:25)*
  > Indeed, XSLT is the source of several ... at risk. For these reasons, &lt;strong&gt;Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform&lt;/strong&gt;....
- [Chrome 152 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-152-beta) *(developer.chrome.com · 2026-07-30T00:00:00)*
  > &lt;strong&gt;Chrome has deprecated client-side XSLT, and is getting close to removing it from the browser, in Chrome 158.&lt;/strong&gt; A deprecation (origin) trial has been set up to allow sites to extend the migration time away from XSLT by about nine months...
- [Chrome 153 beta \| Chrome for Developers (@ChromiumDev) on X](https://x.com/ChromiumDev/article/2093424350036660456) *(x.com · 2026-08-28T19:43:15)*
  > Chrome has already begun to deprecate and remove XSLT.
- [Chrome and Edge remove XSLT: what breaks, what does not](https://doctor-seo.net/en/blog/news/chrome-edge-removing-xslt) *(doctor-seo.net · 2026-10-13T09:05:08)*
  > Chrome Platform Status, feature 4709671889534976, XSLT, read via the public API 12 October 2026: &lt;strong&gt;deprecation 143, removal 158, origin trial 152–175, final 176&lt;/strong&gt;; Gecko and WebKit positions Positive, web developer view Negative.
- [Chrome turns off XSLT on 17 November 2026. How we got here \| @tradik/xslt-processor](https://xslt-processor.tradik.com/blog/chrome-is-turning-off-xslt) *(xslt-processor.tradik.com · 2026-10-20T18:35:53)*
  > &lt;strong&gt;Chrome 143 (December 2025) made the deprecation official, in DevTools and in Lighthouse&lt;/strong&gt;. Since then two ways to buy time have opened: an enterprise policy (Chrome 146, March 2026), for companies that manage their browsers, and · an o...
- [Chrome 158 Drops XSLT on 17 November: Fix RSS and Sitemaps - DEV Community](https://dev.to/akaranjkar08/chrome-158-drops-xslt-on-17-november-fix-rss-and-sitemaps-4moc) *(dev.to · 2026-10-18T13:16:42)*
  > The page is explicit that &quot;we won&#x27;t be removing XML from the browser; only XSLT is being considered for removal.&quot;\[1\] Chrome is also planning to move XML parsing off libxml2 onto a Rust-based parser, which is a separate change. \| 142 \| ...
- [Chrome XSLT removal: migrate before Chrome 158](https://ecorpit.com/chrome-xslt-removal-november-2026-migration-guide) *(ecorpit.com · 2026-08-03T00:00:00)*
  > Chrome 158 turns off XSLT on 17 November 2026. How to detect XSLT in your codebase and pick between server-side rendering, JSON, SaxonJS and the WASM polyfill.
- [PSA: Libxslt is unmaintained and has 5 unpatched security bugs \| Hacker News](https://news.ycombinator.com/item?id=45060004) *(news.ycombinator.com · 2025-09-03T08:02:43)*
  > A couple of years ago, I had the idea of funding libxslt development with Google Chrome bug bounties. This was cut short after reporting two or three issues. Google refused to pay bounties for valid reports because I was a contributor to libxslt, reg...
- [A few things to note: - This isn't Chrome doing this unilaterally. https://githu... \| Hacker News](https://news.ycombinator.com/item?id=44953117) *(news.ycombinator.com · 2025-08-29T12:36:44)*
  > &lt;strong&gt;It&#x27;s an issue open on the HTML spec for the HTML spec maintainers to consider&lt;/strong&gt;. It was opened by a Chrome engineer after at least two meetings where a Mozilla engineer raised the topic, and where there was apparently vendor suppo...
- ["Remove mentions of XSLT from the html spec" \| Hacker News](https://news.ycombinator.com/item?id=44952185) *(news.ycombinator.com · 2025-08-29T12:36:44)*
  > &lt;strong&gt;It&#x27;s an issue open on the HTML spec for the HTML spec maintainers to consider&lt;/strong&gt;. It was opened by a Chrome engineer after at least two meetings where a Mozilla engineer raised the topic, and where there was apparently vendor suppo...
- [Death Comes for XSLT \| Hacker News](https://news.ycombinator.com/item?id=50371408) *(news.ycombinator.com · 2026-11-06T06:50:30)*
  > From one of the issue trackers: · I wouldn&#x27;t quite call it it a failed experiment; I&#x27;ve personally used it in a couple of my websites \[0\] and I&#x27;ve had pretty good experiences with it

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09:29 -0700 I'm follow...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[em...
- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com · 2026-08-14T17:30:47)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You signed out...
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17362.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Thu, 03 Sep 2026 11:12:46 -0700 On Thu, Se...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/2vIj7qvjAwAJ) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Intent to Deprecate and Remove: Deprecate and remove XSLT Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Deprecate and Remove: De...

## 📚 Platform Documentation & Specifications

- [xslt · Issue #1310 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1310) *(github.com)*
- [GitHub - spagu/XSLT-Processor: JavaScript implementation of XSLTProcessor for browser environments and Node.js CLI. This package provides a complete implementation of the W3C XSLTProcessor API that can be used as a drop-in replacement for the native browser implementation. · GitHub](https://github.com/spagu/XSLT-Processor) *(github.com)*
- [Should the web platform adopt XSLT 3.0? · Issue #11578 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11578) *(github.com)*
- [Re: Issue #11523 Removal of XSLT from the web platform · Issue #12103 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12103) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 54 result(s) found across 10 planned queries — **33 verified relevant**
  - `"chromestatus.com/feature/4709671889534976" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"Deprecate and remove XSLT" API` — *Core feature API query* (8 returned)
  - `"Deprecate and remove XSLT" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"v1.0" OR "www.w3" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove XSLT" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove XSLT" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"deprecating XSLT" OR "remove XSLT" Chrome "web-platform"` — *Find Chrome developer posts and blog articles explaining the XSLT deprecation timeline and replacement strategies.* (8 returned)
  - `"XSLTProcessor" feature detection fallback JS OR Saxonica` — *Discover JavaScript code patterns for detecting XSLTProcessor support and falling back to JS-based XML processors.* (8 returned)
  - `"deprecate and remove XSLT" OR "XSLTProcessor" chromestatus OR webkit OR gecko` — *Track official browser engine standards tracking, intent to deprecate/remove announcements, and removal schedules across Chromium, Firefox, and Safari.* (8 returned)
  - `"XSLT" deprecation security libxslt site:news.ycombinator.com OR site:reddit.com/r/javascript OR site:github.com` — *Explore developer community sentiment, security discussions around libxslt vulnerabilities, and impact on legacy web applications.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **8 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 6 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **2 verified relevant**
- **Hacker News Algolia:** 3 result(s) found — **3 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 6 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xslt", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xslt": Chrome 63.2% passing (stable)*

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4709671889534976)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4709671889534976)
- [Chromium Tracking Bug](https://crbug.com/435623334)
