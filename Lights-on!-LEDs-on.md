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

![Connect NodeMCU](https://lh3.googleusercontent.com/_y9IJO9Cx-hmkRFLimHD2mmFVzU9vfBmEwAdAF78kRNkKWPJWBiRZDBokm6YWv2d33FN5xY4aA1V1wArgS74f989UnrB-3poMqsl3aeF05Jw4cXhoSTCsPSwkjEa09YVZwGBAzbgwBxrfL92xfgtOM9uUd62vPdktcXDnQCfHPcCYs7Yuw8jltlzQfFTRLcCDHtdysg1nhys4tsZp8NzaC6PxDatbQ5-AoM8z2429sKpzgP6mgwfvLO_rjxPJYbPt0N5gdqU14cYDpYLCczj5pfB7v3eQgPuiJq6AwMsaI8boMh9GZ5iTQMKeSvUkGR729PFvoAEWRYr7ZJ0mpD5PHE57aKK5mhWW3xNCNoAHrdr_Y_6CnqbhsRhJR6LfKIdGofv-IYHc3hCSXds7BuoPDz4AuJ4tfK7kh0Xj7XldUyaT10792xt7X_m0W823-aWngbT299iyIlFQShrkXFKlObxC9ZSIuRLQn1PXk13vMFMxa30TIY2Z39KV6oUOl9pvK1ZX_YKh3sQ9zZo0ifOAKfKvp-k7WCAMer7fsJmjjiSVKQoE3K1jq7JELBifMBW6k2833b7bO8IFYyvUeGt81LOr0zxIvJA9qqoqVnq4mo-G_aAIHxitEGGSNhBetHzYae-Sd8Y_0ANAEQGWOoOrvy84B0wfXjxpgsxWHslkQ=w1689-h950-no)

Connect LED to your protoboard

![Connect LED](https://lh3.googleusercontent.com/A-DjjWH8bwBJ8s59BDUI7Fv42wiC2ACbC5N88ZjlgBgS-__jLsRBo1JUsaSJY626qwMfJEFzeYccYt-vDoHrk8ijuXsW0WhcM1H4Kc8C9N70zaWQDI6WMJMpdlMLoxqgMa5lDUU5sBK866mfUNKdfekHaD6r9znRGsms5pPYio_Mnp7nPja63Xggv4I52YnZEjGGmpicjFTsgd_T2di_ezOGnIYZES6RobPc1li-JoqcTOhqlwPLOb0mrliJ2gBpved7IxZvZb1ya3NCyhsBFm5Llbcx034OI6882Be7oaStnexua47ozvUl2aqHiNyNO6fl12umjqwtB2P6h-yxyNY4xRtqMljMvZH4rNECEvmx6-NreuDJ2-Yn0l0cTPkoV_sAO64MRZDM3u6SdOO6-QXwyscdSqNXcJtSfH3lOp3RDpSp6fVBx28S2B_DYT7dAxSp5Z87V54LUhWukzLq8pGz53MPye78ve3NGwQEDQUqWK4F078mTY9raywttYvo6pMn2NOw6-2LY7An45EPJF1eeLoDWzJQ_WdK44WhTZE3wUJShTXPl2n26bRktT-zSqKE6OeL6ZxAIXSxfWMScIXyvJYDNxf0E7SYX4Wu4mcmldmrnMRTJ-NOzL1zDLlRqnJJM4rwSlny5zNA_qd92wpQxXU7nUMbFVVGb4WPWg=w1689-h950-no)

Connect gpio "D7" to LED anode (+) using a jumper cable

![Connect Anode](https://lh3.googleusercontent.com/iq9ZXrJIv8sZqNVzAJxvIzpAQCFJuhrTFEAjHeDmrpquTnM09AVaJrrAXZJ9Ff7xKwoxQHr5ZKKP_qULZpkb5xNPE5aQfyUhPbAypfHD6DYxRiL65jZUyeX0fA5Ymk5wa97tETJRTK8ayRmFOYoAmKYJy6uV_Oai5I38m1wqS1agMlx3qT_Jd1hDwmFn0ugGfKsT68UM01Q7fFX3PNZtWkUhuVXeXy065Dp_RiVZQ7eZaOxzi476nJKW71xf0Q99GI3sf4kMlzsxlqefXpWxIBv-8VjEZfYHaHD-Ea56xmIPMkE4NguDntKGdl_GvvPU_qPQqWU-0f1HzQx7bqY5dqFAkIz8zzSVqRuKyTHfP2GMqPQk9SI-iW4ijGEgVONTH3NjTX8AKfXu6dN8m4uH_SiLIOmTDbMxv0Boo7q8Nkldzao5PX88q1uFio6a3K-badBiRq6X_IXRAswyzkTKP1K1g4rXpMRWvbx6-igHYmn8Ef6bewAsv6mCX3pw1C48jMh32HVXBN1zx8_stJ8mZ-4Z22euUT74Gqbbxn07kSDjj1for147lpUS57xRpL9JAmjSbpN_50PBzH9OnZJ-7133F5EUYBn_37vuplb8wXtL6y5fNq1N3jMgu5kr8wPahkZxNyK51Rlyd30uWhhqXliuA78_CrCnZJGtOB2Ncw=w1689-h950-no)

Connect LED catode (-) to resistors (46 and 22 ohm = 68 ohm series) to your protoboard

![Connect resistors](https://lh3.googleusercontent.com/BvzHOsXcgpzcku2_ByMUCzPAFlGLeK9FUKbWI69YIKY_nb56YTC695ao_T6qQe9ZRKU_2OaraLBR96fVaA11BbnC8S04YOXEPdJGkjJSqDNELgkvmd6HMGicJj-z8cT8bxhp-F9cQNTff6BPSvp-N01Zs8f7jXivKJ48Nqi3gn7t1wfVIOMjeIBAQYrD2rtxoh0jr5luNWkXRD8q0xJN5XVc3Q9ECsjPh8XO-NHOYLC3xrb1WDOMBZSaiKgcatYPibXivDu2IlnpsFfuM2DU428R3X13wG4bcP72-MdsPaAQRJe3-z7vTJGQwcaabXHvU82Nmj9HWUre-0u6AdMHvQ34bOZJ9iUQ4oEb5JfsxoeC8g2fO-rxPGrpGHUm69TeiIDIoWoM_n21QGvg-IgSeBxDYa9mlQzsGqlMnAQhDo7TJhqbXCaWDipWd8oFgtbloIaHe1Q4g0Iq0nlW_eZz0An4Qff41Ee1WEIHGhf6Po501cFjLA0HhFd4ybIdyPC3R19T3JefS3Hm2MTsMzda5HYmaqxDvGx3hcW__miEoPgRe4p6eNHJdsqfJpvCV2byBG6F_e5shc8h_Kz60ldWp1X-pGQNL4uGXh4FZ12oN1VbTpDZ5pdWNHqwc8bFv6YswcCn6ekmED8690A9mHPBONBj9j0zfri2wYzolSe0iw=w1689-h950-no)

Connect resistor to negative rail, and then to NodeMCU GND

![GND](https://lh3.googleusercontent.com/VHS55xwDpHe_HZ_HYEPjYSO50_qF4UA6u353bQMvRduA83IjCRk-U-FFq1SnTdeNNhlxkpP21A6QYMZw8t98ZvD5WVd3fYjxnBrj9Yhc_QfxrfFwidF72PUsczxRnfjhQ5KVEaxeD4hIrNr3_hl5C8AwzjRkdjwGaMfCR31fvoVQOrTUfB-Vq6_g17C3wDCUXVFn_TOY6Uc1gAPpv0hmcbPVJQ_glbTWl8ZQXs9GOScBSj7s6JjE8RGGA6HXBeT60ozZjAZ4_j6sSbI3t85I7fWmjmluDGHNoh6gXy5o5HGe73YORWjMDvu9goQgxyHuqmV1y1hPGTZPqmXtMEa5Qg-H1a2R6FfGSWiVwgBhI_M6rlNjndMz0MkAXwziDV6BULqXjflXK_cy2Ivebz90gZyijA56IKOUZQx0_X6TqJnHvf4CYNfOO4dkFpk21rKD8DRH8wtxUF1Jxafj1uuexBDkNEUxruCwRrsFjTn1vrrzlzm9zsAbM8vwbMxdNmUrunruP7POn6IrmqQLAEyVvG-s-oDJS8SRL1uqC_Ttu9b-jP3uIONw_H4NdBZ_tM1sz6lHhGvAfSn7UhSGanGeo5nsLaaRGCWjj4pS7ldBicNMEFOkdw4ZcPXyjzaFDdiyj2zvUlHq4miSiIIb9wonGgtWcDLA2M2h51i-zm1HYg=w1689-h950-no)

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

![Finished](https://lh3.googleusercontent.com/v1K08BPsEZY58nsD7GVGtUd1jfipiXXFNbxBAd-Zj3CePPTgT3PK2o0fKMJqc736weu23KyCEZA5qmvz4nJKUjJ5F_6j8D5eDK0mQC9RHlgW4YSNzYKdq_37U7xJPB91C19GKj_AwU4x7iOH3GkZhzdk7gkIJMRg4dk8nWcM8_v4cUo_RGp3pGwklHZvjM2BFd1h4bU_tvDKBkX4eXuHkobIgoZtgx5qW3ePsjFnsN7t8lDwUcP4M0F_n-om2pefzT4pA8ukR7khjHpNrgQ4Kc2T8_JQzdkpZ_PQetzbbEAd96PokDUZW9zmYDeYnKbwtaVSBol6ElGmkWrNfKTACP9_NxfRk0rck5TBJDaTvUj9fkcp76XdBR5uJg0Xif0eZ4lylkgRrh9BP474pFaOK5PnG-JR_588xicAFQSf-UBVZn0HpOJKX4PuTkqA1gMs7pDHBu6nJ8rIk5FkVfmHJbhXcwJpJr2XZsWSVqgP5-_1jtfKoblydEYUs6Ukx8Di8NRTiXMSk1DVYK_Mx9HVNeLk7O7tC_VxIJFrPILm98-y6DFX_W2FJeuQ-IpTaKSpAyRZM2RQhH4Dr_VaENzz-UmQxZBehEqpoQUWhitd3Y-grErECTTNs4w3KM03ObgMkJuWitP16H6gtwSrnBS8vMCPp_OkZcFSwuwP0sWMcw=w1689-h950-no)

