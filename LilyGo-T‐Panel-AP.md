The [LilyGo T-Panel S3](https://www.lilygo.cc/products/t-panel-s3?_pos=1&_sid=f6ce2c79c&_ss=r) is a standard off the shelf product from 
Lilygo which can be used as an OEPL AP without modifications with 802.15.4 and Bluetooth based tags.

>[!IMPORTANT]
> The "Lite" version of the T-Panel can not be used as an OEPL AP since it lacks a ESP32-H2 processor. Both other available options will be fine. See [#646](https://github.com/OpenEPaperLink/OpenEPaperLink/issues/646)

## Installing OpenEPaperLink AP firmware on the LilyGo T-Panel

Step 1: Connect the T-Panel's S3 USB port to PC.

Step 2: Force the S3 into programming mode.

![LILYGO-T-Panel_s3](https://github.com/user-attachments/assets/1ffdb6ef-bf77-4777-a7d0-2e77bc4a6ec2)

Step 3: Goto https://install.openepaperlink.de/ and select the T-Panel AP.

![select-t-panel](https://github.com/user-attachments/assets/9c3615cf-7139-43af-b4bc-63d67b87438d)

Step 4:. Click connect

![click_connect](https://github.com/user-attachments/assets/f4a539c7-a5af-4895-a58e-5f5e3f1000a8)

Step 5: Select the COM port corresponding to the T-Panel and click Connect.

![click_connect1](https://github.com/user-attachments/assets/5b2690c7-c339-4584-bc30-1a976b466b2d)

Step 6: Click "INSTALL OPENEPAPERLINK"

![install_oepl](https://github.com/user-attachments/assets/5e76d37f-b495-4290-92bf-634135af7b5a)

Step 7: Confirm the installation.

![confirm_install](https://github.com/user-attachments/assets/fbe0c233-3510-43bc-a89e-09095f106190)

After a few minutes firmware installation on the **S3** should complete successfully.

![install_complete](https://github.com/user-attachments/assets/6055524d-1a12-4964-8fc7-282712206301)

Now we need to install the OpenEPaperLink RF coprocessor firmware on the H2.

Step 8: Connect the T-Panel's H2 USB port to PC.

Step 9: Force the S3 into programming mode.

Since the OpenEPaperLink S3 firmware will periodically reset the H2 if it 
isn't communicating as expected we need to force the S3 into programming mode
again to prevent it from interferring with flashing the H2 (see step 2 above).

10. Force the H2 into programming mode.

![LILYGO-T-Panel_h2](https://github.com/user-attachments/assets/db439428-ccb4-46e8-bbfd-10700903b2c8)

11. Flash the H2.

Follow steps 3 though 7 above again.  This time flashing the firmware should be
much quicker.

4. Power cycle the T-panel and you are finished!

You should end up with S3 version 2.75 or later and H2 version 001f or later.  If
this is not the case head continue [here](https://github.com/skiphansen/OpenEPaperLink/wiki/Installing-the-Coprocessor-OTA-Beta)
to update.

See ticket [#420](https://github.com/OpenEPaperLink/OpenEPaperLink/issues/420) for more information.

## SubGhz support

If you are interested in supporting SubGhz Tags with your new AP see [SubGhz-support-for-the-LilyGo-T-Panel](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/SubGhz-support-for-the-LilyGo-T%E2%80%90Panel).


