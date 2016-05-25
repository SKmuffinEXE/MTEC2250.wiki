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
