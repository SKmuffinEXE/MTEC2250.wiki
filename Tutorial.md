I’ll be doing my tutorial on the Alcohol Gas Sensor MQ-3, which will help me create a breathalyzer.

What I’ll be using also to figure out this component is also LEDs.

Monday

Looked at the code I’ll be using to test this.  I’ll be using the code here:

http://www.danielandrade.net/2010/03/07/building-an-breathalyzer-with-mq-3-and-arduino/

I have all the materials needed.

Tuesday

I set up the board in place.  Only getting 0’s in my serial however.  At least I’m getting a reading.  No alcohol in my house to test if the numbers will change, for all I know I could be thinking I see a reading but without testing, I can’t show any results.  Didn’t have much time to further test this out but will do so tomorrow in class.

Friday (4/22)

Switched tutorials.  Found I needed to order the breakout board.  The last tutorial used it in the picture but didn’t put it in the list.  Might be able to still work the MQ-3 sensor without it, but the sensor is easier to use with the breakout board.  Wish I ordered it earlier with the MQ-3 sensor now.  Also ordered the 100K ohm pot that the first tutorial recommended to better calibrate it.  Might be able to use my 50K but I want to copy the tutorial.

Thursday(4/28)

Finally got my breakout board that I needed for the MQ-3 sensor.  I was able to succeed in getting proper readings this time.  It was vastly easier with the breakout board.  No idea where my 100K ohm potentiometer is though.  Going to use that to test out the MQ-3 sensor more for the breathalyzer project.

Problems

There are quite a few problems for this unit.  THe MQ-3 sensor first off, needs about 5 hours to heat up.  Apparently this is the average time for it to heat up.  This would mean I’d have to show up incredibly early for it to be functional.  The next problem is that I’m using my cousins 5-volt power source.  I’m not sure how long I can borrow it though but hopefully it’ll be til after the class.  The last problem is that for the sensor to even sense the breath, it has have a continuous amount of breath.  I can’t just breathe into it a little, I have to breathe into it a lot.  For it to properly get a reading, I either have to have a lot of alcohol in my system, or I need to breathe into it for about 15 seconds.  Although it's not that much time, I had to take another breath before the sensor actually activated.  Maybe something higher concentrated in alcohol like Vodka might get the sensor to activate sooner.

Code I used:

>    const int analogPin = 0;    // the pin that the potentiometer is attached to
    const int ledCount = 10;    // the number of LEDs in the bar graph

    int ledPins[] = {
      10,9,8,7,6,5,4,3,2,1 // Here we have the number of LEDs to use in the BarGraph
      };  
    
    void setup() {
    
      for (int thisLed = 0; thisLed < ledCount; thisLed++) {
        pinMode(ledPins[thisLed], OUTPUT);
      }}
    
    void loop() {
      //This is the code to light up LED's
      int sensorReading = analogRead(analogPin);
    
      int ledLevel = map(sensorReading, 500, 1023, 0, ledCount);
    
    
      for (int thisLed = 0; thisLed < ledCount; thisLed++) {
    
        if (thisLed < ledLevel) {
          digitalWrite(ledPins[thisLed], HIGH);
        }
    
        else {
          digitalWrite(ledPins[thisLed], LOW);
        }  }}


![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/F5RE2HEH1ZG8OIM.LARGE.jpg?raw=true)

The way this works is pretty simple.  First you power it up via an external power supply.  It takes 5 hours to heat up, but once its heated up, it'll work until you power it off.  Then just breathe into the sensor for it to detect your alcohol levels.  It takes 15 seconds or so of breathing into it before it fully picks up on the signal, though it may be faster if you use a drink with higher concentrated levels of alcohol then regular beer.  Please note that soldering is required.  Also please be aware that when soldering to the sensor, be extremely careful as the plastic surrounding the pins are VERY fragile and easy to burn.