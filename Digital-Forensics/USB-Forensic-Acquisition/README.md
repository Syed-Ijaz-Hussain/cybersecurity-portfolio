# USB Forensic Acquisition & Evidence Integrity Verification

A practical digital forensics project documenting the physical acquisition of a USB storage device and verification of the resulting forensic image using Exterro FTK Imager.

<p align="center">
  <img src="https://img.shields.io/badge/Activity-Physical%20Acquisition-176B87?style=flat-square" alt="Physical acquisition">
  <img src="https://img.shields.io/badge/Image%20Format-E01-287A55?style=flat-square" alt="E01 image format">
  <img src="https://img.shields.io/badge/Integrity-MD5%20%7C%20SHA--1-6B5B95?style=flat-square" alt="Hash verification">
</p>

## 1. Project Overview

This project documents the acquisition of a physical USB storage device using **Exterro FTK Imager 4.7.3.81**.

The device was acquired in E01 forensic image format. FTK Imager subsequently reported successful verification of the MD5 and SHA-1 hash values.

This project is limited to device identification, physical acquisition, image creation, integrity verification, and related documentation. It does not claim a content examination or deleted-file recovery.

## 2. Objectives

- Identify and document the USB storage device.
- Perform physical-drive acquisition using FTK Imager.
- Create a forensic image in E01 format.
- Verify image integrity using MD5 and SHA-1.
- Preserve the acquisition details, screenshots, report, and activity log.
- Clearly document the scope and limitations of the practical.

## 3. Tools and Environment

| Tool | Version | Documented use |
|---|---|---|
| Exterro FTK Imager | 4.7.3.81 | Physical acquisition, E01 creation, and image verification |
| Windows PowerShell | 5.1 | Physical disk identification |

The tool versions above are the versions recorded for this practical. No additional tool or write-blocker use is claimed.

## 4. Evidence Information

| Attribute | Recorded information |
|---|---|
| Evidence ID | E-001 |
| Source type | Physical USB storage device |
| Device model | VendorCo ProductCode USB Device |
| Interface | USB |
| Removable drive | True |
| Source data size | 7680 MB |
| Bytes per sector | 512 |
| Sector count | 15,728,640 |

The device serial number is intentionally excluded from this public documentation.

**Case metadata note:** The original FTK Imager acquisition report left the Case Number, Evidence Number, Unique Description, Examiner, and Notes fields blank. The portfolio identifiers `FTK-CASE-001` and `E-001`, and the examiner name, are maintained separately as portfolio documentation metadata.

Detailed record: [Evidence description](./01-Evidence-Information/evidence-description.md).

## 5. Acquisition Details

| Attribute | Recorded result |
|---|---|
| Acquisition tool | Exterro FTK Imager 4.7.3.81 |
| Acquisition method | Physical Drive |
| Image format | E01 |
| Image filename | `E-001_USB_Forensic_Image` |
| Number of segments | 6 |
| Acquisition started | 28 November 2026, 12:39:59 |
| Acquisition finished | 28 November 2026, 12:48:03 |

The six segments recorded in the acquisition report are:

1. `E-001_USB_Forensic_Image.E01`
2. `E-001_USB_Forensic_Image.E02`
3. `E-001_USB_Forensic_Image.E03`
4. `E-001_USB_Forensic_Image.E04`
5. `E-001_USB_Forensic_Image.E05`
6. `E-001_USB_Forensic_Image.E06`

- [Acquisition methodology](./02-Acquisition-Process/acquisition-methodology.md)
- [Acquisition settings](./02-Acquisition-Process/acquisition-settings.md)

## 6. Hash Verification

The following values were recorded in the FTK Imager acquisition report:

| Algorithm | Recorded hash | Reported verification |
|---|---|---|
| MD5 | `d2e9b10993c118049a843d83bb9ebf5b` | Verified |
| SHA-1 | `8adf9b9b22a0944a03a3e5876cf08eca8c7db359` | Verified |

**Verification interval:** 28 November 2026, 12:48:03–12:48:57.

FTK Imager reported that both computed hash values matched their corresponding verification values. The report also recorded that no bad blocks were found in the image.

Detailed record: [Hash verification](./04-Hash-Verification/hash-verification.md).

## 7. Practical Evidence and Screenshots

The screenshots below are the files stored in this project's screenshot directory. Select an image to view the original.

| Step | Screenshot |
|---|---|
| 1. PowerShell disk identification | [01-powershell-disk-identification.png](./03-Screenshots/01-powershell-disk-identification.png) |
| 2. USB partition verification | [02-usb-partition-verification.png](./03-Screenshots/02-usb-partition-verification.png) |
| 3. USB properties | [03-usb-properties.jpg](./03-Screenshots/03-usb-properties.jpg) |
| 4. Disk Management | [04-disk-management.jpg](./03-Screenshots/04-disk-management.jpg) |
| 5. FTK source selection | [05-source-selection.jpg](./03-Screenshots/05-source-selection.jpg) |
| 6. E01 image type | [06-image-type-e01.jpg](./03-Screenshots/06-image-type-e01.jpg) |
| 7. Create image summary | [07-create-image-summary.jpg](./03-Screenshots/07-create-image-summary.jpg) |
| 8. Image destination settings | [08-image-destination-settings.jpg](./03-Screenshots/08-image-destination-settings.jpg) |
| 9. Acquisition progress | [09-acquisition-progress.jpg](./03-Screenshots/09-acquisition-progress.jpg) |
| 10. Verification result | [10-verification-result.jpg](./03-Screenshots/10-verification-result.jpg) |

[Open the screenshot gallery and walkthrough video](./03-Screenshots/README.md).

## 8. Findings

The documented acquisition report supports the following results:

- A physical USB acquisition was performed using FTK Imager 4.7.3.81.
- The output was created in E01 format and comprised six segments.
- FTK Imager reported MD5 verification as successful.
- FTK Imager reported SHA-1 verification as successful.
- The acquisition report recorded no bad blocks in the image.

These are acquisition and integrity-verification results only. They are not findings about the contents, user activity, or presence of deleted data on the USB device.

## 9. Scope and Limitations

**Included in this practical:**

- Physical USB identification
- Physical-drive acquisition
- E01 image creation
- MD5 and SHA-1 verification
- Acquisition screenshots and documentation

**Not included in this practical:**

- Deleted-file recovery
- File-system examination
- Evidence content analysis
- Interpretation of recovered data

Hardware write-blocker usage is not documented in the available acquisition report. Therefore, this project makes no claim that a hardware write blocker was used or that hardware write protection was verified.

The original E01 image segments and any private case data are not included in this public repository.

## 10. Project Documentation

| Document | Purpose |
|---|---|
| [Evidence description](./01-Evidence-Information/evidence-description.md) | Evidence source and recorded device details |
| [Acquisition process](./02-Acquisition-Process/README.md) | Acquisition documentation index |
| [Acquisition methodology](./02-Acquisition-Process/acquisition-methodology.md) | Recorded acquisition procedure |
| [Acquisition settings](./02-Acquisition-Process/acquisition-settings.md) | Acquisition configuration |
| [Hash verification](./04-Hash-Verification/hash-verification.md) | Recorded hash values and verification |
| [Forensic report](./05-Forensic-Report/final-report.md) | Final acquisition report |
| [Evidence activity log](./06-Logs/evidence-activity-log.md) | Recorded activity history |
| [Screenshot gallery](./03-Screenshots/README.md) | Screenshot descriptions and walkthrough |

## 11. Conclusion

The physical USB acquisition was completed using Exterro FTK Imager 4.7.3.81. The resulting E01 image contained six segments. FTK Imager reported successful MD5 and SHA-1 verification and reported no bad blocks in the image.

The project documents the acquisition and integrity-verification stages only; further forensic examination is outside its stated scope.

## 12. Author

**Syed Ijaz Hussain**  
BS Cyber Security  
Digital Forensics & Cybercrime Investigation

## Project Status

- Physical USB identification: Documented
- Physical acquisition: Completed
- E01 image creation: Completed
- MD5 verification: Reported verified
- SHA-1 verification: Reported verified
- Screenshots: Present in repository
- Methodology and supporting records: Documented
- Content examination / deleted-file recovery: Not part of this project
