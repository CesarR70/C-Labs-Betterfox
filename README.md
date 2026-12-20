# C-Labs Firefox Configuration

An opinionated Firefox configuration based on [Betterfox](https://github.com/yokoffing/Betterfox), with additional privacy, security, performance, and usability preferences.

This repository contains a customized `user.js` designed to provide a streamlined Firefox experience by reducing unnecessary background activity, limiting telemetry and data collection, disabling unwanted features, and refining browser behavior.

## About

This project is a personal fork and modification of [Betterfox](https://github.com/yokoffing/Betterfox) by [yokoffing](https://github.com/yokoffing).

Betterfox provides an excellent foundation for improving Firefox's privacy, security, performance, and overall browsing experience. This configuration builds upon that foundation with a more opinionated selection of preferences that reflect my own priorities and preferences.

Rather than attempting to introduce an entirely new set of browser optimizations, the goal is to retain the strengths of Betterfox while making adjustments to areas where I prefer different defaults.

## Key Changes

The configuration retains Betterfox's general organization and incorporates the following adjustments:

### Disk & Memory Caching (Major Departure from Betterfox)

One of the primary differences between this configuration and the upstream Betterfox project is its approach to browser caching.

This configuration explicitly enables both disk and memory caching, allowing Firefox to retain previously downloaded website resources locally and reuse them when appropriate.

The goal is to reduce unnecessary network requests and repeated downloads of resources such as scripts, stylesheets, images, and other website assets. By making greater use of locally cached content, Firefox can avoid some of the work associated with repeatedly retrieving and processing the same resources.

**The rationale:** Modern browsers can benefit from making effective use of available local storage. Rather than continually retrieving resources that are already cached and still valid, Firefox can reuse locally stored content. This can reduce network activity, unnecessary data transfers, and associated processing overhead.

This is an intentional departure from the upstream Betterfox configuration and reflects a preference for making Firefox more efficient through local resource reuse.

Other Key adjustments (original to Betterfox) include:

- Explicitly enables persistent disk caching.
- Enables memory caching alongside disk caching.
- Allows Firefox to automatically manage memory cache capacity.
- Adjusts maximum memory cache entry size.
- Enables media caching during private browsing sessions.
- Increases the media memory cache allocation.

### Privacy & Security
- Enables Firefox's Strict Enhanced Tracking Protection.
- Enables Global Privacy Control (GPC).
- Enforces HTTPS-only browsing.
- Disables DNS prefetching, speculative connections, and link prefetching.
- Enables IDN punycode display to help mitigate internationalized domain name spoofing.
- Disables remote download reputation checks.
- Disables OCSP certificate status checking.
- Enables isolation of anti-tracking content script resources.
- Disables various browser features that communicate with Mozilla services unnecessarily.

### Telemetry & Data Collection
- Disables Firefox telemetry and health report uploads.
- Disables crash report submissions.
- Disables Firefox Shield Studies and Normandy experiments.
- Disables Nimbus rollouts.
- Disables New Tab telemetry and activity reporting.
- Disables coverage and usage data reporting.

### Firefox AI & Machine Learning
- Blocks Firefox's built-in AI controls by default.
- Disables Firefox machine learning functionality.
- Disables the built-in AI chatbot and associated menu integration.
- Disables AI-powered link previews.
- Disables automatically generated smart tab groups.

### Browser UI & Usability
- Removes sponsored content and recommendations from the New Tab page.
- Disables Mozilla promotional notifications and feature recommendations.
- Disables trending search suggestions and Quick Suggest.
- Removes unnecessary browser onboarding and discovery features.
- Enables compact mode and legacy stylesheet customization.
- Removes fullscreen transition delays and notification timeouts.
- Enables bookmark menu behavior adjustments and highlights all search results.

## Installation

**Recommended:** Back up your existing Firefox profile before applying these preferences.

1. Download `user.js` from this repository.
2. Open Firefox and navigate to `about:profiles`.
3. Locate the profile you want to modify and select **Open Folder** under Root Directory.
4. Place `user.js` inside that profile directory.
5. Restart Firefox to apply the preferences.

**Important:** Firefox's `user.js` is reapplied when the browser starts. Changes made to individual preferences through `about:config` may be overwritten the next time Firefox launches. To make persistent modifications, edit the `user.js` file itself.

For additional information about Firefox profiles and the `user.js` mechanism, see [Mozilla's documentation](https://support.mozilla.org/en-US/kb/profile-manager-create-remove-switch-firefox-profiles).

## Important Considerations

This is an opinionated configuration. Not every preference will be appropriate for every user or browsing environment.

Some settings may affect website compatibility, browser functionality, or certain security features. In particular:

- Disabling OCSP removes Firefox's OCSP-based certificate revocation checking.
- Disabling remote download reputation checks reduces one layer of download protection.
- Disabling telemetry and experimentation means opting out of certain diagnostic and feature rollout mechanisms.
- Strict tracking protection and other privacy-related settings may occasionally affect website functionality.

Review the preferences before applying them, especially if using Firefox in an environment with specific security or compatibility requirements.

This configuration is not intended to replace a properly configured DNS provider, content blocker, or other layers of security.

## Upstream Project & Attribution

This project is derived from:

- **[Betterfox](https://github.com/yokoffing/Betterfox)** — Original Firefox configuration by yokoffing.
- **[Mozilla Firefox](https://www.mozilla.org/firefox/)** — The browser for which these preferences are configured.

Betterfox deserves the credit for providing the foundation and much of the underlying work. This repository is an independently maintained customization and is not an official Betterfox release.

Please refer to the upstream Betterfox repository for its original documentation, development history, and licensing information.

## Disclaimer

Provided as-is, without warranties or guarantees. Preferences may change, become deprecated, or behave differently as Firefox evolves.

Always review changes and maintain a backup of your Firefox profile before applying modifications.
