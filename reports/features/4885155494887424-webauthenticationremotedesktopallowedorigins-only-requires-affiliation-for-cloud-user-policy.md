# WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy

> **Report Week:** 2026-W49 | **Milestone:** Chrome 160 | **Category:** Enabled by default

## Overview

The WebAuthenticationRemoteDesktopAllowedOrigins policy lets administrators allow remote desktop web clients, such as Azure Virtual Desktop and Windows 365, to make WebAuthn requests on behalf of a remote session.  On Windows, macOS, Linux and Android, the policy applies when it's set as platform policy, at machine or user level, or as machine-level cloud policy from Chrome Enterprise Core. This lets organizations that manage devices with Group Policy, Microsoft Intune, Jamf or another MDM use the policy without user affiliation. When it's set as cloud user policy, it only applies to affiliated users. The policy is sensitive, so on Windows and macOS, platform policy is ignored unless the device is domain-joined, Entra-joined or enrolled in an MDM. On Android, platform policy means managed configurations set by an EMM, including for a work profile. On ChromeOS, the policy only applies to affiliated users and in kiosk sessions.

### Motivation

Many organizations manage devices with Group Policy, Microsoft Intune, Jamf or another MDM, or with Chrome Enterprise Core alone, and their users aren't affiliated with the browser's management. Requiring affiliation for every policy source blocks these organizations from allowing remote desktop web clients, such as Azure Virtual Desktop and Windows 365, to make WebAuthn requests. Platform policy and machine-level Chrome Enterprise Core policy are set by whoever controls the device, so they don't need affiliation. Cloud user policy can come from an account that isn't related to the device's management, so it still requires affiliation.

## Ecosystem Status

- **Momentum:** Emerging (no earlier number to compare with yet; footprint 100 points)
- **Standards Alignment:** Chromium-Led
- **Sentiment:** Positive
- **Executive Take:** The WebAuthenticationRemoteDesktopAllowedOrigins policy allows enterprise administrators to authorize remote desktop web clients, such as Azure Virtual Desktop, Windows 365, and Amazon WorkSpaces Secure Browser, to execute WebAuthn passkey and security key requests for remote sessions. Chromium relaxed its restriction so that local platform policies (Group Policy, Microsoft Intune, Jamf) and machine-level Chrome Enterprise Core policies no longer require user browser affiliation. User affiliation remains strictly required for cloud user policies to prevent unauthorized policy override from unmanaged user profiles.

### Recommendations
- Actionable Advice: Enterprise IT teams should configure WebAuthenticationRemoteDesktopAllowedOrigins via device-level MDM (Intune, Jamf, or Group Policy) or machine-level cloud policy without waiting for user profile affiliation. Web application teams building remote desktop clients should ensure target origins are HTTPS and test remote WebAuthn flows across managed Windows, macOS, Linux, and Android environments.
- Shipping enabled by default in Chrome 160. Developers can begin adopting in production with progressive feature detection.
- Non-Chromium browser engines (WebKit/Gecko) have not formally signaled support. Wrap calls in conditional feature checks.
- No verified standalone runtime polyfill available; design progressive enhancement fallbacks for non-supporting browsers.

## 📰 Ecosystem Blogs & Articles

- [Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/webauthenticationremotedesktopallowedorigins) *(learn.microsoft.com)*
  > Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft Edge to take advantage of the ...
- [chromium.org](https://issues.chromium.org/588039044) *(issues.chromium.org)*
  > Google consolidated its internal remote desktop WebAuthn policies (retiring legacy policies like \`WebAuthenticationRemoteProxiedRequestsAllowed\`) into \`WebAuthenticationRemoteDesktopAllowedOrigins\`
- [Documentation relative aux stratégies du navigateur Microsoft Edge : WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn](https://learn.microsoft.com/fr-fr/deployedge/microsoft-edge-policies/webauthenticationremotedesktopallowedorigins) *(learn.microsoft.com)*
  > Cette politique s’applique uniquement aux utilisateurs affiliés.
- [Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/webauthenticationremotedesktopallowedorigins) *(learn.microsoft.com · 2025-09-02T00:00:00)*
  > Microsoft Edge Browser Policy Documentation WebAuthenticationRemoteDesktopAllowedOrigins \| Microsoft Learn Skip to main content Skip to Ask Learn chat experience This browser is no longer supported. Upgrade to Microsoft Edge to take advantage of the ...
- [WebAuthenticationRemoteDesktopAllowedOrigins: Allowed Origins for Proxied WebAuthn Requests from Remote Desktop Applications. \| Chrome Enterprise](https://chromeenterprise.google/policies/web-authentication-remote-desktop-allowed-origins) *(chromeenterprise.google)*
  > WebAuthenticationRemoteDesktopAllowedOrigins: Allowed Origins for Proxied WebAuthn Requests from Remote Desktop Applications. \| Chrome Enterprise chrome enterprise Jump to Content chrome enterprise Get in touch Download Chrome Get advanced security p...
- [WebAuthenticationRemoteDesktopAllowedOrigins - Instinctive library of Chrome settings](https://instinctive.app/chromesettings/webauthenticationremotedesktopallowedorigins) *(instinctive.app)*
  > WebAuthenticationRemoteDesktopAllowedOrigins - Instinctive library of Chrome settings Instinctive Features & Pricing Item 1 Item 2 --&gt; Chromebook Checkout NEW: LOGIN SECURITY Inventory Chromebooks automatically, keep students on their own device, and...
- [Chrome 136 browser Enterprise and Education release notes](https://storage.googleapis.com/support-kms-prod/BAHiUd362yifYpwUTI99xnwxnk9hKodFD9MI) *(storage.googleapis.com)*
  > Current Chrome Enterprise Core updates · WebAuthn support for Remote Desktop Clients on managed devices · This change allows users on managed devices to securely access websites on remote hosts using · their local security keys or passkeys. With the ...
- [FIDO2 Security Keys \| KeeperPAM and Secrets Manager \| Keeper Documentation Portal](https://docs.keeper.io/keeperpam/privileged-access-manager/remote-browser-isolation/setting-up-rbi/fido2-security-keys) *(docs.keeper.io · 2026-08-27T00:00:00)*
  > defaults write com.google.Chrome WebAuthenticationRemoteDesktopAllowedOrigins -array &quot;https://your-vault-url.com&quot; Windows: Open a terminal with administrator privileges and run the following command, replacing the URL with the address you u...
- [Re: \[blink-dev\] Intent to Prototype: WebAuthn remoteClientDataJSON Extension](http://www.mail-archive.com/blink-dev@chromium.org/msg16907.html) *(mail-archive.com)*
  > I had a few questions: 1. The authorized remote origin list will piggyback off the existing enterprise policy, but there will also be a flag to set them for non enterprise environments. Do you feel this is appropriate? The authorization mechanism wil...
- [Configuring local browser policy for WebAuthn - Amazon WorkSpaces Secure Browser](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/configure-local-browser-policy.html) *(docs.aws.amazon.com)*
  > Add the following origin to the &lt;strong&gt;WebAuthenticationRemoteDesktopAllowedOrigins&lt;/strong&gt; &lt;strong&gt;policy&lt;/strong&gt; based on your region: ... The specific configuration method depends on whether you are managing browsers in an &lt;strong&gt;enterprise&lt;/s...

## 🔍 Investigation Audit Trail

### Searches Executed

- **Brave Search:** 52 result(s) found across 11 planned queries — **9 verified relevant**
  - `"chromestatus.com/feature/4885155494887424" -site:chromestatus.com` *(Reverse Citation)* — *Inbound citations linking to ChromeStatus entry* (0 returned)
  - `"docs.google.com/document/d/15IA5jmqytE3xzg6CMrB0dIN1F-xN4-Yvuo9PmPeCRHQ/edit" -site:docs.google.com` *(Reverse Citation)* — *Inbound citations linking to Specification* (0 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy" API` — *Core feature API query* (0 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy" (blog OR tutorial OR guide OR "how to use")` — *Community tutorials and developer blogs* (8 returned)
  - `"machine-level" OR "domain-joined" (javascript OR web OR css)` — *Code syntax and WebIDL method usage* (8 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy" (adoption OR shipping OR "developer preview" OR PWA)` — *Ecosystem adoption and developer sentiment* (8 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins only requires affiliation for cloud user policy" (site:x.com OR site:twitter.com)` — *Twitter / X developer sentiment and commentary* (5 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins" Intune OR Jamf OR "Azure Virtual Desktop"` — *Searches for admin guides and tutorials on configuring the WebAuthn remote desktop policy via MDMs like Intune and Jamf.* (8 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins" policy chrome enterprise` — *Finds technical schema, policy syntax, and official Chrome Enterprise documentation for the remote desktop WebAuthn policy.* (8 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins" affiliation "cloud user policy"` — *Tracks Chromium enterprise updates and adoption trends regarding policy user affiliation requirements.* (0 returned)
  - `"WebAuthenticationRemoteDesktopAllowedOrigins" site:bugs.chromium.org OR site:reddit.com` — *Discovers IT admin discussions, issue reports, and community feedback about WebAuthn remote desktop policy execution.* (8 returned)
- **Google Search Grounding (gemini-3.8-flash):** 9 result(s) found — **2 verified relevant**
- **Twitter / X API v2:** *found 0 tweet(s)*
- **Tweets found by web search:** 3 result(s) found — **0 verified relevant**
- **Dev.to Community Blogs:** 2 result(s) found — **0 verified relevant**
- **Hacker News Algolia:** 0 result(s) found — **0 verified relevant**
- **Standards Positions:** 0 result(s) found — **0 verified relevant**
- **Engine Bug Trackers:** 0 result(s) found — **0 verified relevant**
- **Baseline (baseline.dev):** *untracked*
- **NPM Registry:** 0 result(s) found — **0 verified relevant**
- **web-features mapping:** *not in a web-features group*
- **Web Platform Tests (wpt.fyi):** *not in a web-features group*
- **Sources cited by the AI synthesis:** 5 result(s) found — **2 verified relevant**

### Content Inspected

- **Specification:** ✔ Formally verified
- **Explainers:** 0 document(s) analyzed
- **Standards Discussion Comments:** 0 engineer comment(s) read
- **Web Page Excerpts Ingested:** 9 page(s)

## Useful Links

- [ChromeStatus](https://chromestatus.com/feature/4885155494887424)
- [ChromeStatusLite](https://chromestatuslite.com/feature/4885155494887424)
- [Specification](https://docs.google.com/document/d/15IA5jmqytE3xzg6CMrB0dIN1F-xN4-Yvuo9PmPeCRHQ/edit?usp=sharing)
- [Chromium Tracking Bug](https://issues.chromium.org/issues/582471561)
