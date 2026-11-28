# Evidence Description

## Evidence Item
- Evidence description: 8 GB USB flash drive
- Evidence number: `E-001` (project identifier)
- Forensic image format: E01
- Acquisition tool: FTK Imager 4.7.3.81

## Source Image
The Autopsy examination uses the previously acquired E01 forensic image. The lab document instructs the examiner to select the first segment, `E-001_USB_Forensic_Image.E01`, and allow Autopsy to recognize the segmented image.

## Evidence Integrity
The supplied lab document states that the physical forensic image was verified using MD5 and SHA-1 hashes. It does not provide the hash values on these pages. Record the verified values from the FTK acquisition record if they are required in the final case documentation.

## Handling
Do not examine the original USB directly for this workflow. Use the acquired forensic image as the Autopsy data source.
