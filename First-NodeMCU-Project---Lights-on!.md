Hi! 

This is the first tutorial of my small series of NodeMCU (ESP8266) exercises!

My objective is to practice maker skills with simple component connection and short and simple coding .

**What will be done**

With these steps, you will be able to blink your first LEDs in a few minutes

**What is needed?**

NodeMCU ESP8266 (v1.0 recommended)
1x Small Protoboard
2x LEDs (1 red, 1 green)
2x 22 ohm Resistors
2x 46 ohm Resistors
5x Jumper Cables

**Step 1 - Connecting components**

TODO

**Step 2 - Coding**

This exercise requires only a few lines of code. 

As we have taken only 2 gpio as outputs, we need only to initialize two pinMode() on setup() procedure.

The loop() procedure will be responsible to call digitalWrite() function, responsible for interacting with the LEDs.

```c++
void setup() {
  // initialize digital pin 13 and 15 as outputs.
  pinMode(13, OUTPUT);
  pinMode(15, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second

  digitalWrite(15, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(15, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

**Step 3 - Uploading code and Results**

TODO

****And we're done! =)****


