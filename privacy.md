---
title: Usage Dog Privacy Policy
---

# Usage Dog Privacy Policy

Effective December 5, 2026

This policy describes how Rhythmlag's Usage Dog for macOS handles data.

## Data on your Mac

Usage Dog stores account labels, settings and cached quota information on your Mac. It uses the macOS Keychain for provider credentials and CLIProxyAPI management keys. You choose the services and accounts you connect. Usage Dog has no Rhythmlag account, cloud quota store, advertising or analytics SDK. Rhythmlag does not receive your provider credentials or quota history from the app. App diagnostic messages stay in the local macOS log.

## Connected services and purchases

Usage Dog sends authentication and quota requests to the services you choose. Those services receive the credentials and request information needed for sign-in, retrieving usage limits and quota actions you request. If you add a CLIProxyAPI hub, Usage Dog sends the management key, account queries and quota requests to that hub. If you configure a proxy, provider requests use that proxy as configured. Providers, hub operators and proxy operators handle the data they receive under their own privacy terms. Choose services you trust.

If you enable local Antigravity quota monitoring, the macOS app reads the quota snapshot from the folder you choose. The optional Terminal Helper refreshes that snapshot on your Mac using the Antigravity CLI. The snapshot remains in the selected folder unless you move or copy it.

Apple handles subscription purchases and payments. Usage Dog uses StoreKit to check whether Pro is active and to restore purchases. Rhythmlag does not receive your payment card details.

## Retention and control

Remove an account or hub in Usage Dog to stop its refreshes and remove its stored sign-in from Usage Dog. For the local Antigravity feed, disconnect it in the app, stop the helper if enabled and delete snapshots you no longer need. Files you export remain under your control. You can also revoke an authorization or request deletion through the provider or hub operator that processed it.

If you contact Rhythmlag, we use the information you choose to share to respond. GitHub handles messages submitted through its support channel under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). For a question about privacy or removal of information shared with support, use the contact link below and omit sensitive information from the public issue.

[Contact Usage Dog Support](./)
