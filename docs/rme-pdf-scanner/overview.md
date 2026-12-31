---
description: >-
  RME 1.10.0 for Android: supported scans, library recovery, PDF tools, Office exports and offline translation.
---

# RME: Private PDF Scanner

Scan a receipt, a book or a stack of pages on Android. RME recognizes text on your device so you can find a passage, export a searchable PDF or hide selected details in a separate copy.

> RME: Private PDF Scanner was previously known as PageHarbor and RME: PDF & Document Scanner. Its Android application ID remains unchanged for compatibility.

## Purpose

Explain what RME PDF Scanner does, its current availability, and its privacy-first operating model.

## Who it is for

- Android users installing RME PDF Scanner
- Android users evaluating local document-scanning workflows
- Security, privacy, and compliance reviewers

## Prerequisites

- Android 8 (API 26) or later
- RME installed from Google Play, GitHub Releases, or the SourceForge mirror
- Non-sensitive sample documents for testing

## Current availability

These guides cover **1.10.0 (version code 27)**. If you installed RME from [Google Play](https://play.google.com/store/apps/details?id=org.synapseworks.pageharbor&referrer=utm_source%3Dgitbook%26utm_medium%3Ddocumentation%26utm_campaign%3Drme_1100), update there when your account is offered the release. The [signed standalone APK and release notes](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.10.0) are available for Android 8 and later. See [Getting started](getting-started.md) before switching channels.

## New in 1.10.0

The Google Play update was submitted for review. In the new built-in camera review, save a single page directly into the editable library. Drag a corner or a whole edge with eight controls. Keyboard and screen reader actions are available.

Auto Enhance protects pale marks. Document Cleanup reduces halos and can process a page faster on multicore phones. OCR follows more rows of prices in order. Review Irish and Romanian receipt totals before export. Some PDFs use less space by reusing identical images and packing eligible JPEG data without additional quality loss.

[Compare original and processed pages](https://synapseworks.org/rme-pdf-scanner/?utm_source=gitbook&utm_medium=documentation&utm_campaign=rme_1100#difference) · [See the measured results and limits](https://synapseworks.org/rme-pdf-scanner/performance/)

## New in 1.9.2

The built-in camera preview now fits above or beside the controls and follows a 180° turn. Saving is more reliable after an interruption, and switching pages quickly no longer causes a late preview update to clear the current image.

## New in 1.9.0

- Start a document, receipt or ID scan from a launcher shortcut or the **RME Scan** widget. [Optional draft recovery](getting-started.md#resume-an-unfinished-scan) lets you pick up an interrupted scan.
- Rotate pages directly in the editor. Save your changes to the library or export a separate PDF.
- [Search and redact](workflow.md#search-and-redact) lets you choose which occurrences of a word to cover. Preview the image-only PDF before sharing.
- Jump to matching passages, find related documents, set reminders and assemble pages into a PDF packet.
- [Automatic filing](privacy-and-support.md#automatic-filing-and-computer-delivery) can save an additional phone copy outside app lock. It is off by default. Computer delivery requires separate approval in RME Sync.

[Visit the product page](https://synapseworks.org/rme-pdf-scanner/)

## Capability summary

- Capture a document or batch, split an open book into two pages, or place both sides of an ID on one A4 or Letter page. Review the crop, perspective and shadows before saving.
- Import PDF, JPEG, PNG or WebP through the Android picker, or share a supported file from another app. RME can read standard exports from another scanner without accessing its library.
- Run OCR on-device, compare a passage with the scan, review spelling and search saved pages. Supported devices can also translate recognized text offline after a language pack is installed.
- Organize documents with folders, tags and favorites. Merge documents, split or extract pages, undo edits, or restore a deleted document from the Recycle bin.
- Fill compatible PDF forms, annotate pages, place a handwritten signature or prepare a password-protected copy. Share-Safe can permanently black out selected content in a separate output.
- Export PDF, JPEG or text. Supported workflows also produce editable Word documents, Excel reports, CSV tables and PowerPoint slides. Fit Upload Limit prepares a copy for a target size.
- Create a portable library backup with optional password protection, or require Android device authentication when opening RME.

RME processes document content on-device and requires no RME account. For Google component downloads, SDK diagnostics and user-selected destinations, see [Privacy and support](privacy-and-support.md).

## Common issues

- The optional **Tools → Google auto scan** flow is limited to 20 pages per session. Import, migration, backup, and restore can preserve longer documents.
- A size target is a best effort: RME preserves readability and may not reach every arbitrary limit.
- Deleted documents stay in the Recycle bin until restored or permanently deleted. New portable backups exclude them.

## Related pages

- [Getting started](getting-started.md)
- [Scanning and export workflow](workflow.md)
- [Privacy and support](privacy-and-support.md)
- [Documentation index](../index.md)
- [RME PDF Scanner Android source](https://github.com/lucianRME/rme-pdf-scanner)
