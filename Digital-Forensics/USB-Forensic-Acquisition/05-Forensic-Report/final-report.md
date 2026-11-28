# Final Forensic Acquisition Report

## 1. Project Information

- **Project:** USB Forensic Imaging & Integrity Verification
- **Project Case ID:** FTK-CASE-001
- **Evidence ID:** E-001
- **Examiner:** Syed Ijaz Hussain
- **Forensic Tool:** Exterro FTK Imager 4.7.3.81

## 2. Investigation Objective

The objective of this practical was to create a forensic image of a USB storage device and verify the integrity of the acquired image using cryptographic hash values.

## 3. Evidence Description

| Attribute | Details |
|---|---|
| Evidence ID | E-001 |
| Evidence Type | USB Storage Device |
| Source Type | Physical Drive |
| Device Model | VendorCo ProductCode USB Device |
| Interface | USB |
| Removable Drive | Yes |
| Source Data Size | 7680 MB |
| Sector Count | 15,728,640 |
| Bytes per Sector | 512 |

## 4. Acquisition Details

- **Tool:** Exterro FTK Imager 4.7.3.81
- **Acquisition Method:** Physical Drive Imaging
- **Image Format:** E01
- **Image Filename:** E-001_USB_Forensic_Image
- **Number of Segments:** 6
- **Acquisition Started:** 28 November 2026, 12:39:59
- **Acquisition Finished:** 28 November 2026, 12:48:03

### Image Segments

1. E-001_USB_Forensic_Image.E01
2. E-001_USB_Forensic_Image.E02
3. E-001_USB_Forensic_Image.E03
4. E-001_USB_Forensic_Image.E04
5. E-001_USB_Forensic_Image.E05
6. E-001_USB_Forensic_Image.E06

## 5. Hash Values

| Algorithm | Computed Hash |
|---|---|
| MD5 | `d2e9b10993c118049a843d83bb9ebf5b` |
| SHA-1 | `8adf9b9b22a0944a03a3e5876cf08eca8c7db359` |

## 6. Image Verification

- **Verification Started:** 28 November 2026, 12:48:03
- **Verification Finished:** 28 November 2026, 12:48:57
- **MD5 Result:** Verified
- **SHA-1 Result:** Verified
- **Bad Blocks:** No bad blocks found in image

Both hash values were successfully verified by FTK Imager.

## 7. Findings

1. The USB device was identified as a physical USB storage device.
2. A forensic image was created in E01 format.
3. The image was stored in six segments.
4. MD5 and SHA-1 verification completed successfully.
5. No bad blocks were reported in the image.

## 8. Conclusion

The USB forensic imaging practical was completed using Exterro FTK Imager 4.7.3.81.

The acquired E01 image was successfully verified using MD5 and SHA-1 checksums. Both verification results were reported as verified by FTK Imager.

The acquisition and verification results have been documented for the project portfolio.

## 9. Limitations and Notes

- The report documents the acquisition and verification activities only.
- No claim is made about the contents or interpretation of the USB data.
- Hardware write-blocker usage has not been documented in the supplied acquisition report.
- The original acquisition report should be retained as supporting evidence.
- The USB serial number is intentionally omitted from this report.

## 10. Project Status

**Forensic Acquisition:** Completed  
**Hash Verification:** Completed  
**Final Report:** Prepared
