---
title: Clipnest Privacy Policy
permalink: /privacy/en/
---

# Clipnest Privacy Policy

Last updated: August 9, 2026

SEVEN DOT, LIMITED LIABILITY COMPANY ("we", "us") respects your privacy. This policy explains what information the macOS application "Clipnest" ("the App") handles.

## 1. Information We Collect

**We do not collect any information about your clipboard content, pinboard content, search queries, or text processed by AI Transform.**

The direct-sale version (Developer ID distribution) makes no network connections of any kind. Nothing about your usage, clipboard content, or device is ever sent to our servers or to any third party.

The Mac App Store version includes the RevenueCat (RevenueCat, Inc.) SDK to manage purchases/subscriptions and for sales analytics; only purchase transaction information is sent to RevenueCat (see Section 5, "Sharing With Third Parties," for details). Your clipboard content, pinboard content, search queries, and text processed by AI Transform are never sent externally in either version. The App contains no analytics SDK and no advertising SDK.

## 2. Information Stored On Your Device

The App stores the following information only inside your Mac's local App Sandbox container. None of this data ever leaves your device.

- **Clipboard history**: the text, images, and URLs (links) you copy. The free tier keeps up to the most recent 10 items; the Pro tier keeps up to 2,000.
- **Pinboards**: text and images you manually save (1 board on the free tier, unlimited with Pro).
- **Diagnostic logs**: app operation records (e.g. hotkey registration status, errors). These are only copied elsewhere on your device (a location you choose, or your clipboard) if you explicitly use the "Export Diagnostic Log…" or "Copy Diagnostic Log" menu items. They are never sent to us automatically.
- **Preferences**: panel position and size, and similar settings.

This data is stored as local, unencrypted JSON files.

## 3. Accessibility Permission

The App requests macOS's "Accessibility" permission for one purpose only: to send a paste command (⌘V) to the app you're pasting into after you select a history item in the panel.

- This permission is used solely to send the paste keystroke.
- The App does not monitor or log keystrokes in any other application.
- If Accessibility permission is not granted, the selected item is still copied to your clipboard, but the automatic paste will not occur.

## 4. Automatic Secret Detection

The App includes a heuristic feature that detects when copied text is likely a sensitive credential (API key, token, private key, etc.). Detected text is handled as follows:

- It is never written to the regular history file.
- It exists only in memory and is automatically deleted after 60 seconds.
- It is displayed masked on screen (only the first few characters are shown).

This detection relies on pattern matching and heuristics (known token formats and entropy analysis) and does not guarantee detection of every secret.

## 5. Sharing With Third Parties

We never sell your information. Except for the service provider (subprocessor) described below, we do not share or otherwise disclose your information to third parties.

The Mac App Store version bundles the RevenueCat, Inc. ("RevenueCat") SDK to manage subscription/purchase status and for sales analytics. Only purchase transaction information is sent to RevenueCat; your clipboard content, pinboard content, search queries, and text processed by AI Transform are never sent. See RevenueCat's privacy policy at https://www.revenuecat.com/privacy.

The direct-sale version (Developer ID distribution) does not include the RevenueCat SDK, and no such transmission occurs.

Other than as described above, the App does not bundle any third-party advertising, analytics, or crash-reporting framework that transmits data externally.

## 6. AI Transform Feature

The App's "AI Transform" feature (summarize, translate, bulletize, and rewrite-politely) uses Apple's on-device Apple Intelligence (Foundation Models) available on supported Macs. All processing happens locally on your device; text is never sent to an external server. This feature requires macOS 26 or later with Apple Intelligence enabled.

## 7. StoreKit (Purchases)

Pro is available through three plans. All purchases and billing are processed entirely through Apple's StoreKit.

- Monthly (auto-renewable subscription, product ID `jp.co.sevendot.clipnest.pro.monthly`): ¥500/month, with a 1-week free trial
- Yearly (auto-renewable subscription, product ID `jp.co.sevendot.clipnest.pro.yearly`): ¥4,000/year, with a 1-week free trial
- Lifetime (non-consumable In-App Purchase, product ID `jp.co.sevendot.clipnest.pro.lifetime`): ¥12,000, with no free trial

The Monthly and Yearly plans belong to the "Clipnest Pro" subscription group and can be managed or cancelled at any time from your Apple ID's Subscriptions settings. If you don't cancel before the free trial ends, the subscription automatically renews and your Apple ID is charged. If you cancel, the App reverts to the free tier's limits (10 history items, 1 pinboard).

All purchase processing and subscription management/cancellation is handled entirely by Apple's App Store / StoreKit. We never receive or store payment information (such as credit card numbers).

## 8. Deleting Your Data

To remove clipboard history and pinboard data stored by the App:

- Use "Clear All History" from the App's menu bar icon, or
- Delete (uninstall) the App from your Mac. Removing the App also removes its App Sandbox container and the data stored within it.

## 9. Contact

For questions about this policy, contact:

SEVEN DOT, LIMITED LIABILITY COMPANY
E-mail: info@seven-dot.jp

## 10. Changes to This Policy

This policy may be updated as the App's features change. Material changes will be reflected by updating the "Last updated" date above.
