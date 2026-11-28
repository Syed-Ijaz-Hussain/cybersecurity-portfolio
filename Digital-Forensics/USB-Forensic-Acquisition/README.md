# USB Forensic Acquisition & Evidence Integrity Verification

A practical digital forensics project documenting physical USB drive acquisition and forensic image integrity verification using Exterro FTK Imager.

## 1. Project Overview

This project demonstrates the acquisition of a physical USB storage device using Exterro FTK Imager 4.7.3.81.

The device was acquired in E01 forensic image format. After acquisition, the image was verified using MD5 and SHA-1 hash algorithms.

Both hash verification results were reported as verified by FTK Imager.

## 2. Project Objectives

- Identify and document a USB storage device.
- Perform physical drive acquisition.
- Create a forensic image in E01 format.
- Verify image integrity using MD5 and SHA-1.
- Document acquisition and verification results.
- Maintain organized forensic documentation.

## 3. Tools Used

| Tool | Version | Purpose |
|---|---|---|
| Exterro FTK Imager | 4.7.3.81 | Forensic acquisition and image verification |
| Windows PowerShell | Windows PowerShell 5.1 | Physical drive identification |

## 4. Evidence Information

| Attribute | Verified Information |
|---|---|
| Evidence ID | E-001 |
| Source Type | Physical |
| Device Model | VendorCo ProductCode USB Device |
| Interface Type | USB |
| Removable Drive | True |
| Source Data Size | 7680 MB |
| Bytes per Sector | 512 |
| Sector Count | 15,728,640 |

**Privacy:** The device serial number is intentionally excluded from this public project documentation.

**FTK Report Note:** In the original FTK Imager acquisition report, `Case Number`, `Evidence Number`, `Unique Description`, `Examiner`, and `Notes` were left blank. `Case ID: FTK-CASE-001`, `Evidence ID: E-001`, and `Examiner: Syed Ijaz Hussain` are documented separately as portfolio case metadata.

## 5. Acquisition Information

| Attribute | Actual Result |
|---|---|
| Acquisition Tool | Exterro FTK Imager 4.7.3.81 |
| Acquisition Method | Physical Drive |
| Image Format | E01 |
| Image Filename | E-001_USB_Forensic_Image |
| Number of Segments | 6 |
| Acquisition Started | 28 November 2026, 12:39:59 |
| Acquisition Finished | 28 November 2026, 12:48:03 |

### E01 Image Segments

The acquisition report lists these six image segments:

1. `E-001_USB_Forensic_Image.E01`
2. `E-001_USB_Forensic_Image.E02`
3. `E-001_USB_Forensic_Image.E03`
4. `E-001_USB_Forensic_Image.E04`
5. `E-001_USB_Forensic_Image.E05`
6. `E-001_USB_Forensic_Image.E06`

## 6. Hash Verification

The following hash values were recorded in the FTK Imager acquisition report.

| Algorithm | Computed Hash | Verification |
|---|---|---|
| MD5 | `d2e9b10993c118049a843d83bb9ebf5b` | Verified |
| SHA-1 | `8adf9b9b22a0944a03a3e5876cf08eca8c7db359` | Verified |

### Verification Details

- **Verification Started:** 28 November 2026, 12:48:03
- **Verification Finished:** 28 November 2026, 12:48:57
- **MD5:** Verified
- **SHA-1:** Verified
- **Bad Blocks:** No bad blocks found in image

Both computed hash values matched the stored verification hashes according to the FTK Imager report.

## 7. Project Folder Structure

```text
FTK-Imager-Forensic-Imaging/
│
├── README.md
├── .gitignore
│
├── 01-Evidence-Information/
│   └── evidence-description.md
│
├── 02-Acquisition-Process/
│   ├── README.md
│   ├── acquisition-methodology.md
│   └── acquisition-settings.md
│
├── 03-Screenshots/
│   ├── README.md (workflow media gallery)
│   ├── forensic-acquisition-walkthrough.mp4 (video recording)
│   └── [10 workflow screenshots]
│
├── 04-Hash-Verification/
│   └── hash-verification.md
│
├── 05-Forensic-Report/
│   └── final-report.md
│
├── 06-Logs/
│   └── evidence-activity-log.md
│
└── Evidence-Images/
    └── [Private E01 image segments]
```

## 8. Scope and Limitations

This practical covers:

- Physical USB drive identification
- Forensic image acquisition
- E01 image creation
- MD5 and SHA-1 verification
- Acquisition documentation

The following activities are outside the scope of this project:

- Deleted-file recovery
- File-system examination
- Evidence content analysis
- Interpretation of recovered data

Hardware write-blocker usage is not documented in the available acquisition report. No claim of hardware write protection is therefore made.

## 9. Conclusion

The physical USB acquisition was completed using Exterro FTK Imager 4.7.3.81.

The resulting forensic image was created in six E01 segments. FTK Imager reported successful verification of both MD5 and SHA-1 hash values. No bad blocks were reported in the image.

The acquisition and verification results have been documented as a practical digital forensics portfolio project.

## 10. Author

**Syed Ijaz Hussain**

BS Cyber Security  
Digital Forensics & Cybercrime Investigation

## Project Status

- Physical acquisition: Completed
- E01 image creation: Completed
- MD5 verification: Verified
- SHA-1 verification: Verified
- Documentation: Prepared
