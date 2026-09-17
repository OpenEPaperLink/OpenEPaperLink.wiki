## Debug probes for flashing

A wide range of debug probes are supported, including
- [CMSIS-DAP](https://arm-software.github.io/CMSIS_5/DAP/html/index.html) v1 (HID) or v2 (WinUSB), including:
  - Raspberry Pi Pico (with appropriate firmware)
  - Raspberry Pi Pico 2 (with appropriate firmware)
  - Sipeed SLogic Combo 8 (an $8 combo logic analyzer / USB-UART / DAPLink dongle)
  - Cypress KitProg3 or MiniProg4
- [DAPLink](https://github.com/ARMmbed/DAPLink) based debug probe, either on-board or standalone
- SEGGER J-Link, including Silicon Labs' [Simplicity Debugger](https://www.silabs.com/development-tools/wireless/simplicity-link-debugger)
- STLinkV2 or STLinkV3, either on-board or the standalone versions
- [PE Micro](https://pemicro.com/) Cyclone and Multilink

Currently APs that support flashing **DO NOT** support the SiLabs
EFR32 chips used on M3 Newton Displays.


## Software for flashing
Depending on the debugger you're using, one of:
- [pyOCD](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-Tags-using-reflash.py)
- [Simplicity Commander](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-tags-using-J%E2%80%90link-compatible-debug-adapters)
- [JFlash](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-tags-using-J%E2%80%90link-compatible-debug-adapters)
- [[OpenOCD|Flashing-Solum-EFR32BG22-(M3-SiLabs)-with-Raspberry-Pi-Pico-2]]

[pyOCD](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-Tags-using-reflash.py) is recommended for most users.
It is the simplest and supports the widest range of debug adapters.

## Debug-locked devices

Tags are usually debug-locked by their manufacturer to prevent unauthorized
reading of their (trade secret) firmware. As long as 'unauthenticated debug unlock' is
not disabled, it is possible to unlock the chip for reflashing. The side-effect 
of this is that the original firmware is erased before gaining access to the
chip (as this function intended).

## User Data (aka UICR on nRF devices)

The *user data* portion of flash contains tag configuration information that is 
used by the universal software to determine how to drive the display.  
If the doesn't work the contents of the *user data* is needed to add support.  
For this reason it is **HIGHLY RECOMMENDED** that *user data* be read and 
saved before a new tag is flashed.

User data is a 1K block of flash located at address  0x0FE00000.

## Debugger connections

>[!Important]
> The debug pads are located under the battery cover, so CR2450 batteries
> cannot be installed while probing. 
> 
> Make sure to provide 3.3V to VDD from either an external 3.3V power supply or
> the debugger.
>
> The RESET line is mandatory for the unlock procedure.

The programming test point layout on M3 Displays are the same for ZBS, NRF and EFR32xG22 based displays so the same you can 3D print a universal pogo pin jig.  

Various pogo pin programming jigs available [here](https://github.com/OpenEPaperLink/Hardware) to choose from. E.g. the handheld universal one [here](https://github.com/OpenEPaperLink/Hardware/blob/main/M3%20Newton%20Jigs%20by%20Jelmer/M3-universal.stl).

Of course wires can also be soldered directly to the test points, the pads are relatively large and easy to solder to.

<img width="1000" height="833" alt="Image" src="https://github.com/user-attachments/assets/578973be-7465-4e5e-88d8-ed08038ff8a3" /><br>
<a href="https://blog.jirkabalhar.cz/2024/11/solum-newton-m3-teardown-and-firmware-dump/">image from jirkabalhar blog</a>

## Universal M2/M3 Pad Layout for ZBS/nRF/EFR32  

| ZBS2 | nRF | EFR32 |  M3 Newton<br>EFR32 GPIO | Note |
| :- | :- | :- | :- | - |
|GND | GND| GND ||
| Reset | Reset | RST|
| Rxd | Rxd | P0.26<br>-or-<br>RX | PB03 | serial input, not used currently|
| Test | - | P0.27<br>-or-<br>MP  |PB04 | not used currently |
|Clk | SWDCLK | SWDCLK | |
|MISO | SWDIO | SWDIO|
|VCC  | VCC/VDD| VCC |
| MOSI | - | No Pad |
| CS | - | P0.22<D/L> |||
| Txd | Txd | P0.25<br>-or-<br>TX | PB02|serial debug output |

