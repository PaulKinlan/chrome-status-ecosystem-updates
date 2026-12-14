# Deprecate and remove XSLT

> **Report Week:** 2026-W51 | **Milestone:** Chrome 158 | **Category:** Stepped rollout

## Overview

Extensible Stylesheet Language Transformations \[XSLT v1.0\](https://www.w3.org/TR/xslt-10/), which all browsers adhere to, was standardized in 1999. In the meantime, XSLT has evolved to v2.0 and v3.0, adding features, and growing apart from the old version frozen into browsers. This lack of advancement, coupled with the rise of JavaScript libraries and frameworks that offer more flexible and powerful DOM manipulation, has led to a significant decline in the use of client-side XSLT. Its role within the web browser has been largely superseded by JavaScript-based technologies, such as JSON and React.  Chromium uses the \*\*libxslt\*\* library to process these transformations, and \[libxslt was unmaintained\](https://discourse.gnome.org/t/stepping-down-as-libxslt-maintainer/27615) for ~6 months of 2025. Libxslt is a complex, aging C codebase of the type notoriously susceptible to memory safety vulnerabilities like buffer overflows, which can lead to arbitrary code execution. Because client-side XSLT is now a niche, rarely-used feature, these libraries receive far less maintenance and security scrutiny than core JavaScript engines, yet they represent a direct, potent attack surface for processing untrusted web content. Indeed, XSLT is the source of several recent high-profile security exploits that continue to put browser users at risk.   For these reasons, Chromium (along with both other browser engines, Gecko and WebKit) plans to deprecate and remove XSLT from the web platform. The modern web is powered by three major browser engines: \[Blink\](https://www.chromium.org/blink/) (Chromium), \[Gecko\](https://firefox-source-docs.mozilla.org/overview/gecko.html) (Firefox), and \[WebKit\](https://webkit.org/) (Safari). They interpret code to render pages.   For more details, see this \[Chrome for Developers article\](https://developer.chrome.com/docs/web-platform/deprecating-xslt).  From Chrome 158, XSLT will stop functioning on Stable releases.

### Motivation

Security risks for all users outweigh the very small usage of this feature on the open web.  Usage of XSLTProcessor (https://chromestatus.com/metrics/feature/timeline/popularity/79) is fairly volatile, registering somewhere between 0.01% and 0.1% of page loads, averaging around 0.05% over time. These numbers are above the typical 0.001% deprecation threshold. Again, we feel that the increased potential for breakage is balanced by the reduced security risk to 100% of Chromium users. And we are doing everything we can to mitigate this breakage and be proactive in reaching out to potentially affected sites and particularly libraries that might account for significant chunks of the overall usage. In addition, several sites we surveyed that use XSLTProcessor have feature detection code with fallbacks to JS libraries like Saxonica. Of the ~220 sites we've surveyed so far, roughly 72% of them are still functional even with XSLT disabled.  The usage of XSL Processing Instructions (https://chromestatus.com/metrics/feature/timeline/popularity/78) is significantly lower, around 0.001% for the last few years.

## Ecosystem Status

- **Momentum:** Moderate (+40 points since 2026-11-16; footprint 903 points)
- **Standards Alignment:** Multi-Engine Consensus
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Client-side XSLT is being phased out across the web platform due to critical memory-safety risks in aging C libraries like libxslt alongside negligible modern open-web usage. Chromium commenced the full default removal of both the XSLTProcessor JavaScript API and XML stylesheet processing instructions in Chrome 158, offering temporary enterprise policies and origin trials as transitional bridges. Cross-browser consensus is firmly aligned toward deprecation, despite acknowledged disruption to styled XML sitemaps, RSS feeds, and legacy enterprise software.

### Recommendations
- Actionable Advice: Teams relying on client-side transformations should shift immediately to server-side or build-time compilation using CLI tools, or deploy WebAssembly-based solutions like xslt-polyfill as a drop-in fallback. Enterprise administrators running legacy portals should configure temporary management policies like XSLTEnabled strictly to buy time for permanent application upgrades.
- Standards Activity (WebKit): Latest discussion from @annevk: "WebKit is cautiously supportive. We'd probably wait for one implementation to fully remove support, though if there's a known list of origins that par..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Hacker News: "Intent to Deprecate and Remove XSLT" (87 points, 149 comments).

## Standards Positions

- **WebKit:** [Should we remove XSLT from the web platform?](https://github.com/whatwg/html/issues/11523) [open]

## Web-features Group

*group-level data: web-features [`xslt`](https://webstatus.dev/features/xslt), shared with 1 other ChromeStatus feature*

- Share of tests passing in the web-features group `xslt` on [wpt.fyi](https://wpt.fyi/results?q=feature:xslt) (via webstatus.dev) — stable: Chrome 56.5% · Edge 56.5% · Firefox 87% · Safari 91.3%; experimental: Chrome 60.9% · Edge 60.9% · Firefox 87% · Safari 87%

## Community Discussions & Social Pulse

- 💬 **Hacker News:** [Intent to Deprecate and Remove XSLT](https://news.ycombinator.com/item?id=45779261) — *87 pts, 149 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=45734849) — *3 pts, 1 comments*
- 💬 **Hacker News:** [Intent to Deprecate and Remove: XSLT](https://news.ycombinator.com/item?id=6102357) — *2 pts, 0 comments*

## 📰 Ecosystem Blogs & Articles

- [Intent to Deprecate and Remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA/m/yNs4EsD5AQAJ) *(groups.google.com · 2025-11-01T04:31:52Z)*
  > Good riddance. The web needs to shed all the old baggages like this to move forward. Looking forward to MCP becoming part of the browser.
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/forum) *(groups.google.com · 2013-07-25T13:40:31Z)*
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It - DEV Community](https://dev.to/alanwest/chrome-158-removes-xslt-on-nov-17-heres-what-breaks-and-how-to-fix-it-206c) *(dev.to)*
  > Chrome 158 Removes XSLT on Nov 17. Here&#39;s What Breaks and How to Fix It - DEV Community Skip to content Powered by Algolia Log in Create account DEV Community Add reaction Like Unicorn Exploding Head Raised Hands Fire Jump to Comments Save Boost ...
- [Removing XSLT from browsers was long overdue and I'm saying that as ex-maintaine... \| Hacker News](https://news.ycombinator.com/item?id=45955183) *(news.ycombinator.com)*
  > The multi-browser initiative to \*\*deprecate and remove XSLT\*\* from the Web Platform has sparked significant coverage across developer channels, browser vendors, and tech blogs Features insights from former \`libxslt\` maintainers discussing the realiti...
- [Removing XSLT for a more secure browser  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/deprecating-xslt) *(developer.chrome.com)*
  > \*\*What is being removed:\*\* Both the JavaScript API (\`new XSLTProcessor()\`) and the XML document stylesheet processing instruction (\`&lt;?xml-stylesheet type="text/xsl" ... ?&gt;\`) \*\*Chrome 142–143 (Late 2025):\*\* Console and DevTools deprecation warnings
- [tradik.com](https://xslt-processor.tradik.com/blog/chrome-is-turning-off-xslt) *(xslt-processor.tradik.com)*
  > In early 2025, \`libxslt\` saw its primary maintainer step down, leaving it unmaintained for months Features insights from former \`libxslt\` maintainers discussing the realities of maintaining complex C libraries against continuous memory-safety bug dis...
- [Chrome XSLT Removal 2026 Explained: What Breaks, What to Do \| SevyDevy](https://www.sevydevy.com/learn/chrome-november-2026-xslt-removal-explained-migration) *(sevydevy.com)*
  > \*\*Low Usage vs. High Risk:\*\* Client-side XSLT accounted for only ~0.02% of page loads, yet exposed all browser users to a severe attack surface The 0.02% of page loads using XSLT are predominantly older pages where developers are no longer active to ...
- [google.com](https://groups.google.com/a/chromium.org/d/msgid/blink-dev/8eb9aa16-e8e9-43fa-bc68-deae1da19a27%40chromium.org) *(groups.google.com)*
  > \*\*Multi-Engine Consensus:\*\* WHATWG agreed on the deprecation, with unanimous consensus across Google (Blink), Mozilla (Gecko), and Apple (WebKit) Vendors and specification authors favored full removal to simplify the platform, reduce binary bloat, an...
- [doctor-seo.net](https://doctor-seo.net/en/blog/news/chrome-edge-removing-xslt) *(doctor-seo.net)*
  > \*\*Chrome 152 (August 2026):\*\* Deprecation Origin Trial opened Developer community reactions across tech blogs (e.g., SevyDevy, Doctor SEO, Hacker News) have focused on three core themes
- [biggo.com](https://finance.biggo.com/news/e249cde2-242d-4be8-b1db-ab9cf68805b4) *(finance.biggo.com)*
  > \*\*Chrome 176 (August 2027):\*\* Complete end-of-life; enterprise policies and origin trial exemptions expire
- [chrome.com](https://developer.chrome.com/blog/chrome-147-beta?hl=en) *(developer.chrome.com)*
  > Details how Chromium is transitioning general XML parsing away from C (\`libxml2\`) to a memory-safe \*\*Rust-based XML parser\*\*, which requires dropping the unmaintainable C XSLT layer
- [browsers.to](https://browsers.to/news/chrome-xslt-removal-feeds) *(browsers.to)*
  > While developers acknowledge the security justifications (memory corruption vulnerabilities in an unmaintained C codebase), critics pointed out that older, unmaintained portals (academic repositories, government sites, legacy router/IoT web UIs) will...
- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[email&#160;p...
- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09:29 -0700 I'm following up on ...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17584.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Chris Harrelson Tue, 29 Sep 2026 14:39:23 -0700 LGTM1 Th...
- [Intent to Deprecate and Remove: Deprecate and remove XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/CxL4gYZeSJA) *(groups.google.com · 2025-10-24T00:00:00)*
  > The proposed timeline for Chromium is to &lt;strong&gt;deprecate in M143, remove in M155&lt;/strong&gt; (except for Origin Trial and Enterprise Policy users), and discontinue the Origin Trial and…
- [Intent to Deprecate and Remove: XSLT](https://groups.google.com/a/chromium.org/g/blink-dev/c/zIg2KC7PyH0) *(groups.google.com)*
  > To mitigate this risk, I plan to remove support gradually. My first step will be to &lt;strong&gt;remove the API entry points (i.e., the XSLT processing instruction and the XSLTProcessor JavaScript API)&lt;/strong&gt;.
- [Chrome is Removing XSLT: dates, impact and what to do](https://xmlvalidators.com/guides/chrome-is-removing-xslt) *(xmlvalidators.com)*
  > …JavaScript class and the &lt;?xml-stylesheet type=&quot;text/xsl&quot;?&gt; processing instruction, and both &lt;strong&gt;stop working on Chrome&lt;/strong&gt; stable on 17 November 2026.
- [Michael Tsai - Blog - Removing XSLT From the Web Platform](https://mjtsai.com/blog/2025/08/21/removing-xslt-from-the-web-platform) *(mjtsai.com · 2025-08-21T00:00:00)*
  > &lt;strong&gt;Chromium has officially deprecated XSLT, including the XSLTProcessor JavaScript API&lt;/strong&gt; and the XML stylesheet processing instruction.
- [Chrome removed XSLT in Chrome 158: browser support today and what to do \| XSLT Playground](https://xsltplayground.com/blog/posts/chrome-removing-xslt-what-to-do) *(xsltplayground.com · 2026-08-14T00:00:00)*
  > Chrome showed a banner saying “This site uses XSLT”: what Chrome’s banner means. You want the &lt;strong&gt;extension: the XSLT Polyfill extension&lt;/strong&gt;.
- [Chrome 158 Removes XSLT on Nov 17. Here's What Breaks and How to Fix It \| Authon Blog](https://blog.authon.dev/chrome-removing-xslt-what-breaks-how-to-fix) *(blog.authon.dev · 2026-10-18T16:20:02)*
  > Set window.xsltUsePolyfillOnlyIfNeeded = true before it loads to skip it in browsers that still have native support.
- [Chrome XSLT deprecation: Your Fix Guide - CloudMinister](https://cloudminister.com/blog/chrome-xslt-deprecation-guide) *(cloudminister.com · 2026-11-03T07:51:49)*
  > This &lt;strong&gt;guide&lt;/strong&gt; covers Chrome &lt;strong&gt;XSLT removal&lt;/strong&gt; for website owners, developers and server admins: what changes, who is affected, how to check your own site, three ways to fix it and how…
- [What the end of browser XSLT breaks, and what to do about it \| @tradik/xslt-processor](https://xslt-processor.tradik.com/blog/xslt-removal-impact) *(xslt-processor.tradik.com · 2026-10-01T10:00:00)*
  > Desktop apps built on Electron or other Chromium embeddings inherit the &lt;strong&gt;removal&lt;/strong&gt; when they update Chromium.
- [The tangled web of XSLT browser support \[LWN.net\]](https://lwn.net/Articles/1034560) *(lwn.net · 2025-08-27T00:00:00)*
  > The Chrome Platform Status page for the &quot;feature&quot; to deprecate XSLT &lt;strong&gt;lists 2026 as the estimated shipping year&lt;/strong&gt;, though many of the details for the deprecation plan are still…
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=152&featId=5148353408139264) *(chromeenterprise.google · 2026-11-04T13:09:25)*
  > From Chrome 158, &lt;strong&gt;XSLT&lt;/strong&gt; will stop functioning on Stable releases. Get excited! Explore the latest release notes for Chrome Enterprise…
- [Intent to Deprecate and Remove XSLT \| Hacker News](https://news.ycombinator.com/item?id=45779261) *(news.ycombinator.com · 2025-11-03T07:09:21)*
  > And so here they are now planning to &lt;strong&gt;remove&lt;/strong&gt; a well-entrenched (if not especially commonly used) feature against the clearly-expressed will of the actual &lt;strong&gt;developers&lt;/strong&gt;, in a one…
- [\[blink-dev\] Request for Deprecation Trial: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg16892.html) *(mail-archive.com)*
  > For these reasons, &lt;strong&gt;Chromium (along with both other browser engines) plans to deprecate and remove XSLT from the web platform&lt;/strong&gt;.
- [Chrome Removes XSLT: What Breaks and How to Detect It](https://ortamarco.me/en/blog/chrome-removes-xslt-what-breaks) *(ortamarco.me · 2026-09-13T00:00:00)*
  > …produced, so the seal cannot be verified · &lt;strong&gt;Server-side ext-xsl, xslt-polyfill with a flattened stylesheet, or SaxonJS&lt;/strong&gt; (details below)
- [Chrome XSLT removal: migrate before Chrome 158](https://ecorpit.com/chrome-xslt-removal-november-2026-migration-guide) *(ecorpit.com · 2026-08-03T00:00:00)*
  > &lt;strong&gt;SaxonJS&lt;/strong&gt; from &lt;strong&gt;Saxonica&lt;/strong&gt; is the serious option when XSLT is load-bearing rather than cosmetic.
- [Chrome 158 Drops XSLT on 17 November: Fix RSS and Sitemaps - DEV Community](https://dev.to/akaranjkar08/chrome-158-drops-xslt-on-17-november-fix-rss-and-sitemaps-4moc) *(dev.to · 2026-10-18T13:16:42)*
  > &lt;strong&gt;A WebAssembly-based polyfill, xslt-polyfill.min.js, that replaces XSLTProcessor&lt;/strong&gt; so existing code keeps working.
- [XSLT problem in Chrome 158 - Google Chrome Community](https://support.google.com/chrome/thread/480029395/xslt-problem-in-chrome-158?hl=en) *(support.google.com · 2026-12-03T11:44:42)*
  > Adopt SaxonJS: For full modern XSLT support up to version 3.0 in the browser, &lt;strong&gt;migrate your client-side transformations to SaxonJS&lt;/strong&gt;.
- ["Remove mentions of XSLT from the html spec" \| Hacker News](https://news.ycombinator.com/item?id=44952185) *(news.ycombinator.com · 2025-08-29T12:36:44)*
  > It&#x27;s not just a matter of replacing the &lt;strong&gt;libxslt&lt;/strong&gt;; libxslt integrates quite closely with libxml2.
- [&gt; Last time this came up the consensus was that libxstl was barely maintained an... \| Hacker News](https://news.ycombinator.com/item?id=45874461) *(news.ycombinator.com · 2025-11-22T16:19:19)*
  > &lt;strong&gt;The Chrome developer who proposed removing XSLT developed a browser extension that embeds libxslt&lt;/strong&gt; , so my preferred solution would be to bundle that by default with the browser.
- [Removing XSLT for a more secure browser \| Hacker News](https://news.ycombinator.com/item?id=45823059) *(news.ycombinator.com · 2025-11-07T23:04:05)*
  > The fact is that &lt;strong&gt;all the major browsers are looking to deprecate this functionality because they all agree it’s a security bug farm and too underutilized&lt;/strong&gt; to justify fixing.
- [r/programming on Reddit: No, Google Did Not Unilaterally Decide to Kill XSLT](https://www.reddit.com/r/programming/comments/1mxswpp/no_google_did_not_unilaterally_decide_to_kill_xslt) *(reddit.com · 2025-08-23T05:21:06)*
  > …as well tested or maintained &lt;strong&gt;(libxslt) removed&lt;/strong&gt; than V8 which has teams maintaining it and a lot better coverage and reactive…
- [r/webdev on Reddit: XSLT.RIP - Google are killing XSLT!](https://www.reddit.com/r/webdev/comments/1ot89gw/xsltrip_google_are_killing_xslt) *(reddit.com · 2025-11-10T08:14:07)*
  > Pro-XSLT is a fast, lightweight JavaScript library implementing XSLT 1.0. &lt;strong&gt;As XSLT 1.0 is being deprecated&lt;/strong&gt;, upcoming releases will add…
- [PSA: Libxslt is unmaintained and has 5 unpatched security bugs \| Hacker News](https://news.ycombinator.com/item?id=45060004) *(news.ycombinator.com · 2025-09-03T08:02:43)*
  > &lt;strong&gt;Major browsers responded by deprecating/removing XSLT support&lt;/strong&gt;. XSLT is/was mainly used for rendering and transforming SGML, HTML, and XML to other forms, I didn&#x27;t even realize…
- [Should we remove XSLT from the web platform? \| Hacker News](https://news.ycombinator.com/item?id=44909599) *(news.ycombinator.com · 2025-08-22T07:31:47)*
  > So the &lt;strong&gt;libxml/libxslt unpaid volunteer maintainer wants to stop doing &#x27;disclosure&lt;/strong&gt; embargo&#x27; of reported security issues: https://gitlab.gnome.org/GNOME/libxml2/-/issues/913
- [Medium](https://medium.com/@tangweikun123/stop-shipping-client-side-xslt-chrome-158-turns-it-off-today-333f069d73dc) *(medium.com)*
  > Medium Stop Shipping Client-Side XSLT — Chrome 158 Turns It Off Today \| by Neo Tang \| Nov, 2026 \| Medium Sitemap Open in app Sign up Sign in Get app Write Search Sign up Sign in Neo Tang Web Development Xml Front End Development JavaScript Security S...
- [Chrome and Edge retiring XSLT support - Software & Applications - Spiceworks Community](https://community.spiceworks.com/t/chrome-and-edge-retiring-xslt-support/1258584) *(community.spiceworks.com)*
  > Chrome and Edge retiring XSLT support - Software & Applications - Spiceworks Community = 40rem)" rel="stylesheet" data-target="chat\_desktop" /&gt; = 40rem)" rel="stylesheet" data-target="discourse-ai\_desktop" /&gt; = 40rem)" rel="stylesheet" data-target="d...
- [XSLT Deprecation in Google Chrome Browser \| Community](https://community.nintex.com/nintex-automation-k2-3/xslt-deprecation-in-google-chrome-browser-74072) *(community.nintex.com)*
  > XSLT Deprecation in Google Chrome Browser \| Community Skip to main content Nintex Community Menu Bar Nintex Customer Central Nintex Help Nintex University Nintex Gallery Nintex Ideas Request a Demo Ask a Question Login New at Nintex: Your Nintex year...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg14983.html) *(mail-archive.com · 2025-10-24T00:00:00)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Fri, 24 Oct 2025 14:58:43 -0700 Contact emails \[em...
- [Deprecate and remove XSLT \[435623334\] - Chromium](https://issues.chromium.org/issues/435623334) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Chromium Sign in
- [\[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17583.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Mason Freed Tue, 29 Sep 2026 14:09:29 -0700 I'm follow...
- [Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT](http://www.mail-archive.com/blink-dev@chromium.org/msg17584.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Skip to site navigation (Press enter) Re: \[blink-dev\] Re: Intent to Deprecate and Remove: Deprecate and remove XSLT Chris Harrelson Tue, 29 Sep 2026 14:39:23 -070...
- [Google Chrome Deprecating XLST · Issue #624 · mtconnect/cppagent · GitHub](https://github.com/mtconnect/cppagent/issues/624) *(github.com · 2026-10-26T19:25:15)* *(Cites: `https://chromestatus.com/feature/4709671889534976`)*
  > Google Chrome Deprecating XLST · Issue #624 · mtconnect/cppagent · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. Reload to refresh your session. You sig...

## 📚 Platform Documentation & Specifications

- [Google Chrome Deprecating XLST · Issue #624 · mtconnect/cppagent · GitHub](https://github.com/mtconnect/cppagent/issues/624) *(github.com)*
- [1990759 - Investigate deprecation and removal of XSLT (deprecate and remove XSLT)](https://bugzilla.mozilla.org/show_bug.cgi?id=1990759) *(bugzilla.mozilla.org)*
- [Removal of XSLT from HTML living standard · Issue #1287 · mozilla/standards-positions · GitHub](https://github.com/mozilla/standards-positions/issues/1287) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 65 result(s) found across 11 planned queries — **34 verified relevant**
  - `"chromestatus.com/feature/4709671889534976" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"Deprecate and remove XSLT" API` — *Core feature API query* (8 returned)
  - `"Deprecate and remove XSLT" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"v1.0" OR "www.w3" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Deprecate and remove XSLT" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Deprecate and remove XSLT" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"deprecating XSLT" OR "deprecate and remove XSLT" (Chromium OR Chrome OR Blink)` — *Finds official announcements, Chromium intent threads, and vendor statements regarding the deprecation and removal timeline for XSLT.* (8 returned)
  - `"XSLTProcessor" deprecation alternatives OR migrate OR fallback javascript (SaxonJS OR Saxonica)` — *Surfaces developer guides, migration tutorials, and alternative JavaScript-based XML/XSLT libraries such as SaxonJS.* (8 returned)
  - `"new XSLTProcessor()" ("importStylesheet" AND "transformToFragment") javascript example` — *Identifies real-world JavaScript code snippets and legacy DOM manipulation patterns using the browser XSLTProcessor Web API.* (8 returned)
  - `("remove XSLT" OR "deprecate XSLT") "libxslt" (site:news.ycombinator.com OR site:reddit.com)` — *Discovers community sentiment, developer reactions, and debates surrounding security risks in libxslt and removing legacy web standards.* (8 returned)
  - `("standards-positions" OR "standards position") "XSLT" (site:github.com/mozilla OR site:github.com/WebKit)` — *Tracks Mozilla Gecko and Apple WebKit standards positions and cross-engine consensus on removing client-side XSLT support.* (2 returned)
- **Google Search Grounding (gemini-3.8-flash):** 14 result(s) found — **10 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **2 verified relevant**
- **Hacker News Algolia:** 3 result(s) found — **3 verified relevant**
- **Standards Positions:** 1 result(s) found — **1 verified relevant**
- **Engine Bug Trackers:** 6 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 6 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "xslt", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "xslt": Chrome 56.5% passing (stable)*
- **Sources cited by the AI synthesis:** 6 result(s) found — **6 verified relevant**

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 5 engineer comment(s) read
- **Web Page Excerpts Ingested:** 11 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4709671889534976)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4709671889534976)
- [Chromium Tracking Bug](https://crbug.com/435623334)
