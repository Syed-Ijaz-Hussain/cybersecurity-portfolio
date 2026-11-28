# Acquisition Settings

## Project Information

| Field | Details |
|---|---|
| Project | FTK Imager USB Forensic Imaging |
| Evidence ID | E-001 |
| Acquisition Tool | Exterro FTK Imager |
| Tool Version | 4.7.3.81 |
| Acquisition Date | 28 November 2026 |

## Source Evidence

| Field | Details |
|---|---|
| Source Type | Physical |
| Device Model | VendorCo ProductCode USB Device |
| Interface | USB |
| Removable | True |
| Source Size | 7680 MB |
| Source Disk | Disk 1 |
| Windows Drive Letter | H: |

The source device was identified as the USB device connected to the system. Windows reported it as Disk 1. The internal system drive was Disk 0 and was not selected as the evidence source.

## Image Configuration

| Setting | Value |
|---|---|
| Image Format | E01 |
| Image Base Name | E-001_USB_Forensic_Image |
| Destination Folder | `Evidence-Images` |
| Image Type | Physical (`\\.\PHYSICALDRIVE1`) |
| Image Fragment Size | 1500 MB |
| Compression Level | 4 (scale 0–9) |
| AD Encryption | Disabled (unchecked) |
| Verify Images After Creation | Enabled (checked) |
| Precalculate Progress Statistics | Disabled (unchecked) |
| Create Directory Listings | Disabled (unchecked) |
| Image Segmentation | Six image segments |

The resulting image files were:

- `E-001_USB_Forensic_Image.E01`
- `E-001_USB_Forensic_Image.E02`
- `E-001_USB_Forensic_Image.E03`
- `E-001_USB_Forensic_Image.E04`
- `E-001_USB_Forensic_Image.E05`
- `E-001_USB_Forensic_Image.E06`

## Hash Configuration

The acquisition report recorded the following hash algorithms:

- MD5
- SHA1

The generated image was verified using both algorithms after acquisition.

## Acquisition and Verification Time

| Activity | Start | Finish |
|---|---|---|
| Acquisition | 12:39:59 | 12:48:03 |
| Image Verification | 12:48:03 | 12:48:57 |

## Verification Result

- MD5 verification: Verified
- SHA1 verification: Verified
- Bad blocks: No bad blocks found in image (recorded in FTK Imager verification results dialog; see [Verification Results Screenshot](../03-Screenshots/10-verification-result.jpg))

## Settings Not Recorded

The supplied acquisition report and screenshots do not confirm the following setting:

- Hardware write-blocker usage

This setting is not claimed in this documentation.

## Documentation Note

This document records the acquisition configuration and results available in the FTK Imager report. It does not replace the original acquisition report or the evidence image files.

The original evidence image segments should be retained securely and should not be uploaded to a public GitHub repository.