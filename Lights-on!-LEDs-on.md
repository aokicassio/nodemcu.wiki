Hi! 

This is the first tutorial of my small series of NodeMCU (ESP8266) exercises!

The objective is to practice beginner maker skills with simple component connection & short, easy coding.

**What will be done**

With these steps, you will be able to _**blink your LED**_ in a few minutes.

**What is needed?**

* NodeMCU ESP8266 (v1.0 recommended)
* 1x Small Protoboard
* 1x 5mm 2V LED (any colour you want)
* 1x 22 ohm Resistor
* 1x 46 ohm Resistor
* 3x Jumper Cables

**Step 1 - Connecting components**

Connect your NodeMCU to your protoboard

![Connect NodeMCU](https://lh3.googleusercontent.com/NKQ4ajESQyBbK_tw8Dh6TNWniHJA6JZK5yI4eyozIy3lsZaZ9WetW0CVkkC6XbTh4ZylFshl0OTy95yOJGc6HMXZKKpA6U4W0wItdBMuWiy9M1-mytrq4XYsK3ltfTR9u--bIFv3VOOJpvdxqdTA79WWkmcgAPPXdgCpBOlahvset5BIMwoklIWOc3Lajb5hHLJ96CevIt-Xyxrua8Ajmi2gFA99_utKAQj4j4r606Qk0Y85yS5iX4uj9m2uEyAnXcQfW7N1d76pXPPB101eYO77QaWr8O7nUlK53SgKnKYwA5ylnKI77GuYQUNB7jy7Ur_j2z7ua1r3_hXhjvmiUBs2wOb2qT7co31ey6NgqLx86kcac2k3IdpaCeliN1_fkiUJf8gIv6v8D1JHi-N2ybcx3RYOZnTmMoRZOACCxFC5bbsK4701rk8JqEKIUyyuAomHUA5tuKi8ur3-zfgFKp-ouTwCAbe4Y4jeDZKb1FwKog0RttjfJjIEmHpFHmp5_v3XnQSiZ8NCl0nTzqfgNJYNkXiIq4Ti03AY3DYiqYs8c6nj_z5_i8e7GwQtXwMwCBGrxUSf9QmGwOzSekg2mrulEG7yIkvF_EnwClLHH0GlvjnDPrRP=w1689-h950-no)

Use a jumper cable to connect GPIO "D7" to 22 ohm and 46 ohm (sum of 68 ohm) 

![Connect jumper cable](https://lh3.googleusercontent.com/Td-NigFJghRmhQ-8CSlA0c67h4CvmMbAkMdRhN8eeUcXPYF3i_bz_ugyRco2Ztcj4CTeuPOkE2_-2sOX5m77F7JxxSnck-vDxtS5beJPPvqQ2O-_h6Ajuy1I5KJNBosEd2F0j_fY9BAfCIYe-tLdzyMMzsyCy4jzshxcAmeIbHhO_fQTqV5ypWNYiXZCkPVqknvursbzcLyESf0C_hC7j2k8PdbgksMdax_DQRGiuKk1VE_hSGFFWQZSr78F2AobAoe-vAR4-la5Mx7L8bpTmOvqrKaBdL5DhQd77gJRu_wu5UtY3GDnIUcv86cVnYMEBnQw0FutKXso7frIKCLd_78mrIgnlpYDlTtLNHigiNwHkhD1dbB7-OxvyyvHs3hhtcNIH0NnkwWMRdv3pVQlroXApe4o23Vp8miGnS3YTEZ5AqjduszNw9JTEaK_P8wN_jjVe4ZNxiYC1YHStnUgZcoG8QTWrN04P4r6LPiztDLzHQAXj76U5Qb2oqYsBamlbwuGogiAWCzyZ8eQOmNq7taw81osiSKlCplDIyAyu5nz9li1tRwocTk9HKHEZ3dMyL4Nh99-yBn_MawymbnLjfiernKoo2Qf9CjXN6ZS5spLKGBK=w1689-h950-no)

![Connect resistors](https://lh3.googleusercontent.com/ZcIbSg-c1kB2lxzKYLi2s6-ONsTFeIXrWLT8Dh7vSG-4CkMM3Ll3NdAeDWnhO_1fq02nPsfxy0EseZ7aiqPG0vwYxj9qiQC9ME0D1bHoZzVcTxYU5UPtXhJag1TzRyNj7JHKRs4jzPS4qAOmBQ3ofKD_rEyGWNmJEs6Qe36zizYQlJRE2gZQLplBeOJu-nfYtMFDDtCPGTAPTG82Um4WfY-7Ybn3qT9Nm0Cj7x-XH4NCTD1bJyxM7SenVw_MEeHex-nlK_r0nQMdkoghbck0Ouu4_AkARMMPcVB9_SXMaOE3Vt-pbeX59QwBj8pn-YieC0OVuDcJ-dp6TNNH3OiNs9uxxutbzyjCjsfnYi9fs5KD_nSMHNK0jzmvry2MvFbUzeKcSbAEuC4HnlB44wWihHapwyKh8t8zFhoy1X4v16ql6beUrG01hmzfqp9_oZNXPH17u4YIOB7Ve_xQ__-wgr584Ftk-SFVF11wz0nw6oX41qVQbhS7-VgMiUD7d0NPDan9M2xi-B_--kg_7VWeV4A9LI3f2u8hGDxib5HGAqEn_WhkcQdp3VWKzh5ZipZfjXES2bhaJCkl8MfJivdSk5gu4o7hgSNCjAWWC_xQknb4pD_E=w1689-h950-no)

Connect LED after the resistors

![Connect LED](https://lh3.googleusercontent.com/lOyqTK1SVvopgQW1Q2GSm2WONl4EC5gYRhAqGlIZUH3ekapxPTOrXXQbW1Hc2e99lZpjr85pC0w-SZohrYEZZTjBwCu50-ciP20En_1vlH-SwHVeOljlvbJ2mQBaHDO6u3Ir5zhU4EwXv2AEEsvFdD6zDSRZQBlcAUMrFM3CHreZjsXyFx-hCp6uPUzPqdNzJX-qIsYmT_Htak9RM7g26EXtvhwKglDomRSalNowKRAAUNczseGk4EqX1e2g9ECmAmSpUev__wgLHLxI5qZH-Il5T4xl6Rq17Nj4t_hkvxcDOul581ed4ei-8Qgp4VYQQdRT1Ae5L8QDSDPf-PG0Qz1MCEb5Fq5FRnZz9SrvZdk1DJ6UrmO1kN0ad1866dBSJtWmOBOpws5ArO3uJtJEHWFy3NZmlkm9AoRjCa0bfvhq2erTD46lLqo6-EzQtJEEntCrdoi4bZAjbCoCMP5Z_Duyrr_dbKyrbM7zDGXcCjxKEz2bSJ2Nqi630lvpR5NnSlko1zrJjiKJQnaQ9J49r1Rn0fOukM2U9HOaQju8G1qBYWEFiTExMc4JXE6YFj4HSULFAsVeBrPVwUtCvvmSwlLD44fOnL62hDkf9RRCaKbmhc8W=w1689-h950-no)

Use jumper cable to connect LED to negative rail. Then another one to connect to GND (ground)

![Connect jumper cables to ground](https://lh3.googleusercontent.com/9knS7HQ9ahu64Jq5nd-zEj7LzxAw22YcDDEPX-_-HVPvamZaK13PsXHc-fpH3pAKU2MsTHtZbVXiJr7xtYzrouHwKbcDkHzsr5GbEqGGPsxQLC4IqgiVWuDAaxkN4VZROFbQhaDEBK1o2yZMDY3AMC2VT1yW522xln7_4pehM2vdRzV6Y7mhpO-dgdfIgsk5uqrDZvethpPYqcMSe8nxOnggWSMad-xKT29EzmunyoN7yRs2SqVt6SUhs0kzGpueIB-1JkjcreXWDyTQhIMrz5Jrerqv7fSWqqStILVk4fU1GSIq6oHfNRcRX1nB_qZBYxO1Ioh88DLjPJYpTd1nkK1gXZs1TK6zIp-FtnsRQRVWpU17lGxPbx98fp28pnFNj3cPA1RQ8zLL3TEe08PqnrpfnWfM2GUk0cJ1-4bM_-S2JbsunbzHXYBn2aaO0BsUzctbb96oqS8WYyLYZjxc1qIO1Y8Ljnk323UqFuVJeYpFvrLgvBAdyuB3k5GzCirANe195XNthtfOF4n07apGtM-V0y8L47ghbXQQIVZwJn2VhgVoh7DCJvVTbCSQ4ahtJYjhRRUFKWQUiCxAMbDjWnPKK5nOecrnve0RxIO7kfRdnBlj7KWO_1l07UwPyhIYUiL2w1GFBgstG137R9ySiPwDC3eKCG5gy7KuaaAJgQ=w1689-h950-no)

**Step 2 - Coding**

This exercise requires only a few lines of code. 

As we have taken only 1 gpio as output, we need only to initialize onepinMode() on setup() procedure.

The **loop()** procedure will be responsible for calling digitalWrite() function (which is responsible for interacting with the LEDs).

```c++
void setup() {
  // initialize digital pin 13 as output
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

See NodeMCU ESP8266 pin mapping on this page:

> [https://github.com/aokicassio/nodemcu/wiki/NodeMCU-GPIO-pin-mapping](https://github.com/aokicassio/nodemcu/wiki/NodeMCU-GPIO-pin-mapping)

**Step 3 - Uploading code and result**

Upload your code using Arduino IDE. 

And we're done! =)

![Finished](https://lh3.googleusercontent.com/6GAk0yasdxhKr0b-heA6rXfYG4P3yXb6eMazJ5-jppC5mjtxaaifxHZwNg3i_yYOvG3xKyCnZIm1zyZF1Nf-wRM5EfLxDlVbjlsqbb3-mrCuwCepxOTu7ItuDd9Jkq-OGAgWfkm4PiXhhki7y3hufMaFj1vW_bKtIU4X2VO9KW5KbS3Ss5H0vCE4HqBWkPMnf2sj2XusnshqQb2ngoSPmuz_t6cek-qyu17KN6zdyPWF_pXqOy_zMtMU70p2wZLShBvMCNm7VPtMnXC1f9LrMqIQy2G-y6O42Ia21PYMB4xqdTpLkYTfG88io7jW-HUQG8eptJ6YWQFHs_Tu9ilMbOSAYrlXNzDnUZhQUIetFI0hNErG3uHY5i0qj2QJsBCQQlGgmEC94Wuirrw2IYfAsG7Jux8F_iiMaJ2e1yjIf9okBwYzyzgKnZtoucBF-SDmYwg7oLHTBK2E61ZGsKRKznr3Rj6wMrxxh6-_4pUvGXfunCy8JRWiINAiurEeRmn0foK2LORcarh2jUoE4lInoM-FsUrJUj_-cNNTkgFTdIhuuXNNlEPxPS0un0GVXSDn0g9zR8_lA-kLYOe_Qd4WjPyzw0CoYxJumhNd9C1fPa40CPsiDVyb=w1689-h950-no)

