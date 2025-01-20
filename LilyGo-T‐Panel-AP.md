The [LilyGo T-Panel S3](https://www.lilygo.cc/products/t-panel-s3?_pos=1&_sid=f6ce2c79c&_ss=r) is a standard off the shelf product from 
Lilygo which can be used as an OEPL AP without modifications with 802.15.4 and Bluetooth based tags.

>[!IMPORTANT]
> The "Lite" version of the T-Panel can not be used as an OEPL AP since it lacks a ESP32-H2 processor.

## Installing OpenEPaperLink AP firmware on the T-Panel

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

## SubGhz support

**NB: SubGhz support is NOT functional in the current release, but Beta binaries are available [here](https://github.com/skiphansen/OpenEPaperLink/releases).**

Support for SubGhz tags can be added by connecting an CC1101 module to
the T-Panel via the H2 expansion port accessible externally.  

![T-panel_subghz](https://github.com/user-attachments/assets/c0ce7d0d-70e8-4aac-958c-d57753e8509b)


<a href="https://github.com/user-attachments/assets/50d0effd-9505-4113-999b-fd9d69b5d015"><img src="https://github.com/user-attachments/assets/50d0effd-9505-4113-999b-fd9d69b5d015" width=50%></a>

## SubGhz Connections for LilyGo T-Panel S3

An CC1101 module can be connected to the H2 expansion port using a 16 pin 
ribbon cable with a 1.27mm / 0.05" pin spacing.

|T-PANEL Pin | Signal | Usage | Ebyte<br>E07-900M10S<br>Pin |
| :-:        | :-:      | -     | :-: |
| 1 | 5v | - | | |
| 2 | 3.3v | Power | 9 |
| 3 | GND  | GND | 12 |
| 4 | GND  | GND | 11 |
| 5 | GND  | GND | 4  |
| 6 | IO25 | MISO | 16 |
| 7 | IO22 | GDO2 | 14 |
| 8 | IO02 | GDO0 | 15 |
| 9 | IO08 | CSn | 19 | 
| 10 | IO03 | SCLK | 18 |
| 11 | IO11 | MOSI | 17|
| 12 | IO00 | | |
| 13 | IO10 | | |
| 14 | IO01 | | |
| 15 | IO14 | | |
| 16 | IO13 | | | 

An PCB is planned to replace the need for spaghetti wiring.

NOTE: Pin 1 is the lower right hand pin looking at the back of the T-Panel
with the USB connectors at bottom.

![T-panel_subghz_back](https://github.com/user-attachments/assets/c40cc977-f5ce-417f-8b61-00711d096f4b)
