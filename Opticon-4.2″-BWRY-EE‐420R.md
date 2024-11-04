


## THIS TAG IS NOT (YET) SUPPORTED! ##


Opticon 4.2″ BWRY EE‐420R

* 96kbyte CC2533 6kbyte RAM
* 1Mbyte Flash
* 400x300px BWRY E-Paper display

[EE-420R Spec Manual.pdf](https://github.com/user-attachments/files/17623358/EE-420R.Spec.Manual.pdf)

![image](https://github.com/user-attachments/assets/a9e1658d-c77b-4d5f-baba-7a02ec0df6d4)
![image](https://github.com/user-attachments/assets/2b81c6d9-d038-49ff-94df-5bf6522650a1)
![image](https://github.com/user-attachments/assets/0754332f-82e6-4080-8772-33e60de330ef)

## EPD Initialization
```
reset asserted 3x (active low)


epdWrite(0x71, 1, 0xFF);
epdWrite(0x12, 0);
(busy goes high)
epdWrite(0x1B, 1, 0x7F);
epdWrite(0x74, 1, 0x54);
epdWrite(0x7E, 1, 0x3B);
epdWrite(0x2B, 2, 0x04, 0x63);
epdWrite(0x0C, 4, 0x8E, 0x8C, 0x85, 0x3F);
epdWrite(0x01, 3, 0x2B, 0x01, 0x00);
epdWrite(0x18, 1, 0x80);
epdWrite(0x21, 2, 0x08, 0x80);
epdWrite(0x22, 1, 0xB1);
epdWrite(0x20, 0);
(busy goes high)
epdWrite(0x1B, 0);
epdRead?(0x15, 0x00);

epdWrite(0x11, 1, 0x03);
epdWrite(0x44, 2, 0x00, 0x31);
epdWrite(0x45, 4, 0x00, 0x00, 0x2B, 0x01);
epdWrite(0x4E, 2, 0x00, 0x00);
epdWrite(0x4F, 3, 0x00, 0x00, 0x00);
epdWrite(0x24, 0);

<data>

epdWrite(0x11, 1, 0x03);
epdWrite(0x44, 2, 0x00, 0x31);
epdWrite(0x45, 4, 0x00, 0x00, 0x2B, 0x01);
epdWrite(0x4E, 2, 0x00, 0x00);
epdWrite(0x4F, 3, 0x00, 0x00, 0x00);
epdWrite(0x26, 0);

<data>

epdWrite(0x22, 1, 0xC7);
epdWrite(0x20, 0);
(refresh, busy goes high)


sleep?
epdWrite(0x10, 1, 0x01);


```