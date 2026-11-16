# Local network access restrictions

> **Report Week:** 2026-W47 | **Milestone:** Chrome 156 | **Category:** Stepped rollout

## Overview

Chrome 142 restricted the ability to make requests to the user's local network, gated behind a permission prompt. A local network request is any request from a public website to a local IP address or loopback, or from a local website (for example, intranet) to loopback.   Gating the ability for websites to perform these requests behind a permission mitigates the risk of cross-site request forgery attacks against local network devices such as routers, and reduces the ability of sites to use these requests to fingerprint the user's local network.  This permission is restricted to secure contexts. If granted, the permissions additionally relax mixed content blocking for local network requests (since many local devices are not able to obtain publicly trusted TLS certificates for various reasons).  This work supersedes a prior effort called \[Private Network Access\](https://chromestatus.com/feature/5737414355058688), which used preflight requests to have local devices opt in. For more information on this feature, see \[Adapting your website for new Local Network Access restrictions in Chrome\](https://docs.google.com/document/d/1QQkqehw8umtAgz5z0um7THx-aoU251p705FbIQjDuGs/edit?usp=sharing).  Chrome 145 introduced more granular permissions for websites requesting access to a user's local network. The previous single \`local-network-access permission\` is being split into two distinct permissions:  \* \`local-network\`: Grants access to IP addresses in the local network space (for example, intranets, internal devices). \* \`loopback-network\`: Grants access to loopback IP addresses (for example, \`localhost\`, \`127.0.0.1\`).  The old \`local-network\` permission will remain as an alias, ensuring existing configurations and permissions policies continue to function as expected.   This change provides both users and Admins with more precise control over how websites interact with internal network resources. Current enterprise policies managing local network access will not be affected by this change.  Chrome 146 introduces two new enterprise policies for managing local network access restrictions:  \[LocalNetworkAccessIpAddressSpaceOverrides\](https://chromeenterprise.google/policies/#LocalNetworkAccessIpAddressSpaceOverrides) and  \[LocalNetworkAccessPermissionsPolicyDefaultEnabled\](https://chromeenterprise.google/policies/#LocalNetworkAccessPermissionsPolicyDefaultEnabled). These policies can be set using \[custom configurations\](https://support.google.com/chrome/a/answer/14749672).  Chrome 147 expands Local Network Access restrictions to include WebSocket and WebTransport connections.  In Chrome 156, the \[LocalNetworkAccessRestrictionsTemporaryOptOut\](https://chromeenterprise.google/policies/#LocalNetworkAccessRestrictionsTemporaryOptOut) policy will be removed.

### Motivation

Currently public websites can probe a user's local network, perform CSRF attacks against vulnerable local devices, and generally abuse the user's browser as a "confused deputy" that has access inside the user's local network or software on their local machine. Gating the ability for sites to make local network requests behind a permission prompt helps stop the exploitation of vulnerable devices and servers from the drive-by-web, and gives users control over which sites can probe their local network.

## Ecosystem Status

- **Momentum:** Quiet (0 points since 2026-10-19; footprint 625 points)
- **Standards Alignment:** Partial Multi-Engine Interest
- **Sentiment:** Mixed / Skeptical
- **Executive Take:** Local Network Access (LNA) restrictions prevent public websites from making unprompted cross-origin requests to private IP ranges and loopback addresses by gating them behind secure contexts (HTTPS) and explicit user permission prompts. Chromium browsers lead the rollout—shipping initial restrictions in Chrome 142 and splitting permissions into granular \`local-network\` and \`loopback-network\` tokens in Chrome 145—superseding the prior preflight-based Private Network Access (PNA) design. While LNA effectively mitigates drive-by cross-site request forgery (CSRF) and local network fingerprinting, cross-browser consensus on using permission prompts remains divided.

### Recommendations
- Actionable Advice: Development teams building applications that communicate with local services or hardware should immediately enforce HTTPS secure contexts, update headers to delegate \`local-network\` and \`loopback-network\` via Permissions-Policy, and design explicit UX guidance to assist users if permission is denied. Enterprise administrators should utilize local network access policy overrides and allowlists to prevent workflow disruptions across internal infrastructure.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## Web-features Group

*group-level data: web-features [`local-network-access`](https://webstatus.dev/features/local-network-access), shared with 7 other ChromeStatus features*

- Results of the web-features group `local-network-access` on [wpt.fyi](https://wpt.fyi/results?q=feature:local-network-access) (webstatus.dev has no pass rates for it)

## Packages & Polyfills

- [qz-lna](https://www.npmjs.com/package/qz-lna) `v0.1.3` — Helpers for Local Network Access restrictions

## 📰 Ecosystem Blogs & Articles

- [New permission prompt for Local Network Access  \|  Blog  \|  Chrome for Developers](https://developer.chrome.com/blog/local-network-access) *(developer.chrome.com)*
  > The \*\*Local Network Access (LNA)\*\* specification (formerly \*Private Network Access\* or \*PNA\*) represents a major security shift in web browsers By restricting public websites from making unprompted cross-origin requests to private IP ranges (\`192.168...
- [Chrome's Local Network Access (LNA) Permission Explained](https://blog.openreplay.com/chrome-local-network-access-lna-permission) *(blog.openreplay.com)*
  > By restricting public websites from making unprompted cross-origin requests to private IP ranges (\`192.168.x.x\`, \`10.x.x.x\`, \`.local\`) or loopback addresses (\`127.0.0.1\`, \`localhost\`), browsers effectively neutralize Cross-Site Request Forgery (CSRF)...
- [Local Network Access  \|  Modern Web Guidance  \|  Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access) *(developer.chrome.com)*
  > \*\*Chrome 145:\*\* Granularly split permissions into \`local-network\` (intranet/LAN IPs) and \`loopback-network\` (\`localhost\`/loopback) PNA relied on CORS preflight responses (\`Access-Control-Allow-Private-Network: true\`) sent by the local endpoint
- [stackoverflow.com](https://stackoverflow.com/questions/79819723/how-to-adapt-to-local-network-access-introduced-in-chrome-142) *(stackoverflow.com)*
  > \*\*Secure Context & Mixed Content:\*\* Outlines that LNA permission prompts can \*only\* be requested by secure contexts (HTTPS origins) Developer forum discussions on Reddit (\`r/webdev\`) and Stack Overflow highlight initial developer confusion around loc...
- [uillinois.edu](https://help.uillinois.edu/TDClient/37/uic/KB/Article/2993/How-do-I-edit-Google-Chrome-Local-Network-Access-Permissions) *(help.uillinois.edu)*
  > Details how the \`Permissions-Policy\` header allows top-level origins to delegate or restrict \`local-network\` and \`loopback-network\` permissions to embedded \`&lt;iframe&gt;\` elements Articles and security advisories from authentication vendors (Okta FastPas...
- [figma.com](https://forum.figma.com/ask-the-community-7/chrome-local-network-access-policy-will-make-plugins-published-within-the-organization-unavailable-46262) *(forum.figma.com)*
  > Details how the \`Permissions-Policy\` header allows top-level origins to delegate or restrict \`local-network\` and \`loopback-network\` permissions to embedded \`&lt;iframe&gt;\` elements Articles and security advisories from authentication vendors (Okta FastPas...
- [r/webdev on Reddit: I've never seen this before... What does it mean?](https://www.reddit.com/r/webdev/comments/1pu40e8/ive_never_seen_this_before_what_does_it_mean) *(reddit.com)*
  > Highlights DNS resolution nuances: if a domain name resolves to a local IP address space, Chrome intercepts the request \*after\* DNS lookup and prompts the user before sending payload data Developer forum discussions on Reddit (\`r/webdev\`) and Stack O...
- [okta.com](https://support.okta.com/help/s/article/configure-chrome-to-suppress-the-local-network-access-prompt-for-okta-fastpass?language=en_US) *(support.okta.com)*
  > Articles and security advisories from authentication vendors (Okta FastPass, Duo Desktop) and enterprise platforms (OneDrive Sync Client, Figma Plugins, Box Tools) discuss friction caused by Chrome 142+ Web-based sign-in flows that depend on communic...
- [patchmypc.com](https://patchmypc.com/blog/the-localnetworkaccessallowedforurls-policy-you-never-deployed) *(patchmypc.com)*
  > Articles and security advisories from authentication vendors (Okta FastPass, Duo Desktop) and enterprise platforms (OneDrive Sync Client, Figma Plugins, Box Tools) discuss friction caused by Chrome 142+
- [northwestern.edu](https://services.northwestern.edu/TDClient/30/Portal/KB/PrintArticle?ID=2819) *(services.northwestern.edu)*
  > Web-based sign-in flows that depend on communicating with a local desktop agent (e.g., \`127.0.0.1\`) began triggering unexpected prompt UI or getting blocked outright
- [chromeenterprise.google](https://chromeenterprise.google/policies/local-network-access-restrictions-temporary-opt-out) *(chromeenterprise.google)*
  > To prevent disruptions across enterprise fleets, IT administrators had to pre-configure Chrome/Edge Enterprise policies—specifically \`LocalNetworkAccessAllowedForUrls\` and \`LoopbackNetworkAllowedForUrls\`—to auto-grant permissions for trusted internal...
- [microsoft.com](https://learn.microsoft.com/en-us/ecdn/how-to/configure-local-network-access-policy) *(learn.microsoft.com)*
  > To prevent disruptions across enterprise fleets, IT administrators had to pre-configure Chrome/Edge Enterprise policies—specifically \`LocalNetworkAccessAllowedForUrls\` and \`LoopbackNetworkAllowedForUrls\`—to auto-grant permissions for trusted internal...
- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Lo...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Local network acces...
- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Developer Test...
- [\[☂️\] Permission-gated Local Network Access \[394009026\] - Chromium](https://issues.chromium.org/issues/394009026) *(issues.chromium.org)*
  > https://chromestatus.com/feature/5152728072060928 · &lt;strong&gt;Specific implementation work will be split up into child issues&lt;/strong&gt;. Mentioned issues (1) Links (7) Hide all · “ Proposal: http://shortn/\_hAgrHkcOwB ” · ct...@ #1 · “ Design doc: http:/...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Experiment: Loc...
- [Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate()](https://groups.google.com/a/chromium.org/g/blink-dev/c/8AK8V4fSZFU/m/rnM8z5EABQAJ) *(groups.google.com · 2026-02-19T06:59:28)*
  > Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate() Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Int...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype: Local Ne...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY) *(groups.google.com)*
  > Intent to Ship: Local network access restrictions Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Local network access restrictions 2,...
- [\[blink-dev\] Intent to Extend Experiment: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg15683.html) *(mail-archive.com)*
  > Explainer https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt; Specification https://wicg.github.io/local-network-access Design docs https://github.com/explainers-by-googlers/local-network-access https://docs.google.co...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14536.html) *(mail-archive.com)*
  > Best, Alex On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; Contact emails &gt; &gt; cth...@chromium.org &gt; &gt; Explainer &gt; &gt; https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt;...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14537.html) *(mail-archive.com)*
  > &gt; &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; &gt;&gt; Contact emails &gt;&gt; &gt;&gt; cth...@chromium.org &gt;&gt; &gt;&gt; Explainer &gt;&gt; &gt;&gt; https://&lt;strong&gt;githu...
- [Intent to Ship: Local Network Access allowing same-origin fetches to potentially trustworthy origins](https://groups.google.com/a/chromium.org/g/blink-dev/c/hMfzJiqb6d0) *(groups.google.com)*
  > https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt; · https://wicg.github.io/local-network-access/#secure-context-restriction
- [Local Network Access](https://wicg-github-io.translate.goog/local-network-access/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(wicg-github-io.translate.goog)*
  > This section lays out that implementers perform local network access checks after obtaining the connection but before continuing to perform the fetch using that connection. To address wicg/local-network-access issue #103 we will need to instead integ...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY/m/hk8YuZDWHgAJ) *(groups.google.com)*
  > https://github.com/WICG/local-network-access/blob/main/explainer.md · https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt;
- [Adapting your website for new Local Network Access restrictions in Microsoft Edge \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/ms-edge-local-network-access) *(learn.microsoft.com)*
  > When requesting a permission, it ... you use it for. The Permissions API &lt;strong&gt;allows you to query whether a user granted (or denied) a given permission, and thus customize your UI accordingly&lt;/strong&gt;....
- [Preparing Your Web App for Chrome's Local-Network-Access Policies \| Paul Serban](https://blog.paulserban.eu/post/preparing-your-web-app-for-chromes-local-network-access-policies) *(blog.paulserban.eu · 2026-02-28T00:00:00)*
  > Added the following headers to the IoT device&#x27;s API server responses: Access-Control-Allow-Origin: https://iot-dashboard.example.com Access-Control-Allow-Private-Network: true ... Enhanced UI messaging to guide users to grant permissions if prom...
- [Chrome's Local Network Access: What It Breaks and How to Fix It \| Steele O'Brien Consulting](https://steeleobrienconsulting.com/blog/chrome-local-network-access) *(steeleobrienconsulting.com · 2026-03-01T00:00:00)*
  > Even the LocalNetworkAccessAllowedForUrls enterprise policy has a critical limitation here: browser policies cannot override iframe sandbox restrictions. Even if the parent origin is whitelisted, nested iframes remain blocked unless the parent frame ...
- [Browser Local Network Access (LNA) Permission Guide](https://nhimg.org/browser-local-network-access-guide) *(nhimg.org · 2026-11-11T17:00:14)*
  > This guide explains what the permission covers, how it replaced the earlier Private Network Access preflight design, what breaks when it is enforced, and how to manage it with Chrome and Edge enterprise policies.
- [How to Debug Blocked Requests: Local-Network-Access in Chrome \| Paul Serban](https://blog.paulserban.eu/post/how-to-debug-blocked-requests-local-network-access-in-chrome) *(blog.paulserban.eu · 2026-02-13T00:00:00)*
  > We&#x27;ll also provide code examples, step-by-step techniques, and actionable insights. Local-Network-Access restrictions &lt;strong&gt;protect users from unauthorized access to their local devices&lt;/strong&gt; (like routers, IoT devices, and local servers).
- [Best Practices for Configuring Local Network Permissions in Chrome \| Paul Serban](https://blog.paulserban.eu/post/best-practices-for-configuring-local-network-permissions-in-chrome) *(blog.paulserban.eu · 2026-09-04T15:45:32)*
  > Moreover, nested iframes require properly delegated permissions. Without the &lt;strong&gt;allow=&quot;local-network-access&quot; attribute, any embedded iframes attempting local network access will be blocked by Chrome, even if the top-level page has perm...
- [Chrome's Local-Network-Access: Troubleshooting and Best Practices \| Paul Serban](https://blog.paulserban.eu/post/chromes-local-network-access-troubleshooting-and-best-practices) *(blog.paulserban.eu · 2026-09-04T15:45:32)*
  > Chrome v142 and beyond have introduced new restrictions under the local-network-access (LNA) umbrella, aiming to enhance user privacy and restrict unauthorized access to local network resources. While well-intentioned, these changes present a unique ...
- [Allow detection of permissions for Local Network Access from JS \[438135963\] - Chromium](https://issues.chromium.org/issues/438135963) *(issues.chromium.org · 2025-08-12T00:00:00)*
  > The entire feature, including the new permission type, is still behind the feature flag LocalNetworkAccessChecks -- you can enable it in chrome://flags/#local-network-access-check (setting it to &quot;Enabled (Blocking)&quot; will get you the behavio...
- [Local Network Access iFrame Restrictions Causing Development Problems - Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/5646980/local-network-access-iframe-restrictions-causing-d) *(learn.microsoft.com · 2025-12-04T00:00:00)*
  > &lt;strong&gt;With the release of Chrome v143 and Edge v143, Local Network Access restrictions have been implemented&lt;/strong&gt;. Due to this, our Teams app development has been halted as it now throws CORS errors in the dev environment.
- [Look for and connect to any device on your local network Chrome](https://www.thewindowsclub.com/website-wants-to-connect-device-on-local-network) *(thewindowsclub.com · 2026-01-22T15:19:53)*
  > This new permission prompt, named Local network access, was introduced in Chrome version 138 and Edge v 144. Private network access is a security feature in Chrome or Edge that helps protect users’ local networks.
- [Chrome Local Network Access Prompt: Localhost Dev Fixes \| InstaTunnel](https://instatunnel.my/blog/chromes-local-network-access-prompt-what-breaks-for-localhost-dev-and-when-a-tunnel-is-the-wrong-fix) *(instatunnel.my · 2026-10-31T04:52:44)*
  > The permission prompt reads “Look for and connect to any device on your local network.” · Sources: Chrome’s guidance tracker entry, Chrome’s developer blog, Chrome Geek’s Chrome 156 coverage. The rule of thumb is a less-private origin calling a more-...
- [Chrome 156 Blocks Local Network? How to Grant Access (2026)](https://www.superchargebrowser.com/library/chrome-156-local-network-access) *(superchargebrowser.com · 2026-09-25T00:00:00)*
  > Yes. Set LocalNetworkAccessAllowedForUrls (with the matching block lists) as a custom configuration until these policies ship in the main Admin Console UI. &lt;strong&gt;Use LocalNetworkAccessIpAddressSpaceOverrides if a CG-NAT range is wrongly triggering ...
- [Explore New Chrome Enterprise Browser, Core, Premium Features](https://chromeenterprise.google/intl/en_us/resources/release-notes/?ver=156) *(chromeenterprise.google)*
  > Chrome 146 introduces two new enterprise policies for managing local network access restrictions: LocalNetworkAccessIpAddressSpaceOverrides and LocalNetworkAccessPermissionsPolicyDefaultEnabled.
- [Microsoft Edge Browser Policy Documentation LocalNetworkAccessIpAddressSpaceOverrides \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/localnetworkaccessipaddressspaceoverrides) *(learn.microsoft.com · 2026-09-11T00:00:00)*
  > Preference Key name: LocalNetworkAccessIpAddressSpaceOverrides
- [Chrome 156 Removes Your Local Network Opt-Out. Or M163 Does.](https://reptile.haus/journal/chrome-156-local-network-access-opt-out-removal-enterprise-policy-migration-2026) *(reptile.haus · 2026-09-16T09:37:21)*
  > The allowlist policies are dynamic\_refresh: true and per\_profile: true, so they behave the way admins expect. LocalNetworkAccessIpAddressSpaceOverrides and LocalNetworkAccessPermissionsPolicyDefaultEnabled are both dynamic\_refresh: false and per\_prof...
- [Microsoft Edge Browser Policy Documentation LocalNetworkAccessPermissionsPolicyDefaultEnabled \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/localnetworkaccesspermissionspolicydefaultenabled) *(learn.microsoft.com)*
  > Value name: LocalNetworkAccessPermissionsPolicyDefaultEnabled · Value type: REG\_DWORD · 0x00000001 · Preference Key name: LocalNetworkAccessPermissionsPolicyDefaultEnabled · Example value: &lt;true/&gt; Preference Key name: LocalNetworkAccessPermissi...
- [Chrome and Edge Embedding Issues (Local Network Access) - Curator by InterWorks Documentation](https://docs.curator.interworks.com/embedding_using_analytics/tableau_dashboards/chrome_edge_embedding_issues) *(docs.curator.interworks.com · 2026-09-03T02:41:23)*
  > LocalNetworkAccessIpAddressSpaceOverrides (Edge 146+) - Reclassify IP ranges (e.g., 100.64.0.0/10=public for Zscaler’s carrier-grade NAT range) LocalNetworkAccessPermissionsPolicyDefaultEnabled (Edge 146+) - Let iframes inherit the permission granted...
- [r/webdev on Reddit: Why are so many websites now asking to "access your local network?"](https://www.reddit.com/r/webdev/comments/1t22lta/why_are_so_many_websites_now_asking_to_access) *(reddit.com · 2026-05-02T21:38:17)*
  > &lt;strong&gt;LNA permission was recently added (eary 2026) as a requirement to access local private networks&lt;/strong&gt;, where before it wasn&#x27;t a requirement and these websites were just doing it anyways.
- [Permissions Policy Enforcement Issue: local-network-access overrides explicit loopback-network 'none' \[474738661\] - Chromium](https://issues.chromium.org/issues/474738661) *(issues.chromium.org · 2026-01-10T00:00:00)*
  > Feature: Local Network Access (Private Network Access) Component: Blink &gt; SecurityFeature &gt; PermissionsPolicy ·
- [r/macsysadmin on Reddit: Microsoft Edge on macOS 26 – Local Network Access issues every morning](https://www.reddit.com/r/macsysadmin/comments/1rptdci/microsoft_edge_on_macos_26_local_network_access) *(reddit.com · 2026-03-10T10:33:28)*
  > From my understanding, the Edge policy (e.g. LocalNetworkAccessAllowedForUrls) controls Edge’s Private Network Access behavior inside the browser itself.

## 🔗 Inbound Citations & Reverse Links

The following external publications and discussions explicitly link to or cite this feature's specification, explainer, or ChromeStatus entry:

- [Intent to Prototype: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/DAIKnQ12YNU/m/68e8ItW9AAAJ) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local network access restrictions for WebTransport Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Pro...
- [Intent to Ship: Local network access restrictions for WebTransport](https://groups.google.com/a/chromium.org/g/blink-dev/c/OuQArRDHoBg) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local network access restrictions for WebTransport Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Local net...
- [Ready for Developer Testing: Local network access restrictions for WebSockets](https://groups.google.com/a/chromium.org/g/blink-dev/c/4gx2y5jPGbU) *(groups.google.com · 2025-09-18T00:00:00)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Ready for Developer Testing: Local network access restrictions for WebSockets Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Ready for Deve...
- [\[☂️\] Permission-gated Local Network Access \[394009026\] - Chromium](https://issues.chromium.org/issues/394009026) *(issues.chromium.org)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > https://chromestatus.com/feature/5152728072060928 · &lt;strong&gt;Specific implementation work will be split up into child issues&lt;/strong&gt;. Mentioned issues (1) Links (7) Hide all · “ Proposal: http://shortn/\_hAgrHkcOwB ” · ct...@ #1 · “ Design d...
- [Intent to Extend Experiment: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/lRnFRIfzDMU) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Extend Experiment: Local network access restrictions Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Extend Exper...
- [Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate()](https://groups.google.com/a/chromium.org/g/blink-dev/c/8AK8V4fSZFU/m/rnM8z5EABQAJ) *(groups.google.com · 2026-02-19T06:59:28)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Ship: Local Network Access restrictions on Service Worker WindowClient.navigate() Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#...
- [Intent to Prototype: Local Network Access Restrictions for WebRTC](https://groups.google.com/a/chromium.org/g/blink-dev/c/CDy8LAs-DoA) *(groups.google.com)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Intent to Prototype: Local Network Access Restrictions for WebRTC Groups Groups Search Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Prototype...
- [Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/29) *(github.com · 2026-09-14T08:09:52)* *(Cites: `https://chromestatus.com/feature/5152728072060928`)*
  > Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub Skip to content Navigation Menu Sign in Search / Sign in Sign up Appearance set...
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY) *(groups.google.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Intent to Ship: Local network access restrictions Groups Groups Conversations All groups and messages Send feedback to Google Help Training Sign in Groups Groups &#xE5C4; &#xE899; &#xE408; &#xE409; Intent to Ship: Local network access restr...
- [\[blink-dev\] Intent to Extend Experiment: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg15683.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Explainer https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt; Specification https://wicg.github.io/local-network-access Design docs https://github.com/explainers-by-googlers/local-network-access https://docs...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14536.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > Best, Alex On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; Contact emails &gt; &gt; cth...@chromium.org &gt; &gt; Explainer &gt; &gt; https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.m...
- [\[blink-dev\] Re: Intent to Ship: Local network access restrictions](https://www.mail-archive.com/blink-dev@chromium.org/msg14537.html) *(mail-archive.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > &gt; &gt; Best, &gt; &gt; Alex &gt; &gt; On Wednesday, September 3, 2025 at 12:32:02 AM UTC+1 Chris Thompson wrote: &gt; &gt;&gt; Contact emails &gt;&gt; &gt;&gt; cth...@chromium.org &gt;&gt; &gt;&gt; Explainer &gt;&gt; &gt;&gt; https://&lt;st...
- [Intent to Ship: Local Network Access allowing same-origin fetches to potentially trustworthy origins](https://groups.google.com/a/chromium.org/g/blink-dev/c/hMfzJiqb6d0) *(groups.google.com)* *(Cites: `https://github.com/WICG/local-network-access/blob/main/explainer.md`)*
  > https://&lt;strong&gt;github.com/WICG/local-network-access/blob/main/explainer.md&lt;/strong&gt; · https://wicg.github.io/local-network-access/#secure-context-restriction
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Note: This specification replaces Private Network Access, which was at https://github.com/WICG/private-network-access/ This is the repository for the Local Network Access specification.
- [Local Network Access](https://wicg-github-io.translate.goog/local-network-access/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc) *(wicg-github-io.translate.goog)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > This section lays out that implementers perform local network access checks after obtaining the connection but before continuing to perform the fetch using that connection. To address wicg/local-network-access issue #103 we will need to ins...
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Note: This specification replaces Private Network Access, which was at https://github.com/WICG/private-network-access/ This is the repository for the Local Network Access specification.
- [Intent to Ship: Local network access restrictions](https://groups.google.com/a/chromium.org/g/blink-dev/c/cwu_RUmBpzY/m/hk8YuZDWHgAJ) *(groups.google.com)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > https://github.com/WICG/local-network-access/blob/main/explainer.md · https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt;
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > Component: DOM: Core &amp; HTML → DOM: Networking · Whiteboard: \[necko-triaged\] URL: https://wicg.github.io/private-networ... See Also: → https://github.com/mozilla/standards-positions/issues/143 · Summary: Do something with CORS rfc 1918 →...
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com · 2026-01-09T00:43:55)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > I see that 5.4.4.3 of https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt;/#local-network-access-check does have some &quot;prompt the user&quot; language, so presumably that corresponds to &quot;local-network&quot;.
- [Local Network Access · Issue #163 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/163) *(github.com · 2023-04-06T08:41:15)* *(Cites: `https://wicg.github.io/local-network-access`)*
  > WebKittens @annevk Title of the spec Local Network Access (aka Private Network Access, CORS-RFC1918) URL to the spec https://&lt;strong&gt;wicg.github.io/local-network-access&lt;/strong&gt; URL to the spec&#x27;s repository htt...

## 📚 Platform Documentation & Specifications

- [Local network access - Security - MDN Web Docs - Mozilla](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Local_network_access) *(developer.mozilla.org)*
- [Local Network Access restrictions (Chrome 142–156, now including WebSocket/WebTransport + policy removal) · Issue #29 · getsentry/browser-updates-radar · GitHub](https://github.com/getsentry/browser-updates-radar/issues/29) *(github.com)*
- [GitHub - WICG/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/WICG/local-network-access) *(github.com)*
- [GitHub - carline706/local-network-access: A proposal to restrict sites from accessing a users' local network without permission · GitHub](https://github.com/carline706/local-network-access) *(github.com)*
- [1481298 - (local-network-access) \[meta\] Local Network Access](https://bugzilla.mozilla.org/show_bug.cgi?id=1481298) *(bugzilla.mozilla.org)*
- [Clarify what "local-network" and "loopback-network" permissions enable (and when to prompt the user) · Issue #89 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/89) *(github.com)*
- [Local Network Access · Issue #163 · WebKit/standards-positions · GitHub](https://github.com/WebKit/standards-positions/issues/163) *(github.com)*
- [content/files/en-us/web/http/reference/headers/permissions-policy/local-network/index.md at main · mdn/content · GitHub](https://github.com/mdn/content/blob/main/files/en-us/web/http/reference/headers/permissions-policy/local-network/index.md?plain=1) *(github.com)*
- [\[Proposal\] Allow querying permissions for specific URL · Issue #108 · WICG/local-network-access · GitHub](https://github.com/WICG/local-network-access/issues/108) *(github.com)*
- [Firefox 153 supports local-network and loopback-network permissions by RizgarOzan · Pull Request #30685 · mdn/browser-compat-data · GitHub](https://github.com/mdn/browser-compat-data/pull/30685) *(github.com)*
- [Record Local Network Access permission decisions and report them from navigator.permissions by igower · Pull Request #74003 · WebKit/WebKit · GitHub](https://github.com/WebKit/WebKit/pull/74003) *(github.com)*
- [Local network access restrictions · Issue #1127 · GoogleChrome/modern-web-guidance-src · GitHub](https://github.com/GoogleChrome/modern-web-guidance-src/issues/1127) *(github.com)*
- [Permissions-Policy: local-network-access directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network-access) *(developer.mozilla.org)*
- [Permissions-Policy: local-network directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network) *(developer.mozilla.org)*

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 67 result(s) found across 12 planned queries — **50 verified relevant**
  - `"chromestatus.com/feature/5152728072060928" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (8 returned)
  - `"github.com/WICG/local-network-access/blob/main/explainer.md" -site:github.com` *(Reverse Citation)* — *Inbound citations linking to Explainer* (8 returned)
  - `"wicg.github.io/local-network-access" -site:wicg.github.io` *(Reverse Citation)* — *Inbound citations linking to Specification* (8 returned)
  - `"Local network access restrictions" API` — *Core feature API query* (8 returned)
  - `"Local network access restrictions" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"local-network-access permission" OR "local-network" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"Local network access restrictions" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"Local network access restrictions" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (8 returned)
  - `"Local Network Access" OR "Private Network Access" permission prompt chrome tutorial` — *Guides and tutorials explaining how to adapt web applications for Chrome local network access restrictions and permission prompts.* (8 returned)
  - `"local-network" OR "loopback-network" "Permissions-Policy" OR "navigator.permissions.query"` — *API syntax and header configuration for local-network and loopback-network permissions policy.* (8 returned)
  - `"LocalNetworkAccessIpAddressSpaceOverrides" OR "LocalNetworkAccessPermissionsPolicyDefaultEnabled"` — *Enterprise policy documentation and corporate adoption details for managing local network access restrictions.* (8 returned)
  - `"Local Network Access" OR "Private Network Access" site:news.ycombinator.com OR site:reddit.com OR site:issues.chromium.org` — *Developer community reactions, issue reports, and feedback on local network access restrictions affecting local development and web sockets.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 15 result(s) found — **13 verified relevant**
- **Twitter / X API v2:** *found 10 tweet(s)*
- **Tweets found by web search:** 7 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 3 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 8 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 5 result(s) found — **1 verified relevant**
- **Baseline (baseline.dev):** *limited*
- **NPM Registry:** 5 result(s) found — **1 verified relevant**
- **web-features mapping:** *group "local-network-access", shared with 7 other ChromeStatus feature(s)*
- **Web Platform Tests (wpt.fyi):** *group "local-network-access": no stable pass rate for Chrome yet*

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 1 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 8 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/5152728072060928)
- [ChromeStatusLite](https://chromestatuslite.com/feature/5152728072060928)
- [Specification](https://wicg.github.io/local-network-access)
- [Chromium Tracking Bug](https://crbug.com/394009026)
