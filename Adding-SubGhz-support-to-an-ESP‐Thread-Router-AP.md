## SubGhz Connections for ESP-Thread Router AP

> [!IMPORTANT]  
>SubGhz is **NOT** supported on the ESP-Thread Router currently.<br>
>This page documents possible **UNTESTED** connections that might be used by future FW.

An Ebyte E07-900M10S module can be connected to the H2 expansion port two ribbon cables or DuPont wires to provide support for SubGhz tags.

|GW | Signal | Usage | Ebyte<br>E07-900M10S<br>Pin |
| :-:        | :-:      | -     | :-: |
| J4.3 | 3.3v | Power | 9 |
| J4.1 | GND  | GND | 12 |
| J4.2 | GND  | GND | 11 |
| J5.1 | GND  | GND | 4  |
| J5.5 | H2_GPIO10 | MISO | 16 |
| J5.7 | H2_GPIO11 | GDO2 | 14 |
| J5.6 | H2_GPIO14 | GDO0 | 15 |
| J5.8 | H2_GPIO8 | CSn | 19 | 
| J5.3 | H2_GPIO13 | SCLK | 18 |
| J5.2 | H2_TXD0 | MOSI | 17|


> [!NOTE]  
> **H2 firmware changes are required.**<br>
> The S3 firmware must be modified configure H2_TXD0 as an input.<br>
> The S3 and H2 firmware must be modified to use H2_GPIO12 and S3_GPIO6 for the H2 -> S3 serial line.<br>
> These pins are marked as **Reserved** on the schematic and are believed to be available for this usage with our firmware.

