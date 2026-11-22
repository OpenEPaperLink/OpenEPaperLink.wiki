# The Simplest AP (aka "Spaghetti AP")

The "Spaghetti AP" is frequently discussed in our Discord channel. This Wiki entry helps beginners build an AP easily. The Spaghetti AP simply consists of two ESP boards (1x ESP32-S3 and 1x ESP32-C6) connected via a handful of Dupont cables.

![image](https://github.com/user-attachments/assets/b00b15c3-028d-46ef-88c9-3559fc468ca7)

## Required Materials

You need relatively little material to build the AP, which can be obtained from your trusted electronics retailer. *(Note: The articles linked below go to AliExpress as examples, they are not affiliate links):*

* **ESP32-S3 N16R8:** [AliExpress Link](https://de.aliexpress.com/item/1005005755597419.html)
* **ESP32-C6:** [AliExpress Link](https://de.aliexpress.com/item/1005006306703709.html)
* **Dupont cables (female-to-female):** [AliExpress Link](https://de.aliexpress.com/item/1005005364298980.html)

To solder the pins, you also need a soldering iron, solder (e.g., 1mm cross-section), and preferably a breadboard. 
*Alternative:* You can buy ESPs that already come with pre-soldered header pins from the factory. In that case, you don't need any soldering equipment at all.

> [!TIP]
> I opted for an ESP32-S3 with an integrated display. The advantage is that the display can show OpenEPaperLink status information, or you can use it as a tag. Of course, you can also use a standard ESP32-S3 without a display. 

## Soldering the Pins

To solder the pins straight and easily, plug the pins into the breadboard first, and then place the ESP on top to solder them. 

![IMG_6183](https://github.com/user-attachments/assets/4a904ece-d6cd-4a49-bf6b-75185765773b)

*(If you are a beginner, there are many simple soldering tutorials available on YouTube).*

## Connect the Cables

Next, you have to connect the cables between the two boards. There are 8 connections in total. Make sure that the cables are plugged in properly and do not wobble.

The designations refer to the two ESPs linked above. The pin-out corresponds to the **Yellow AP** hardware design (see details [here](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Access-point-pinouts)).

![image](https://github.com/user-attachments/assets/44307e32-66ae-486a-895b-0522dabec17d)

Or as a simplified graphical representation: 

![Pinout_Spaghetti](https://github.com/user-attachments/assets/db466892-2356-4824-b02c-cc1c209cafbd)

Note: If you're using a cheap C6 super mini instead of the C6 dev board, the reset pin is only available at the RST-button.
Also there is an WS2812 connected to GPIO8, which may cause issues with OTA firmware updates.
Removing the LED (hot air is recommended, if not available, destructive removal with sidecutters is also an option) and adding some resistor (e.g. 10kΩ) from GPIO8 to 3v3 helps.

## Installing OpenEPaperLink

1. Connect the **ESP32-S3** to your computer via USB.
2. Go to the web flasher: [install.openepaperlink.de](https://install.openepaperlink.de/)
3. **IMPORTANT:** Please select **"Yellow AP"** from the drop-down menu.
4. The installation process is self-explanatory. After finishing, it will show you the default IP address.
5. Connect to the newly created WiFi SSID `OpenEpaperLink`.
6. Open your browser and navigate to the displayed IP: [http://192.168.4.1/setup](http://192.168.4.1/setup).
7. In the setup interface, connect the ESP32-S3 to your local home WiFi network. You can also assign a static IP address (which is highly recommended).

## Flashing the ESP32-C6

After installing OpenEPaperLink, the ESP32-C6 still needs to be flashed. This is done via the AP's web interface. Find your AP's new IP address in your router's DHCP leases (or look at the S3's display if you bought the display version!).

There are three ways to flash the C6:

### 1. The Easy Way (OTA)
* Go to the **Settings** (cogwheel symbol) -> **Update** section.
* Change the Repo to `OpenEPaperLink/OpenEPaperLink`. Click "Change" and confirm it. 
* Afterwards, click on the **"Update ESP32-C6"** button at the bottom.

### 2. The Complex Way (if OTA fails)
* Download the 4 firmware files manually from the [ESP32-C6 GitHub folder](https://github.com/OpenEPaperLink/OpenEPaperLink/tree/master/binaries/ESP32-C6).
* Go to the **Settings** (cogwheel symbol) in your AP interface and open the integrated file browser.
* Upload all 4 files manually.
* Then go back to **Update** and click **"Update ESP32-C6"**.

### 3. The "Hacky" Way (USB)
* Plug the USB cable directly into the **ESP32-C6** and connect it to your PC.
* Visit [install.openepaperlink.de](https://install.openepaperlink.de/) again.
* Select **Yellow AP** and flash it directly.

## 3D Printed Case

If you own a 3D printer, there is a custom case designed specifically for the Spaghetti AP:  
[Spaghetti AP Case Files](https://github.com/OpenEPaperLink/Hardware/tree/main/Spaghetti%20AP%20Case)

## SubGHz Support

See [[Yellow-AP-with-EByte-CC1101-module]] and [SubGHz Connections For C6 Based APs](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Access-point-pinouts#sugghz-connections-for-c6-based-aps) for information on adding a CC1101 module to the AP to provide support for SubGHz tags.

---
*Voila! You have your first Spaghetti AP up and running. Have fun with it!*