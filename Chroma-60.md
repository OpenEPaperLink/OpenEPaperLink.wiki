## Specs
* TI CC1110 - 26Mhz 8051 32kB Flash / 4kB RAM
* 4.7 x 3.5 in ePaper display (BWR or BWY) 600x448px
* UC8159 like EPD controller supports 3 bits per pixel
* 1 Mbyte SPI flash, 10 image slots
* 4x CR2450 button cells (SN JD0xxxxxxx) or
* 6x CR2450 button cells (SN JD1xxxxxxx)
* SubGhz (868 Mhz / 915 Mhz) Radio
* FCC ID: 8910A-1200131

<img width="718" height="587" alt="chroma60" src="https://github.com/user-attachments/assets/752118eb-743f-448b-929a-da3ea9d55195" />

> [!IMPORTANT]
> Chroma60 tags typically operate reliability until the battery voltage falls below about 2.2 V.<br>
> It is advisable to replace the batteries before they fall below 2.2v to prevent the EEPROM data from being corrupted.

## Programming

See [Flashing CC1110 Based Chroma tags](https://github.com/jjwbruijn/OpenEPaperLink/wiki/Chroma-Series-SubGhz-Tags#flashing-cc1110-based-chroma-tags) for information on how to flash custom firmware onto the Chroma60.

## Compatibility

There is only two **KNOWN** versions of the Chroma60, if you have one with a PCB labeled as
something other than "EDK288 Issue 3 2015" or "EDK288 Issue 4 2016" please let us know.

## Battery Current

The expected battery current while the tag is sleeping between updates is about 1.3 microamps for a JD01xxxxxxxB tag.
