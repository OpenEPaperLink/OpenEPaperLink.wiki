## "4inch AP"

An "4inch AP" can be built by adding a RF coprocessor module to a 
[Guition ESP32-4848S040 ESP32-S3 module](https://s.click.aliexpress.com/e/_onbIed5) via the 8 pin connection on the back.

The Guition module is basically a LilygoT-Panel without the H2 and is a lot less expensive.

<a href="https://github.com/user-attachments/assets/87a5d839-f1f5-447a-95e1-9f3430a56b0d"><img src="https://github.com/user-attachments/assets/87a5d839-f1f5-447a-95e1-9f3430a56b0d" width=50%></a>

Any RF coprocessor module that supports the OELP serial protocol for IEEE 
802.15.4 and/or SubGhz communications can be used.  

Currently OEPL coprocessor firmware is available for TLSR, ESP-C6 and ESP-H2 
modules.

## ATC1441's TLSR RF coprocessor

<a href="https://github.com/user-attachments/assets/38e74ce5-de7a-4da8-ad17-a81f2886a0ad"><img src="https://github.com/user-attachments/assets/38e74ce5-de7a-4da8-ad17-a81f2886a0ad" width=50%></a>

<a href="https://github.com/user-attachments/assets/ad416af8-2613-483a-9588-7118470c9f39"><img src="https://github.com/user-attachments/assets/ad416af8-2613-483a-9588-7118470c9f39" width = 50%></a>

Parts:
1. [TB03F TLSR Module](https://www.lcsc.com/product-detail/Bluetooth-Modules_Ai-Thinker-TB-03F-AT_Mesh_C2764070.html)
2. AMS1117 3.3V Regulator
3. Pin header Male 2x4 or 2*1x4 2.54mm

<a href="https://github.com/user-attachments/assets/5d4caa3d-6e1b-4d26-a540-e51193712cb3"><img src="https://github.com/user-attachments/assets/5d4caa3d-6e1b-4d26-a540-e51193712cb3" width = 50%></a>

| Pin | Signal | TB-03F | ESP32-S3 | Regulator |
| - | - | - | -| - |
| 1 | GND | GND | GND | GND |
| 2 | GND | GND | GND | GND |
| 3 | TXD out | PB1  | GPIO40 |  |
| 4 | RXD in | PA0 | GPIO44 |  |
| 5 | SWS | SWS | GPIO2  |  |
| 6 | N/C |  |  | | 
| 7 | Reset | Reset | GPIO1 | | 
| 8 | 5V |  |   | VIn |
|  | 3.3V | 3V3 |   | VOut |

> [!IMPORTANT]
> The RF coprocessor should not be connected to the Guition module while 
flashing since the RXD pin of the ESP32-S3 is needed for flashing via USB and is also used by the coprocessor.
Flashing of the TLSR module needs to be done via the good old UART Method as 
any other TLSR Txd to SWS.

Once a 3.3v compatible UART is connected to the TLSR module open https://atc1441.github.io/ATC_BLE_OEPL_Image_Upload.html (Advanced view and UART Flasher Tab) in a browser
with Web USB support to flash it.

In the future a programmer might be added to the OEPL AP.


TLSR Firmware is available [here](https://github.com/OpenEPaperLink/OpenEPaperLink/tree/master/binaries/TLSR) 
and PCB Gerber files are available [here](https://github.com/OpenEPaperLink/Hardware/tree/main/4inch%20AP%20by%20ATC1441).

For the best fit it is best to remove the spacer from the 2.54mm header and 
snip of the extra pins height after building the PCB.

<a href="https://github.com/user-attachments/assets/bef52073-b20b-4a69-91da-09a6b7bf2319" ><img src="https://github.com/user-attachments/assets/bef52073-b20b-4a69-91da-09a6b7bf2319" width=50%>
<a href="https://github.com/user-attachments/assets/9b3ea7a9-e535-40d0-857d-9043669875b2" ><img src="https://github.com/user-attachments/assets/9b3ea7a9-e535-40d0-857d-9043669875b2" width=50%>
<a href="https://github.com/user-attachments/assets/24f474b5-0a33-4d39-af72-71ef5f5ceb8c"><img src="https://github.com/user-attachments/assets/24f474b5-0a33-4d39-af72-71ef5f5ceb8c" width = 50%></a)

