# FAQ

## Purpose
Answer common cross-product questions for SynapseWorks products.

## Who it is for
- Jira administrators
- Browser extension users and reviewers
- Product owners and delivery managers
- Security and compliance reviewers

## Prerequisites
- Access to this documentation set
- Access to the relevant product environment for checks

## Steps
1. Check product scope first: Jira Apps, Browser Tools, or Android Apps.
2. Match your question to setup, workflow, export, security/data, or privacy topics.
3. If unresolved, follow the support process in [Support](support.md).

## FAQ
### What product groups does SynapseWorks document?
- Jira Apps: Synapse and Decision Register for Jira.
- Browser Tools: Submit Guard Chrome extension.
- Android Apps: RME: Private PDF Scanner.

### Does Synapse replace Atlassian AI or Rovo?
No. Synapse complements Atlassian AI/Rovo by enforcing consistent execution structure through subtasks and validation, instead of only providing suggestions.

### Which app is read-only in Jira?
Decision Register is read-only against Jira issue data and change history.

### Which app can create Jira artefacts?
Synapse can create subtasks from generated requirement previews.

### Where are user preferences stored?
- Decision Register: per-user preferences in Forge storage (`storage:app`).
- Synapse: auto-generate-on-open preference in browser `localStorage`.
- Submit Guard: local extension settings in `chrome.storage.local`.

### Are Jira credentials stored by SynapseWorks Jira apps?
No. Jira credentials are not stored by SynapseWorks Jira apps.

### Is Submit Guard a Jira or Atlassian product?
No. Submit Guard is a Chrome extension for browser workflows.

### Is RME PDF Scanner publicly available on Google Play?
Yes. Use the [Google Play listing](https://play.google.com/store/apps/details?id=org.synapseworks.pageharbor) to update a Play installation. The [1.9.0 standalone APK](https://github.com/lucianRME/rme-pdf-scanner/releases/tag/v1.9.0) is also available. Play and standalone editions use different signing certificates. See [Getting started](../rme-pdf-scanner/getting-started.md) before switching.

### Does RME PDF Scanner upload documents to SynapseWorks?
No. Scanning, OCR and supported translation run on the device. **Save to RME** keeps a private library copy. You choose whether to export, share or copy content to the clipboard. See [Privacy and support](../rme-pdf-scanner/privacy-and-support.md) for Google resource downloads, SDK diagnostics and handling by receiving apps.

### Can I resume an interrupted scan?
If **More → Recover unfinished scans** was enabled, reopen RME and tap **Resume** to load the last completed draft. [Draft recovery](../rme-pdf-scanner/getting-started.md#resume-an-unfinished-scan) is optional and saves one draft on the device.

### Can I hide only some occurrences of a name?
Yes. Use [Search and redact](../rme-pdf-scanner/workflow.md#search-and-redact), select individual matches and review every page. OCR can miss words. Share the new image-only PDF. The original still includes the name.

### Why are PDFs appearing in Downloads while delivery is paused?
Automatic phone copies and computer delivery have separate controls. Use **Stop creating phone copies** in Scanner to stop new copies. [Review delivery and existing files separately](../rme-pdf-scanner/privacy-and-support.md#automatic-filing-and-computer-delivery).

### Can I move my RME library to another installation or phone?
Yes. Restore any items you want to keep from the **Recycle bin** first. Create a portable backup, optionally protect it with a password, and verify that you can access the file before uninstalling RME or switching installation channels.

### Why did 1.7.2 refuse my camera photo?

Version 1.7.2 could reject ordinary high-resolution photos before preparing a smaller working image. Install the latest update and retry the original through **Import**. The fix was verified with 13 MP and 48 MP photos. Safety limits still apply. See [photo import troubleshooting](../rme-pdf-scanner/getting-started.md#common-issues).

### Does Submit Guard send form contents to SynapseWorks?
No. Submit Guard is local-only, has no SynapseWorks backend, and does not send form contents to SynapseWorks.

## Common issues
- "Feature mismatch": verify whether you are reading the correct product docs (`docs/synapse/*`, `docs/decision-register/*`, `docs/submit-guard/*`, or `docs/rme-pdf-scanner/*`).
- "Permission errors": confirm Jira project permissions and app installation state.
- "Submit Guard does not appear": confirm the extension is installed and enabled for the current site.

## Related pages
- [Documentation index](../index.md)
- [Trust and security overview](trust-security.md)
- [Support](support.md)
- [Synapse security and data](../synapse/security-data.md)
- [Decision Register security and data](../decision-register/security-data.md)
- [Submit Guard privacy](../submit-guard/privacy.md)
- [RME: Private PDF Scanner privacy and support](../rme-pdf-scanner/privacy-and-support.md)
