**NB: SubGhz support is NOT functional in the current release.  This is a preview of the PLANNED support.**

The [LilyGo T-Panel S3](https://www.lilygo.cc/products/t-panel-s3?_pos=1&_sid=f6ce2c79c&_ss=r) is a standard off the shelf product from 
Lilygo which can be used as an OEPL AP without modifications with 802.15.4 and Bluetooth based tags.

Support for SubGhz tags can be added by connecting an CC1101 module to
the T-Panel via the H2 expansion port accessible externally.  

SubGhz can be added to both the RS485 and CANFD versions of the T-Panel, but 
**NOT** the "Lite" version since it does not include the H2 expansion port.

## SubGhz Connections for LilyGo T-Panel S3

<a href="https://github.com/user-attachments/assets/50d0effd-9505-4113-999b-fd9d69b5d015"><img src="https://github.com/user-attachments/assets/50d0effd-9505-4113-999b-fd9d69b5d015" width=50%></a>

NOTE: Pin 1 is the lower right hand pin looking at the back of the T-Panel
with the USB connectors at bottom.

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

