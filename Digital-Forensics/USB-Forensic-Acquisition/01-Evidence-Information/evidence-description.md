# Evidence Description

## 1. Case Information

| Attribute | Details |
|---|---|
| Case ID | FTK-CASE-001 |
| Evidence ID | E-001 |
| Project Name | USB Forensic Imaging & Integrity Verification |
| Examiner | Syed Ijaz Hussain |
| Evidence Type | USB Storage Device |

## 2. Initial Evidence Identification

| Attribute | Details |
|---|---|
| Drive Letter | H: |
| Volume Label | ESD-ISO |
| File System | NTFS |
| Reported Capacity | 8 GB (7.49 GB / 8,051,994,624 bytes in Windows Properties) |
| Used / Free Space | 417 MB used / 7.09 GB free |
| Bus Type | USB |
| Operational Status | Online |

## 3. Verified Physical Device Information

The physical USB device was identified using Windows PowerShell.

| Attribute | Verified Details |
|---|---|
| Physical Disk Number | Disk 1 |
| Device Name | VendorCo ProductCode |
| Drive Letter | H: |
| Bus Type | USB |
| Capacity | 8,053,063,680 bytes |
| Operational Status | Online |

**Verification Commands:**

```powershell
Get-Disk | Format-Table Number, FriendlyName, SerialNumber, BusType, Size, OperationalStatus
```

```powershell
Get-Partition -DriveLetter H | Get-Disk |
Format-List Number, FriendlyName, SerialNumber, BusType, Size
```

**Note:** Windows identifies the device as VendorCo ProductCode. The initially reported HP manufacturer identity has not been independently verified.

**Supporting Screenshots:** [PowerShell Disk Identification](../03-Screenshots/01-powershell-disk-identification.png) | [PowerShell Partition Verification](../03-Screenshots/02-usb-partition-verification.png) | [Windows USB Properties](../03-Screenshots/03-usb-properties.jpg) | [Windows Disk Management](../03-Screenshots/04-disk-management.jpg)

## 4. FTK Imager Source Information

The acquisition report recorded the following physical source information:

| Attribute | Recorded Information |
|---|---|
| Source Type | Physical |
| Drive Model | VendorCo ProductCode USB Device |
| Drive Interface Type | USB |
| Removable Drive | True |
| Source Data Size | 7680 MB |
| Cylinders | 979 |
| Tracks per Cylinder | 255 |
| Sectors per Track | 63 |
| Bytes per Sector | 512 |
| Sector Count | 15,728,640 |

## 5. Evidence Acquisition Reference

| Attribute | Details |
|---|---|
| Acquisition Tool | Exterro FTK Imager 4.7.3.81 |
| Acquisition Method | Physical Drive |
| Image Format | E01 |
| Image Filename | E-001_USB_Forensic_Image |
| Image Segments | 6 |
| Acquisition Date | 28 November 2026 |

## 6. Evidence Integrity Reference

The following hash values were recorded in the FTK Imager report.

| Algorithm | Hash Value | Verification |
|---|---|---|
| MD5 | `d2e9b10993c118049a843d83bb9ebf5b` | Verified |
| SHA-1 | `8adf9b9b22a0944a03a3e5876cf08eca8c7db359` | Verified |

**Bad Blocks:** No bad blocks found in image.

## 7. Privacy and Handling Notes

- The USB serial number is intentionally excluded from this public documentation.
- The original evidence image segments should be preserved securely.
- The original USB device should not be modified during forensic handling.
- Hardware write-blocker usage has not been established in the available acquisition report.
- The actual acquisition report should be retained as supporting documentation.

## 8. Evidence Identification Status

- Initial USB identification: Completed
- Physical device identification: Completed
- FTK Imager source information: Recorded
- Forensic acquisition: Completed
- Hash verification: Verified

