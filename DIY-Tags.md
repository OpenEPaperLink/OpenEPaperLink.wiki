# Do It Yourself OEPL Tags

## Why?

1. You have a left over EPD panel from an Rpi or Arduino project that you would like to use with OEPL.
1. You broke a display while opening a tag and now have a controller you don't know what to do with.
4. You have a price tag that can't be supported by OEPL.  Perhaps it's [IR based controller](https://github.com/OpenEPaperLink/Hardware/tree/main/Modchip%20by%20stevew817#oepl-hardware-modchip-for-non-flashable-devices-by-stevew817)
or the code is stored in ROM.
4. You have a price tag with a unknown SOC (and you're not [Dimtry](https://dmitry.gr) or [atc1441](https://www.youtube.com/@atc1441)).
5. You are just in the mood for a cool geek project to impress your friends and family.

## Controllers

A large majority of EPD displays use a standard 24 pin connector.  If your panel 
is one of them then there are a lot of choices for a controller.

Controllers for which open source OEPL code is already available are the best 
options, however most of these controllers will need to be salvaged from a 
commercial tag.

Silabs or nRF based "_M3_" tags are probably the best choices.  

This [PR](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22/pull/23) might be a good starting point for creating DIY builds for Silabs based controllers.

The nRF based [Seeedstudio's EN04](https://wiki.seeedstudio.com/epaper_EN04) controller 
supported by the [Opendisplay](https://opendisplay.org) project is also a good
choice, however OEPL support is not available yet. This controller also supports
EPDs with 50 pin cables.


## DIY Frankenstein 7.4" BWRY tag

<a src="https://github.com/user-attachments/assets/af6c867d-af7f-4753-ad98-eddb2fbe60e2">
<img src="https://github.com/user-attachments/assets/af6c867d-af7f-4753-ad98-eddb2fbe60e2" width=50%/></a>

This "tag" consists of an [ePaper 7.4" BWRY display from Pervasive Displays Inc](https://www.mouser.com/ProductDetail/Pervasive-Displays/E2741QS0B3?qs=yc9RBI4tIALK9i8Hvi25SQ%3D%3D&srsltid=AfmBOoquM_jjZ_qT6GhV49Rq-cz-vvyWZV4k6qfZQ9VZe7gTsiiiLS2G)
housed in an [IKEA RODALM Picture Frame](https://github.com/OpenEPaperLink/OpenEPaperLink/wiki/Picture-Frame-for-7.4%E2%80%9D-Price-tags) with a
Solum controller salvaged from a 4.2" Tag powered by a CR123A lithium battery.

There is nothing special about the 4.2" controller, any other EFR32 based Solum 
controllers can be used instead.

## Battery

Commercial 7.4" tags are typically powered by 4 to 6 CR2450 button cell 
batteries and are typically spec'ed to have a 5 to 10 year battery life with
a couple of updates per day.

For our proposes we would also like a long battery life, but we don't need 5 years.

A CR123A battery was selected for this build because it provides around 1500mAh
in a single cell simplifying the wiring.  It is also much easier to insert and
remove than multiple CR2450 batteries when you need to reset the tag.

A single CR123A battery provides about the same capacity as 3 CR2450s so
battery life should easily exceed a year.

## Mounting the components

For this build the display was attached directly to the picture frame's mat
using hot glue.

The controller and battery holder were attached directly to the display using
hot glue.  

> [!WARNING]
> The glass EPD panel of this particular display is attached to
>a support board, it is probably **NOT** a good idea to attach the controller
>and battery holder to a bare panel !


<a src="https://github.com/user-attachments/assets/afd35b20-b5f1-45fc-b817-298f184131cf">
<img width=50% src="https://github.com/user-attachments/assets/afd35b20-b5f1-45fc-b817-298f184131cf"/>
</a>

Bare in mind that the back panel of the picture frame must be cut to accommodate 
the battery holder when mounting it


<a src="https://github.com/user-attachments/assets/18c5824a-c289-41a7-a7c0-e328246408a4">
<img width=50% src="https://github.com/user-attachments/assets/18c5824a-c289-41a7-a7c0-e328246408a4" />
</a>

## Development Convenience 

While you are doing development it's a smart idea to make the SWD and debug 
serial ports available without dissembling the frame.

<a src="https://github.com/user-attachments/assets/0d8e7bf3-8222-43bf-b9c4-02278993d718">
<img width=50% src="https://github.com/user-attachments/assets/0d8e7bf3-8222-43bf-b9c4-02278993d718"/></a>
