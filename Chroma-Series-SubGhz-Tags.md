## Displaydata Chroma Series Tag Specs

All of the Chroma series of tags support three colors, either black, white, and red (BWR) or black, white, and yellow (BWY).

It is suspected that the first two letters of the SN indicate if the display
is BWR or BWY, details [here](Chroma-Series-SubGhz-Tags#chroma-serial-number-and-mac-address).

| Model | Screen size | Resolution | EEPROM<br>size | Supported | Support Planned |
| -| -| - | :-: | :-: | :-: |
| Chroma 16 | 1.08 x 1.08 in | 152 x 152 |? | N | N |
| Chroma 21 | 1.9 x 1.00  in | 212 x 104 |? | N | Y |
| Chroma 27 | 2.4 x 1.20  in | 296 x 152 |? | N | N |
| [Chroma 29](2.9%22-Chroma-29) | 2.6 x 1.10  in | 296 x 128 | 128K | [**Beta available**](https://github.com/skiphansen/OpenEPaperLink/releases) | Y |
| Chroma 37 | 3.2 x 1.85  in | 416 x 240 |? | N | N |
| [Chroma 42](4.2"-Chroma-42) | 3.3 x 2.50  in | 400 x 300 | 1024K | N | Y |
| Chroma 60 | 4.7 x 3.50  in | 600 x 448 |? | N | maybe |
| [Chroma 74](Chroma-74) | 6.4 x 3.50  in | 640 x 384 | 1024K | [**Beta available**](https://github.com/skiphansen/OpenEPaperLink/releases) | |
| Chroma 74H+ | 6.4 x 3.90  in | 800 x 480 | 1024K | N | maybe |
| Chroma 125 | 10.0 x 7.50  in | 1304 x 984 | | N | N |

The displays with support marked as "N" means that no one (or at least no developer) has any.

The displays with planned support marked as "maybe" means that there isn't a sufficient supply currently to make it worth the effort.

All of the older Chroma tags used the same basic design based on the TI CC1110 SOC with an 26Mhz 8051 MCU,
32kB of Flash and 4kB of RAM.  Once one model is supported it is likely that only the EPD driver will need to be changed to support additional models.

The newer Chroma tags have replaced the legacy CC1110 SOC with
a newer ARM Cortex M3 based CC1310F64 SOC.  So far the newer version of the
Chromas are rare.

## Flashing CC1110 Based Chroma Tags

Unlike other tags the test points needed to flash custom firmware are not 
accessible on Chroma tags without opening the case.  

The test points needed for flashing are labeled by the silk screen and 
should be easy to locate.

The case is fairly easy to open and if it is opened carefully it is 
unlikely to be damaged. 

The EPaper display on the other hand is fragile and can be broken if you
are not careful. **NEVER** pry between between the display and the bezel
to open the tag.

Carefully prying the white front away from the gray back starting at a 
corner is the easiest.

Finally the display's cable is **GLUED** onto the main PCB and can separate with rough handling.

Try to minimize flexing of the cable while connecting the programmer.

Early versions of firmware **may not support OTA** or it may be **unreliable** so
would be **wise** to route the programming wires out of the case so that they can
be easily accessed again when needed.

After programming the case can be easily snaped back together.


## Programmers

Currently OEPL APs and flashers do not support the CC1110 SOC so some kind
of "programmer" will be needed.

There are at least 3 ways to flash the firmware:

1. The TI CC-Debugger or an inexpensive clone.
2. ATC1441's [ESP_CC_Flasher](https://github.com/atc1441/ESP_CC_Flasher), [video](https://www.youtube.com/watch?v=1mIrL0A4vOM).
3. Rpi based [flash_cc2531](https://github.com/jmichault/flash_cc2531).
4. Rpi based [cc1110-prog](https://github.com/zephray/cc1110-prog).

There are probably other options, please feel free to add them to the Wiki !

All flashing methods require 4 wires: GND, DC, DD and Reset_n.  

| Signal | Test point |
|-|-|
| GND     |TP8 or TP18 |
| +VBAT   |TP4 or TP14 |
| DC      |TP5 or TP15|
| DD      |TP3 or TP13|
| Reset_n |TP2 or TP12 |

Note: Test points TP10 and above are on the top/component side of the PCB
the rest are on the other side.

## CC-Debugger

If you go the CC-Debugger route you can use TI [Windows based app](https://www.ti.com/tool/FLASH-PROGRAMMER).

If you run Linux [cc-tool](https://github.com/dashesy/cc-tool) works well.

![cc-debugger-pinout](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/4065f3fe-93b9-4930-bbe7-04d631b34c0c)

| Signal | Test point | CC debugger pin |
|-|-|-|
| GND     |TP8 or TP18 | 1 | 
| +VBAT   |TP4 or TP14 | 2 |
| DC      |TP5 or TP15 | 3 | 
| DD      |TP3 or TP13 | 4 |
| Reset_n |TP2 or TP12 | 7 |

The TI programmer requires the target's +VBAT to be connected for level translators.

**NB:** The LED on the CC-Debugger should be **green** if it detects the CC1110. 

The CC-debugger only looks for the chip when
first connected to USB or when the reset switch is clicked.  If the LED is red try clicking the reset button, if that doesn't
turn the LED green then check your wiring.

If you like you can jumper pins 2 and 9 on the CC-Debugger to power the
tag from the debugger to prevent having to have batteries installed while 
programming.

## Configuring a SubGhz Channel

Unlike the 2.4 Ghz band the frequencies used in SubGhz band are not standarized 
world wide. 

Generally speaking the 868 MHz range is used in Europe and the 915 Mhz range is
used in North America and Australia.

The Open Elink project supports 5 channels in each of these bands, it is up
to the user to configure the system to use a channel which is legal in their
country.

The SubGHz radio is an optional module that can be added to an AP to provide 
SubGhz support.  

Currently the OEPL AP firmware only supports the TI CC1101 
module connected to an AP based on the ESP-C6 (Yellow AP, Mini AP v3 or 
Mini AP v4).

If the ESP-C6 detects the CC1101 module the Settings tab on the Open EPaper
Link Access Point web page will show the SubGhz channel drop down selection 
box.  

SubGhz is disabled by default.

![subgig_disabled](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/e21cb9cd-8088-4ebf-9060-d0cccf246ea1)

If your AP has a CC1101 module and SubGhz channel selection is not shown
make sure your AP firmware has SubGhz support and that you have cleared
your browse's cache. 

If the SubGhz channel selection is stil not shown after clearing the cache
and refreshing the page then something is wrong.

Select a channel appropriate for your country from the drop down list.

![subgig_selecting](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/fb93aa54-0168-4571-81d4-489846567a4c)

Save the new settings, SubGhz communications are now active and SubGhz tags
should be able to connect.

![subgig_saved](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/89bf005e-9fa1-4b25-944c-9408cf2d67c1)

## SubGhz AP Scanning

During initial configuration Chroma tags search for APs on all supported
channels in both the 868 MHz band and the 915 Mhz band.  Once an AP is
detected the AP's channel and band are saved with the tags settings.

On subsequential resets the last channel is checked for an AP and a scan is
only performed if the AP is not detected.  Scans are then restricted to 
channels in the configured band.

This behavior minimizes power consumption and out of band operation.

The tag's settings must be cleared to change bands after the tag
is configured.

## Debug Serial port Connections

Connecting a serial port to the Chroma is very handy for development 
but it is not needed if you just want to flash custom firmware.

The serial port's baudrate is 115200, 8 data bits and no parity.
 
A serial interface compatible with 3v logic levels is required, a 5V
cable **MAY** cause problems, RS232 levels **WILL** probably **destroy** the tag.

An a FTDI [TTL-232R-3V3](https://www.digikey.com/product-detail/en/ftdi-future-technology-devices-international-ltd/TTL-232R-3V3/768-1015-ND/1836393) is
one example, while somewhat expensive it works flawlessly on many operating
systems and supports a wide range of baudrates.

|Test point | Signal | FTDI |
|-|-|-|
|J3  | GND | Black |
|TP7 or TP17 | Serial out Chroma -> PC | Yellow |
|TP9 or TP19 | Serial out PC -> Chroma<br>**Optional** | Orange |

## Displaydata TAG Serial Numbers and MAC address

The tag's serial number (SN) is printed on the label on the back of the tag
and in barcode format on the label and the front or side of the display.

The SN has 11 characters consisting of 2 letters, 8 digits and one letter.
For example "JM10339094B".

The first two letters of the SN appear to indicate the model of the display.

| First 2 Letters | Model | Notes |
| - | - | - |
| GA | EPOP900 | Older LCD type, not an EPaper display |
| JA | BWR Chroma 29 |
| JF | BWY? Chroma 29 |
| JN | BWR Chroma 37 |
| JC | BWR Chroma 42 |
| JD | BWR Chroma 60 |
| JG | Chroma 21 |
| JH | BWY? Chroma 42 |
| JL | BWR Chroma 74 |
| JM | BWY Chroma 74 |
| KA | BW Aura 29 |
| ME | Chroma 29 | CC1310 SOC |
| MJ | Chroma 21 | CC1310 SOC |
| MS | Chroma 74H+ | CC1310 SOC |

The next 8 digits are an unique per tag identifier.

The last character seems to indicate the version of the RF protocol spoken
by the display.

The SN is programmed into the SPI flash during manufacture with the possible
exception of the last character.

Since the OEPL uses the 8 byte extended address specified by [IEEE 802.15.4](https://github.com/fanqh/document/blob/master/802.15.4-2006.pdf) 
and the serial number is only 6 bytes the most significant 2 bytes of the
extended address are fixed (0x44 0x67).


