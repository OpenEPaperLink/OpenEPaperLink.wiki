### Defined tagtypes
See [[defined-tagtypes]].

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
