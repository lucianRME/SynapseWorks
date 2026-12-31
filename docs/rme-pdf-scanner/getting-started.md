---
description: >-
  Install RME 1.10.0, scan from a widget, resume a draft and save a searchable PDF.
---

# RME: Private PDF Scanner — Getting Started

## Purpose

Install RME PDF Scanner and complete a first local scan, OCR, or export session.

## Who it is for

- Android users installing RME PDF Scanner
- Support teams reproducing a scan or export flow

## Prerequisites

- Android 8 (API 26) or later
- RME PDF Scanner installed as described below
- Non-sensitive sample documents

## Install from Google Play

Open the [Google Play listing](https://play.google.com/store/apps/details?id=org.synapseworks.pageharbor&referrer=utm_source%3Dgitbook%26utm_medium%3Ddocumentation%26utm_campaign%3Drme_1100) to install RME or update an existing Play installation. This guide describes **1.10.0 (27)**. The Play update was submitted for review. Check the installed version if your menus differ.

The Android application ID remains `org.synapseworks.pageharbor`. It identifies the existing app listing despite the new public name.

## GitHub and local development

For a standalone installation, download the signed APK from the [1.10.0 GitHub release](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.10.0) or the [SourceForge mirror](https://sourceforge.net/projects/rme-pdf-scanner/). Developers can use the [source and build guidance](https://github.com/lucianRME/rme-pdf-scanner/tree/v1.10.0).

Google Play and GitHub APKs use different signing certificates, so Android cannot install one channel over the other as an update. Before changing channels, create a portable RME backup and confirm that you can access it. Android may require uninstalling the existing app, which removes its app-private library.

## Start from the home screen

On a supported launcher, long-press the RME icon and choose **Document**, **Receipt** or **ID card**. To keep these actions on your home screen, open the launcher’s widget picker, add **RME Scan** and resize it to fit. If app lock is on, unlock RME before scanning.

## Resume an unfinished scan

Turn on **More → Recover unfinished scans** before you start. Recovery is off by default. RME keeps one private draft on this device. If a scan is interrupted, reopen RME and tap **Resume**. Check the last page and edits, as the most recent changes may be missing.

Choose **Save to RME** to keep the document in your library. Saving there, choosing **Discard draft** or turning off recovery removes the draft. A portable backup does not include unfinished scans.

## Your first scan

1. Tap **Scan**, choose **Document** and allow camera access when prompted. For a photo you already have, choose **Import** and select it in the Android picker.
2. Photograph the page. For a single page, choose **Save to RME** directly from review and confirm the name. To adjust the page first, choose **Review corners**. Check that all four corners and the last line of text are inside the crop.
3. If you edited the page first, choose **Save to RME** to keep an editable private library copy. When you reopen and edit it, choose **Save changes**.
4. For a file you can open outside RME, choose **Export PDF** and pick a filename and destination. If the recipient needs to search or select words, run OCR, review the text and choose the searchable PDF output.
5. Reopen the saved file in your PDF reader. If you also saved to RME, you can reopen the library document to make further edits.

## OCR and searchable PDFs

RME PDF Scanner's bundled Latin-script OCR runs on the device. Optional Chinese, Japanese, Korean, and Devanagari models are delivered through Google Play services, then recognition runs on-device after the selected model is available. You can review and correct text, re-run OCR for one page or a whole document, batch-process documents, search recognized text across the library, and jump to a matching page.

Tap a passage to compare it with the scan. Check table rows, quantities and similar characters such as O and 0 before exporting. Spelling suggestions are reviewed offline. Save the document to RME to retain recognized text for library search. **Copy Text** puts the selected text on Android’s clipboard.

## Back up or move a library

Use RME's backup action to create a portable library backup, optionally protected with a password, and choose its destination through Android's system file picker. A restore reconstructs supported folders, documents, editable pages, page order and edits, saved OCR state, and retained source assets. Keep the backup and any password under your control.

## Common issues

- For installation, use the Google Play or latest GitHub Release link above and check that your device meets the Android requirement. Include the installation channel and build type when requesting support.
- A saved or shared file is handled by the destination provider or receiving app after you choose it.
- Clipboard handling after **Copy Text** is controlled by Android and other apps on the device.
- If 1.7.2 refused an ordinary camera photo with “A selected file is too large to import safely,” install the latest update through your installation channel and select the original again. The repair was verified with 13 MP and 48 MP photos. Files exceeding the import limits can still be refused. See the [photo import report](https://github.com/lucianRME/rme-pdf-scanner/issues/6).
- If a document disappears after deletion, open **Recycle bin** and restore it. Restore it before creating a new backup if you want it included.

## Related pages

- [Overview](overview.md)
- [Scanning and export workflow](workflow.md)
- [Privacy and support](privacy-and-support.md)
