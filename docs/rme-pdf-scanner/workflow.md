---
description: >-
  Scan, edit, search and redact documents, then export PDFs or Office files in RME 1.10.0.
---

# RME: Private PDF Scanner — Scanning and Export Workflow

## Purpose

Describe how RME PDF Scanner captures, imports, organizes, processes, saves, and shares documents in version 1.10.0.

## Who it is for

- RME PDF Scanner users
- Android users reviewing local document handling
- Privacy and security reviewers

## Prerequisites

- RME PDF Scanner installed on Android 8 (API 26) or later
- A non-sensitive sample document

## Steps

1. Tap **Scan** and select a mode. Use **Document** for one page, **Batch** for successive captures, **Book** for a spread or the ID mode for front and back. To start from another app, share a supported image to RME or select it through **Import**.
2. Review the preview before committing edits. For a new single camera page, **Save to RME** keeps the original directly from review. To adjust first, use **Review corners**. Move any of the four corners and four edges in **Crop & straighten** or use **Shadow & glare** if uneven lighting obscures the page. For a book, check the gutter and reading order, then choose **Use both pages** or **Keep spread**. For an existing spread, use **Edit → Book split**.
3. For text, run OCR and tap a passage to compare it with the page. Correct errors before copying text or making a searchable PDF. For a spreadsheet, review the table grid and cell values before export.
4. Choose **Save to RME** to keep an editable library document. To deliver a separate file, choose the output below and select its destination or receiving app.

## Search and redact

Say you need to hide a name on two pages but leave it visible on a third.

1. Open the document in the editor. Select **More → Search and redact** and choose **Run offline OCR** if needed.
2. Enter the name. Step through the matches and select only the two occurrences you want to cover.
3. Choose **Preview redactions**. Inspect every page, including any without matches. OCR can miss words, and corrected text may lack an accurate position. Add manual blackouts over anything missed. Check that the margins leave nearby text readable.
4. Choose **Create redacted copy**. Open the finished PDF and check it again before sharing. Send the new file and keep the original private.

Only the blacked-out areas are removed from the image-only PDF. It has no searchable text layer. The original, saved OCR text and earlier exports keep their contents. An annotation or visible text replacement can leave the underlying content readable.

## Save a phone copy or send to a computer

For a single PDF, choose **Send to computer** to open a compatible RME Sync installation. Review the destination in the companion app.

For repeated camera scans on Android 10 or later, choose **More → Automatic filing**, select a dedicated Downloads subfolder and confirm **Turn on phone copies**. Each new all-camera scan you save to RME also gets a PDF in that folder, outside app lock. Imports, edits to saved documents and recovery drafts are excluded.

Computer delivery requires separate approval in RME Sync. Pausing delivery leaves phone copies enabled. See [how to stop each action](privacy-and-support.md#automatic-filing-and-computer-delivery).

## Output handling

| Output | Local processing | User-controlled exit |
| --- | --- | --- |
| Normal PDF | Prepared on the device | Save with the Android file picker |
| JPEG page | Prepared on the device | Save with the Android file picker |
| Recognized text | On-device OCR in the active session, optionally retained in a saved library document | Copied to the Android clipboard through **Copy Text** |
| Searchable PDF | Generated locally with an OCR text layer | Save with the Android file picker |
| Search and redact | Selected matches and manual blackouts are applied to a separate image-only PDF | Save or share the reviewed copy |
| Share-Safe copy | Redaction, watermarking, optional size targeting, and final preview performed locally | Save with the Android file picker or sent to a user-selected share target |
| Fit Upload Limit copy | Readability-aware processing with preservation of documents that already fit | Save with the Android file picker |
| Two-sided card copy | Front and back placed on one A4 or Letter page after zoom/pan review | Save with the Android file picker |
| Editable Word document | Export a supported page layout to DOCX and review the result in your word processor | Save a separate .docx |
| Table or receipt | Correct a table grid before CSV export, or review the receipt or table for an Excel report | Save a separate .csv or .xlsx |
| Presentation | Create slides from page images or supported reviewed text, image and shape objects | Save a separate .pptx |
| Filled PDF form | Fill supported AcroForm fields, review them and keep the source for future use | Save a separate editable PDF |
| Password-protected PDF | From document preview, choose **More → Password-protected PDF**, enter and confirm an opening password, then prepare the encrypted copy | Save or share the encrypted PDF and send the password separately |
| Shared document | Prepared locally | Sent only after the user selects a target in Android Sharesheet |

Office export supports the layouts described above. Importing a Word, Excel or PowerPoint file to convert it to PDF is unavailable in 1.10.0.

## Translate recognized text

On a supported 64-bit ARM device running Android 15 or later, open **More → Offline languages**. In the Play edition, choose a language, review the download size and confirm. In the standalone APK, use the advanced local import with a compatible language pack. The standalone APK contains the runtime for supported devices and ships without models.

French, German, Italian, Spanish, Japanese, Korean, Chinese, Hindi, Marathi and Nepali share one download for translation from English. Romanian supports English to Romanian. Irish supports both directions with English. Open the document’s recognized text, choose **Translate text**, review and edit the result, then save or share a TXT file or a searchable, reflowed PDF. The translated PDF uses a new layout.

## Library and document tools

The app-private library can retain document pages, thumbnails, titles, timestamps, page order and edits, folder assignments, and optional saved OCR text. You can reopen and edit a saved document, use folders and subfolders, sort the library, search titles or recognized text, and jump to matching pages.

Share-Safe creates a separate copy with destructive blackout redaction and optional watermarking. Use it when the recipient must not recover the covered content. Fit Upload Limit prioritizes readability and may exceed a very small target.

RME can also merge documents and split or extract pages. The optional **Tools → Google auto scan** session has a 20-page limit, while migration, import, backup, and restore can preserve longer documents without silently truncating them.

## Storage and sharing boundaries

RME PDF Scanner does not provide cloud storage or a proprietary document backend. Its persistent library is local and app-private. The Android file picker lets the user choose an export or backup destination, which may be device storage or an installed external provider. RME PDF Scanner does not receive that provider's account credentials or control its retention practices.

Temporary app-private files may be created for importing, processing, or sharing. External viewers, storage providers, and share targets apply their own terms and privacy policies once a user selects them. RME's private library and database are excluded from Android automatic backup and device transfer. Portable backup and restore occur only when the user explicitly starts them.

## Common issues

- The final filename and destination are controlled by the system picker or selected provider.
- Changing from the Google Play build to a GitHub APK, or back, may require uninstalling the current app because the channels use different signing certificates. Create and verify a portable backup first.
- A deleted library document can be restored from **Recycle bin** until permanently removed. The imported original and previously exported copies remain wherever you saved them.

## Related pages

- [Overview](overview.md)
- [Getting started](getting-started.md)
- [Privacy and support](privacy-and-support.md)
