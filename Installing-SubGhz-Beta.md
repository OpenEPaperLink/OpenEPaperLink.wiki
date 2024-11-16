**NB: The SubGhz beta is no longer needed.**

**SubGhz works "out of the box" for releases 2.70 and later.**

Here is the procedure for installing the SubGhz Beta

1. Update the Yellow (aka Mini V3) or Mini V4 AP to the latest release.
2. Change the update Repo to "skiphansen/OpenEPaperLink"
3. Update the ESP-S3.
4. Download the beta version OpenEPaperLink_esp32_C6.bin from https://github.com/skiphansen/OpenEPaperLink/releases 
and save it to the root of the AP.
5. Deselect the "download latest version" option on the update page.
6. Update the C6.
7. Navigate to the AP settings page.
8. **Clear your browser's cache and REFRESH** the page.
9. Navigate back to the AP settings page.
10. Verify that the SubGhz channel selection is present.
11. You are **finished!**

Now that the SubGhz beta is installed continue to [[configure the SubGhz channel|SubGhz-AP-Configuration]].

## Update the Yellow (aka Mini V3) or Mini V4 AP to the latest release

![select_update](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/a9c8dd5e-22ac-47cc-826c-3b70b9d06047)

Make sure to update the C6 with the "download latest version" checked even
if your C6 is current.

This downloads the firmware.json, bootloader.bin and partition-table.bin files which will be needed later.

![update_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/0735d75a-8e84-4f48-ae1d-c5fe1a1efeac)

## Change the update Repo to "skiphansen/OpenEPaperLink" and update the ESP-S3.

![change_repo](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/58dfa3c7-de5b-4eb2-b790-26b3df2528d0)

## Download OpenEPaperLink_esp32_C6.bin and save it to the root of the AP.

First delete the standard release OpenEPaperLink_esp32_C6.bin downloaded automagically earlier.

![delete_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/001dd79f-14a2-49a1-a872-47745e503032)

Now download the beta and save it somewhere.

![save_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/c3420ece-af93-4a95-abd3-c5aabcf9368a)

Now that you have it on your PC upload it to the AP.

![upload_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/69717793-8d63-4fba-95c9-cff77ddde5ee)

Deselect the "download latest version" option on the update page and then click
the "Update ESP32-C6" button to update the C6 to the beta version.

![update_c6](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/2c73be5b-cce4-4f46-a315-9f9543a2a931)

## Navigate to the AP settings page and **clear your browser's cache and REFRESH** the page.

![refresh_settings](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/87c90d8d-d858-447a-a53a-54aed434900b)

## You are **DONE**

If everything worked correctly you find the SubGhz channel selection on the settings page.

![subgig_settings](https://github.com/jjwbruijn/OpenEPaperLink/assets/4642629/495158d8-6be2-4322-81d5-d27fd65b6dbb)

