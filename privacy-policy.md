---
title: Privacy Policy
---

# Privacy Policy

**SubGuardian**
Last updated: March 2, 2026

## Overview

SubGuardian is a subscription tracking app for iOS. Your privacy is important — this policy explains what data the app collects, how it is processed, and your rights.

## Accounts and Authentication

SubGuardian offers optional account creation via Apple Sign In or Google Sign In. When you create an account:

- Your name and email address (as provided by Apple or Google) are stored on our servers to identify your account.
- Authentication is handled by [Supabase](https://supabase.com), our backend provider. Supabase stores your authentication credentials securely.
- You can use SubGuardian without an account. If you choose "Continue without account," all data stays on your device only.

## Data Storage

SubGuardian stores subscription data (merchant names, amounts, dates, billing intervals) locally on your device using Apple's SwiftData framework.

If you are signed in, your subscription data is also synced to our cloud servers (hosted by Supabase on AWS in the EU, region eu-central-1) to enable backup and cross-device access. Your local device is the primary source of truth — the app works fully offline.

If you are not signed in, no data leaves your device.

## Screenshot Scanning

SubGuardian includes an optional feature that extracts subscription details from screenshots using AI. When you use this feature:

- Your screenshot is temporarily uploaded to our secure cloud storage (Supabase Storage).
- The screenshot is processed by Anthropic's Claude API on our server using the developer's API key. You do not need to provide your own key.
- The extracted subscription details are returned to your device.
- **Screenshots are deleted from our servers immediately after processing.** We do not retain your screenshots.
- The developer does not manually access or review your screenshots.
- Anthropic's use of data sent to their API is governed by their privacy policy: [https://www.anthropic.com/privacy](https://www.anthropic.com/privacy)

Free users receive 3 screenshot scans. Additional scans require a premium subscription.

## In-App Purchases

SubGuardian offers a premium subscription for unlimited screenshot scanning, managed through Apple's App Store. Purchase and subscription management is handled entirely by Apple. We store only your subscription status (active/expired) and Apple's transaction identifier — we do not have access to your payment details.

## Notifications

SubGuardian can send local push notifications to remind you of upcoming subscription renewals. These notifications are generated entirely on your device. No notification data is sent to any external server.

## Data We Collect

When you use SubGuardian with an account, we store the following on our servers:

- **Account information:** Name, email address, authentication provider (Apple or Google)
- **Subscription data:** Merchant names, amounts, billing intervals, renewal dates, and other details you enter or that are extracted from screenshots
- **Scan usage:** A count of screenshot scans used (for free tier limits) and scan timestamps
- **Premium status:** Whether you have an active premium subscription

We do **not** collect:

- Usage analytics or telemetry
- Advertising identifiers
- Location data
- Crash reports

## Data Processing

Your data is processed by the following services:

- **Supabase** (database, authentication, file storage): Hosted on AWS in the EU (eu-central-1). See [Supabase Privacy Policy](https://supabase.com/privacy).
- **Anthropic** (screenshot analysis): Screenshots are sent to Anthropic's Claude API for text extraction only. See [Anthropic Privacy Policy](https://www.anthropic.com/privacy).
- **Apple** (in-app purchases): Subscription payments are handled by Apple. See [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

## Your Rights Under GDPR

As the data controller, SubGuardian (operated by Tara von Metzen) processes your data to provide the app's functionality. You have the following rights:

- **Access:** All your data is visible within the app. You can also request a copy of your server-side data by contacting us.
- **Deletion:** You can delete your account and all associated data from the Profile screen in the app. This permanently removes your data from our servers. You can also contact us to request deletion.
- **Portability:** You can export your subscription data as JSON from the Profile screen.
- **Rectification:** You can edit any subscription data within the app.
- **Objection:** You can stop cloud sync at any time by signing out. Your local data remains on your device.

If you use SubGuardian without an account, all data is stored locally and we hold none of your data. No request to the developer is necessary.

## Data Retention

- **Account data and subscriptions:** Retained until you delete your account.
- **Screenshots:** Deleted immediately after processing. Never retained.
- **Scan logs:** Retained for billing and abuse prevention purposes. Contain no screenshot content.

## Children's Privacy

SubGuardian does not knowingly collect data from children under 13.

## Changes to This Policy

This policy may be updated to reflect changes in the app's functionality. Updates will be posted at this URL with a revised date.

## Contact

If you have questions about this privacy policy or wish to exercise your data rights, contact:

Tara von Metzen
[taravonmetzen@gmail.com](mailto:taravonmetzen@gmail.com)
