# Host and screenshot restrictions for chrome.debugger API

> **Report Week:** 2026-W47 | **Milestone:** Chrome 155 | **Category:** Enabled by default

## Overview

### Update (November 4, 2026): Feature rollback  Based on customer feedback, the enforcement of an all-or-nothing enterprise policy for the \[\`chrome.debugger\` extension API\](https://developer.chrome.com/docs/extensions/reference/api/debugger) can cause issues in certain environments.   While we design a more flexible approach, we have decided to roll back this change. For details on how to apply the rollback, see our addendum to this \[Chrome Developer blog post\](https://developer.chrome.com/blog/debugger-enterprise-policy-restrictions#guidance\_for\_enterprise\_administrators).  ### Feature description (September 23, 2026)  The \[\`chrome.debugger\` extension API\](https://developer.chrome.com/docs/extensions/reference/api/debugger) lets you send \[Chrome DevTools Protocol\](https://chromedevtools.github.io/devtools-protocol/) commands to a specified \`target\`, for example, a tab, an iframe, or a service worker. When connecting (attaching) to a target, the API can now enforce permissions on managed browsers by validating enterprise host and screenshot policies.  On enterprise devices, some policies can restrict extensions from attaching the debugger using an all-or-nothing model at attach time (\`chrome.debugger.attach()\`):  - For hosts, the \[ExtensionSettings\](https://chromeenterprise.google/policies/#ExtensionSettings) enterprise policy can be configured to block hosts for an extension, returning the error \`Host access is restricted by policy\`. - For screenshots, the \[DisableScreenshots\](https://chromeenterprise.google/policies/#DisableScreenshots) enterprise policy disables screenshot capture or Data Loss Prevention (DLP) rules apply, returning the error \`Screenshot capture is restricted by policy\`.  Developers can handle attach rejections gracefully or use higher-level APIs like \[\`chrome.scripting\`\](https://developer.chrome.com/docs/extensions/reference/api/scripting) and \[\`chrome.declarativeNetRequest\`\](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) that support granular origin permissions in restricted enterprise environments.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-10-19; footprint 120 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Chrome 155 introduced strict enterprise policy checks for the chrome.debugger extension API, causing attachment attempts to fail under an all-or-nothing model when host or screenshot policies were active. Following widespread disruption across enterprise browser extensions and developer tooling, Google issued a server-side rollback in November 2026 while working on a more flexible design. Because chrome.debugger exposes low-level Chrome DevTools Protocol capabilities, this mechanism remains unique to Chromium without cross-browser standardization.

### Recommendations
- Actionable Advice: Extension teams should implement explicit try-catch blocks around chrome.debugger.attach() calls to surface policy rejections gracefully rather than hanging. Wherever feasible, developers should migrate CDP-dependent features to high-level APIs like chrome.scripting that support granular origin permissions.
- Shipping enabled by default in Chrome 155. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.
- Verified community discussion on Twitter / X: "chrome.debugger policy enforcement rolled back 🔄  Chrome 155–159: host + screenshot restrictions disabled by default (N" (0 points, 0 comments).

## Community Discussions & Social Pulse

- 🐦 **Twitter / X:** [chrome.debugger policy enforcement rolled back 🔄  Chrome 155–159: host + screenshot restrictions disabled by default (N](https://twitter.com/cwspycom/status/2121220716284543028) — *by @cwspycom, 0 likes/RTs, 0 replies*

## 📰 Ecosystem Blogs & Articles

- [Stricter enterprise policy enforcement for chrome.debugger in Chrome 155  \|  Chrome for Developers](https://developer.chrome.com/blog/debugger-enterprise-policy-restrictions) *(developer.chrome.com)*
  > Stricter enterprise policy enforcement for chrome.debugger in Chrome 155 \| Chrome for Developers Skip to main content / English Deutsch Español – América Latina Français Indonesia Italiano Nederlands Polski Português – Brasil Tiếng Việt Türkçe Русс...
- [Chrome reverts a debugger policy that broke enterprise extensions · Azeem Hassni](https://azeemhassni.com/blog/wire-chrome-debugger-enterprise-policy-rollback) *(azeemhassni.com)*
  > Chrome reverts a debugger policy that broke enterprise extensions · Azeem Hassni Skip to content Home Shopify Plus The Wire Blog Get in touch Chrome reverts a debugger policy that broke enterprise extensions A Chrome 155 enterprise policy change made...
- [Chrome 155 Debugger Restrictions: Enterprise Policies & Automation Fixes](https://extpower.dev/blog/chrome-155-debugger-enterprise-extension-policy) *(extpower.dev)*
  > \*\*Ecosystem Commentary & Community Reactions (e.g., \*Azeem Hassni's Blog\*, \*EXTPOWER\*, and GitHub Discussions)\*\*
- [Google rolls back strict Chrome 155 extension restrictions following feedback](https://piunikaweb.com/2026/11/05/google-rolls-back-chrome-155-extension-debugger-policy) *(piunikaweb.com · 2026-11-05T08:23:30)*
  > Google has rolled back a disruptive Chrome 155 policy that broke enterprise extensions using the debugger API. Here is what changed and how to get the fix.
- [Stricter enterprise policy enforcement for chrome.debugger in Chrome 155  \|  Chrome for Developers](https://developer.chrome.com/blog/debugger-enterprise-policy-restrictions?hl=en) *(developer.chrome.com · 2026-09-07T21:16:38)*
  > // Promise-based (Manifest V3) try { await chrome.debugger.attach({ tabId }, &quot;1.3&quot;); } catch (error) { if (error.message.includes(&quot;Host access is restricted by policy&quot;)) { console.warn(&quot;Debugger attach blocked: Extension has ...
- [chrome.debugger  \|  API  \|  Chrome for Developers](https://developer.chrome.google.cn/docs/extensions/reference/api/debugger) *(developer.chrome.google.cn)*
  > Host restrictions: If enterprise policy ExtensionSettings configures blocked hosts (runtime\_blocked\_hosts) for an extension, chrome.debugger.attach() is blocked on all targets with the error &quot;Host access is restricted by policy.&quot; (even if i...
- [DisableScreenshots: Disable taking screenshots \| Chrome Enterprise](https://chromeenterprise.google/intl/en_uk/policies/disable-screenshots) *(chromeenterprise.google)*
  > &lt;strong&gt;Setting the policy to Disabled or not set allows screenshots&lt;/strong&gt;. As of Google Chrome version 154, enabling this policy also prevents extensions from attaching the debugger via &#x27;chrome.debugger...
- [Can you stop a browser extension from attaching a debugger](https://safeguard.sh/resources/blog/can-you-stop-a-browser-extension-attaching-a-debugger) *(safeguard.sh · 2026-10-19T05:45:47)*
  > The Chromium definition of ExtensionSettings says two relevant things: Per-extension entries may include blocked\_permissions, a list of permissions the extension is not allowed to use, and runtime\_blocked\_hosts, a list of URL patterns the extension c...

## 📚 Platform Documentation & Specifications

- [bug(browser-relay): Chromium 155 rejects every chrome.debugger.attach ("Host access is restricted by policy"); relay only reports a generic timeout · Issue #16748 · can1357/oh-my-pi · GitHub](https://github.com/can1357/oh-my-pi/issues/16748) *(github.com)*
- [Claude in Chrome: all debugger tools fail with "Host access is restricted by policy" in Comet 155 (Chrome 156 unaffected) · Issue #103981 · anthropics/claude-code · GitHub](https://github.com/anthropics/claude-code/issues/103981) *(github.com)*
- [Chrome/Edge 155: non-empty runtime\_blocked\_hosts now blocks chrome.debugger on every site · Issue #3 · drpwchen/kimi-webbridge-lockdown · GitHub](https://github.com/drpwchen/kimi-webbridge-lockdown/issues/3) *(github.com)*
- [Windows / Comet: existing tabs are listed but binding fails with 'Host access is restricted by policy' (26.1021.31345) · Issue #57230 · openai/codex · GitHub](https://github.com/openai/codex/issues/57230) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 51 result(s) found across 10 planned queries — **11 verified relevant**
  - `"chromestatus.com/feature/5072259281715200" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"Host and screenshot restrictions for chrome.debugger API" API` — *Core feature API query* (3 returned)
  - `"Host and screenshot restrictions for chrome.debugger API" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"chrome.debugger" OR "chrome.debugger.attach()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Host and screenshot restrictions for chrome.debugger API" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Host and screenshot restrictions for chrome.debugger API" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `chrome.debugger api enterprise policy restrictions error handling` — *Finds guides and blog posts detailing how to handle host access and screenshot restrictions when using chrome.debugger in managed environments.* (8 returned)
  - `chrome.debugger.attach error "Host access is restricted by policy" OR "Screenshot capture is restricted by policy"` — *Searches for real-world JavaScript code examples, error handling patterns, and WebIDL API usage for chrome.debugger attach rejections.* (8 returned)
  - `chrome debugger enterprise policy rollback chrome developer blog` — *Discovers official announcements, ecosystem sentiment, and developer reactions to the feature update and subsequent rollback.* (8 returned)
  - `chrome.debugger extension policy ExtensionSettings DisableScreenshots` — *Locates community discussions and documentation references regarding enterprise policies impacting extension debugging permissions.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 5 result(s) found — **4 verified relevant**
- **Twitter / X API v2:** *found 8 tweet(s)*
- **Tweets found by web search:** 5 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 8 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ○ Not available
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5072259281715200)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5072259281715200)
- [Chromium Tracking Bug](https://g-issues.chromium.org/issues/533240995)
