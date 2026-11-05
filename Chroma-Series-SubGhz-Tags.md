# Chroma Series Tags

![Chroma_family](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/88627353-758e-4dc9-a29d-782c2b5e9646)

## Table of Contents
- [AP Compatibility](#ap-compatibility)
- [Supported Tags & Specifications](#supported-tags--specifications)
- [Tag Serial Numbers and MAC Address](#tag-serial-numbers-and-mac-address)
- [Flashing Chroma Tags](#flashing-chroma-tags)
  - [Programmers for CC1110 Based Tags](#programmers-for-cc1110-based-chroma-tags)
  - [CC-Debugger](#cc-debugger)
  - [Programmers for CC131x Based Tags](#programmers-for-cc131x-based-chroma-tags)
  - [Hands-free Flashing for Chroma tags](#Hands-free-Flashing-for-Chroma-tags)
- [Advanced / Developer Info](#advanced--developer-info)
  - [SubGHz AP Scanning](#subghz-ap-scanning)
  - [Debug Serial Port Connections](#debug-serial-port-connections)

---

## AP Compatibility

All of the Chroma series tags use the SubGHz band (either 868 or 915 MHz) for communications.  

In theory, the SubGHz band provides better range than 2.4GHz because of the increased ability of lower frequencies to penetrate walls. The SubGHz band is also free from interference from nearby WiFi, Bluetooth, and Zigbee devices.

None of the current OEPL AP designs support SubGHz without the addition of a SubGHz radio module. 
Some early designs from Nic and ATC1441 included footprints for [generic CC1101 modules](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Generic-CC1101-modules-for-SubGhz), while later designs included footprints for the `EByte_E07-900M10` module.

Adding SubGHz support to these APs simply requires soldering the appropriate module to the footprint. SubGHz support can also be added to DIY ["spaghetti" APs](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Beginners-Guide-for-an-easy-to-build-Access-Point-%28aka-spaghetti-AP%29) by adding an [EByte_E07-900M10 module](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Yellow-AP-with-EByte-CC1101-module).  

> [!WARNING]
> If you are building your own AP, please save yourself grief and **avoid generic CC1101 modules** like the plague!<br>
> A high percentage of generic CC1101 modules have been found to be **defective** one way or another, while Ebyte modules have been rock solid.

---

## Supported Tags & Specifications

All of the Chroma series of tags support three colors: either black, white, and red (**BWR**) or black, white, and yellow (**BWY**).

*Binaries are available here: [OpenEPaperLink/Tag_Binaries](https://github.com/OpenEPaperLink/OpenEPaperLink/tree/master/binaries/Tag).*  
*Source code is available [here](https://github.com/OpenEPaperLink/Tag_FW_Chroma).*

### Current Tag Support List

| Tag | SN Format | Display Type | Binary filename | 
| - |-|-| -|
| Chroma 29 | `JA0xxxxxxxB` or `JA1xxxxxxxB` | BWR | `chroma29_<type>_<version>.bin` |
| Chroma 29 | `JA1xxxxxxxC` | BWR | `chroma29_8151_<type>_<version>.bin` |
| Chroma 42 | `JC0xxxxxxxB` | BWR | `chroma42_<type>_<version>.bin` |
| Chroma 42 | `JH1xxxxxxxB` | BWY | `chroma42_8176_<type>_<version>.bin` |
| Chroma 60 | `JD1xxxxxxxB` | BWR | `chroma60_<type>_<version>.bin` |
| Chroma 74 | `JM1xxxxxxxB` | BWY | `chroma74y_<type>_<version>.bin` |
| Chroma 74 | `JL1xxxxxxxB` | BWR | `chroma74r_<type>_<version>.bin` |

*Where `<type>` is either `full` or `ota` and `<version>` is the 4-digit firmware version in hex (e.g., `chroma29_8151_full_0012.bin`).*

> [!CAUTION]
> When using a programmer, always flash using the **_full_** version. The **_ota_** version is for Over-The-Air updates **ONLY**.

### Hardware Specifications & Tag Types

All of the older Chroma tags used the same basic design based on the TI **CC1110** SOC with a 26MHz 8051 MCU, 32kB of Flash, and 4kB of RAM. 
The newer Chroma tags have replaced the legacy CC1110 SOC with a newer ARM Cortex M3 based **CC1310F64** or **CC1311R3** SOC. A porting effort for [CC131x based tags](https://github.com/skiphansen/Tag_FW_CC13xx) is currently underway.

| Model | Screen size | Resolution | HW_ID / Base | EEPROM | Supported |
| -| -| - | :-: | :-: | :-: |
| Chroma 16 | 1.08 x 1.08" | 152 x 152 | - | 128K | N |
| [Chroma 21](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/2.1%E2%80%B3-Chroma%E2%80%9021) | 1.9 x 1.00" | 212 x 104 | - | 128K | Planned |
| Chroma 27 | 2.4 x 1.20" | 296 x 152 | - | 128K | N |
| [Chroma 29](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/2.9%E2%80%B3-Chroma-29) | 2.6 x 1.10" | 296 x 128 | `0x82` / `0x01` | 128K | Y|
| Chroma 37 | 3.2 x 1.85" | 416 x 240 | - | ? | N | 
| [Chroma 42](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/4.2%E2%80%B3-Chroma-42) | 3.3 x 2.50" | 400 x 300 | `0x83` / `0x02` | 1024K | Y|
| [Chroma 60](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Chroma-60) | 4.7 x 3.50" | 600 x 448 | `0x84 / none` | 1024K | Y |
| [Chroma 74](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Chroma-74) | 6.4 x 3.50" | 640 x 384 | `0x80` / `0x05` | 1024K | Y |
| [Chroma 74H+](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Chroma-74H-)| 6.4 x 3.90" | 800 x 480 | - | 1024K | [In process](https://github.com/skiphansen/Tag_FW_CC13xx) |
| [Chroma Aeon 74](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Chroma-Aeon-74) | 6.4 x 3.90" | 800 x 480 | `0x81` / `0x36` | 1024K  | [In process](https://github.com/skiphansen/Tag_FW_CC13xx) |
| Chroma 125 | 10.0 x 7.50" | 1304 x 984 | - | ? | N |

*(Note: "N" means no active developer has the hardware yet. "Maybe" means low supply making it currently not worth the effort).*

---

## Tag Serial Numbers and MAC Address

The tag's serial number (SN) is printed on the label on the back of the tag and in barcode format on the label/side of the display.
The SN has 11 characters consisting of **2 letters, 8 digits, and 1 letter** (e.g., `JM10339094B`).

The **first two letters** of the SN indicate the model of the display and colors:

| First 2 Letters | Model | Notes |
| - | - | - |
| **GA** | EPOP900 | Older LCD type, not an EPaper display |
| **JA** / **JF** | Chroma 29 | JA = BWR, JF = BWY |
| **JB** / **JG** / **LD** / **MJ**| Chroma 21 | JB = BWR, JG = BWY, LD/MJ = CC1310 SOC |
| **JC** / **JH** | Chroma 42 | JC = BWR, JH = BWY |
| **JD** / **JJ** | Chroma 60 | JD = BWR, JJ = BWR? |
| **JK** / **MC** | Chroma 16 | JK = BW? |
| **JL** / **JM** | Chroma 74 | JL = BWR, JM = BWY |
| **JN** | Chroma 37 | BWR |
| **KA** / **KD** | Aura 29 / 42 | BW |
| **ME** | Chroma 29 | CC1310 SOC |
| **MS** | Chroma 74H+ | CC1310 SOC |
| **SR** | Chroma Aeon 74 | BWY, CC1311 SOC |

* The **first digit** indicates if the Tag includes hardware support for disconnecting power from the EPD when not used (`0` = No, `1` = Yes).
* The **next 7 digits** are a unique per-tag identifier.
* The **last character** indicates the version of the RF protocol spoken by the display.

Since OEPL uses the 8-byte extended address specified by IEEE 802.15.4 and the serial number is only 6 bytes, the most significant 2 bytes of the extended address are fixed (`0x44 0x67`).

---

## Flashing Chroma Tags

Unlike other tags, the test points needed to flash custom firmware are not accessible on most Chroma tags without opening the case. The test points are labeled on the silk screen and should be easy to locate. 

To open the case: Carefully pry the white front away from the gray back starting at a corner. After programming, the case can be snapped back together easily.

> [!CAUTION]
> The EPaper display is fragile and can be broken if you are not careful.<br>
> **NEVER** pry between the display and the bezel to open the tag.<br>
> The display's cable is **GLUED** onto the main PCB and can separate with rough handling.<br>
> Try to minimize flexing of the cable while connecting the programmer.

After the Tag is flashed and reset, the OpenEPaperLink splash screen should be displayed:

![chroma29_splash](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/a66ee296-6773-4a1c-9dec-8f5ea0cc7f6f)

> [!IMPORTANT]
> If the MAC address ends with 8 zeros, then the Tag's SPI EEPROM is corrupt.<br>
> Continue [here](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Restoring-Lost-Serial-Numbers-in-Chroma-Tags) to reset the serial number from which the MAC address is derived.

### Programmers for CC1110 Based Chroma Tags

There are several ways to flash the firmware:
1. TI CC-Debugger or an inexpensive clone.
2. ATC1441's [ESP_CC_Flasher](https://github.com/atc1441/ESP_CC_Flasher).
3. Rpi based [flash_cc2531](https://github.com/jmichault/flash_cc2531).
4. Rpi based [cc1110-prog](https://github.com/zephray/cc1110-prog).
5. OEPL [Tag-Flasher](https://github.com/OpenEPaperLink/OpenEPaperLink/tree/master/Tag_Flasher).
6. Butch708/z9m's [ESP32-CC-Tool-Pro](https://github.com/z9m/ESP32-CC-Tool-Pro).

All flashing methods require 4 wires. *(Note: Test points TP10 and above are on the top/component side of the PCB, the rest are on the back).*

| Signal | Test point |
|- | - |
| **GND**     | TP8 or TP18 |
| **+VBAT**   | TP4 or TP14 |
| **DC**      | TP5 or TP15 |
| **DD**      | TP3 or TP13 |
| **Reset_n** | TP2 or TP12 |

### Hands-free Flashing for Chroma tags

Hands-free [OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink) flashing for
**Chroma** electronic shelf labels built for flashing a batch of tags with hand-held probes and no jig.

OssBozier used Claude to assist him with flash his tags without building a programming jig or soldering wires this [video](https://www.youtube.com/watch?v=3eGFNBBCvZ4) shows a demo of him using it (around 3:42).

While you hold the probes on the pads, `chroma-flash` drives the whole job and tells you out loud
what is happening, so your eyes and hands can stay on the tag:

0. **Reads the tag's serial from its label** with the computer's camera (barcode, or OCR of the
   printed serial), or you type it. You get 10 seconds to press `n` if the read is wrong.
1. **Waits for the chip.** No need to press the debugger's Reset button (see the cc-tool patch below).
2. **Backs up the stock firmware** so the tag can go back to stock. Factory firmware is normally
   readable; a "locked" answer is usually a probe that isn't fully on its pad.
3. **Erases, writes and verifies**, retrying up to 8 times if a probe slips.
4. **Restarts the tag.**
5. **Reads the tag's MAC address back from RAM and checks the serial**:
   - matches the label: says so, nothing else to do;
   - missing (`4467090000000000`, the firmware couldn't read the factory serial): patches the
     label's serial into a copy of the image, flashes that, and checks again;
   - different from the label: stops and warns you.

Documentation and scripts are on [github](https://github.com/OssBozier/chroma-flasher).

### CC-Debugger

If you go the CC-Debugger route, you can use TI's [Windows based app](https://www.ti.com/tool/FLASH-PROGRAMMER) or [cc-tool](https://github.com/dashesy/cc-tool) for Linux.

![cc-debugger-pinout](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/4065f3fe-93b9-4930-bbe7-04d631b34c0c)

| Signal | Test point | CC debugger pin |
|-|-|-|
| **GND**     | TP8 or TP18 | 1 | 
| **+VBAT**   | TP4 or TP14 | 2 |
| **DC**      | TP5 or TP15 | 3 | 
| **DD**      | TP3 or TP13 | 4 |
| **Reset_n** | TP2 or TP12 | 7 |

* The TI programmer requires the target's `+VBAT` to be connected for level translators.
* **NB:** The LED on the CC-Debugger should be **green** if it detects the CC1110. It only looks for the chip when first connected to USB or when the reset switch is clicked. 
* *Tip:* You can jumper pins 2 and 9 on the CC-Debugger to power the tag from the debugger.

### Programmers for CC131x Based Chroma Tags

A programmer with **cJTAG** support is needed to program CC131x based tags. The least expensive option currently known is this [TI debugger (XDS110)](https://www.ti.com/tool/LP-XDS110). *(Many TI eval boards include a compatible XDS110 debugger).*

| Signal | Test point |
|-|-|
| **GND**  | TP8 or TP18 |
| **+VBAT**| TP4 or TP14 |
| **TSMC** | TP5 or TP15 |
| **TCKC** | TP3 or TP13 |
| **Reset_n** | TP2 or TP12 |

---

## Advanced / Developer Info

### SubGHz AP Scanning
During initial configuration, Chroma tags search for APs on all supported channels in both the 868 MHz and 915 MHz bands. Once an AP is detected, the AP's channel and band are saved. 
On subsequential resets, the last channel is checked first. Scans are then restricted to channels in the configured band to minimize power consumption. **The tag's settings must be cleared to change bands after initial configuration.**

### Debug Serial Port Connections

Connecting a serial port to the Chroma is very handy for development, but **not needed** for basic custom firmware flashing.

* **Settings:** 115200 baud, 8 data bits, no parity.
* **Warning:** A serial interface compatible with **3.3V logic levels is required**. 5V cables *may* cause problems; RS232 levels *will* destroy the tag. (e.g., FTDI [TTL-232R-3V3](https://www.digikey.com/product-detail/en/ftdi-future-technology-devices-international-ltd/TTL-232R-3V3/768-1015-ND/1836393)).

| Test point | Signal | FTDI Wire |
|-|-|-|
| **J3** | GND | Black |
| **TP7** or **TP17** | Serial out (Chroma -> PC) | Yellow |
| **TP9** or **TP19** | Serial in (PC -> Chroma) *(Optional)* | Orange |

**Reset Trick:**
To easily reset the tag without removing batteries, connect the `Reset_n` line to the serial output from the PC. This allows the tag to be reset by simply sending any character via terminal.

| Test point | Signal | FTDI Wire |
|-|-|-|
| **J3** | GND | Black |
| **TP7** or **TP17** | Serial out (Chroma -> PC) | Yellow |
| **TP2** or **TP12** | Reset_n | Orange |