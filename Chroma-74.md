## Specs
* TI CC1110 - 26Mhz 8051 32kB Flash / 4kB RAM
* 6.4 x 3.5 in ePaper display (BWR or BWY) 640x384px
* UC8159 like EPD controller supports 3 bits per pixel
* 1 Mbyte SPI flash, 10 image slots
* 6x CR2450 button cell
* SubGhz (868 Mhz / 915 Mhz) Radio
* FCC ID: VC7120-0157

![chroma74_wide_weather](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/f835e9bc-8d3d-44f8-ba07-24ca613ee16a)

## Status

A [[beta|Installing-SubGhz-Beta]] version of OpenEPaper firmware is available. Chroma74 firmware images are available [here](https://github.com/skiphansen/OpenEPaperLink/releases/tag/chroma_v0001).

**NB: The beta is for developers and advanced users at this point.<br>If you don't feel comfortable recovering from a bricked AP and/or tag please wait a while for others to do some testing!**


## Programming

See [Flashing CC1110 Based Chroma tags](https://github.com/jjwbruijn/OpenEPaperLink/wiki/Chroma-Series-SubGhz-Tags#flashing-cc1110-based-chroma-tags) for information on how to flash custom firmware onto the Chroma74.

Refer to [ATC1441's](https://raw.githubusercontent.com/atc1441/E-Paper_Pricetags/main/CHROMA74%207.5%20CC1110/Stock_pcb.jpg) and [bimmi's](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/815c2141-6697-451b-8c77-d8e0072609a1) pictures for test point locations.

## Opening Chroma 74

One way to open the TAG is to gently pry the base away from the bezel using a small flat screwdriver or spundger starting
in the middle of a long size and then moving towards a corner.

Once the bezzle is removed place the tag screen size down on a table and then release the two tabs between the batteries next
to the label.  

The back should now pull off easily.

All of the test points are on the top side of the PCB so there's no need to remove the board from the plastic separator. 

## Chroma74 Programming Jig

Discord user bimmi designed a handy [programming jig](https://github.com/OpenEPaperLink/OpenEPaperLink/blob/master/Hardware/3D-Printed/chroma74_debug_jig.STL) for the Chroma74 which is particularly helpful if you have more than one that you want to flash.

<img src="https://github.com/user-attachments/assets/62954d47-2d34-43bc-b33d-6b3bc730fd17" width = 50%>

## Compatibility

There is only one **KNOWN** version of the Chroma74, if you have one with a PCB labeled as
something other than "EDK293 Issue 2" please let us know.


## To Do List

This list is in no particular order.  
- Modify code to use original LUT data from SPI flash (to support temperature compensation)
- Add slide show support
- Add support for gray scale images (black + 5 shades of gray + white + red/yellow).  This also requires AP firmware modifications.
- Add button support (3 GPIOs are available on test points)
- Add custom LUT table support

Effort is spent on items on the "To Do" list based on available flash and RAM 
space as well as developer motivation.

If something important to you is on the list please make your desires known!

## History

This was one of the tags reverse engineered by [Dmitry Grinberg](https://dmitry.gr/?r=05.Projects&proj=29.%20eInk%20Price%20Tags) 
who's code is the basis of the OpenEPaperLink project.

This tag has been somewhat readily available for some time and multiple DIY 
projects have used it successfully.  

At the moment (March 2024) the tag is still available from multiple vendors on 
ebay.  

Several of the ads have been active for several months and ads with higher 
asking prices for multiple years.  

Even the higher priced units aren't completely outrageous ($44) but are 
close to the price of a new display from Waveshare.  

This tag is no longer in production, it was replaced by the Chroma 74 H+ which 
has a higher resolution screen and a more modern SOC.  From outward appearances 
the Chroma 74 and Chroma 74 H+ are identical.

## Battery Current

| Mode | Average | Peak | Notes |
| - | - | - | - |
| Deep sleep | .74 microamps | | |
| Sleeping | 1.2 microamps | | |
| Only CPU running | 4.2 milliamps | | |
| CPU running<br>SubGhz rx| 28.0 milliamps | | |
| CPU running<br>SubGhz Tx| 36.8 milliamps | | Full power|
| Display update | 15.3 milliamps | 94.4 milliamps | Probably depends on the image being drawn |

This [PPK2](https://www.nordicsemi.com/Products/Development-hardware/Power-Profiler-Kit-2) screen shot captures
the Chroma74 waking up, downloading an image update and displaying it on the screen.

![dl_current](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/716aff33-419a-431b-88bf-8ef2aa91be5f)

## SPI Flash Memory Map

EEPROM size: 0x10.0000 / 1024k / 1 Megabyte.

Image size:  (640 x 384 x 3 bits/pixel) / 8 bit / byte = 92160 bytes, rounded up to erase boundary = 94,208 / 0x1.7000.

 
| Start Adr | End Adr  | Size | Usage |
|     -     |    -     |   -  |   -   |
| 0x0.0000  | 0x0.1fff |   8k | Factory NVRAM
| 0x0.2000  | 0x0.5fff |  16k | Factory LUT ???
| 0x0.6000  | 0x0.dfff |  36k | unused ???
| 0x0.e000  | 0x0.ffff |   4k | OEPL Settings
| 0x1.0000  | 0x1.8fff |  36k | OTA FW update
| 0x1.9000  | 0x4.6fff |  92k | Image slot 0
| 0x4.7000  | 0x5.dfff |  92k | Image slot 1
| 0x5.e000  | 0x7.4fff |  92k | Image slot 2
| 0x7.5000  | 0x8.bfff |  92k | Image slot 3
| 0x8.c000  | 0xa.2fff |  92k | Image slot 4
| 0xa.3000  | 0xb.bfff |  92k | Image slot 5
| 0xb.a000  | 0xe.7fff |  92k | Image slot 6
| 0xe.8000  | 0xd.0fff |  92k | Image slot 7
| 0xd.1000  | 0xe.7fff |  92k | Image slot 8
| 0xe.8000  | 0xf.efff |  92k | Image slot 9
| 0xf.f000  | 0xf.ffff |   4k | unused


## Misc Chroma74 links of interest

* [Dmitry's original project](https://dmitry.gr/?r=05.Projects&proj=29.%20eInk%20Price%20Tags)
* DisplayData's [Chroma Datasheet](https://github.com/TechIsCool/Chroma74/blob/master/research/Electronic-Labels.pdf)
* [TechIsCool's PCB pictures](https://github.com/TechIsCool/Chroma74/tree/master/pictures)
* [atc1441's PCB picture](https://raw.githubusercontent.com/atc1441/E-Paper_Pricetags/main/CHROMA74%207.5%20CC1110/Stock_pcb.jpg)
* [Weather Station Project](https://hackaday.io/project/175947-74-e-ink-shelf-label-used-as-a-weather-station)
* [Skip's updated version of Dmitry's code](https://github.com/skiphansen/dmitrygr-einkTags)


