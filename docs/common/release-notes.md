# Release Notes

## Purpose
Provide a standard format for documenting functional changes, fixes, and operational notes.

## Who it is for
- Product and release managers
- Jira administrators tracking behavioural changes
- Browser extension users and reviewers tracking behavioural changes
- Security reviewers tracking data-handling-impacting changes

## Prerequisites
- Confirmed change scope and deployment date
- Validation evidence (test notes, dry-run output, extension test result, or production observation)

## 2026-12-30 - RME PDF Scanner 1.10.0

Save an original from single-page review, adjust all four sides as well as corners and check receipt details in English or Romanian. Eligible PDF exports can use less space without another lossy conversion.

[Release notes and signed APK](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.10.0) · [Examples and measurements](https://synapseworks.org/rme-pdf-scanner/performance/). Version 1.10.0 is also available on Google Play. Use the same distribution as your existing installation.

## 2026-12-29 - RME PDF Scanner 1.9.2

The built-in camera preview now fits above or beside the controls and follows a 180° turn. Saving is more reliable after an interruption, and switching pages quickly no longer causes a late preview update to clear the current image.

[Release notes and signed APK](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.9.2)

## 2026-12-21 - RME PDF Scanner 1.9.1

Start a separate scan from Home or Documents. To extend an existing document, open it and choose **Add pages**. You can also read PDFs offline and choose the default PDF export quality in Preferences. Both editions removed in-app donation links.

[1.9.1 release notes](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.9.1)

## 2026-12-16 - RME PDF Scanner 1.9.0

- Start a document, receipt or ID scan from a launcher shortcut or the resizable **RME Scan** widget. [Recover unfinished scans](../rme-pdf-scanner/getting-started.md#resume-an-unfinished-scan) can keep one local draft when enabled.
- [Search and redact](../rme-pdf-scanner/workflow.md#search-and-redact) lets you select individual matches and add manual blackouts. Review every page of the separate image-only PDF. OCR can miss details.
- Rotate pages directly, navigate matching passages, set reminders and assemble PDF packets. The editor distinguishes saving library changes from exporting a copy.
- [Optional automatic filing](../rme-pdf-scanner/privacy-and-support.md#automatic-filing-and-computer-delivery) creates phone copies outside app lock. Computer delivery has separate controls in RME Sync.
- Improved redaction on rotated pages, Office previews, large-text layouts and memory use during translation.

[Update on Google Play](https://play.google.com/store/apps/details?id=org.synapseworks.pageharbor) or use the [signed standalone release](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.9.0). Stay with your current channel to preserve your library.

## 2026-11-26 - RME PDF Scanner 1.8.0

- Capture a batch, split a book spread or scan both sides of an ID. Review page corners, perspective and shadows before export.
- Compare recognized passages with the scan, check table row order and review spelling offline. Supported devices can translate recognized English text with installed language packs, including Irish.
- Export supported content to DOCX, XLSX, CSV and PPTX. Fill compatible PDF forms, annotate pages, place handwritten signatures and create password-protected PDF copies.
- Recover deleted library documents from the Recycle bin. New backups omit bin items.
- Fixed a 1.7.2 import refusal affecting ordinary high-resolution photos. Verified examples include 13 MP and 48 MP images.
- RME’s camera modes request permission when selected. Android file import remains available without camera permission. See [Privacy and support](../rme-pdf-scanner/privacy-and-support.md) and the [signed 1.8.0 release](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.8.0).

## 2026-10-14 - RME PDF Scanner 1.7.1

### Fixed
- Made saved-document deletion more reliable when database or private-file cleanup is interrupted.
- Improved automatic recovery of interrupted document deletion after an application restart.
- Added conservative cleanup for safely identifiable private document files left behind by earlier deletion failures, while preserving files whose ownership cannot be established safely.

### Security and data impact
- No change to RME's account, network-permission, backend, analytics, advertising, or cloud-storage boundaries.
- Cleanup remains limited to private files whose ownership RME can establish safely; external imported files are not deleted.

## 2026-10-11 - RME PDF Scanner 1.7.0

### Added
- Share-Safe copies with destructive blackout redaction, purpose/date watermarking, optional file-size targets, and final preview before save or share.
- Fit Upload Limit with common and custom targets, readability-aware processing, and preservation of documents that already fit.
- Two-sided ID/card copy with A4 or Letter layouts and zoom/pan review.
- Improved migration from standard PDFs and images exported by other scanner apps.

### Changed
- Improved OCR review, correction, re-recognition, batch processing, page-aware search, searchable-PDF workflows, document review, navigation, accessibility, large-text behavior, and the Graphite Teal interface.

### Fixed
- Improved import and tool continuation, first-run OCR result presentation, Share-Safe preparation, already-fits handling, redaction direct manipulation, and related reliability behavior.

### Security and data impact
- Share-Safe creates a separate copy and leaves the original unchanged.
- Document-content processing remains on-device; migration uses user-exported PDFs and images and does not access another app's private storage, database, account, or cloud.

## Steps
1. Create a new entry using the template below.
2. List only verified changes and clearly label behavioural impact.
3. Add any security/data/privacy impact with links to the relevant product page.
4. Publish the update in GitBook after review.

## Entry template
```markdown
## YYYY-MM-DD - Release name

### Added
- Item

### Changed
- Item

### Fixed
- Item

### Operational notes
- Item

### Security and data impact
- None
```

## Common issues
- Unverified claims in release notes can cause support rework.
- Missing behavioural impact notes increase rollout risk.

## Related pages
- [Documentation index](../index.md)
- [Support](support.md)
- [Submit Guard overview](../submit-guard/overview.md)
- [RME: Private PDF Scanner overview](../rme-pdf-scanner/overview.md)
