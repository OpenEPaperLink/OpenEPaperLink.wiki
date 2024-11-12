The Opticon CC2533-based tags share a very similar map on the pinouts. The CC2533 doesn't allow many different configurations for hardware-accelerated serial/SPI anyway, which is probably the reason.

## Pinout
| Signal name   | CC2533 pin | 2.2 | 2.9 | 4.2 | 7.5 | Remark |
|---------------|------------|-----|-----|-----|-----|--------|
| EPD MISO      | P0.2       | X   | X   | I   | I   |        |
| EPD MOSI      | P0.3       | X   | X   | X   | X   |        |
| EPD CLK       | P0.5       | X   | X   | X   | X   |        |
| EPD Reset     | P0.0       | X   | X   | X   | X   |        |
| EPD D/C       | P0.4       | X   | X   | X   | X   |        |
| EPD CS        | P0.7       | X   | X   | X   | X   |        |
| EPD CS2       | P0.6       |     |     | U   | X   |        |
| EPD BUSY      | P0.1       | X   | X   | I   | I   |        |
| EPD VPP       | P1.1       |     |     | I(U)   | I(U)   |        |
| EPD POWER     | P1.1       | X   | X   |     |     | MOSFET (active low) |
| EPD POWER 1   | P1.2       |     |     | X   | X   | Converter ~SHDN (active high) |
| EPD POWER 2   | P1.3       |     |     | X   | X   | MOSFET (active low)  |
| EPD POWER PU? | P1.0       |     |     | X   | X   | Through 1M resistor        |
| LED           | P1.0       | X   | X   |     |     |        |
| EEPROM MOSI   | P1.6       | X   | X   | X   | X   |        |
| EEPROM MISO   | P1.7       | X   | X   | X   | X   |        |
| EEPROM CLK    | P1.5       | X   | X   | X   | X   |        |
| EEPROM CS     | P1.4       | X   | X   | X   | X   |        |
| SERIAL DEBUG  | P2.0       | X   | X   | X   | X   | SW     |

| Abbreviation | Meaning       |
|--------------|---------------|
| X            | Connected     |
| U            | Unused        |
| I            | Via buffer IC |

The larger tags that use AAA batteries have a buck/boost converter that powers the EPD. These tags have multiple power pins; one that switches on a p-channel MOSFET that allows power to the converter and a buffer IC, and one that switches on the converter. There is also a separate pull-up line that can be used to pull-up the MOSFET through a 1M resistor.

EPD MOSI and MISO are multiplexed on the same pin, through a resistor. This resistor limits the current sourcing capability, and needs to be bridged when sniffing the EPD bus.

Some lines like EPD VPP are sometimes used as MISO lines when using certain EPD controllers, such as the UC8159. This is currently not the case. Also, the CS2 line is configured and deasserted in the stock firmware, but isn't actively used by any current tags/EPD controllers. This is probably routed/connected on the board to support different EPD's in the future.

## Programming
CC2533 SoC's can be programmed with a bunch of different programmers, including DIY-programmers built with ESP32's. Another option for these SoC's is the CC-debugger. The tags have a 6-pin header with 1.27mm spacing. This allows commercially available test-clips to be used to temporarily connect to the PCB/SoC.

The firmware provides optional debug output on P2.0 at 115200 baud, you'll need a TTL->USB converter to read this data.

<img src="https://github.com/user-attachments/assets/aabe6766-79f0-4ec0-a8c0-308d3b1c2cdb" width="600">

<img src="https://github.com/user-attachments/assets/c5579af8-6d1e-4caf-ae72-866a3aa4f003" width="300">
<img src="https://github.com/user-attachments/assets/f7a3e38f-e950-4429-92d7-d4dc27736a18" width="300">
<img src="https://github.com/user-attachments/assets/c15a3162-011e-4261-a84f-98aeb09e1f44" width="300">


Please note that a stock tag come with a 'lock' on the SoC. It's only possible to erase the chip, not read it out. Flash the appropriate 'hex' file to the SoC, and you're done!