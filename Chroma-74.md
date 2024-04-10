## Specs
* TI CC1110 - 26Mhz 8051 32kB Flash / 4kB RAM
* 6.4 x 3.5 in ePaper display (BWR or BWY) 640x384px
* UC8159 like EPD controller supports 3 bits per pixel
* 1 Mbyte SPI flash, 10 image slots
* 6x CR2450 button cell
* SubGhz (868 Mhz / 915 Mhz) Radio
* FCC ID: VC7120-0157

## Programming

See [Flashing CC1110 Based Chroma tags](https://github.com/jjwbruijn/OpenEPaperLink/wiki/Chroma-Series-SubGhz-Tags#flashing-cc1110-based-chroma-tags) for information on how to flash custom firmware onto the Chroma74.

Refer to ATC1441's [PCB picture](https://raw.githubusercontent.com/atc1441/E-Paper_Pricetags/main/CHROMA74%207.5%20CC1110/Stock_pcb.jpg) for test point locations.

## Status

This tag is not supported by OpenEPaper link yet, but a port is in progress, 
see below for status.

There is only one **KNOWN** version of the Chroma74, if you have one with a different FCC ID please let us know.

If you are interested in playing with the Chroma 74 in the mean time an updated version of 
Dmitry Grinberg's original Chroma74 code and AP firmware can be found [here](https://github.com/skiphansen/dmitrygr-einkTags).

## OEPL port status

![screen_demo](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/b0ed02ab-2229-4428-b108-98d14a9ca373)

- [x] Dmitry's original code up and running
- [x] zbs243_Tag_FW recompiled for CC1110 processor (it **didn't fit** by a **LOT!**)
- [x] Comment out unneeded and optional code (still didn't fit)
- [x] Analyze memory map looking for areas to reduce RAM and code usage
- [x] Changed BLOCK_DATA_SIZE from 4096 (**all the CC1110 RAM**) to 1089 (11 * 99).
- [x] Added SubGhz support to an OEPL AP
- [x] Pings between Tag and AP working
- [x] Create JSON type tag
- [x] Tag registration working with AP
- [x] Add support for 868 Mhz channels
- [x] Add support for channel selection to AP
- [x] Add detection of CC1101 presence to AP
- [x] Add sleep support
- [x] AP search working
- [x] Modify image download routine for 1089 BLOCK_DATA_SIZE w/o changing OEPL protocol
- [x] Image download to flash from AP working
- [x] Display image from flash working
- [x] "UI" working
- [x] Reasonable sleep current working
- [ ] OTA FW updates from AP working
- [ ] Release beta FW
- [ ] Reverse engineer LUT data in SPI flash
- [ ] Modify code to use original LUT data from SPI flash (which supports temperature compensation)
- [ ] Send firmware PR for OEPL release (auto updates, etc)
- [ ] Start porting next tag (Chroma 42)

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

## Misc Chroma74 links of interest

* DisplayData's [Chroma Datasheet](https://github.com/TechIsCool/Chroma74/blob/master/research/Electronic-Labels.pdf)
* [TechIsCool's PCB pictures](https://github.com/TechIsCool/Chroma74/tree/master/pictures)
* [atc1441's PCB picture](https://raw.githubusercontent.com/atc1441/E-Paper_Pricetags/main/CHROMA74%207.5%20CC1110/Stock_pcb.jpg)
* [Weather Station Project](https://hackaday.io/project/175947-74-e-ink-shelf-label-used-as-a-weather-station)
