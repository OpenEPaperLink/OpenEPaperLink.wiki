>[!Note]
> Most of the following information on this page pilfered from https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/issues/13

## Software for flashing
Depending on the debugger you're using, one of:
- [Simplicity Commander](https://www.silabs.com/developers/simplicity-studio/simplicity-commander) for Silicon Labs' debugger / J-Link adapters
- [JFlash](https://www.segger.com/products/debug-probes/j-link/technology/flash-download/) for J-Link adapters
- [[OpenOCD|Flashing-Solum-EFR32BG22-(M3-SiLabs)-with-Raspberry-Pi-Pico-2]] for CMSIS-DAP based debuggers


Of course Silicon Labs [Simplicity Studio](https://www.silabs.com/developers/simplicity-studio) or Segger's [Ozone](https://www.segger.com/products/development-tools/ozone-j-link-debugger/) debugger can also be used to flash tags.

>[!Note]
>Neither Simplicity Studio nor Ozone are lightweight installs.  Only install them if you are planning on doing development and/or live debugging.

## Debug adapter requirements for Simplicity Commander or JFlash

A J-Link compatible debug adapter is required to flash the firmware using
Simplicity Commander.

The cheapest officially compatible debugger known is [this one](https://www.silabs.com/development-tools/wireless/simplicity-link-debugger?tab=overview) 
at $35, but note that it will only program Silicon Labs parts. 

If you want a J-Link that can do 'all' ARM-based MCUs, the cheapest would 
be a mini edu at around $70, e.g. [here](https://www.digikey.com/en/products/detail/segger-microcontroller-systems/8-08-91/7387472).

J-Link clones exist on AliExpress etc, but we can't vouch for them - they 
might be incompatible, have weird quirks, or otherwise not be fit for 
purpose. It is known that some of them are being touted as 'J-Link' while in
reality they are ST-Link clones and will thus only work with ST parts. If you
feel confident that you've found an actual J-Link clone and want to give that
a shot, feel free to report back with your experience.

## Debugger requirements for Openocd

A Raspberry Pi Pico 2, Raspberry Pi 3 or just about any Linux machine cane
be used to flash using Openocd.  

See [[Flashing Solum EFR32BG22 (M3 SiLabs) with Raspberry Pi Pico-2|Flashing-Solum-EFR32BG22-(M3-SiLabs)-with-Raspberry-Pi-Pico-2]] for details.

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


## Pinout connections for Silicon Labs debugger

See sections [2.3.2/2.3.3 in the user guide](https://www.silabs.com/documents/public/user-guides/ug548-brd1015a-user-guide.pdf):

| Tag | Debugger |  Note |
|:- | :- | :- |
|VDD  | VTARGET| make sure either the debugger (see section 4 in the user manual) or another power source is providing 3.3V to the tag |
|GND | GND|
|SWDIO (DIO) | SWDIO|
|SWDCLK (CLK)| SWCLK|
|nReset (RST)| RST|
|P0.25 (TX)| VCOM_RX |serial debug output (optional)|
|P0.26 (RX)| VCOM_TX | serial input (not used currently) |
|P0.27 (MP)| - | |
|P0.22 (D/L>|-||

<img width="491" height="465" alt="image" src="https://github.com/user-attachments/assets/cb5980b4-f73d-4b21-9799-43aeeeff8c08" />

## Connections for Segger J-Link with 20 Pin Header

<img width="256" height="337" alt="image" src="https://github.com/user-attachments/assets/7a4e13a8-ab81-4163-9baf-c0099d6be0d6" />

*On later J-Link products like the J-Link ULTRA+, these pins are reserved for firmware extension purposes

| Tag | Debugger |  Suggested Color<br>for flying wires | Note |
| - | - | :- | - |
|VCC  | 1 | Red | Input only does not provide power to Tag |
|GND | 4,6,8,10 | Black | Pick one |
|SWDIO | 7| White |
|SWDCLK | 9| Blue |
|nRESET | 15 | Green |

## Debug-locked devices

Some EFR32xG22 devices are debug-locked by their manufacturer to prevent unauthorised
reading of their (trade secret) firmware. As long as 'unauthenticated debug unlock' is
not disabled on the chip, it is possible to unlock the chip for reflashing. The side-
effect of this is that the original firmware is erased before gaining access to the
chip (as this function intended).

Unlocking is best done using Simplicity Commander (works with any J-Link based probe).
Use 'unlock debug access' in the 'flash' tab in the GUI, or issue the command
`commander device unlock`.

## User Data (aka UICR on nRF devices)

The *user data* portion of flash contains tag configuration information that is used by the universal software to determine how to drive the display.  
If the doesn't work the contents of the *user data* is needed to add support.  For this reason it is recommended that *user data* be read and saved when a new tag is flashed.

User data is a 1K block of flash located at address  0x0FE00000.

This script can be used on Linux to automate the complete flashing process for a fresh tag, including dumping the *user data*.

```bash
#!/bin/bash

log=flash.log
device=EFR32BG22C222F352GM40
commander=~/.local/bin/commander/commander
version=41
image=full_binaries/v${version}/SOLUM_AUTODETECT_FULL_v${version}.s37

echo "----" >> ${log}
${commander} device unlock -d ${device} 2>&1 | tee -a ${log}
${commander} device info -d ${device} 2>&1 | tee -a ${log}
${commander} readmem -d ${device} --region "@userdata" 2>&1 | tee -a ${log}
${commander} flash -d ${device} ${image} 2>&1 | tee -a ${log}

```

## Universal M2/M3 Pad Layout for ZBS/nRF/EFR32  

| ZBS2 | nRF | EFR32 |  EFR32 GPIO | Note |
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
