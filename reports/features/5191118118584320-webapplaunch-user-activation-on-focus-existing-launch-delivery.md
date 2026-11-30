# WebAppLaunch: user activation on focus-existing launch delivery

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Grants transient user activation to an installed web app's existing window when a launch is delivered into it through the launch\_handler "focus-existing" client mode. Today the launchQueue consumer runs without activation even though the user clicked a link, shortcut, file, or share that caused the launch, so the page cannot call activation-gated APIs such as window.open() or requestFullscreen() in response. With activation granted at delivery, apps that use focus-existing to avoid duplicate windows can still open a separate window when the launched URL belongs to a different document or workspace, in the same way a click on a Notification created by the page already activates that page.

### Motivation

launch\_handler "focus-existing" routes every launch into the most recently used app window and delivers LaunchParams with no user activation, so the launchQueue consumer cannot open a window for a launch that belongs to a different document or workspace, nor call other activation-gated APIs. Each launch is one user action outside the app. Precedent: a click on a Notification created by the page activates that page; notificationclick grants a service worker window interaction. Developer report: https://github.com/WICG/manifest-incubations/issues/141

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 160 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** This feature grants transient user activation to an installed PWA's existing window when a launch is delivered via the \`focus-existing\` client mode of the Web App Launch Handler API. Introduced in Chrome 160, it resolves a major developer limitation where \`launchQueue\` consumers were unable to invoke activation-gated APIs like \`window.open()\` or \`requestFullscreen()\`. While Chromium continues to enhance its desktop PWA capabilities, the feature remains exclusive to Chromium as non-Chromium engines have not adopted the underlying Launch Handler spec.

### Recommendations
- Actionable Advice: PWA development teams utilizing \`launch\_handler: { "client\_mode": "focus-existing" }\` should leverage this capability progressively to call activation-gated APIs when handling incoming launch parameters. For non-Chromium environments lacking Launch Handler support, teams must maintain fallback single-window navigation patterns or UI prompts.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery) *(chrome-platform-showcase.com)*
  > \*\*WebAppLaunch: user activation on focus-existing launch delivery\*\* addresses a key limitation in Progressive Web App (PWA) launch handling Because the consumer script ran without user activation, developers could not invoke activation-gated APIs—suc...
- [Launch Handler API  \|  Web Platform  \|  Chrome for Developers](https://developer.chrome.com/docs/web-platform/launch-handler) *(developer.chrome.com)*
  > When a PWA configures its Web App Manifest with \`"launch\_handler": { "client\_mode": "focus-existing" }\`, any incoming launch (triggered by a file open, protocol link, OS shortcut, or share action) routes to the PWA’s already open window rather than s...
- [netlify.app](https://mdn2.netlify.app/en-us/docs/glossary/transient_activation) *(mdn2.netlify.app)*
  > \*\*Source:\*\* \*MDN Web Docs (Transient Activation & Launch Handler API)\* \*\*Key Takeaway:\*\* MDN documentation frames transient activation as a critical security window mechanism designed to prevent malicious background popups while allowing legitimate u...
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Chromestatus W...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the launch\_handler &quot;focus-existing&quot; client mode&lt;/strong&gt;. Today the launchQueue consumer runs without activat...
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the launch\_handler &quot;focus-existing&quot; client mode&lt;/strong&gt;. Today the launchQueue consumer runs without activat...
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the launch\_handler &quot;focus-existing&quot; client mode&lt;/strong&gt;.
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery · Contact emails dmu...@google.com Explainer https://github.com/WICG/web-app-launch/blob/main/unread, Web-Facing Change PSA: WebAppLaunch: user activation on focus...

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Chro...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [mozilla.org](https://developer.mozilla.org/en-US/docs/Glossary/Transient_activation) *(developer.mozilla.org)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*
- [Give launch queue consumer a user activation effect when user opens a file or a shortcut · Issue #141 · WICG/manifest-incubations · GitHub](https://github.com/WICG/manifest-incubations/issues/141) *(github.com)*
- [sw\_launch\_event: add the multiple-but-limited windows use case by dmurph · Pull Request #100 · WICG/web-app-launch · GitHub](https://github.com/WICG/web-app-launch/pull/100) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 58 result(s) found across 12 planned queries — **12 verified relevant**
  - `"chromestatus.com/feature/5191118118584320" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/WICG/web-app-launch/blob/main/launch_handler.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"wicg.github.io/web-app-launch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" API` — *Core feature API query* (7 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"launch_handler" "focus-existing" "user activation"` — *Find tutorials and articles discussing how focus-existing mode grants user activation for PWA launch handling.* (8 returned)
  - `"launchQueue.setConsumer" "focus-existing" "requestFullscreen" OR "window.open"` — *Search for code examples calling activation-gated APIs inside launchQueue handlers.* (8 returned)
  - `site:github.com/WICG/web-app-launch "focus-existing" "user activation"` — *Locate specification discussions and GitHub issues about transient user activation for launch\_handler.* (0 returned)
  - `"launch_handler" "focus-existing" Chromium OR Chrome OR Edge "user activation"` — *Track browser vendor intent-to-ship posts, release notes, and browser support for WebAppLaunch activation.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 7 result(s) found — **5 verified relevant**
- **Twitter / X API v2:** *found 1 tweet(s)*
- **Tweets found by web search:** 4 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 1 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "app-launch-handler", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "app-launch-handler" has no test results*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 7 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5191118118584320)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5191118118584320)
- [Specification](https://wicg.github.io/web-app-launch/#dfn-prepare-an-application-context)
- [Chromium Tracking Bug](https://crbug.com/583976233)
