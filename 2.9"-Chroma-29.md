## Specs
* TI CC1110 - 26Mhz 8051 32kB Flash / 4kB RAM
* 2.6 x 1.10 in ePaper display (BWR or BWY) 296x128px
* 128Kbyte SPI flash
* 2 x CR2450 button cell
* SubGhz (868 Mhz / 915 Mhz) Radio
* FCC ID: VC7120-0112

## Status

![chroma29_splash](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/a66ee296-6773-4a1c-9dec-8f5ea0cc7f6f)

A [[beta|Installing-SubGhz-Beta]] version of OpenEPaper firmware for edk286 Issue 8 and 9 boards is available. 

The firmware images are available [here](https://github.com/skiphansen/OpenEPaperLink/releases/tag/chroma_v0001).

It is possible that the beta will work with versions not listed in the chart below, if you test the beta on another board issue **please report your finding** if it works or not.

Other versions of the Chroma29 **MAY** be supported in the future.

## Programming

See [Flashing CC1110 Based Chroma tags](https://github.com/jjwbruijn/OpenEPaperLink/wiki/Chroma-Series-SubGhz-Tags#flashing-cc1110-based-chroma-tags) for information on how to flash custom firmware onto the Chroma29.

## Chroma29 Programming Jig

Discord user mindstormer7 designed a handy [programming jig](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/master/Hardware/3D-Printed/Chroma29_Flashing_Jig_v1.5.stl) for the Chroma29 which is particularly helpful if you have more than one that you want to flash.<br>

<a href="https://github.com/user-attachments/assets/73a8fd63-2318-463d-80e6-f1433076650b"> <img src="https://github.com/user-attachments/assets/73a8fd63-2318-463d-80e6-f1433076650b" width=25%></a>
<a href="https://github.com/user-attachments/assets/42217f9e-cc01-4537-a363-fb0ad687eba5"> <img src="https://github.com/user-attachments/assets/42217f9e-cc01-4537-a363-fb0ad687eba5" width=25%></a><br>
<a href="https://github.com/user-attachments/assets/0ac1f8d2-ba4d-48ee-86ff-c7bd4ea3174f"> <img src="https://github.com/user-attachments/assets/0ac1f8d2-ba4d-48ee-86ff-c7bd4ea3174f" width=25%></a>


## History

The were several versions of the Chroma29 which are/were manufactured,
unfortunately they are not all compatible.  

If you have version of the Chroma29 not listed before we **PLEASE** add details you can provide in
the following table.

| Supported | SN Format | Board Rev | Controller | EPD Panel | Notes |
| :-: |:-: | - | - | - | - |
| N|? | unknown | similar to UC8151C || Rev used by Dmitry's original firmware |
| Y|JA0xxxxxxxB | edk286 Issue 8<br>220-0067-08<br>2014| similar to UC8154 | WF0290T1PBZ01 | Display is always enabled (nEnable is ignored)|
| Y|JA0xxxxxxxB<br>or<br>JA1xxxxxxxB | [edk286 Issue 9](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/4642629/b9cb9b99-83b6-418b-bb90-938cca3a55b2)<br>220-0067-09<br>2015| similar to UC8154 | [WF0290T1PBZ01](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/4642629/757efd5f-58a8-4e63-9203-8971989b2726)|1. EPD pin 4&5 (VGL,VGH) are n/c<br>2. Q2 & Q3 added for nEnable|
| N | JFxxxxxxxxB | [edk286 Issue 12](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/7ffb3ac0-856f-4fcb-bce5-9fe58fc8e1ea)<br>220-0067-12<br>2015| ? | [WF0290T1DBZ010E42](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/d05beb5e-3ad6-4102-ab54-370bd405b9ad)<br>[cable](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/39d32401-1df3-4b57-bef5-32f39535ad41) | Note: Some Issue 9 tags also start with JF<br>these **may be** BWY rather than BWR models. |
| N|? | [edk296 Issue 1](https://user-images.githubusercontent.com/1102694/112720670-0b763400-8f00-11eb-93ba-e635734bff6d.jpg)<br>220-0094-01<br>2018 |?|WFD0290BF33|
| N|MExxxxxxxxC | [edk505 Issue4](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/9e215e18-6269-4eb7-b318-d2aa57d2d5fe)<br>220-0095-004<br>2019| ? | DEPG0290RWU51011HPB1E|Processor is a CC1310<br> FCC ID: VC7120-0200 |

# General Chroma 29 Info

Known EPD controllers are either similar to the [UC8151](https://www.orientdisplay.com/wp-content/uploads/2022/09/UC8151C.pdf) or the [UC8154](https://v4.cecdn.yun300.cn/100001_1909185148/UC8154.pdf) depending on version.
                                                                                                
The SPI flash chip is the 128k byte [MX25V1006E](https://www.macronix.com/Lists/Datasheet/Attachments/8649/MX25V1006E,%202.5V,%201Mb,%20v1.5.pdf).

The flash is organized as 32 4k sectors or 2 65k blocks. Sectors, blocks, or 
the entire chip can be erased at a time.

## CC Debugger Connections

| Test point | Signal | CC debugger pin |
|-|-|-|
|TP8 | J3, GND |  1 |
|TP5 | DC | 3 |
|TP4| J2, +VBAT | 2 <br>(and 9 to power <br>board from debugger) |
|TP3 | DD | 4 |
|TP2  | Reset_n | 7 |

## Debug Serial port Connections

Connecting a serial port to the Chroma is very handy for development 
but it is not needed if you just want to flash custom firmware.

| Test point | Signal | FTDI |
|-|-|-|
|J3  | GND | Black |
|TP7 | Serial out | Yellow |
|TP9 | Serial in | Orange |

## Chroma 29 Test Points

| Test point | Signal | 
|:-:|-|
| TP2  | Reset_n |
|TP3 | DD |
|TP4| J2, +VBAT | 
|TP5 | DC | 
|TP6 | P0_1 |
|TP7 | P1.6 (Serial out) |
|TP8 | J3, GND |
|TP9 | P1_7 (Serial in) |
|TP10| J1.23 PREVGL ?|
|TP11 | J1.21 PREVGH ? |

## UC8154 LUTs

The following tables were captured from the EPD SPI bus while sending an 
image using [atc1441's Custom PriceTag Access Point](https://github.com/atc1441/E-Paper_Pricetags/tree/main/Custom_PriceTag_AccesPoint) to
a tag running stock firmware.

|Table|Values|
|:-:|-|
|Vcom1 LUT<br>(Cmd 0x20)|0x01 0x01 0x01 0x03 0x04 0x09 0x06 0x06<br>0x0A 0x04 0x04 0x19 0x03 0x04 0x09 |
|White LUT<br>(Cmd 0x21)|0x01 0x01 0x01 0x03 0x84 0x09 0x86 0x46<br>0x0A 0x84 0x44 0x19 0x03 0x44 0x09 |
|Black LUT<br>(Cmd 0x22)|0x01 0x01 0x01 0x43 0x04 0x09 0x86 0x46<br>0x0A 0x84 0x44 0x19 0x83 0x04 0x09 |
|Gray1 LUT<br>(Cmd 0x23)||
|Gray2 LUT<br>(Cmd 0x24)||
|Vcom2 LUT<br>(Cmd 0x25)|0x0A 0x0A 0x01 0x02 0x14 0x0D 0x14 0x14<br>0x01 0x00 0x00 0x00 0x00 0x00 0x00|
|Red0 LUT<br>(Cmd 0x26)|0x4A 0x4A 0x01 0x82 0x54 0x0D 0x54 0x54<br>0x01 0x00 0x00 0x00 0x00 0x00 0x00 |
|Red1 LUT<br>(Cmd 0x27)|0x0A 0x0A 0x01 0x02 0x14 0x0D 0x14 0x14<br>0x01 0x00 0x00 0x00 0x00 0x00 0x00|
