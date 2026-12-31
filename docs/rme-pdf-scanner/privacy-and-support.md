---
description: >-
  Where RME 1.10.0 keeps drafts, library scans and extra phone copies, and how to control sharing.
---

# RME: Private PDF Scanner — Privacy and Support

## Purpose

Summarize RME PDF Scanner data handling and provide the correct support and security paths.

## Who it is for

- RME PDF Scanner users and developers
- Security, privacy, and compliance reviewers
- Support teams

## Prerequisites

- Understanding that RME PDF Scanner is an Android app, not a cloud document service
- Access to the relevant device or test build when reporting an issue

## Privacy summary

The [RME PDF Scanner Privacy Policy](https://synapseworks.org/rme-pdf-scanner/privacy/) is the authoritative public policy. If this documentation and the policy differ, follow the policy and report the discrepancy.

- No RME PDF Scanner account or login
- No ads
- No RME PDF Scanner analytics or tracking
- No RME PDF Scanner backend or proprietary cloud storage
- On-device processing of scan images, imported content, OCR text, document tools, and searchable-PDF content
- An app-private local library only when the user chooses **Save to RME**
- User-initiated portable backup and restore, with optional password protection

RME requests Android camera permission when you choose an in-app capture mode. You can decline and import an existing photo or PDF. The optional **Tools → Google auto scan** screen manages its own camera access. RME declares neither `INTERNET` nor `ACCESS_NETWORK_STATE` and requests no broad storage access. Saving a reviewed business card as a contact opens the Android contact editor. You decide whether to save it and to which account.

## Drafts and saved documents

**Recover unfinished scans** is off by default. If enabled under **More**, it keeps one private draft on this device. The last completed copy can include page images, original PDFs, accepted edits and completed OCR. The latest changes may be missing. App lock applies before you can resume or discard the draft.

Saving to the library, discarding the draft or turning off recovery removes it. Drafts are excluded from Android and portable backups. Clearing a draft cannot withdraw a PDF already shared with someone else.

When you save a document to RME, the app stores page copies, thumbnails, metadata, folder assignments, edits, and any explicitly recognized text needed for local search in private app storage. Android automatic backup and device transfer are disabled for this data.

## Automatic filing and computer delivery

**Automatic filing** starts off. On Android 10 or later, choosing a Downloads subfolder and confirming **Turn on phone copies** saves an extra PDF for each new camera-only scan you save to RME. The copies are outside app lock. Other apps with folder access may read the names and contents immediately.

- **On the phone**, use **Stop creating phone copies** to prevent future copies. Delete existing files separately. Removing the library document or uninstalling RME leaves exported files in place.
- **For computer delivery**, approve the folder and paired computer in the RME Sync companion. Pause or revoke it in Sync and check queued transfers. Phone copies continue before pairing and while delivery is paused. Stopping phone copies does not cancel queued deliveries.
- **For one document**, **Send to computer** gives a verified RME Sync installation temporary read access to a prepared PDF. Linking a folder passes its relative path. Sync manages its own file access. See the [privacy policy](https://synapseworks.org/rme-pdf-scanner/privacy/) for status checks and delivery receipts.

## Search, reminders and shortcuts

Search and related-document suggestions work on the device. Redaction removes covered areas from the new image-only copy. Originals and backups retain the original content. [Review the redacted pages](workflow.md#search-and-redact) before sharing.

Reminders use generic notifications, which need notification permission on Android 13 and later. Launcher shortcuts and the widget show action names and icons without document names or previews.

## Third parties and destinations

The user chooses save destinations through Android SAF and share targets through the Android Sharesheet. External storage providers, viewers, and receiving apps have their own policies. RME PDF Scanner does not receive external-provider account credentials.

Google ML Kit processes scan and OCR content on-device. Latin recognition is bundled. Google Play services may download scanner components and optional Chinese, Japanese, Korean or Devanagari OCR models. ML Kit may send encrypted technical diagnostics to Google, including app and device information, installation identifiers, feature use and errors. According to Google, these diagnostics exclude document images, text input and recognition output.

Translation is separate from OCR. On supported devices the Play edition downloads a language pack only after you choose it. The pack request identifies the pack, and Google Play handles delivery. Your scan, recognized text and translation stay on-device during translation. If you choose to rate the app, Google Play handles the rating and any review you submit. See the [public privacy policy](https://synapseworks.org/rme-pdf-scanner/privacy/) for both disclosures.

## Retention and deletion

Deleting a saved document moves it to the app-private **Recycle bin**. It disappears from active library search and is excluded from new portable backups. You can restore it until you permanently delete it, empty the bin or clear the app’s data. Uninstalling also removes the private library. Permanent deletion leaves imported originals, previously exported files and existing backups in their own locations. Deleting a folder moves its documents out of that folder.

Exports, shared files, clipboard contents, and portable backups are controlled separately by Android and the destination or receiving app. A password-protected backup keeps its password under the user's control. Do not lose it or include it in a support report.

## Support and security

For product help, use [SynapseWorks Support](https://synapseworks.org/support/). When reporting a defect, include the Android version, device model, RME PDF Scanner version, installation channel, the action being tested, and redacted error details. Do not send sensitive documents, OCR text, saved-file paths, backup passwords, account credentials, or unredacted logs.

For security reports, use the [SynapseWorks security page](https://synapseworks.org/security/).

## Source and license

Source: [RME PDF Scanner Android repository](https://github.com/lucianRME/rme-pdf-scanner). RME PDF Scanner is licensed under the Apache License 2.0.

## Common issues

- Android or an external provider may retain a saved, shared, or copied item under its own controls.
- The lack of `INTERNET` and `ACCESS_NETWORK_STATE` permissions in RME does not change the separate resource-delivery and diagnostic disclosures for Google ML Kit and Google Play services.
- The 1.10.0 update was submitted for review on [Google Play](https://play.google.com/store/apps/details?id=org.synapseworks.pageharbor&referrer=utm_source%3Dgitbook%26utm_medium%3Ddocumentation%26utm_campaign%3Drme_1100). See [Getting started](getting-started.md) for installation and separate developer-build guidance.

## Related pages

- [Overview](overview.md)
- [Getting started](getting-started.md)
- [Scanning and export workflow](workflow.md)
- [Trust and security overview](../common/trust-security.md)
