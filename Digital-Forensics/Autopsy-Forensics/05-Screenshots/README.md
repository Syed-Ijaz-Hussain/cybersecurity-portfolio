# Autopsy Forensic Analysis Screenshots

This directory contains visual documentation organized by investigation phases for the Autopsy examination of **`E-001_USB_Forensic_Image.E01`** (Case: `USB-Forensic-Analysis` / `FTK-CASE-001`).

---

## 01. Case Creation
- **Welcome Screen:** `01-case-creation/01-autopsy-welcome-screen.png` — Autopsy launch and New Case option.
- **New Case Information:** `01-case-creation/02-new-case-information.png` — Case Name (`USB-Forensic-Analysis`) and base directory setup.
- **Optional Information:** `01-case-creation/03-case-optional-information.png` — Case number (`FTK-CASE-001`) and examiner details (`Syed Ijaz Hussain`).

## 02. Data Source Addition
- **Select Data Source Type:** `02-data-source/05-select-disk-image-or-vm-file.png` — Selecting Disk Image or VM File.
- **E01 Image Selected:** `02-data-source/06-e01-image-selected.png` — Selecting the first segment `E-001_USB_Forensic_Image.E01`.

## 03. File System Analysis
- **File System Overview:** `03-file-system-analysis/09-file-system-overview.png` — Directory tree and volume structure.
- **File System File List:** `03-file-system-analysis/10-file-system-file-list.png` — Detailed file listing with timestamps and metadata.

## 04. Deleted File Analysis
- **Deleted Files View:** `04-deleted-file-analysis/11-deleted-files-view.png` — Tree view highlighting deleted files category.
- **Deleted Files List:** `04-deleted-file-analysis/12-deleted-files-list.png` — Recovered and deleted file directory entries.

## 05. Keyword Search
- **Keyword Search Settings:** `05-keyword-search/13-keyword-search-settings.png` — Exact match and substring keyword search configuration.

## 07. Artifact Analysis
- **File Artifact Analysis:** `07-artifact-analysis/15-file-artifact-analysis.png` — Extracted metadata, MIME types, and document properties.
- **Image Gallery Analysis:** `07-artifact-analysis/16-image-gallery-analysis.png` — Visual thumbnail gallery view of media files.

## 08. Timeline Analysis
- **Timeline Event Details:** `08-timeline-analysis/17-timeline-event-details.png` — Chronological event listing with modified/accessed/created timestamps.
- **Timeline Overview:** `08-timeline-analysis/18-timeline-overview.png` — Graphical activity bar chart across chronological intervals.

## 09. Report Generation
- **Report Generation:** `09-report-generation/20-autopsy-forensic-report.png` — HTML / Excel report export wizard.

---

> [!NOTE]
> All original evidence images, case database files (`autopsy.db`), and unredacted working files are preserved locally and excluded via `.gitignore`.
