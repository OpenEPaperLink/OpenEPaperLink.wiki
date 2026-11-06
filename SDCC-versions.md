## History 

Various price tags use SOCs with embedded 8051 like processors.  Unfortunately gcc doesn't
support these pieces of antiquity so we use the Small Device C Compiler (SDCC).
SDCC is the only known open source C compiler for the 8051. Commercial
compilers exist but the only free ones limit the amount of code that can be
compiled so they do not meet our needs.

Different SDCC versions can behave VERY differently, i.e. they are **BROKEN**
with respect to this project.  


See the chart below to determine which firmware expects which version of
SDCC.


| Version | Size of <br>chroma74r_full_0015.bin | Notes |
| - | :-: | - |
|4.6.4 @r17068 | 31424 | Used for [Tag_FW_Chroma](https://github.com/OpenEPaperLink/Tag_FW_Chroma) releases starting with v0016. |
|4.6.0 |31730 | Used by [Tag_FW_Chroma](https://github.com/OpenEPaperLink/Tag_FW_Chroma) github builds.<br>(because it was the latest release available from sourceforge when the build script was last updated.) |
|4.4.0 |32059 | Used by [Tag_FW_Opticon](https://github.com/OpenEPaperLink/Tag_FW_Opticon), and [Tag_FW_ZBS243](https://github.com/OpenEPaperLink/Tag_FW_ZBS243) starting with release v0029. |
|4.2.0 |32015 | Used by [Tag_FW_Chroma](https://github.com/OpenEPaperLink/Tag_FW_Chroma) up to release v0015 and Tag_FW_ZBS243 up to release v0028. |
|4.0.7 | 32019 | Version used by [Dmitry](https://dmitry.gr/?r=05.Projects&proj=29.%20eInk%20Price%20Tags).|

## SDCC bugs which have been seen during OEPL tag firmware development

### SDCC bug [#3706](https://sourceforge.net/p/sdcc/bugs/3706)

Sometimes very innocent looking C code such as

```c
CmdBytes = CmdBytes - 1;
```

Generated incorrect code.

### SDCC bug [#3711](https://sourceforge.net/p/sdcc/bugs/3711/)

Sometimes SDCC just crashes.

