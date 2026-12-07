# Permissions Policy: focus-without-user-activation

> **Report Week:** 2026-W50 | **Milestone:** Chrome 158 | **Category:** Enabled by default

## Overview

Gives embedders control over programmatic focus from embedded content via the \`focus-without-user-activation\` permissions policy. When the policy is denied for the initiating frame, programmatic focus changes (from \`element.focus()\`, \`autofocus\`, \`window.focus()\`, and the focusing steps for dialogs and popovers) are blocked unless that frame has transient user activation or focus is already within its subtree. This does not prevent dialogs or popovers from opening. User-initiated focus such as clicking or tabbing is never affected. Chromium's existing restriction on autofocus in cross-origin iframes is unchanged: the policy can further restrict autofocus, but allowing it does not enable autofocus in a cross-origin frame.  The policy can be set via a \`Permissions-Policy\` HTTP response header or the iframe \`allow\` attribute. Focus delegation is supported: a parent frame that has focus can programmatically pass focus to a child iframe, even if the child has the policy denied, and once a frame has focus it can move focus within its own subtree.

### Motivation

Embedded third-party content such as ads, widgets, and iframes can programmatically steal input focus from the top-level page without any user interaction, silently redirecting keystrokes and creating security and accessibility problems. This was originally reported by engineers working on advertising security for large publishers.  Today developers have no reliable way to prevent it: the sandbox attribute disables JavaScript entirely, breaking most embedded content, and JavaScript focus-reclaiming hacks using blur listeners or polling are unreliable, cause visible focus flickering, and do not scale across multiple iframes. This policy provides fine-grained, declarative control over programmatic focus from embedded content.

## Ecosystem Status

- **Momentum:** Emerging (+20 points since 2026-11-09; footprint 415 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Positive
- **Executive Take:** The \`focus-without-user-activation\` Permissions Policy provides embedders with declarative control to prevent embedded content from programmatically stealing input focus without explicit user interaction. Enabled by default in Chromium-based browsers starting with Chrome 158 and Edge 158, the feature mitigates serious security risks like keystroke hijacking while eliminating screen reader accessibility disruptions. Although Chromium is the only shipping engine today, WebKit has formally supported the spec and Mozilla is actively evaluating it without objections.

### Recommendations
- Actionable Advice: Web development teams should implement \`Permissions-Policy: focus-without-user-activation=()\` HTTP response headers or iframe \`allow\` attributes immediately on pages hosting third-party widgets and advertising embeds. Because unrecognized Permissions Policy directives are safely ignored by non-supporting browsers like Firefox and Safari, this serves as an instant, zero-risk progressive security enhancement.
- Shipping enabled by default in Chrome 158. Developers can begin adopting in production with progressive feature detection.
- Standards Activity (WebKit): Latest discussion from @aprotyas: "Given our supportive position, there's now a bug tracking the WebKit implementation for \`focus-without-user-activation\`: https://bugs.webkit.org/show\_..."
- Standards Activity (Mozilla): Latest discussion from @ffiori: "cc @smaug---- @zcorpan..."
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Standards Positions

- **WebKit:** [\`focus-without-user-activation\` feature policy](https://github.com/WebKit/standards-positions/issues/406) [closed]
- **Mozilla:** [\`focus-without-user-activation\` feature policy](https://github.com/mozilla/standards-positions/issues/1080) [open]
- **W3C TAG:** ['focus-without-user-activation' permissions policy](https://github.com/w3ctag/design-reviews/issues/1066) [closed]

## 📰 Ecosystem Blogs & Articles

- [trade-assistance.com](https://trade-assistance.com/blog/focus-without-user-activation-permissions-policy-chrome-158) *(trade-assistance.com)*
  > Historically, third-party embeds could execute JavaScript calls like \`element.focus()\`, \`window.focus()\`, or use \`autofocus\` to steal keyboard focus away from the top-level host page without any user interaction Existing workarounds were either overl...
- [caniuse.com](https://caniuse.com/wf-focus-without-user-activation) *(caniuse.com)*
  > \*\*Status:\*\* Shipped in Chromium-based browsers starting with \*\*Chrome 158\*\* and \*\*Microsoft Edge 158\*\*
- [google.com](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig/m/WSWz-Iv5AgAJ) *(groups.google.com)*
  > \*\*WebKit / Safari:\*\* WebKit standard position issue expressed positive support for the policy \*\*Gecko / Firefox:\*\* Mozilla standards positioning remains under discussion with no blocker raised
- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus Wed, 08 Apr 2026 16:33:18 -0700...
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Experiment: P...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Mon, ...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17808.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Tue, 20 Oct 2026 ...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17811.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Wed, 21 Oct 2026 06:09:59 -0700 I th...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](https://www.mail-archive.com/blink-dev@chromium.org/msg16301.html) *(mail-archive.com)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Mike Taylor Thu, 09 Apr 2026 07:28:0...
- [\[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17736.html) *(mail-archive.com)*
  > \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Wed, 14 Oct 2026 22:57:23...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17701.html) *(mail-archive.com)*
  > &lt;strong&gt;Gives embedders control over programmatic focus from embedded content via&lt;/strong&gt; · the focus-without-user-activation permissions policy. When the policy is
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16442.html) *(mail-archive.com)*
  > No concerns - good luck on the trial! On 5/4/26 1:38 p.m., &#x27;Fernando Fiori&#x27; via blink-dev wrote: · Google Groups &quot;blink-dev&quot; group.
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17777.html) *(mail-archive.com)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;Permissions Policy&lt;/strong&gt;: &lt;strong&gt;focus-without-user-activation&lt;/strong&gt; · Alex Russell Mon, 19 Oct 2026 11:17:45 -0700 · LGTM1, pending…
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17793.html) *(mail-archive.com)*
  > &lt;strong&gt;Gives embedders control over programmatic focus from embedded content&lt;/strong&gt; · via the focus-without-user-activation permissions policy. When the policy
- [Microsoft Edge 158 web platform release notes (Nov. 19, 2026) - Microsoft Edge Developer documentation \| Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158) *(learn.microsoft.com · 2026-11-18T08:58:00)*
  > The &lt;strong&gt;focus-without-user-activation permissions policy&lt;/strong&gt; gives you control over programmatic focus changes that are made by a web page that&#x27;s…
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17796.html) *(mail-archive.com)*
  > &lt;strong&gt;activation or focus is already within its subtree&lt;/strong&gt;. This does not prevent · &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \*Initial public proposal\* ... addressed &gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt; \*Origin Trial Name\* &gt;&gt;&gt;&g...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17742.html) *(mail-archive.com)*
  > &lt;strong&gt;Microsoft Teams has already adopted the focus-without-user-activation&lt;/strong&gt; &lt;strong&gt;permissions policy and rolled it out in public preview&lt;/strong&gt;. They&#x27;re expected to
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17810.html) *(mail-archive.com)*
  > &lt;strong&gt;Microsoft Teams has rolled out the policy in public&lt;/strong&gt; preview and · plans to enable it by default once it ships.
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17798.html) *(mail-archive.com)*
  > &lt;strong&gt;Microsoft Teams has rolled out the policy&lt;/strong&gt; in &lt;strong&gt;public preview and plans to enable it by default&lt;/strong&gt; once it ships.
- [Chrome 148 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-148-beta) *(developer.chrome.com · 2026-04-08T00:00:00)*
  > &lt;strong&gt;You can set the policy through a Permissions-Policy HTTP response header or the iframe allow attribute&lt;/strong&gt;. Focus delegation is supported.
- [Web Security  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/security) *(developer.chrome.com · 2026-11-08T00:00:00)*
  > DO: Disable unused browser features ... Fields &lt;strong&gt;syntax&lt;/strong&gt;. DO: Disable &lt;strong&gt;focus-without-user-activation&lt;/strong&gt; for third-party iframes to prevent focus stealing.
- [Chrome 158 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/158) *(chromestatus.com · 2026-11-17T00:00:00)*
  > The policy can be &lt;strong&gt;set via a Permissions-Policy HTTP response header or the iframe allow attribute&lt;/strong&gt;.
- [Chrome 149 beta  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/chrome-149-beta) *(developer.chrome.com · 2026-05-06T00:00:00)*
  > The policy can be set using a &lt;strong&gt;Permissions-Policy&lt;/strong&gt; HTTP response header or the &lt;strong&gt;iframe allow&lt;/strong&gt; attribute.
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17840.html) *(mail-archive.com)*
  > Link to entry on the Chrome Platform Status &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &gt;&gt;&gt;&gt;&gt;&gt;&gt;&gt; &lt;strong&gt;https://chromestatus.com/feature/5179186249465856?gate=4630319955705856&lt;/strong&gt; &gt;&gt;&gt;&gt;&g...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17755.html) *(mail-archive.com)*
  > https://&lt;strong&gt;chromestatus&lt;/strong&gt;.com/metrics/feature/timeline/popularity/5873 · Please list open issues (e.g. links ...m/whatwg/html/pull/11519 &gt;&gt; &gt;&gt; \*Link to entry on the &lt;strong&gt;Chrome&lt;/strong&gt; Platform Status\* &gt;&gt;…

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16291.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Chromestatus Wed, 08 Apr 2026 16:3...
- [Intent to Experiment: Permissions Policy: focus-without-user-activation](https://groups.google.com/a/chromium.org/g/blink-dev/c/GLmp1IrJ4Ig) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Intent to Experiment: Permissions Policy: focus-without-user-activation Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Exp...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16441.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink...
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com · 2026-11-18T08:26:58)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Source: chrome 158.0.8127.36 &lt;strong&gt;(https://chromestatus.com/feature/5179186249465856)&lt;/strong&gt;
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com · 2026-08-14T17:31:47)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance settings You signed in with another tab or window. R...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17808.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Tue, 20...
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17811.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Mike Taylor Wed, 21 Oct 2026 06:09:59 ...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](https://www.mail-archive.com/blink-dev@chromium.org/msg16301.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5179186249465856`)*
  > Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation Mike Taylor Thu, 09 Apr 20...
- [\[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17736.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation Skip to site navigation (Press enter) \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation 'Fernando Fiori' via blink-dev Wed, 14 Oct 202...
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17701.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > &lt;strong&gt;Gives embedders control over programmatic focus from embedded content via&lt;/strong&gt; · the focus-without-user-activation permissions policy. When the policy is
- [Re: \[blink-dev\] Intent to Experiment: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg16442.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > No concerns - good luck on the trial! On 5/4/26 1:38 p.m., &#x27;Fernando Fiori&#x27; via blink-dev wrote: · Google Groups &quot;blink-dev&quot; group.
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17777.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > Skip to site navigation (Press enter) · Re: \[blink-dev\] Intent to Ship: &lt;strong&gt;Permissions Policy&lt;/strong&gt;: &lt;strong&gt;focus-without-user-activation&lt;/strong&gt; · Alex Russell Mon, 19 Oct 2026 11:17:45 -0700 · LGTM1, pending…
- [Re: \[blink-dev\] Intent to Ship: Permissions Policy: focus-without-user-activation](http://www.mail-archive.com/blink-dev@chromium.org/msg17793.html) *(mail-archive.com)* *(Cites: `https://github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md`)*
  > &lt;strong&gt;Gives embedders control over programmatic focus from embedded content&lt;/strong&gt; · via the focus-without-user-activation permissions policy. When the policy

## 📚 Platform Documentation & Specifications

- [webappsec-permissions-policy/policies/focus-without-user-activation.md at main · w3c/webappsec-permissions-policy · GitHub](https://github.com/w3c/webappsec-permissions-policy/blob/main/policies/focus-without-user-activation.md) *(github.com)*
- [Permissions Policy - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy) *(developer.mozilla.org)*
- [\`focus-without-user-activation\` feature policy · Issue #406 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/406) *(github.com)*
- [github.com](https://github.com/mozilla/standards-positions/issues/1080) *(github.com)*
- [fill\_input/press\_key on Chrome 158+: retry blocked focus by delegation, name the focus policy · Issue #165 · raultov/browser-control-mcp · GitHub](https://github.com/raultov/browser-control-mcp/issues/165) *(github.com)*
- [Permissions Policy: focus-without-user-activation · Issue #1324 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1324) *(github.com)*
- [Remove focus-without-user-activation from the security guide by rviscomi · Pull Request #3652 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/pull/3652) *(github.com)*
- [\[focus-without-user-activation\] Clarify focus behavior across browsing contexts when policy is denied · Issue #11839 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/11839) *(github.com)*
- [\[focus-without-user-activation\] Base permission on the initiating document by ffiori · Pull Request #11519 · whatwg/html · GitHub](https://github.com/whatwg/html/pull/11519) *(github.com)*
- [Add focus-without-user-activation permissions policy · Issue #4487 · web-platform-dx/web-features · GitHub](https://github.com/web-platform-dx/web-features/issues/4487) *(github.com)*
- [feature-policy/policies/focus-without-user-activation.md at master · jpchase/feature-policy · GitHub](https://github.com/jpchase/feature-policy/blob/master/policies/focus-without-user-activation.md) *(github.com)*
- [\[focus-without-user-activation\] Parent frame should be able to focus a child with policy denied · Issue #12032 · whatwg/html · GitHub](https://github.com/whatwg/html/issues/12032) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 64 result(s) found across 12 planned queries — **33 verified relevant**
  - `"chromestatus.com/feature/5179186249465856" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/ffiori/webappsec-permissions-policy/blob/focus-without-user-activation-explainer/policies/focus-without-user-activation.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"html.spec.whatwg.org" -site:html.spec.whatwg.org` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" API` — *Core feature API query* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"focus-without-user-activation" OR "element.focus()" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Permissions Policy: focus-without-user-activation" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (3 returned)
  - `"focus-without-user-activation" "Permissions-Policy" tutorial OR guide` — *Find developer tutorials and guides explaining how to prevent iframe focus stealing using the focus-without-user-activation policy.* (8 returned)
  - `"focus-without-user-activation" iframe allow OR "Permissions-Policy" syntax` — *Search for Web API code snippets and header declaration syntax for focus-without-user-activation.* (8 returned)
  - `"focus-without-user-activation" "Intent to Ship" OR "Chrome Status" OR chromestatus` — *Track browser vendor implementation progress, standardization status, and shipping announcements.* (8 returned)
  - `"focus-without-user-activation" "focus stealing" OR iframe site:github.com` — *Discover developer discussions, security reports, and spec issues regarding programmatic focus prevention in iframes.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 10 result(s) found — **7 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 1 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 3 result(s) found — **3 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 7 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5179186249465856)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5179186249465856)
- [Specification](https://html.spec.whatwg.org/#focus-without-user-activation-feature)
- [Chromium Tracking Bug](https://crbug.com/40095111)
