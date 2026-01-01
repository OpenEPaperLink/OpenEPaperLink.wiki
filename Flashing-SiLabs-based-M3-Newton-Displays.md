## Firmware binaries

EFR32xG22 firmware images for M3 Displays can be found [here](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/tree/main/full_binaries).

See the Tag_FW_EFR32xG22 repo's [readme.md](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22?tab=readme-ov-file#flashing) for more information.


>[!Note]
> Most of the following information on this page pilfered from https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/issues/13

## Debugger

A J-Link compatible debug adapter is required to flash the firmware using
Simplicity Commander.

The cheapest officially compatible debugger known is [this one](https://www.silabs.com/development-tools/wireless/simplicity-link-debugger?tab=overview) 
at $35, but note that it will only program Silicon Labs parts. 

If you want a J-Link that can do 'all' ARM-based MCUs, the cheapest would 
be a mini edu at around $70.  

J-Link clones exost on AliExpress etc, but we can't vouch for them - they 
might be incompatible, have weird quirks, or otherwise not be fit for 
purpose.  If you want to give that a shot, feel free to report back with 
your experience.  

## Debugger connections

The programming test point layout on M3 Displays are the same for ZBS, NRF and EFR32xG22 based displays so the same you can 3D print a universal pogo pin jig.  

Various universal pogo pin programming jigs available [here](https://github.com/OpenEPaperLink/Hardware) to choose from.

Of course wires can also be soldered directly to the test points, the pads are relatively large and easy to solder to.

<a href="https://camo.githubusercontent.com/9bd83b5c19758278f26263d32c6f1cab662bf918c85b9caf36547b8b30ee692b/68747470733a2f2f626c6f672e6a69726b6162616c6861722e637a2f77702d636f6e74656e742f75706c6f6164732f323032342f31312f6f6272617a656b2d312e706e67"><img width="50%" src="https://camo.githubusercontent.com/9bd83b5c19758278f26263d32c6f1cab662bf918c85b9caf36547b8b30ee692b/68747470733a2f2f626c6f672e6a69726b6162616c6861722e637a2f77702d636f6e74656e742f75706c6f6164732f323032342f31312f6f6272617a656b2d312e706e67">

| Tag | Debugger |  Note |
| - | - | - |
|VCC  | VTARGET|
|GND | GND|
|SWDIO | SWDIO|
|SWDCLK | SWCLK|
|nRESET | RST|
|P0.25 | VCOM_RX |debug output (optional)|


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


