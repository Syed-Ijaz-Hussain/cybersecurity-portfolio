# Acquisition & Verification Media

This directory contains chronological screenshots and a full workflow screen recording documenting evidence identification, forensic image acquisition, and hash verification for Evidence ID **E-001**.

---

## Video Walkthrough

A practical acquisition demonstration showing device selection, E01 image configuration, acquisition progress, and hash verification in Exterro FTK Imager:

- **[Forensic Acquisition Walkthrough Video](./forensic-acquisition-walkthrough.mp4)** (`forensic-acquisition-walkthrough.mp4`, 4.81 MB)

---

## 1. PowerShell Physical Disk Identification

Identifies physical disks connected to the system (`Disk 1`, `VendorCo ProductCode`, `USB`, `8,053,063,680` bytes, `Online`).

![PowerShell Physical Disk Identification](01-powershell-disk-identification.png)

## 2. PowerShell Partition-to-Disk Mapping

Confirms drive letter `H:` maps to Physical `Disk 1`.

![PowerShell Partition Verification](02-usb-partition-verification.png)

## 3. Windows Drive Properties (`H:`)

Shows volume label `ESD-ISO`, `NTFS` file system, `417 MB` used space, `7.09 GB` free space, and `7.49 GB` (`8,051,994,624` bytes) capacity.

![Windows USB Drive Properties](03-usb-properties.jpg)

## 4. Windows Disk Management

Displays `Disk 1` (`7.50 GB`, Removable, Online) and its active primary `NTFS` partition (`ESD-ISO (H:)`).

![Windows Disk Management](04-disk-management.jpg)

## 5. FTK Imager — Source Selection

Selects **Physical Drive** as the source evidence type in Exterro FTK Imager `4.7.3.81`.

![FTK Imager Source Selection](05-source-selection.jpg)

## 6. FTK Imager — Destination Image Type

Selects **E01** as the destination forensic image format.

![FTK Imager E01 Image Type](06-image-type-e01.jpg)

## 7. FTK Imager — Create Image Summary

Confirms `\\.\PHYSICALDRIVE1` as the image source and **Verify images after they are created** enabled.

![FTK Imager Create Image Summary](07-create-image-summary.jpg)

## 8. FTK Imager — Image Destination & Segment Settings

Records image filename `E-001_USB_Forensic_Image`, **Image Fragment Size: `1500` MB**, **Compression: `4`**, and **Use AD Encryption: unchecked**.

![FTK Imager Image Destination Settings](08-image-destination-settings.jpg)

## 9. FTK Imager — Acquisition Progress

Shows `Creating Image...` in progress for `\\.\PHYSICALDRIVE1`.

![FTK Imager Acquisition Progress](09-acquisition-progress.jpg)

## 10. FTK Imager — Image Verification Results

Shows `Match` for both **MD5** (`d2e9b10993c118049a843d83bb9ebf5b`) and **SHA-1** (`8adf9b9b22a0944a03a3e5876cf08eca8c7db359`), and **Bad block(s) in image: No bad blocks found in image**.

![FTK Imager Verification Results](10-verification-result.jpg)
