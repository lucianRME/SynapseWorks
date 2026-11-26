---
description: >-
  How RME 1.8.0 uses the camera, stores deleted documents, handles language packs and shares files you choose.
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

An unsaved session is not recovered after process death. When the user explicitly saves a document to RME, the app stores page copies, thumbnails, metadata, folder assignments, edits, and any explicitly recognized text needed for local search in private app storage. Android automatic backup and device transfer are disabled for this data.

## Third parties and destinations

The user chooses save destinations through Android SAF and share targets through the Android Sharesheet. External storage providers, viewers, and receiving apps have their own policies. RME PDF Scanner does not receive external-provider account credentials.

Google ML Kit processes scan and OCR content on-device. Latin recognition is bundled. Google Play services may download scanner components and optional Chinese, Japanese, Korean or Devanagari OCR models. ML Kit may send encrypted technical diagnostics to Google, including app and device information, installation identifiers, feature use and errors. According to Google, these diagnostics exclude document images, text input and recognition output.

Translation is separate from OCR. On supported devices the Play edition downloads a language pack only after you choose it. The pack request identifies the pack, and Google Play handles delivery. Your scan, recognized text and translation stay on-device during translation. If you choose to rate the app, Google Play handles the rating and any review you submit. See the [public privacy policy](https://synapseworks.org/rme-pdf-scanner/privacy/) for both disclosures.

## Retention and deletion

Deleting a saved document moves it to the app-private **Recycle bin**. It disappears from active library search and is excluded from new portable backups. You can restore it until you permanently delete it, empty the bin or clear the app’s data. Uninstalling also removes the private library. Permanent deletion leaves imported originals, previously exported files and existing backups in their own locations. Deleting a folder moves its documents out of that folder.

Exports, shared files, clipboard contents, and portable backups are controlled separately by Android and the destination or receiving app. A password-protected backup keeps its password under the user's control; do not lose it or include it in a support report.

## Support and security

For product help, use [SynapseWorks Support](https://synapseworks.org/support/). When reporting a defect, include the Android version, device model, RME PDF Scanner version, installation channel, the action being tested, and redacted error details. Do not send sensitive documents, OCR text, saved-file paths, backup passwords, account credentials, or unredacted logs.

For security reports, use the [SynapseWorks security page](https://synapseworks.org/security/).

## Source and license

Source: [RME PDF Scanner Android repository](https://github.com/lucianRME/rme-pdf-scanner). RME PDF Scanner is licensed under the Apache License 2.0.

## Common issues

- Android or an external provider may retain a saved, shared, or copied item under its own controls.
- The lack of `INTERNET` and `ACCESS_NETWORK_STATE` permissions in RME does not change the separate resource-delivery and diagnostic disclosures for Google ML Kit and Google Play services.
- RME PDF Scanner is publicly available on [Google Play](https://play.google.com/store/apps/details?id=org.synapseworks.pageharbor); see [Getting started](getting-started.md) for installation and separate developer-build guidance.

## Related pages

- [Overview](overview.md)
- [Getting started](getting-started.md)
- [Scanning and export workflow](workflow.md)
- [Trust and security overview](../common/trust-security.md)
