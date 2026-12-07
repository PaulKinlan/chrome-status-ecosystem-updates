# WebAppLaunch: user activation on focus-existing launch delivery

> **Report Week:** 2026-W50 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

Grants transient user activation to an installed web app's existing window when a launch is delivered into it through the launch\_handler "focus-existing" client mode. Today the launchQueue consumer runs without activation even though the user clicked a link, shortcut, file, or share that caused the launch, so the page cannot call activation-gated APIs such as window.open() or requestFullscreen() in response. With activation granted at delivery, apps that use focus-existing to avoid duplicate windows can still open a separate window when the launched URL belongs to a different document or workspace, in the same way a click on a Notification created by the page already activates that page.

### Motivation

launch\_handler "focus-existing" routes every launch into the most recently used app window and delivers LaunchParams with no user activation, so the launchQueue consumer cannot open a window for a launch that belongs to a different document or workspace, nor call other activation-gated APIs. Each launch is one user action outside the app. Precedent: a click on a Notification created by the page activates that page; notificationclick grants a service worker window interaction. Developer report: https://github.com/WICG/manifest-incubations/issues/141

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 150 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Cautiously Optimistic
- **Executive Take:** Enabled by default in Chrome 160 across desktop and Android platforms, this feature grants transient user activation to an existing PWA window when focused via the Launch Handler API's focus-existing mode. This allows installed single-window and multi-document web applications to execute activation-gated APIs—such as window.open() or element.requestFullscreen()—directly inside the launchQueue consumer callback. While the change resolves long-standing functionality gaps for desktop-class web applications, engine adoption remains exclusive to Chromium.

### Recommendations
- Actionable Advice: PWA developers should embrace this pattern progressively by querying navigator.userActivation.isActive within launchQueue.setConsumer() before calling activation-gated methods. Applications should continue offering explicit fallback user interaction buttons for non-installed contexts or browsers without Launch Handler support.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`app-launch-handler`](https://webstatus.dev/features/app-launch-handler), shared with 1 other ChromeStatus feature*

- **Chrome usage:** 0.013% of page loads ([use counter](https://chromestatus.com/metrics/webfeature/timeline/popularity/309))

## 📰 Ecosystem Blogs & Articles

- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery/consumer-activation-probe) *(chrome-platform-showcase.com)*
  > \*\*Target Milestone:\*\* Enabled by default in Chrome 160 (across Windows, macOS, Linux, ChromeOS, and Android) \*\*Kill Switch:\*\* Can be toggled off via \`--disable-features=WebAppLaunchHandlerUserActivation\` for debugging or fallback testing
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery/launch-to-present) *(chrome-platform-showcase.com)*
  > This meant web apps were unable to call activation-gated browser APIs—such as \`window.open()\` (blocked as a popup), \`element.requestFullscreen()\`, or clipboard access—in response to the launch event \*\*File Launchers:\*\* Media players or presentation a...
- [chrome-platform-showcase.com](https://chrome-platform-showcase.com/v160/webapplaunch-user-activation-on-focus-existing-launch-delivery/conformance) *(chrome-platform-showcase.com)*
  > With this update, transient user activation is automatically granted directly inside the \`launchQueue.setConsumer()\` callback upon delivery \*\*Behavior Details:\*\* Transient activation (\`navigator.userActivation.isActive = true\`) is only granted to exi...
- [chromestatus.com](https://chromestatus.com/feature/5191118118584320/activity) *(chromestatus.com)*
  > Developer guides emphasize checking \`navigator.userActivation.isActive\` inside \`launchQueue.setConsumer()\` to cleanly execute user-gated actions
- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Chromestatus W...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)*
  > Chromium Sign in
- [Chrome 160 Release Notes - Chrome Platform Status](https://chromestatus.com/release-notes/160) *(chromestatus.com)*
  > Grants transient &lt;strong&gt;user activation&lt;/strong&gt; to an installed web app&#x27;s existing window when a &lt;strong&gt;launch is delivered&lt;/strong&gt; into it through the launch\_handler…
- [Chrome Release 160](https://chromestatuslite.com) *(chromestatuslite.com)*
  > Grants transient &lt;strong&gt;user activation&lt;/strong&gt; to an installed web app&#x27;s existing window when a &lt;strong&gt;launch is delivered&lt;/strong&gt; into it through the launch\_handler &quot;focus-existing&quot; client mode.
- [Chrome 160 demos — Chrome Platform Showcase](https://chrome-platform-showcase.com/v160) *(chrome-platform-showcase.com)*
  > WebAppLaunch: user activation on focus-existing launch delivery &lt;strong&gt;Grants transient user activation to an installed web app&#x27;s existing window when a launch is delivered into it through the&lt;/strong&gt;…
- [blink-dev - Google Groups](https://groups.google.com/a/chromium.org/g/blink-dev) *(groups.google.com)*
  > Nov 11 · Web-Facing Change PSA: &lt;strong&gt;WebAppLaunch: user activation on focus-existing launch delivery&lt;/strong&gt; · Blink is the rendering engine used by Chromium.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [\[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery](http://www.mail-archive.com/blink-dev@chromium.org/msg18005.html) *(mail-archive.com)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Skip to site navigation (Press enter) \[blink-dev\] Web-Facing Change PSA: WebAppLaunch: user activation on focus-existing launch delivery Chro...
- [\[PWA\] Grant transient user activation when LaunchParams are delivered to an existing client (focus-existing launch handler) \[583976233\] - Chromium](https://issues.chromium.org/issues/583976233) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5191118118584320`)*
  > Chromium Sign in

## 📚 Platform Documentation & Specifications

- [github.com](https://github.com/WICG/web-app-launch/issues/99) *(github.com)*
- [github.com](https://github.com/WICG/web-app-launch/issues/104) *(github.com)*
- [Weekly hardening 2026-11-22: coverage sweep of the "demo pending" features by PaulKinlan · Pull Request #30 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/30) *(github.com)*
- [Weekly hardening 2026-11-15: pending-feature builds, v153 critiques, v149 goal-setting fixes by PaulKinlan · Pull Request #29 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/29) *(github.com)*
- [Combine the six open weekly hardening PRs into one, and stop routines rebuilding the same features by PaulKinlan · Pull Request #31 · PaulKinlan/chrome-platform-showcase · GitHub](https://github.com/PaulKinlan/chrome-platform-showcase/pull/31) *(github.com)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 62 result(s) found across 12 planned queries — **9 verified relevant**
  - `"chromestatus.com/feature/5191118118584320" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (2 returned)
  - `"github.com/WICG/web-app-launch/blob/main/launch_handler.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (7 returned)
  - `"wicg.github.io/web-app-launch" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" API` — *Core feature API query* (7 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"window.open" OR "github.com" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebAppLaunch: user activation on focus-existing launch delivery" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"launch_handler" "focus-existing" PWA guide OR tutorial` — *Finds tutorials and developer guides covering PWA launch handling with focus-existing mode.* (7 returned)
  - `"launchQueue.setConsumer" "focus-existing" "LaunchParams"` — *Searches for real-world JavaScript code snippets using launchQueue and launch\_handler.* (8 returned)
  - `"focus-existing" "user activation" "launch_handler" site:chromestatus.com OR "intent to ship"` — *Tracks browser implementation status and intent to ship for transient user activation on focus-existing launch.* (2 returned)
  - `site:github.com/WICG "launch_handler" "focus-existing" "user activation"` — *Discovers standard specification discussions and issue threads about user activation in web-app-launch.* (0 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **6 verified relevant**
- **Twitter / X API v2:** *HTTP 402*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **0 verified relevant**
- **web-features mapping:** *group "app-launch-handler", shared with 1 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "app-launch-handler" has no test results*
- **Sources cited by the AI synthesis:** 4 result(s) found — **4 verified relevant**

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
