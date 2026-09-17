>[!Note]
> Some of the information on this page pilfered from https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/issues/22
> and modified for the reflasher.py script.<br>
> Credit goes to [wipeer](https://github.com/wipeer) for his contributions.

## What You Need
- [Debug probe](https://pyocd.io/docs/debug_probes.html) compatible with pyOCD.
- Python 3.9.0 or later.
- Linux, macOS, FreeBSD, Windows 7 or newer
- pyOCD and bincopy python packages
- Python OEPL reflasher script reflash.py
- Solum M3 ESL tag with **EFR32BG22** SoC (not the nRF52811 variant!)
- 5 jumper wires (or soldering equipment + pogo pins)
- 3.3V power source for the tag

## Flashing procedure

1. Install pyOCD and it's requirements
2. Download the OEPL firmware for you tag.
3. Download OEPL reflasher script.
4. Connect the debug probe to the tag.
5. Backup the tag's user data using the reflasher script.
6. Unlock the tag using the reflasher script.
7. Flash the OEPL firmware on your tag using the reflasher script.
8. Test, rinse and repeat

## Debug probes

pyOCD supports a large number of debug probes including the Raspberry Pi Pico and
Raspberry Pi Pico 2.  The RPI Pico boards are inexpensive and readily available

- [CMSIS-DAP](https://arm-software.github.io/CMSIS_5/DAP/html/index.html) v1 (HID) or v2 (WinUSB), including:
  - Raspberry Pi Pico (with appropriate firmware)
  - Raspberry Pi Pico 2 (with appropriate firmware)
  - Sipeed SLogic Combo 8 (an $8 combo logic analyzer / USB-UART / DAPLink dongle)
  - Raspberry Pi Picoprobe
  - Atmel EDBG/nEDBG
  - Atmel-ICE
  - Cypress KitProg3 or MiniProg4
  - [DAPLink](https://github.com/ARMmbed/DAPLink) based debug probe, either on-board or standalone
  - Keil ULINKplus
  - NXP LPC-LinkII
  - NXP MCU-Link
  - WCH-Link (1a86:8011, 2a86:8011 and others)
- SEGGER J-Link, including Silicon Labs' [Simplicity Debugger](https://www.silabs.com/development-tools/wireless/simplicity-link-debugger)
- STLinkV2 or STLinkV3, either on-board or the standalone versions
- [PE Micro](https://pemicro.com/) Cyclone and Multilink

#### Only if using an RPi Pico as debugger: Installing DAPLink debugger firmware

The RPI2 firmware for the original Pico free_dap_rp2040.uf2 can be downloaded from [here](https://github.com/ataradov/free-dap).

The RPI2 firmware for the Pico2 debugprobe_on_pico2.uf2 can be downloaded from [here](https://github.com/raspberrypi/debugprobe/releases/latest/download/debugprobe_on_pico2.uf2).

1. Download the appropriate debug probe firmware on your host.
2. Hold the **BOOTSEL** button on the Pico while plugging it into USB.
3. The Pico should appear as a mass storage drive called `RPI-RP2` on your host.
3. Drag and drop the .uf2 firmware file you downloaded onto the Pico mass storage drive.
4. The Pico should flash the firmware and then reboot as a DAPLink device.

## Step 1 - Install pyOCD and its requirements

Although not absolutely necessary it is always advisable to use a virtual
Python environment to avoid modifying the system wide Python environment.

On linux this can be accomplished as follows
```bash
$ python -mvenv env
$ . ./env/bin/activate
(env) $
```

```bash
(env) $ pip install bincopy
(env) $ pip install pyocd
```

Optional: install the Silicon Labs EFR32BG Series 2 ARM CMSIS-Pack for pyOCD
(the script will download the pack automatically if not present)

```bash
(env) $ pyocd pack --update
(env) $ pyocd pack --install efr32bg22
```

## Step 2 - Download the OEPL firmware for your tag

>[!Important]
> Always use the `_FULL.s37` file for first-time flashing (includes bootloader + app).

The latest OEPL firmware can be found [here](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/releases).

## Step 3 — Connect the debug probe to the tag

>[!Note]
> Since debug pads are located under the battery cover CR2450 batteries
> cannot be installed while probing. <br>You muse use an external 3.3V power source 
> connected to VCC and GND pads to power the tag.

Tag pad layout (battery compartment side):

<img width="1000" height="833" alt="Image" src="https://github.com/user-attachments/assets/578973be-7465-4e5e-88d8-ed08038ff8a3" />

<a href="https://blog.jirkabalhar.cz/2024/11/solum-newton-m3-teardown-and-firmware-dump/">image from jirkabalhar blog</a>

You need to connect GND, RST, CLK, DIO, and VCC for a total of 5 connections.

>[!Important]
> The RESET line is mandatory for the unlock procedure.<br>
> Debug probes which do not provide one will **NOT WORK**.

Wiring charts:

- [Original RPI Pico](#original-rpi-pico-wiring-chart)
- [RPI Pico 2](#rpi-pico-2-wiring-chart)
- [Silicon Labs debugger](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-tags-using-J%E2%80%90link-compatible-debug-adapters#pinout-connections-for-silicon-labs-debugger)
- [Segger Jlink](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Flashing-SiLabs-tags-using-J%E2%80%90link-compatible-debug-adapters#connections-for-segger-j-link-with-20-pin-header)

>[!Note]
> If you are using a Linux host setup the needed [permissions](#set-up-usb-permissions-on-linux) before preceding.

With the tag connected to the debug probe connect the debug probe to a USB port.

If you are using an external 3.3V power source to power the tag turn it on.

Now test the connection to the debug probe.

```bash
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py -l
Detected adapters:
        ID 4C89F195 - Alex Taradov Combined VCP and CMSIS-DAP Adapter
```
As long as an adapter is found pyOCD is able to detect your debug probe.

Next check that the debug probe is able to communicate with the tag

```bash
(pyocd) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py -s
Transfer error while reading AHB-AP#0 ROM table: Memory transfer fault (SWD/JTAG communication failure (FAULT ACK)) @ 0xe00fefd0-0xe00fefff
No cores were discovered!
Device status: 0x20
Device family: EFR32xG22
SE FW version 0x1020c
Debug lock is applied - flashing not possible without unlock
Debug unlock is allowed
... Lots of output deleted ...
```

Don't worry about the errors these are expected. As long as the script states one of these two messages, you can proceed:
- `No debug locks applied - flashing can proceed`
- `Debug lock is applied - flashing not possible without unlock` <br> `Debug unlock is allowed`

## Step 4 - Unlock the tag if "Debug lock is applied" and "Debug unlock is allowed"

```bash
(pyocd) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py -u
Transfer error while reading AHB-AP#0 ROM table: Memory transfer fault (SWD/JTAG communication failure (FAULT ACK)) @ 0xe00fefd0-0xe00fefff
No cores were discovered!
Transfer error while reading AHB-AP#0 ROM table: Memory transfer fault (SWD/JTAG communication failure (FAULT ACK)) @ 0xe00fefd0-0xe00fefff
... Lots of output deleted ...
```

Don't worry about the errors these are expected.

Now verify that the unlock worked

```bash
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py -s
Device status: 0x20
Device family: EFR32xG22
SE FW version 0x1020c
Debug unlock is allowed
Error during board uninit:
```

The absence of "lock is applied - flashing not possible without unlock" 
indicates that the unlock operation was successful.

## Step 5 - Backup the tag's user data section

```bash
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py --dump-ud
Content of UD:
      0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
000: b6 7d 0e 0c 18 07 08 04 00 20 03 68 01 b8 00 38
010: 00 07 01 9d 20 00 75 00 00 00 00 00 00 00 00 00
020: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
030: 00 00 00 00 ff ff ff ff ff ff ff ff ff ff ff ff
040: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
... Lots of output deleted ...
```

**SAVE** this data in case you need it later - it is always required in case this specific tagtype is not supported yet and support needs to be added.

---

## Step 6 - Flash the OEPL firmware on your tag using the reflasher script.


First erase the chip
```bash
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py -e
Error during board uninit:
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$
```

Drum roll ... final step: flash it!

```bash
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$ python reflash.py -f full_binaries/v42/SOLUM_AUTODETECT_FULL_v42.s37
FileProgrammer no_reset parameter is deprecated and ignored; this option will be removed in a future release
[==================================================] 100%
[==================================================] 100%
Wrote firmware full_binaries/v42/SOLUM_AUTODETECT_FULL_v42.s37 at 0x00000000
(env) skip@Dell-5510:~/esl/Tag_FW_EFR32xG22$
```

That's it.  Power cycle the tag and it should update the display with the
OEPL splash page.

# Additional information

## What to do if it doesn't work

If the OEPL splash page isn't displayed after a successful flash then your tag is probably not supported (yet).

If that is the case please open a new issue [here](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/issues).

Be sure to include 
- The full model number from the back of the tag (pictures are welcome)
- The user data you saved in [step 6](#step-6---backup-the-tags-user-data).
- Any pictures of the tag you have taken (particularly if the displays updates but isn't correct)

Please be patient, this is a volunteer project.  Development is driven by spare time and depends on motivation. 
As such, it comes with no guarantee about future support whatsoever, but any contributions made to it will be highly welcome.

## Set Up USB Permissions on Linux

On Linux, the operating system blocks non-root users from directly accessing raw 
USB devices by default. You need to configure udev rules.

For the original RPI-RP2 Pico with free_dap firmware run the following

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="6666", ATTR{idProduct}=="9930", MODE:="666" | \
  sudo tee /etc/udev/rules.d/99-pico.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

For the RPI-RP2 Pico 2 with debugprobe firmware run the following

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="2e8a", MODE="0666"' | \
  sudo tee /etc/udev/rules.d/99-pico.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Original RPI Pico wiring chart

| Pico Pin   | Function | Tag Pad |
|:-------------|:---------|:--------|
| **GP11**     | SWCLK    | CLK     |
| **GP12**     | SWDIO    | DIO     |
| **GP15**     | nRESET   | RST     |
| **GND**      | Ground   | GND     |
| **3V3(OUT)** | Power    | VCC     |


## RPI Pico 2 wiring chart

| Pico 2 Pin   | Function | Tag Pad |
|:-------------|:---------|:--------|
| **GP2**      | SWCLK    | CLK     |
| **GP3**      | SWDIO    | DIO     |
| **GP4**      | nRESET   | RST     |
| **GND**      | Ground   | GND     |
| **3V3(OUT)** | Power    | VCC     |


