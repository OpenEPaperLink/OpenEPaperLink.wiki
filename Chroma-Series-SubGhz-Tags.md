## Displaydata Chroma Series Tag Specs

All of the Chroma series of tags support three colors, either black, white, and red (BWR) or black, white, and yellow (BWY).

There is no known way to determine if a display is BWR or BWY from the serial
or model number.

| Model | Screen size | Resolution | EEPROM<br>size | Supported | Support Planned |
| -| -| - | :-: | :-: | :-: |
| Chroma 16 | 1.08 x 1.08 in | 152 x 152 |? | N | N |
| Chroma 21 | 1.9 x 1.00  in | 212 x 104 |? | N | Y |
| Chroma 27 | 2.4 x 1.20  in | 296 x 152 |? | N | N |
| [Chroma 29](2.9%22-Chroma-29) | 2.6 x 1.10  in | 296 x 128 | 128K | N | Y |
| Chroma 37 | 3.2 x 1.85  in | 416 x 240 |? | N | N |
| [Chroma 42](Chroma42.md) | 3.3 x 2.50  in | 400 x 300 | 1024K | N | Y |
| Chroma 60 | 4.7 x 3.50  in | 648 x 480 |? | N | maybe |
| [Chroma 74](Chroma-74) | 6.4 x 3.50  in | 640 x 384 | 1024K | N | Y |
| Chroma 74H+ | 6.4 x 3.90  in | 800 x 480 | 1024K | N | maybe |
| Chroma 125 | 10.0 x 7.50  in | 1304 x 984 | | N | N |

The displays with support marked as "N" means that no one (or at least no developer) has any.

The displays with planned support marked as "maybe" means that there are not a sufficient supply currently to make it worth the effort.

All of the older Chroma tags used the same basic designed on the TI CC1110.  This SOC has an 26Mhz 8051 MCU with 32kB Flash and 4kB RAM.  Once one model is supported it is likely that only the EPD driver will need to be changed to support additional models.

The newer Chroma tags have replaced the legacy CC1110 SOC with
a newer ARM Cortex M3 based CC1310F64 SOC.  So far the newer version of the
Chromas are rare.
