Following the series of exercises, now I will introduce some different stuff: the buzzer!

This one is a easy simple project too. Easy code, easy build!

**What will be done**

Let's make some noise! We will code our NodeMCU to horn a short duration beep.

**What is needed?**

* NodeMCU ESP8266 (v1.0 recommended)
* 1x Small Protoboard
* 1x Passive 3.3-5V Buzzer (**Do not use active buzzer** for this tutorial)
* 5x Jumper Cables

**Step 1 - Connecting Components**

Connect your buzzer to your protoboard

![Connect buzzer](https://lh3.googleusercontent.com/pb9MIdXIgi0L-ekzO0mU2tatq-tZOjkvlIOCojddDxelVg3LP_XYkPVTYrHJ4iJVEbWwwA6FRWnczu4Kbwv35lly4flmtcJCoQAqV9VQkxp8WjPS9SQLk6VX8dR586Bnys1GBPFZRg3EPGGT5LjQ8tM3wVe6S092N4mHpG-e3rcecbmvumZuHz3OutQeYFAn9kUXy7wh1x0H-VvVLojRYPb0MOZaHv_6uaLpUF6Go0sADidmUrWG5mxtqLKAFnxfqGmj60TyIamu-GDbJkfx8OsYJU26aJxdOiPeMqoAaRiAkWYPVfbBKv3xTJ4Zc9r8H45Dbk5XX_qnioHrZqpP4-pTNYeI9I6xthkRmgn11Rx-sRX7e0ukmpWOmeMtlKTwtC6qApLNXA0uaBUpIgu56GvUnCO2Br5Zs5uHA9Uny451lmQLaxc7uvT6K111PEMDj1sxQmfztFIDuT3X1SAG5If6tcKeQFEJ-_kJWu-Y99ZihifewVYqTSBH_9JoB-lXr4MTMFZwL9o2rNzad33DUoJSba5ksnYbyd18BZ6e5WbnQ35x29KBUPA57XtgmSyxQaHbLqOWzeNTKR6shFkAougkUEIhiHhprSeiHMfp6SUg4hT321TG7mbNswwrjXO9Mj0cXZspZl9vWzD2gvjS-Pb5ZVufAoStY4wWGnh6-A=w1689-h950-no)

Connect a jumper cable to GPIO "D7"

![Connect IO](https://lh3.googleusercontent.com/uOgvku-KhhWccboCaHPKAA9f24UfCH_npIlarnwVuIt6b8E5fADpzjIXY3HXVm17ZM8g6T77_uvPA1ciR2MK-xqaSPooGI6ebluxR7A8jLa8-nWWVScHNn08R94fGWpdtZnBQoHw1_uWKG9tkiGVRiblSjax9utgucsUGQk7ZdHk6yxXKg6cyOlV-4oJibCk40vmuRagbCZWX_WaMXSqBbHmKgXcgn8dkGv45jDnuSVyROE67u7mcKcKycag8i2tABhKtPNCq56He0hUmJd-bIlVqs0nABImSHQ33-QNGWhRZDysmMtdaZNJGZ8bK1h-PBxOkbht1eNdcprjeo2SfwHi8A4z-DYroTAxuz3BdMwKVYVTtN4W25glOyW8Gcwkcu-nMz7OZs6gJe9Vld7HEuLCCBJtDCV494QOZ6GkZB77EQe-G5jxe01tO8Dtk_muOfAyD0Az8yVx7Uu1S_j75ELd_RnTsyyU7MBj5LI5Mp-1vcAYTNnMHBEhQ-FpSkf8Gz_c9s6Th6aJFHxDKx9pYcne7UdB0iFeDMz9SeEqBcIpTvZOmArb0ptygarAdbzdn_sRHUoLi76hwUMwNv-IjrARrIVOlUR2Hd_-8zU5Si90co6X0Hi1Mp8mslSmfI0SQ3X2xgPiSskle5U3IVG7fgXBc2-BCfx4F1SsZwjaFg=w1689-h950-no)

Connect VCC to positive rail with a jumper cable. Then connect it to 3V3 (check red wires)

![VCC Positive](https://lh3.googleusercontent.com/P7PXgLW3RHT1FaY0OizaIs9TSC-FdzF78BCnsO5umDcE4VgFcDFMuzsSRHx-E1DbTABGoxU3KdEW3mFSzRKNAuEN0YkDYQQWcad7XHiqsUzO_G90daJ12PaOm0sbpyPAaXqtV8STcDrpt0jRdYQF6Z_y-mh4_2cLpt3Vxh7FqdmhhKphHUX8yuMS9h9bMVzOdhzkuGo30-gPzJCrssl_UHRCpZkCJzcxVfYhZIMYc-EUZdGfDxiz-C6Jp5kQjjVt-Z4dgMV7PKPcDBuENDopBne2c5_muk39QzBRZJu9KxJPoIoY6AsKtAa3fcol0_vNQVfYlDD7rVL5Bryzmftj31FRady53dLOKJwm4MhUPfRVFoHd-qBfHSiJ4K0wCGl8EXO0-csEFegJhrqxQAOuLLmU_mMfG7CB6OlbyzFA2qrodIThZWtzUh6nQeGX01PbDJnvkHQzMifRmLmRp3x7IV0aCc6nH3Yh-XowYfxAgGsMXXoyzGnxJjruG4__b3AcEwq3262KitBeEGezYO2mJuaLmjGDk7kGGTANHVOewmCXcSF5Scd5VtaQ2dpsBZJxGpB5cdSyd6BNOZM9rnwZ2SnEC4J3wM7dbsdJVouBwaZwrzmDRnUN0GzNf-tzhMdwvvak-GAM5meC4tmeI-S0ilhJIbL53-7IOkd6CLtPOg=w1689-h950-no)

Connect the buzzer GND to the negative rail. Then connect to NodeMCU GND (check blue wires)

![GND](https://lh3.googleusercontent.com/FGD5DqynDZgA5m4c4jG_P5_Bq6fVtZ_1vegYRIJB5umrQAXE9PHWTGomeEBBGzUP05cqCE3TVN-USyevs4bDzg4dvGOPjBWU2GPkPv12f5iFmFsX7T2FvL9PIq0rsdWHd3RACPz0FgEMuUrb3mJTB7ek0t-K32eaxdhIaWHfkkIHwoNrsmWUoTQVwXXMb6XbXHlZ6k9JwopcTiLrVGTBfmkRLdLCPXgL0jNlQgZGKJm6-ICucm7OIyWQWQzIwulu72U9hZoOp6rClT7-IJwyodKdOECX1ZmHdijl7ivGGv2sa42SqFAZBdkSGfaoxUYmmEmEMULbl7uIKn-L115wjq94PdvXWYo3X8SPUL8zu7NfSyKbC_pEotxocU_NNFk-tw4WlRoKX3Crk5rV_ZEoivyV0xvOvrf7132nUc9V7gY6cneu6B0azh5TJ2DeQf6rt0SJU5Q4OZsQQNvIYe2X5UEDDeGPB7vyp57DeWkllvJPaOctpjL2OsseH_iF8LvQ6PV6TfZioO8h_ULhVC3ehCmjOI6Mj4OLv5MbO0Uh-gUtrB9vIDjOUfS_j3hsMOe_AtpHzXuWs7WpAQvEHxywVUT9o4TK2h_TCE3l73wcNI6e21agBbqgbQOpsX9k-4wDue1V2ULkEheem9vvxOzJ56ug5p_n_mGbTUCMTmG5nQ=w1689-h950-no)

**Step 2 - Coding**

This one is also easy!

We will use "D7" gpio to send commands to the buzzer.

First, declare the buzzPin variable (13 refers to "D7") and frequency as int type. And two delay values.

These values will be used with tone(), noTone() and delay() functions as below:

```c++
int buzzPin=13; 
int frequency=500; //Specified in Hz

int timeOn=1500; //milliseconds
int timeOff=1500; // millisecods

void setup() {
}

void loop(){
  tone(buzzPin, frequency);
  delay(timeOn);
  noTone(buzzPin);
  delay(timeOff);
}
```

**Step 3 - Uploading code and result**

Upload your code using Arduino IDE.

That will do the work! Make the noise! =)

![Final](https://lh3.googleusercontent.com/m_g0hE3F8ctqI2qbZEOrhedMDF2fjnUO0I_40FExiB9DE2vd9Hi-CTVYUhrY4dTvEi4ifqMLm837bHMXpHHjJOI2FtrMFc7t-7nUHTjkbFeyrmuXprda7xlYNOlMbwD92Ol0jx85DTRfLI1rr-e1ibXosfrWWvQB6SZ9Lrf9oSTfO7QKT1hjVa2dg1gixfXRkXT_2m9fjbxCZh-9SrdiMOZm8ok5AFu_LFSpSD9_-MkTK0BPmYUZAKYVibliJHye29v52gIZcXoCP53M85fXegdJMXZ3240B-7wgCeQvPsm22gC2e3hUEC7scoey71AGD-CHPVvY38grofnTClYHEXPT0cYPKVMF4g0QK2jtjxZfTvtHr5U93vyNeGcXfmpa-gDS3g_9iAQu5cCrQsoEws8YTAezs7MegHe4rJHwIfGcngitbcp7Mu06kFqml_4y5EbrCrNDzk-y27kbCSIgWjEXfohan578ALLL0Thzj75HBgs-Auq2GPo5jNcnXlE9AuEtqnmZnKQ2O4_B7iRoMSNkm6aKipdQx3BSX0ZG-CMSvDgwRGGdqlxNGWpEV31L1aXu9KxXnTrYhs0qOGMlbqFW0iyaxXi1IUgh4VnfHfoM0wPuOl6avAoN-NIs7uoWkeE-RPUUCjxVgyCdyZd9V8obGyvyGL84HeTltyl5Kw=w1689-h950-no)