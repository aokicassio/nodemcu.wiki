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

![VCC Positive](https://lh3.googleusercontent.com/9YP6BoC-s_UGzDxwUumxKY-9_9Qe447MXSgUn5WJWizy0i9gqtQ7ju_9bJE_2cyFgsLBYuw-_2b-y7hCuHO2zTO-Dq8sO7YM0yRpB3vmfg0M8RprUoMJ2XABuETY6kcgZ6YrN4kuwUXjslFyu1gaAlyhDrqUVPgNvcENSjjEhvneqq0MJhuvBFTT6RwgR0n9TPYv3xCSx51YGaDuZMYTT2_waGwXTXMxJ2nhuujalYjfwHoF95vceduYKbtbdNNGQkfwFwDnNMjRSyX5SOiZ3YlJsad6aPI5KL02ukjFO7J5kWRnCv9EM7UbY-cYz5x8x8xZmn4SZK_o35ama76dtTTtchwuH_-W-Fjuj7tQ7aW8gsrsJiVNSfJa0MPvjr8qBBIS9NSRHH1zKhcyK3XsrqWYhMfEIPGW7qhkElFbKERwe-0wwfsTCmbEg5WnY6B6iHhhTRbUYjnfVPSLv1hochIGinSIiplbuhs-7QeP6VmymRS3qwLzCRbGHd1O5agEVYkfcSWEQfxt7SCDVNznSmvKU8_udypqCVi_uqSX-7WDW9ftH7RriMcYYIe-rnb54qzPhOT1bltQYR5gA5kwCsvPtX4GmM5DA6RAjV1WBenvl53y=w1689-h950-no)

Connect the buzzer GND to the negative rail. Then connect to NodeMCU GND (check blue wires)

![GND](https://lh3.googleusercontent.com/2wMzGOt_O2OnCxdKcsGQmwAHiW2_AbAwrUi2kRfHeEYt-yFdnN4TotgeAK1S3ImN_d76Lh5B95-eVRDf1NuGDoxPftv0fnsIHgmIthPAspPiBwXiVaSydTOr7f2NYFZRk7j5jSoHkBVLpjWqmJtQwWGC4lDH2sM6uHxFLaUKs-oy6ahSDtTt1l31paEv58VDCe0excDzTo4EhyDH0BiQuOLme40T7ozfvgvZRAuBOsg3Podoreq6QIEjiuY3CbpyB2dxGMazq8pLUyDP2kHWvlVCcd1jpWVyCmI_hjYvhRN5YYbyhkRxR9IMRLZKAz_lH9OENWQfGMpJ8Qvo4IERuH-mzDnVgWdNZxFwLdw3huQXuXOPXDW4c_qzNpU_AzI3yPsKiYhHI-K-5t70657Z3Y8s6mg9JwRGdaJUC05oXTgx6-SXZ1Dt8TI9vpmSnT29uJSHhQxfhmBVUxY2J-xn90ndJ8h8AQMEe7o48tO-OWCPj1vzsIvfaH4Ge8BlOEjowGooUu4uROuJIX9k5QzBUuerm2wMjbVr6wkUWzjJtLs_49yqBLd3VChSqmQjCwXZH5d2-hnVuqAu3x_B1LR4UM09D4z05Mxal3XgsLhneXm5y60b=w1689-h950-no)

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

![Final](https://lh3.googleusercontent.com/8EPFgsblZP4qFujT2CSpKLvy2k2sD4BrOGsbmjMjQ93PLRqg7B0OrSCsmc38gsyRX8uZZuroFqT34HqxWSTmmJZ6ZZOu3QA8ER16hapVp2LCAZ3M0tani0KyazSrYUrmXTTq2JZ0GsIFZNjPw_DqO88wO2mxo16KE1k5oDXJqiUN_lLaYEc6uYYk0WCSjU_ZVhCv4TTsz9zezD9zap1TJ8nmipp2xFK1WG_kYUl249LJtf0P8Xqg-sAki-mMq84LmBUmpdkfVBHsLqBauzul6Ct-ATH_37ciyBy5JXeZ7cJ34P62auT-IW5HeJ55nbWxXX3VgtKHztQpIOJF7rdqVn942MEHBcJUEp67Nq3EKzdSsueGJ6FEL4FFsbwefeYwMYg--mFaUU2GuyhUVNsZVkyZ82ad3a8DvMQBPtp013VzT1cPfo-MRfGG-Ve6wLhIAUuQYvUFs1fZ1BW0mdnzr9E6g_QnAGk64W59V3krK1gwPEJbB9qc-LVl9T1FNJyvcBz9vTJw6hkpyVNugiyPz99L7_R-P2qKmjK-6336BCm1vfzbo8v_FI1ylLHQ001dAgcJu_aM9dto81L1oZRz0l2jy5p6Lte_iH6z3BPGbWD28ccg=w1689-h950-no)