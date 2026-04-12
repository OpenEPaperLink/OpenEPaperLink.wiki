>[!Note]
> Most of the following information on this page pilfered from https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/issues/22
>
> All credit goes to [wipeer](https://github.com/wipeer) !

<h2>Hardware used</h2>
<ul>
<li>Raspberry Pi Pico 2 (flashed with <code>debugprobe_on_pico2.uf2</code>)</li>
<li>Raspberry Pi 3 as host (any Linux machine should work)</li>
<li>Solum M3 tag, SoC markings: <code>BG22 / C222WG</code> (EFR32BG22C222F352GM40)</li>
<li>External 3.3V power source for the tag (the debug pads are under the battery cover, so batteries can't be installed during the process)</li>
</ul>
<h2>What made it work</h2>
<p>The key ingredient is the community OpenOCD fork by <a href="https://github.com/knieriem/openocd-efm32-series2">@knieriem</a> that adds proper EFR32 Series 2 DCI (Debug Challenge Interface) support. Stock OpenOCD cannot unlock these chips.</p>
<p>This fork includes a TCL command <code>efm32s2_dci_device_erase</code> that handles the unlock cleanly over the DCI access port — no timing hacks, no raw <code>apreg</code> commands, no glitching needed.</p>
<p>Before finding this approach, I tried Pi Zero and Pi 3 GPIO bitbanging with stock OpenOCD — none of it worked because the problem was never about timing, but about speaking the correct Series 2 DCI protocol.</p>
<h2>Cost comparison</h2>

|Approach | Cost |
|- | -|
|J-Link EDU Mini | ~€70 |
|SiLabs Simplicity Link Debugger | ~$35 |
|Raspberry Pi Pico 2 | ~$5 |

## Full step-by-step guide

---

### What You Need

- Raspberry Pi Pico 2 (your debug probe)
- Raspberry Pi 3 or similar Linux host (tested on RPi OS, aarch64)
- Solum M3 ESL tag with **EFR32BG22** SoC (not the nRF52811 variant!)
- USB cable for Pico 2
- 5 jumper wires (or soldering equipment + pogo pins)
- External 3.3V power source for the tag

---

### STEP 1 — Identify Your Tag's SoC

Open the tag and check the chip markings. You're looking for:

```
BG22
C222WG
```

This confirms **EFR32BG22C222F352GM40** — the correct chip for this guide.

If you see markings referencing **nRF52** instead, STOP — this guide does not apply.

---

### STEP 2 — Flash the Pico 2 as a Debug Probe

1. Download the debug probe firmware on your host:

```bash
wget https://github.com/raspberrypi/debugprobe/releases/latest/download/debugprobe_on_pico2.uf2
```

2. Hold the **BOOTSEL** button on the Pico 2 while plugging it into USB.

3. It appears as a mass storage drive called `RPI-RP2`. Copy the firmware:

```bash
cp debugprobe_on_pico2.uf2 /media/$USER/RPI-RP2/
```

4. The Pico 2 reboots automatically. Verify it's detected:

```bash
lsusb | grep -i "raspberry"
```

You should see: `Raspberry Pi Debugprobe on Pico (CMSIS-DAP)`

---

### STEP 3 — Wire the Pico 2 to the Tag

| Pico 2 Pin   | Function | Tag Pad |
|:-------------|:---------|:--------|
| **GP2**      | SWCLK    | CLK     |
| **GP3**      | SWDIO    | DIO     |
| **GP4**      | nRESET   | RST     |
| **GND**      | Ground   | GND     |
| **3V3(OUT)** | Power    | VCC     |

> **Note:** The debug pads are located under the battery cover, so CR2450 batteries
> cannot be installed while probing. Use an external 3.3V power source connected to
> the VCC and GND pads. The RESET line is mandatory for the unlock procedure.

Tag pad layout (battery compartment side):

<img width="1000" height="833" alt="Image" src="https://github.com/user-attachments/assets/578973be-7465-4e5e-88d8-ed08038ff8a3" />

<a href="https://blog.jirkabalhar.cz/2024/11/solum-newton-m3-teardown-and-firmware-dump/">image from jirkabalhar blog</a>


You need: GND, RST, CLK, DIO, VCC (5 connections).

---

### STEP 4 — Build Patched OpenOCD

Stock OpenOCD does not support EFR32 Series 2 DCI unlock. You need the community fork.

**4a. Install dependencies:**

```bash
sudo apt update
sudo apt install -y git build-essential autoconf automake libtool \
  pkg-config libusb-1.0-0-dev libhidapi-dev
```

**4b. Clone and set up:**

```bash
cd ~
git clone https://github.com/knieriem/openocd-efm32-series2.git
cd openocd-efm32-series2
sh setup-openocd-src.sh
```

**4c. Configure and build:**

```bash
cd openocd

./configure --enable-cmsis-dap --enable-cmsis-dap-v2 \
  --disable-stlink --disable-jlink --disable-ftdi \
  --prefix=$HOME/openocd-efm32s2-dist
```

Before building, fix GCC 14+ compatibility issues (calloc argument order warnings
treated as errors):

```bash
grep -rl 'calloc(sizeof' src/ | xargs sed -i -E \
  's/calloc\(sizeof\(([^)]+)\),\s*([^)]+)\)/calloc(\2, sizeof(\1))/g'
```

Build and install:

```bash
make -j$(nproc)
make install
```

**4d. Verify:**

```bash
~/openocd-efm32s2-dist/bin/openocd --version
ls ~/openocd-efm32s2-dist/share/openocd/scripts/target/efm32s2*
```

You should see the version string and `efm32s2.cfg` + `efm32s2_g23.cfg`.

---

### STEP 5 — Set Up USB Permissions and Test Connection

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="2e8a", MODE="0666"' | \
  sudo tee /etc/udev/rules.d/99-pico.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

With the Pico 2 wired to the tag, test the connection:

```bash
~/openocd-efm32s2-dist/bin/openocd \
  -s ~/openocd-efm32s2-dist/share/openocd/scripts \
  -f interface/cmsis-dap.cfg \
  -c "transport select swd" \
  -c "adapter speed 1000" \
  -f target/efm32s2.cfg \
  -c "init" \
  -c "targets" \
  -c "exit"
```

Expected output for a locked tag:

```
Info : SWD DPIDR 0x6ba02477
Successfully connected to DCI
Debug lock (config): Enabled
Device erase: Enabled
```

The key line is **`Device erase: Enabled`** — this means the chip CAN be unlocked.

---

### STEP 6 — Unlock the Chip (Device Erase)

This wipes the original Solum firmware and removes the debug lock:

```bash
~/openocd-efm32s2-dist/bin/openocd \
  -s ~/openocd-efm32s2-dist/share/openocd/scripts \
  -f interface/cmsis-dap.cfg \
  -c "transport select swd" \
  -c "adapter speed 1000" \
  -f target/efm32s2.cfg \
  -c "init" \
  -c "efm32s2_dci_device_erase" \
  -c "exit"
```

Expected output:

```
Device erase command sent. Device should now be erased and debug should be available again after a reset
```

---

### STEP 7 — Power Cycle and Verify Unlock

After the erase, the DCI interface needs a hard reset:

1. Disconnect the Pico 2 from the tag
2. Power off the tag (disconnect external supply)
3. Wait 5 seconds
4. Power the tag back on
5. Reconnect the Pico 2 wiring and USB

Then verify:

```bash
~/openocd-efm32s2-dist/bin/openocd \
  -s ~/openocd-efm32s2-dist/share/openocd/scripts \
  -f interface/cmsis-dap.cfg \
  -c "transport select swd" \
  -c "adapter speed 1000" \
  -f target/efm32s2.cfg \
  -c "init" \
  -c "targets" \
  -c "exit"
```

Expected output (unlocked):

```
Info : [efm32s2.cpu] Cortex-M33 r0p4 processor detected
Info : [efm32s2.cpu] target has 8 breakpoints, 4 watchpoints
```

No more "debug lock" messages. The chip is fully accessible.

---

### STEP 8 — Download and Flash the Firmware

```bash
cd ~
wget https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/releases/download/releases%2Fv40/SOLUM_AUTODETECT_FULL_v40.s37

~/openocd-efm32s2-dist/bin/openocd \
  -s ~/openocd-efm32s2-dist/share/openocd/scripts \
  -f interface/cmsis-dap.cfg \
  -c "transport select swd" \
  -c "adapter speed 1000" \
  -f target/efm32s2.cfg \
  -c "init" \
  -c "halt" \
  -c "program SOLUM_AUTODETECT_FULL_v40.s37 verify reset exit"
```

> Always use the `_FULL.s37` file for first-time flashing (includes bootloader + app).
> Check for newer releases at https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/releases

---

### STEP 9 — Set Up an Access Point

The tag now runs OpenEPaperLink firmware but needs an Access Point to function.

See: https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Building-an-Access-Point

---

### Troubleshooting

- **"unable to find a matching CMSIS-DAP device"** — Add udev rules (Step 5) or run with `sudo`. Re-flash the Pico 2 debug probe firmware if needed.
- **Connection works but unlock fails** — Ensure the RESET wire is connected. Try lowering adapter speed to 500. Ensure the tag has stable 3.3V power.
- **"DCI RDATAVALID is set" or stale DCI errors after erase** — Power cycle the tag. This is normal — the DCI needs a hard reset after device erase.
- **GCC build errors (calloc-transposed-args)** — Apply the sed fix from Step 4c before building. Or as a last resort: `sed -i 's/-Werror//g' Makefile`
- **Flash writes but tag doesn't work** — Ensure you used the `_FULL.s37` file. Check the userdata region on the OpenEPaperLink wiki. Power cycle the tag.

---

### Hardware Summary

| Component | Details |
|:----------|:--------|
| Tag SoC | EFR32BG22C222F352GM40 (Cortex-M33, 352KB flash, 32KB RAM) |
| Debug Probe | Raspberry Pi Pico 2 with `debugprobe_on_pico2.uf2` |
| Host | Raspberry Pi 3 (aarch64, Debian/RPi OS) |
| OpenOCD | v0.12.0-dev + knieriem/openocd-efm32-series2 patches |
| Firmware | SOLUM_AUTODETECT_FULL_v40.s37 from Tag_FW_EFR32xG22 |
| Interface | SWD via CMSIS-DAPv2, 1000 kHz |

---

Hope this helps others who have a Pico lying around and don't want to buy a J-Link just for this. Happy to answer questions!
