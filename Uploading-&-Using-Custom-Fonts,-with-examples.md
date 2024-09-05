# Tutorial: Uploading & Using Custom Fonts, with examples

## Purpose
This tutorial provides instructions and examples on how to use custom fonts when designating "Json template" as the content source for OpenEPaperLink (OEPL) tags. This tutorial may be a bit verbose for those inexperienced (noobs) to web development.

## Instructions

1. Find your font. See [Open Source Fonts](#open-source-fonts) section for a very limited list of open-source fonts.

2. Download the font to your computer. For example: download [Font Awesome v6.5.2](https://use.fontawesome.com/releases/v6.5.2/fontawesome-free-6.5.2-web.zip) and then extract the font file `webfonts/fa-regular-400.ttf`
   > 📘 Info
   > 
   > If download is in a compressed (ZIP, GZip, etc) package, then extract the font file(s).

3. On web browser, go to the admin page of your access point (AP), eg, `http://{ap_ip_address}/`. Double-click on file explorer link (folder icon on page's menu bar, to the far right).

   ![AP file explorer link](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/8d9d139e-24b4-4ff0-bba3-45ede5af338a)

   Or just go directly to url: `http://{ap_ip_address}/edit`. You may rename your font file before upload to the AP, but please note the following current filename limitations:
    - Can be alpha-numeric
    - Can have caps
    - Can have spaces
    - limited to 32 characters, including the dot & extension. For example, `ABCDEFGHijklmnopqrstuvwxyz 1.ttf`

4. Upload your font file to the `/fonts` directory.

   ![Tutorial-Custom_Fonts-fonts_folder](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/779670fa-95d0-4fc9-a268-10602c27da2d)

5. On AP admin page, configure tag to:
   - Content: Json template
   - source: URL _-or-_ Filename

   ![Tutorial-Custom_Fonts-tag_content](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/40b7a0c6-3aa3-40ff-8ec9-adc9d5e7e8f2)

   If source is "URL", it should produce a valid JSON.

   If source is "Filename", then you must first upload a valid JSON file to the root directory (`/`). See step #3 for how to upload a file. The file should have an extension of '.json'. Once the file has been uploaded, then you can come back to this screen to select the desired file.

## Examples

### Using the included "weathericons.ttf" font

- JSON:
   ```
   [
     { "text": [0, 0, "bahnschrift30.vlw...", "calibrib16.vlw", "red", 0, 16] },
     { "text": [0, 16, "The quick brown fox jumps over the lazy dog", "bahnschrift30.vlw", "black", 0, 30] },
     { "text": [0, 50, "weathericons.ttf...", "calibrib16.vlw", "red", 0, 16] },
     { "text": [1, 66, "\uF000 \uF016 \uf045 \uf0E8    \uF071 \uF07A \uF0C4 \uF0EA", "weathericons.ttf", "black", 3, 30] }
   ]
   ```

- Output:

   ![Tutorial-Custom_Fonts-tag_output_weathericons ttf](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/a0987ff1-f79e-427c-bd9a-73078106dce3)

### Using Font Awesome "fa-regular-400.ttf"
- JSON:
   ```
   [
     { "text": [0, 0, "bahnschrift30.vlw...", "calibrib16.vlw", "red", 0, 16] },
     { "text": [0, 16, "The quick brown fox jumps over the lazy dog", "bahnschrift30.vlw", "black", 0, 30] },
     { "text": [0, 50, "fa-regular-400.ttf...", "calibrib16.vlw", "red", 0, 16] },
     { "text": [1, 66, "\u2665 \uF087 \uF118 \u1F923 \u1F4B3", "fa-regular-400.ttf", "black", 3, 30] }
   ]
   ```

- Output:

   ![Tutorial-Custom_Fonts-tag_output_fa-regular-400 ttf](https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/250bfbd2-f765-49ce-98b9-915c71d53e04)

## Caveats

### Supported Fonts
- As of AP version 2.60b, only the following font types are supported:
   - [Processing fonts](#processing) (`.vlw`): This tutorial does not include instructions for how to create `VLW` font. For that information, please refer to the **Processing** app [below](#processing).
   - TrueType (`.ttf`)

### Referencing specific character
In most cases with icon or symbol fonts (like Font Awesome and Weather Icons) or if you need to use a character that is not accessible via keyboard, you can open that font file using the Linux app `font-manager` (https://github.com/FontManager/font-manager). I don't know the specific apps for MacOS or Windows, sorry.

Using a font viever app like `font-manager`, find the character and get its Unicode number. For example, in the included Weather Icons font, the icon for hail, or is it meteor?, ( [<img src="https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/5dca6dcc-2072-490c-a402-efecf6f8ae3e" height="16"/>]() ) is Unicode F071.

In the JSON template, enter this character as `\uXXXX`. For example, `\uF071`. The "`\u`" must be lowercase "u" but the Unicode hex number (F071) is case insensitive.

### Font Spacing
Some symbol or icon font characters are extra wide and need spacing before and after the character. Make sure you test and review your output.

### Display Error
It looks like Unicode U+010000 to U+10FFFF cannot be display correctly (see https://en.wikipedia.org/wiki/UTF-16#U+0000_to_U+D7FF_and_U+E000_to_U+FFFF). If that is the case, you'll see the character [<img src="https://github.com/OpenEPaperLink/OpenEPaperLink/assets/17230489/d50ab2d1-6b7d-4217-bfee-b6096a942ae4" height="16"/>]() instead. Font Awesome has a few characters in this situation.

### Access Point
Mind not to upload too many custom font files or files too large as some APs have a small amount of memory. See https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Building-an-Access-Point.

## References

### Processing
- [Processing website](https://processing.org)
- [Processing on GitHub](https://github.com/processing)
- [Seeed Studio](https://wiki.seeedstudio.com/Wio-Terminal-LCD-Anti-aliased-Fonts/)

### Open Source Fonts
- [Font Awesome](https://fontawesome.com/)
- [Google Fonts](https://fonts.google.com/)
- [Open Foundry](https://open-foundry.com/)

### OpenEPaperLink JSON Template
- https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Json-template