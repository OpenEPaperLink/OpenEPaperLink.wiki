<div align="center" width="100%">

# Welcome to the OpenEPaperLink Wiki!

</div>

This is an alternative firmware and protocol for various Electronic Shelf Labels (*ESL*). It can be used to set up E-Paper (*EPD*) tags and supply them with content.

The software in this project consists of two parts:
- **Firmware for Access Points (AP)**
- **Firmware for Tags**

Additionally, there are various hardware designs for access points and flasher-interfaces to program tags, preferably using one of the many programming jigs.

> [!CAUTION]
> While considerable effort has been spent researching all of this, most of the information here has been gathered from the tags themselves, information in the FCC database, or extrapolated from other sources. Since there is very little information out there, this is the best we can do. We probably got some stuff wrong...

<div align="center" width="100%">

:godmode: **Please help and add additional information wherever possible** :godmode:

</div>

---

## Table of Contents
- [Editing the Wiki](#editing-the-wiki)
- [Supported Tags](#supported-tags)
  - [ZBS based (M2)](#zbs-based-m2)
  - [nRF based (M3)](#nrf-based-m3)
  - [SiLabs based (M3)](#silabs-based-m3)
  - [CC1x10 based (SubGHz)](#cc1x10-cc1110-cc1310-based-subghz)
  - [Other Tags](#other)
- [Access Points (AP)](#access-points-ap)
  - [SubGHz and Bluetooth](#subghz-and-bluetooth)
- [Information and Usage](#information-and-usage)
  - [Firmware](#firmware)
  - [ESP32 Generated Images](#esp32-generated-images)
  - [User Generated Images](#user-generated-images)
  - [Misc Stuff & Hardware](#misc-stuff)

---

## Editing the Wiki

Feel free to add missing information, write documentation, tips, or tutorials.

> [!IMPORTANT]
> When adding a page, please avoid using characters in the page title that could be illegal for use in a file name, like `:` or `"`. Instead of `2.9"`, use `2.9″`.

---

## Supported Tags

### ZBS based (*M2*)

- [[1.54″ ST-GR16000|1.54″‐1.6″-ST‐GR16000]]
- [[2.7″ ST‐GR27000]]
- [[2.9″ ST‐GR29000|2.9″-ST‐GR29000]]
- [[2.9″ ST-GM29XXF Low Temp|2.9″-ST‐GM29XXF-Low-Temp]]
- [[2.9″ ST‐GM29MT1]]
- [[4.2″ ST-GR42|4.2″-ST‐GR42]]
- **Segmented Display Tags**
  - [[SLT‐EM007 UK|Segmented-Tag-SLT‐EM007-UK-version]]
  - [[SLT‐EM104 DE|Segmented-Tag-SLT‐EM104-EU‐DE-version]]
  - [[SLT‐ES104 DE|Segmented-Tag-SLT‐ES104-EU‐DE-version]]

### nRF based (*M3*)

- [[1.3” EL013H2WRD Peghook]]
- [[2.2″ EL022H3WRA|2.2″ EL022H3WRA]]
- [[2.9″ EL029H3WRA|2.9″-EL029H3WRA]]

### SiLabs based (*M3*)

> [!NOTE]  
> Many, but not all, SiLabs based M3 tags have "Silabs" printed on the label after the serial number.

* The latest OEPL EFR32xG22 firmware images for M3 Displays can be found [here](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/releases).
* See [Flashing SiLabs based M3 Newton Displays](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-based-M3-Newton-Displays) for flashing details.

The following tags have been verified to work with the Universal SiLabs firmware for the *M3*. Additional tags **MAY** also work; if they do, please add them to the list:

- 1.6″ BWRY EL016F5C4C
- [[2.2″ BWRY EL022F6W4A]]
- [[2.6″ BWRY EL026F6W4A|2.6″ BWRY Newton Pro EL026F6W4A]]
- 2.9″ BW Freezer EL029F3WRA
- 2.9″ BWRY EL029F5C4C
- [[4.2″ BWRY EL042F6W4A|M3-4.2″-BWRY-EL042F6W4A]]
- 4.3″ BWRY EL043F5C4C
- 7.5″ BWRY EL075F5CRC
- 11.6″ BWRY EL116F5CRC

Pending support
 - [1.6″ BWRY EL016F6W4A](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/pull/19)
 - [3.5″ BWRY EL035F5C4C](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/pull/30)

### CC1x10 (CC1110, CC1310) based (SubGHz)

- [[2.9″ EL029D2WRA SubGHz|2.9″-EL029D2WRA-SubGHz]]
- [[Chroma Series SubGhz Tags]]
  - [[2.1″ Chroma‐21]]
  - [[2.9″ Chroma-29]]
  - [[4.2″ Chroma-42]]
  - [6.0″ Chroma-60](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Chroma-60)
  - [[7.4″ Chroma 74|Chroma 74]]
  - [7.4″ Chroma 74H+](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Chroma-74H)
  - [[7.4″ Chroma Aeon-74|Chroma-Aeon-74]]

<!-- 
### BLE based (Gicisky/Picksmart)

- 2.13" TFT
- 2.13" EPD
- 2.9"  EPD
- 4.2"  EPD
-->

### Other

- [[Home Built Custom Tags|DIY-Tags]]
- [[2.9″ EL029GSWRN|2.9″ EL029GSWRN]]
- [[2.9″ Opticon BWRY EE‐293RY|Opticon 2.9″ BWRY EE‐293RY]]
- [[2.9″ TG‐GR2900C|2.9″-TG‐GR2900C]]
- [[4.2″ TG‐GR42|4.2″-TG‐GR42]]
- [[7.4″ ST-GM7500N]]
- [[7.5″ ST‐GR750BN|7.5″ ST‐GR750BN]]
- [[13.3″ EL133C2WRN|13.3″-EL133C2WRN]]
- [6″ Pricer HD150](https://github.com/OpenEPaperLink/Hardware/tree/main/Modchip%20by%20stevew817#oepl-hardware-modchip-for-non-flashable-devices-by-stevew817)
- [6″ TG-GR6000N](https://github.com/ratsark/oepl-cc2630-firmware)
- [[7.5″ TG‐GR7500C|7.5″-TG‐GR7500C]]

---

## Access Points (AP)

The following basic tag types are supported by the OpenEPaperLink project:
1. **IEEE 802.15.4** protocol on 2.4 GHz.
2. **Bluetooth Low Energy (BLE)** on 2.4 GHz.
3. **GFSK** with an 802.15.4-like header on 868 or 915 MHz (SubGHz).

**AP Hardware Options:**
> [!IMPORTANT]
> Release [2.75](https://github.com/OpenEPaperLink/OpenEPaperLink/releases/tag/2.75) was the last release that supported ESP32-S2 based APs or ESP32-S3 APs with less than 16MB flash and 8MB RAM.

* The [[BLE only AP]] firmware can be flashed into a number of off-the-shelf ESP32-S3 boards to support BLE tags **ONLY**.
* The [[LilyGo-T‐Panel-AP]] can be flashed with OEPL firmware and used with IEEE 802.15.4 or BLE TAGs without any modifications. Support for SubGHz Tags can be added by attaching an external CC1101 module via the expansion port.
* There are many **DIY AP designs** available. Some OEPL enthusiasts also sell AP kits or ready-to-go APs from time to time. Enquire in the `#lifetime-supply` channel on Discord.




**Learn more about APs:**
- [Access Point Options](https://openepaperlink.org/aps)
- [[Building an AP|Building-an-Access-Point]]
- [[AP Beginners Guide aka "Spaghetti AP"|Beginners-Guide-for-an-easy-to-build-Access-Point-(aka-spaghetti-AP)]]
- [[4inch-AP]]
- [[ESP32‐PoE‐ISO_AP]] with PoE/Ethernet
- [[AP pinouts|Access point pinouts]]
- [[AP Troubleshooting|Troubleshooting-Access-Points]]
- [[Zero-Config multiple APs|Multiple-Access-Points]]
- [[NanoAP: add SD card|Adding an SD card]]

### SubGHz and Bluetooth

- [[AP SubGhz Config|SubGhz-AP-Configuration]]
- [[Adding SubGhz support to LilyGo T‐Panel AP|LilyGo-T‐Panel-AP#subghz-support]]
- [[Generic CC1101 modules for SubGhz]]
- [[Yellow AP with EByte CC1101 module]]

---

## Information and Usage

- [[Frequently Asked Questions|FAQ]]
- [[Usage Troubleshooting|Troubleshooting-usage]]
- [[Tag Troubleshooting|Troubleshooting-Tags]]

### Firmware

- [[Firmware Updates|Firmware-updates]]
  - [[Binary File Nomenclature|Binary file nomenclature]]
  - [[M2 Tag Firmware Changelog|M2 Tag Firmware changelog]]
  - [[M3 Tag Firmware Changelog|M3 Tag Firmware changelog]]
  - [[88MZ100 Changelog]]
- [[Default settings for new Tags]]
- [[Using your own fork with OTA updates|Using your own fork with OTA updates]]
- [[88MZ100 Programming and interfacing]]

### ESP32 Generated Images

- [[Google Apps Scripts (Calendar, RSS, etc.)|Google-Apps-Scripts]]
- [[ICS Calendar|ics-calendar]]
- [[JSON Template|Json-template]]
- [[Custom Fonts|Uploading & Using Custom Fonts, with examples]]

### User Generated Images

- [[Image Specification|Image-specifications]]
- [[Push External Images|Image-upload]]
- [[Home Assistant|Home-assistant]]
- [[Content cards]]

### Misc Stuff

- [[Tag Hardware Mods|Hardware-mods]] (e.g., add a button or reed switch)
- [[Tag Protocol Timing|Tag protocol timing]]
- [[M3 LED control|Led control]]
- [[RF Protocol|RF protocol]]
- [[RF Wake|rf‐wake]]
- [[Lithium-Ion replacement for CR2450]]
- [[Frankenstein tags|https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/DIY-Tags]]
- [Lanyard Mount for Name Tag or Conference Badge](https://www.printables.com/model/1544364-solum-29-st-gr29000-esl-lanyard-mount-for-name-tag)

#### Hardware Data

- [[SoC ZBS243 (SEM9110)|ZBS243-(SEM9110)-SoC]]
- [[NFC Chip|NFC-Solum-2.9″-and-1.54″]]