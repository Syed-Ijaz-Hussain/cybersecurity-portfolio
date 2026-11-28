# Autopsy — USB Forensic Analysis

## Project Overview
This project documents the examination of an acquired USB forensic image using Autopsy. The source document describes a workflow from case creation and evidence-image import through file-system examination, deleted-file examination, keyword searching, artifact review, timeline analysis, and report generation.

## Case Details
- Case Name: `USB-Forensic-Analysis`
- Case Number: `FTK-CASE-001`
- Evidence Number: `E-001` (used in the related FTK project documentation)
- Examiner: `Syed Ijaz Hussain`
- Evidence: 8 GB USB flash drive
- Image Format: E01
- Acquisition Tool: FTK Imager 4.7.3.81
- Examination Tool: Autopsy

## Project Contents
- `01-Case-Information/` — case and evidence information
- `02-Evidence-Preparation/` — source image and verification information
- `03-Autopsy-Analysis/` — documented examination activities
- `04-Findings/` — space to record actual observations
- `05-Screenshots/` — screenshots organized by activity
- `06-Final-Report/` — final report and summary
- `07-Logs/` — activity log

## Examination Workflow
1. Create an Autopsy case.
2. Add the E01 forensic image as a data source.
3. Allow Autopsy to process the image.
4. Examine the file system.
5. Examine deleted-file entries.
6. Perform keyword searches.
7. Review available extracted artifacts.
8. Examine the timeline.
9. Generate the Autopsy forensic report.

## Evidence Handling Note
The forensic image and Autopsy case database are working evidence and case data. Keep them outside this documentation folder and do not upload them to a public GitHub repository. Upload only sanitized documentation and screenshots.

## Reporting Status
This repository contains procedure documentation based on the supplied lab document. Actual findings, counts, recovery results, and conclusions must be entered only after confirming them in Autopsy.
