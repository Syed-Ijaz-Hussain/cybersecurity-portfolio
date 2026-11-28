# Forensic Acquisition Methodology

## 1. Introduction

This document describes the methodology used to acquire a physical USB storage device using Exterro FTK Imager 4.7.3.81.

The acquisition was performed using the Physical Drive method. The resulting forensic image was saved in E01 format and subsequently verified using MD5 and SHA-1 hash algorithms.

## 2. Acquisition Objectives

The objectives of this practical were:

- Identify the physical USB storage device.
- Confirm the source device information.
- Perform physical forensic image acquisition.
- Create a forensic image in E01 format.
- Calculate cryptographic hash values.
- Verify the acquired image against its stored verification hashes.
- Document the acquisition process and results.

## 3. Tools and Environment

| Tool | Version / Details | Purpose |
|---|---|---|
| Exterro FTK Imager | 4.7.3.81 | Forensic acquisition and verification |
| Windows PowerShell | 5.1 | Physical disk identification |
| Windows | Windows 10 Pro | Operating environment |

## 4. Evidence Source Identification

The source device was identified using Windows PowerShell.

### 4.1 Physical Disk Identification

The following command was used:

```powershell
Get-Disk | Format-Table Number, FriendlyName, SerialNumber, BusType, Size, OperationalStatus
```

The USB device was identified as:

| Attribute | Result |
|---|---|
| Physical Disk Number | Disk 1 |
| Device Name | VendorCo ProductCode |
| Bus Type | USB |
| Capacity | 8,053,063,680 bytes |
| Operational Status | Online |

### 4.2 Drive Letter Mapping

The following command was used to identify the physical disk associated with drive H:

```powershell
Get-Partition -DriveLetter H | Get-Disk |
Format-List Number, FriendlyName, SerialNumber, BusType, Size
```

The result identified drive H: as a partition on Physical Disk 1.

## 5. Acquisition Method

**Selected Method:** Physical Drive Imaging

**Forensic Tool:** Exterro FTK Imager 4.7.3.81

**Image Format:** E01

The acquisition report identifies the source type as Physical and records the source device as VendorCo ProductCode USB Device.

## 6. Acquisition Procedure

The acquisition workflow consisted of the following activities:

### Step 1 — Source Device Identification

The USB storage device was connected and identified using Windows PowerShell.

### Step 2 — FTK Imager Preparation

Exterro FTK Imager 4.7.3.81 was used for the forensic imaging procedure.

### Step 3 — Physical Drive Selection

The Physical Drive acquisition method was used to acquire the USB storage device.

### Step 4 — Image Format

The forensic image was created in E01 format.

### Step 5 — Image Destination

The acquisition report records the following image destination:

`Evidence-Images/E-001_USB_Forensic_Image`

### Step 6 — Image Acquisition

FTK Imager performed the physical drive acquisition.

The acquisition report recorded six image segments:

- E-001_USB_Forensic_Image.E01
- E-001_USB_Forensic_Image.E02
- E-001_USB_Forensic_Image.E03
- E-001_USB_Forensic_Image.E04
- E-001_USB_Forensic_Image.E05
- E-001_USB_Forensic_Image.E06

### Step 7 — Hash Calculation

FTK Imager recorded MD5 and SHA-1 computed hash values during acquisition.

### Step 8 — Image Verification

The acquired image was verified using FTK Imager's image verification process.

Both MD5 and SHA-1 verification results were reported as verified.

## 7. Actual Acquisition Details

| Attribute | Recorded Result |
|---|---|
| Acquisition Tool | Exterro FTK Imager 4.7.3.81 |
| Acquisition Method | Physical |
| Source Device | VendorCo ProductCode USB Device |
| Source Interface | USB |
| Source Data Size | 7680 MB |
| Image Format | E01 |
| Image Segments | 6 |
| Acquisition Started | 28 November 2026, 12:39:59 |
| Acquisition Finished | 28 November 2026, 12:48:03 |

## 8. Acquisition Hash Values

| Algorithm | Computed Hash |
|---|---|
| MD5 | `d2e9b10993c118049a843d83bb9ebf5b` |
| SHA-1 | `8adf9b9b22a0944a03a3e5876cf08eca8c7db359` |

## 9. Image Verification

The image verification process was completed using Exterro FTK Imager.

| Verification Attribute | Result |
|---|---|
| Verification Started | 28 November 2026, 12:48:03 |
| Verification Finished | 28 November 2026, 12:48:57 |
| MD5 | Verified |
| SHA-1 | Verified |
| Bad Blocks | No bad blocks found in image |

Both computed hash values matched their stored verification hashes according to the acquisition report.

## 10. Forensic Handling Considerations

- The original USB device should be preserved without modification.
- A hardware write blocker is recommended when acquiring original digital evidence.
- Hardware write-blocker usage was not established in the available acquisition report.
- The original acquisition report should be retained securely.
- The acquired image segments should be preserved together.
- Public documentation should not expose device serial numbers or private evidence data.

## 11. Scope Limitations

This methodology covers physical USB drive acquisition and image integrity verification.

It does not cover:

- File-system analysis.
- Deleted-file recovery.
- Content examination.
- Evidence interpretation.
- Expert reporting or courtroom presentation.

## 12. Conclusion

The physical USB storage device was acquired using Exterro FTK Imager 4.7.3.81.

The acquisition produced six E01 image segments. FTK Imager subsequently reported successful MD5 and SHA-1 image verification, with no bad blocks found in the image.

The acquisition and verification activities were documented as part of this digital forensics practical project.

## 13. Acquisition Status

| Activity | Status |
|---|---|
| Source identification | Completed |
| Physical drive acquisition | Completed |
| E01 image creation | Completed |
| MD5 hash verification | Verified |
| SHA-1 hash verification | Verified |
| Acquisition documentation | Prepared |
