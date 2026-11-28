# Acquisition Process

This section documents the forensic acquisition of the USB evidence identified as **E-001** using Exterro FTK Imager.

The acquisition was performed on 28 November 2026. The physical USB source was imaged in E01 format, and the resulting image was verified using MD5 and SHA1.

## Documentation

| Document | Description |
|---|---|
| [Acquisition Methodology](acquisition-methodology.md) | Describes the acquisition procedure and workflow |
| [Acquisition Settings](acquisition-settings.md) | Records the available acquisition configuration |
| [Evidence Activity Log](../06-Logs/evidence-activity-log.md) | Chronological summary of acquisition and verification activities |

## Acquisition Summary

| Field | Details |
|---|---|
| Evidence ID | E-001 |
| Source | Physical USB device |
| Source Drive | H: |
| Image Format | E01 |
| Image Segments | 6 |
| Hash Algorithms | MD5 and SHA1 |
| Verification | Successful |
| Bad Blocks | None reported |

## Evidence Image

The forensic image was saved in the project's `Evidence-Images` directory.

The original image segments should be stored securely and excluded from public GitHub uploads.

## Verification

The FTK Imager report recorded successful MD5 and SHA1 verification of the acquired image.

Refer to [Hash Verification](../04-Hash-Verification/hash-verification.md) for the documented hash values and verification results.

## Scope

This section covers source identification, physical acquisition, image configuration, and image verification.

It does not document forensic analysis or interpretation of the evidence.