# Adding the E01 Data Source

## Objective
Add the previously acquired USB forensic image to the Autopsy case.

## Procedure
1. Open the created case.
2. Select **Add Data Source**.
3. Select **Disk Image or VM File**.
4. Click **Next**.
5. Browse to the FTK Imager evidence-image folder.
6. Select `E-001_USB_Forensic_Image.E01`, the first segment of the segmented image.
7. Continue through the data-source wizard.
8. Review the time-zone setting and choose the setting appropriate to the evidence timestamps.
9. Continue to the ingest configuration and add the data source.

## Important
Do not select each E01 segment individually. The lab document states that Autopsy should recognize the segmented image when the first segment is selected.

## Screenshot
Add the data-source selection screenshot to `05-Screenshots/02-data-source/`.
