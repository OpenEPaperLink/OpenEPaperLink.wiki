### highlight_color \<color code\>

Optional, by default the highlight color is RED.

This parameter selects the color used to highlight a value on AP 
generated content.  For example high wind speed or large amounts of 
rain on a weather forecast.

|highlight_color| color |
|:-:|-|
| 0| white |
| 1| black |
| 2| red |
| 3| yellow |
| 4| lightgray |
| 5| darkgray |
| 6| pink |
| 7| brown |
| 8| green |
| 9| blue |
| 10| orange |

### rotatebuffer \<rotation type\>

|rotatebuffer|rotation |
|:-:|-|
| 0 | none |
| 1 | 90 degrees |
| 2 | 180 degrees |
| 3 | 270 degrees |

### version \<tag file version\>

Specifies the version of the tagfile.  This is used by the AP when updating
tags.  

The version starts at 1 and should be incremented each time the file is modified.

### g5_compression \<FW version\>

Optional, if present this is the first version of firmware that supported G5 image compression.

### zlib_compression \<FW version\>

Optional, if present this is the first version of firmware that supported zlib image compression.

### usetemplate \<base tag type\>

Optional, if present **AND** a template for the active content type is **NOT** defined in the tagtype file then the template definition is taken from the specified tag type instead.

> [!NOTE]
> The base tag type is specified in DECIMAL but the tagtype filenames are specified in HEX.<br>
> This means that ```"usetemplate": 54``` refers to the tag file ```36.json```.

### options \<list of options supported\>

List of optional hardware supported by tag possible options are "button" and "led".


### template

Template is an map of supported content types.

### contentids 

|contentids||
|:-:|-|
|1| Today's Date|
|2| Count Days|
|3| Count Hours|
|4| Current Weather|
|5| Firmware update|
|7| ImageUrl|
|8| Weather Forecast|
|9| RSSFeed|
|10| QRcode|
|11| Calendar|
|12| RemoteAP|
|13| SegStatic|
|14| NFC URL|
|16| buienradar|
|17| tag command|
|18| tag config|
|19| json template|
|20| display a copy|
|21| ap info|
|22| Static image|
|23| Static image (advanced)|
|24| External image|
|25| Home Assistant|
|26| timestamp|
|27| Day Ahead|
|28| tag command|


### ts_option

Optional parameter for template entries.

The *ts_option* is a bitmapped parameter with a default value of 1 
(black on white, long format @ bottom right).

| bits | value | timestamp location|
| - | - | - |
| b2, b1, b0: | 0 | no timestamp |
|| 1 |bottom right|
|| 2| top right|
|| 3 |bottom left|
|| 4 |top left|
|| 5 -> 7 |reserved|
|&nbsp;|||
|b3 | 0 |long format (year-month-day hr:min) |
||1|short format (month-day hr:min)|
|&nbsp;|||
|b4| 0 |black on white|
||1| white on black|
|&nbsp;|||
|b5 -> b7|| reserved|

# Content Type 4: Current Weather

Example from tagtype 36.json:
```Json
{
   "4": {
       "location": [ 20, 20, "fonts/calibrib50" ],
       "icon": [ 580, 20, 200, 2 ],
       "temp": [ 40, 180, "fonts/calibrib120" ],
       "wind": [ 40, 370, "fonts/calibrib40" ],
       "dir": [ 250, 360, 80 ],
       "umbrella": [ 400, 360, 80 ]
   },   
}
```
|field|values||
|-|-|-|
|location |0,1|location x,y|
||2| font for location|
|&nbsp;|||
|icon|0,1|current weather condition icon location x,y|
||2|current weather condition icon size|
||3|current weather condition icon aligment|
|&nbsp;|||
|temp|0,1|current temperature location x,y|
||2|font for current temperature|
||3|font size|
|wind|0,1|current win speed location x,y|
||2|font for current win speed|
|&nbsp;|||
|dir|0,1|current wind direction icon location x,y|
||2|current wind direction icon size|
|&nbsp;|||
|umbrella|0,1|umbrella icon location x,y|
||2|umbrella icon size|


# Content Type 8: Weather Forecast 
Example from tagtype 36.json:
```Json
{
   "8": {
      "location": [ 10, 0, "fonts/calibrib50" ],
      "column": [ 7, 114 ],
      "day": [ 55, 210, "fonts/calibrib30", 250, 385 ],
      "rain": [ 58, 440 ],
      "icon": [ 55, 280, 60 ],
      "wind": [ 37, 220 ],
      "line": [ 195, 470 ],

      "currentwind": [ 460, 130, "fonts/calibrib40" ],
      "temp": [ 10, 50, "fonts/calibrib120", 1 ],
      "currenticon": [ 770, 0, 140, 2 ],
      "dir": [ 410, 100, 80 ],
      "umbrella": [ 390, 50, 60 ]
   },
}
```

|field|values||
|-|-|-|
|location |0,1|location x,y|
||2| font for location|
||3|font size|
|&nbsp;|||
|timestamp|0,1|location x,y|
||2|font for timestamp|
||3|font size|
|&nbsp;|||
|column|0|number of days|
||1|x of first divider line to right of first column|
|&nbsp;|||
|line|0,1|Start y, end y of vertical line that separates daily entries.|
|&nbsp;|||
|day|0,1|day of week x, y|
||2|font used for day of week, wind speed, temp|
||3|y wind speed|
||4| y for temp|
|&nbsp;|||
|wind|0,1|Start location of wind direction x, y|
|&nbsp;|||
|icon|0|x offset of the *CENTER* of the weather icon|
||1|y offset of the *TOP* of weather icon|
||2|icon size|
|&nbsp;|||
|rain|0,1|location for rain fall amount x,y|

> [!NOTE]
> The entries for currentwind, temp, currenticon, dir, and umbrella are optional
> and are only present on large higher resolution tags.

If the temp field is present then the current weather is displayed as well as
the forecast.

|field|values||
|-|-|-|
|temp|0,1|current temperature location x,y|
||2|font for current temperature|
||3|font size|
|&nbsp;|||
|currentwind|0,1|current win speed location x,y|
||2|font for current win speed|
|&nbsp;|||
|currenticon|0,1|current weather condition icon location x,y|
||2|current weather condition icon size|
||3|current weather condition icon aligment|
|dir|0,1|current wind direction icon location x,y|
||2|current wind direction icon size|
|&nbsp;|||
|umbrella|0,1|umbrella icon location x,y|
||2|umbrella icon size|


### Alignment values

|Value ||
|-|-|
|0  |Top left|
|1  |Top centre|
|2  |Top right|
|3  |Middle left|
|4  |Middle centre|
|5  |Middle right|
|6  |Bottom left|
|7  |Bottom centre|
|8  |Bottom right|
|9 |Left character baseline (Line the 'A' character would sit on)|
|10  |Centre character baseline|
|11  |Right character baseline|

# Defined tagtypes (as of 10/31/2026)

| File | Name | Width | Height | BPP | Compression | Use Template | Content IDs |
|---|---|---|---|---|---|---|---|
| F0.json | SLT‐EM007 Segmented | 0 | 0 | 1 |  |  | 1, 2, 3, 5, 13, 17, 18 |
| FA.json | ConfigMode | 0 | 0 | 1 |  |  | 14, 17 |
| BE.json | ATC MiThermometer BLE | 6 | 8 | 1 |  | 00 | 22 |
| E4.json | BLE TFT 128x128 | 128 | 128 | 2 |  |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21, 27 |
| 43.json | M3 1.3" Peghook | 144 | 200 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21 |
| 00.json | M2 1.54" | 152 | 152 | 2 | g5 |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21, 27 |
| D1.json | GFSK10 1.54" BWR 152x152 | 152 | 152 | 2 | g5 |  | 1, 2, 3, 4, 5, 7, 8, 10, 14, 17, 18, 19, 20, 21, 22, 23, 27 |
| 67.json | HS 2.00" BWY | 152 | 200 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21 |
| 6C.json | HS BWRY 2,00" | 152 | 200 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21 |
| E1.json | TFT 160x80 | 160 | 80 | 16 |  |  | 22, 21 |
| 28.json | M3 1.6" BWRY | 168 | 168 | 2 | zlib | 00 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 30.json | M3 1.6" | 200 | 200 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21 |
| 4A.json | M3 1.6" 200px BWRY | 200 | 200 | 2 | zlib | 30 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 57.json | TLSR BWR 1.54" | 200 | 200 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21 |
| 91.json | M3 1.6" 200px BWRY | 200 | 200 | 2 |  | 30 | 22, 23, 1, 2, 3, 4, 5, 7, 10, 14, 17, 18, 19, 20, 21 |
| 5A.json | HS BW 2.13" LowRes | 212 | 104 | 1 | zlib |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 16, 17, 19, 20, 21, 22, 23, 27 |
| 03.json | M2 2.2" | 212 | 104 | 2 | g5 |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 22, 23, 27 |
| D2.json | GFSK10 2.13" BWR 212x104 | 212 | 104 | 2 | g5 |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21, 27 |
| B0.json | Gicisky BLE EPD BW 2.13" | 250 | 128 | 1 |  |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27 |
| 06.json | Opticon 2.2" | 250 | 128 | 2 | g5 | B1 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 45.json | M3 2.2 Lite" | 250 | 128 | 2 | zlib |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 18, 19, 20, 21, 22, 23, 27 |
| B1.json | Gicisky BLE EPD BWR 2.13" | 250 | 128 | 2 |  |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27 |
| 69.json | TLSR BW 2.13" | 250 | 136 | 1 | zlib |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27, 29 |
| BA.json | Gicisky BLE TFT 2.13" | 250 | 136 | 1 |  |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27 |
| 54.json | HS BW 2.13" | 256 | 128 | 1 | zlib |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27, 29 |
| 58.json | TLSR BW 2.13" | 256 | 128 | 1 | zlib |  | 22, 23, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 18, 19, 20 |
| 55.json | HS BWR 2.13" | 256 | 128 | 2 | zlib |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27, 29 |
| 59.json | TLSR BWR 2.13" | 264 | 136 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 17, 18, 19, 20 |
| 22.json | M2 2.7" | 264 | 176 | 2 | g5 | 01 | 0, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| D0.json | GFSK10 2.7" BWR 176x264 | 264 | 176 | 2 | g5 |  | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 21.json | ST‐GM29XXF 2.9" | 296 | 128 | 1 |  | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21 |
| 27.json | ST‐GM29MT1 2.9" | 296 | 128 | 1 | g5 | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21 |
| B2.json | Gicisky BLE EPD BW 2.9" | 296 | 128 | 1 |  | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21 |
| 01.json | M2 2.9" | 296 | 128 | 2 | g5 |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21, 27 |
| 07.json | Opticon 2.9" | 296 | 128 | 2 | g5 | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 11.json | M2 2.9" (UC8151) | 296 | 128 | 2 | g5 | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 6E.json | HS BWRY 2,9" | 296 | 128 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 82.json | Chroma29 2.9" | 296 | 128 | 2 | g5 | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| B3.json | Gicisky BLE EPD BWR 2.9" | 296 | 128 | 2 |  | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| BB.json | Gicisky BLE EPD BWRY 2.9" | 296 | 128 | 5 |  | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21, 27 |
| 71.json | HS 2.13" BWR High Res | 296 | 144 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 04.json | M2 2.6" | 296 | 152 | 2 | g5 |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21, 27 |
| 56.json | HS BWR 2.66" | 296 | 152 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27, 29 |
| 6F.json | HS BWRY 2,60" | 296 | 152 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27, 29 |
| 31.json | M3 2.2" | 296 | 160 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26 |
| 46.json | M3 2.2" BW | 296 | 160 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26 |
| 4B.json | M3 2.2" BWRY | 296 | 160 | 2 | zlib | 31 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 29.json | M3 2.4" BWRY | 296 | 168 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 47.json | M3 2.7" | 300 | 200 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 21, 27 |
| E0.json | TFT 320x172 | 320 | 172 | 16 |  | 01 | 22, 1, 2, 3, 4, 8, 7, 19, 10, 11, 21 |
| E5.json | TFT 240x320 | 320 | 172 | 16 |  | 01 | 22, 1, 2, 3, 4, 8, 7, 19, 10, 11, 21 |
| 4E.json | M3 2.6" BW | 360 | 184 | 1 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 32.json | M3 2.6" | 360 | 184 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26 |
| 4F.json | M3 2.6" BWRY | 360 | 184 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| C0.json | BWRY example | 360 | 184 | 2 |  | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26 |
| 40.json | M3 2.9" BW | 384 | 168 | 1 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 2B.json | M3 2.9" BWRY | 384 | 168 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 33.json | M3 2.9" | 384 | 168 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 70.json | HS 2.9" HighRes | 384 | 168 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 26, 27 |
| BD.json | BLE EPD BWR 2.9" Silabs | 384 | 168 | 2 |  | 01 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| 62.json | HS BW 3.5" | 384 | 184 | 1 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 17, 18, 19, 20, 29 |
| 60.json | HS BWY 3.5" | 384 | 184 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 17, 18, 19, 20, 27, 29 |
| 61.json | HS BWR 3.5" | 384 | 184 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 17, 18, 19, 20, 29 |
| 6D.json | HS BWRY 3,5" | 384 | 184 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 17, 18, 19, 20, 27, 29 |
| 92.json | M3 3.5" BWRY | 384 | 184 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 17, 18, 19, 20, 27, 29 |
| 2A.json | M3 3.0" BWRY | 400 | 168 | 2 | zlib | 01 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 02.json | M2 4.2" | 400 | 300 | 2 | g5 |  | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 08.json | Opticon 4.2" | 400 | 300 | 2 | g5 | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 12.json | M2 4.2" UC | 400 | 300 | 2 | g5 | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 34.json | M3 4.2" | 400 | 300 | 2 | zlib | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 3C.json | M3 4.2" BWY | 400 | 300 | 2 | zlib | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 14, 17, 18, 19, 20, 27 |
| 63.json | TLSR BWR 4.2" | 400 | 300 | 2 | zlib | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 14, 17, 18, 19, 20, 27 |
| 83.json | Chroma42 4.2" | 400 | 300 | 2 | g5 | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 90.json | M3 4.2" BWRY | 400 | 300 | 2 | zlib | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| B5.json | Gicisky BLE EPD BWR 4.2" | 400 | 300 | 2 |  | 02 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 68.json | HS BWY 3.46" | 480 | 176 | 2 | zlib |  | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 19, 20, 21, 22, 23, 27 |
| 53.json | M3 3.5" BWRY RTL | 480 | 224 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| E2.json | LILYGO TPANEL 4" | 480 | 480 | 16 |  |  | 22, 1, 2, 3, 4, 8, 7, 19, 10, 11, 21 |
| 2C.json | M3 4.3" BWRY | 522 | 152 | 2 | zlib | 2F | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 2F.json | M3 4.3" | 522 | 152 | 2 | zlib | 04 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 11, 17, 18, 19, 20, 27 |
| 35.json | M3 6.0" | 600 | 448 | 2 | zlib | 01 | 22, 23, 1, 4, 5, 8, 9, 7, 19, 10, 11 |
| 84.json | Chroma60 5.8" | 600 | 448 | 2 | g5 |  | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 93.json | M3 6.0" BWRY | 600 | 448 | 2 | zlib | 35 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 26.json | M2 7.5" BW | 640 | 384 | 1 | zlib | 05 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 05.json | M2 7.4" | 640 | 384 | 2 | zlib |  | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 09.json | Opticon 7.5" | 640 | 384 | 2 | g5 | 05 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| 80.json | Chroma 7.4" | 640 | 384 | 2 | g5 | 05 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 27 |
| C1.json | ACeP 4.01 | 640 | 400 | 3 |  | 05 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 50.json | HD150 5.83" BWR | 648 | 480 | 2 | zlib | 01 | 22, 23, 1, 4, 5, 8, 9, 7, 19, 10, 11, 14 |
| 6A.json | HS BWR 5,83" | 648 | 480 | 2 | zlib | 01 | 22, 23, 1, 4, 5, 8, 9, 7, 19, 10, 11, 14 |
| 44.json | M3 5.81" BW | 720 | 256 | 1 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 48.json | M3 5.81" BWR | 720 | 256 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 49.json | M3 5.81" V2 BWR | 720 | 256 | 2 | zlib |  | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 21, 27 |
| 42.json | M3 5.85" BW | 792 | 272 | 1 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 41.json | M3 5.85" | 792 | 272 | 2 | zlib | 33 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 36.json | M3 7.5" | 800 | 480 | 2 | zlib |  | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| 4C.json | M3 7.5" BWRY | 800 | 480 | 2 | zlib | 36 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| 66.json | HS BWY 7,5" | 800 | 480 | 2 | zlib |  | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 14, 17, 18, 19, 20 |
| 6B.json | HS BWRY 7,5" | 800 | 480 | 2 | zlib | 36 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 14, 17, 18, 19, 20 |
| 81.json | Chroma Aeon 74 7.4" | 800 | 480 | 2 | zlib | 36 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| A3.json | M3 7.5" BWRY | 800 | 480 | 2 | zlib | 36 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| D3.json | GFSK10 7.4" BWR 800x480 | 800 | 480 | 2 | g5 |  | 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 22, 23 |
| C2.json | Spectra 7.3 | 800 | 480 | 4 |  | 36 | 22, 23, 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 26, 27 |
| 37.json | M3 11.6" | 960 | 640 | 2 | zlib |  | 22, 23, 1, 5, 8, 9, 7, 19, 10, 11 |
| 4D.json | M3 11.6" BWRY | 960 | 640 | 2 | zlib | 37 | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| 2E.json | M3 9.7" | 960 | 672 | 2 | zlib | 01 | 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 17, 19, 20, 22, 23 |
| D5.json | GFSK10 9.7" BWR 960x672 | 960 | 672 | 2 | g5 | 01 | 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 17, 19, 20, 22, 23 |
| 2D.json | M3 12.2" | 960 | 768 | 2 | zlib |  | 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 14, 17, 18, 19, 20, 22, 23 |
| D4.json | GFSK10 12.2" BWR 960x768 | 960 | 768 | 2 | g5 |  | 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20, 22, 23 |
| 38.json | M3 8.2" BWRY | 1024 | 576 | 2 | zlib |  | 22, 23, 1, 4, 5, 7, 8, 9, 10, 11, 17, 18, 19, 20 |
| E3.json | GDEM1085Z51 10.85" | 1360 | 480 | 2 |  |  | 21, 1 |

