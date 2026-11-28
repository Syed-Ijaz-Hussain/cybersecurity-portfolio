# Evidence Source

## Objective
Identify the acquired forensic image that will be added to Autopsy.

## Evidence Source Details
- Original device: 8 GB USB flash drive
- Image format: E01
- Acquisition software: FTK Imager 4.7.3.81
- Evidence image name shown in the lab instructions: `E-001_USB_Forensic_Image.E01`

## Procedure
1. Open the created Autopsy case.
2. Select **Add Data Source**.
3. Choose **Disk Image or VM File**.
4. Browse to the FTK Imager evidence-image folder.
5. Select the first E01 segment: `E-001_USB_Forensic_Image.E01`.
6. Do not select each segment separately; the instructions state that Autopsy should recognize the segmented image.
7. Continue to the ingest configuration and data-source addition steps.

## Notes
The source document does not specify a particular time-zone selection. Choose the setting appropriate to the evidence timestamps and record the choice made during the actual examination.
