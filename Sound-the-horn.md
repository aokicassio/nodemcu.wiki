Following the series of exercises, now I will introduce some different stuff: the buzzer!

This one is a easy simple project too. Easy code, easy build.

**What will be done**

Let's make some noise! We will code our NodeMCU to horn a short duration beep.

**What is needed?**

* NodeMCU ESP8266 (v1.0 recommended)
* 1x Small Protoboard
* 1x Passive 3.3-5V Buzzer (**Do not use active buzzer** for this tutorial)
* 3x Jumper Cables

**Step 1 - Connecting Components**

TODO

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

Step 3 - Uploading code and result

Upload your code using Arduino IDE.

That will do the work! Make the noise! =)