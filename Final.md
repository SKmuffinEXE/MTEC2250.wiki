Intended Plan

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13296075_10208508016753816_1388916886_n.jpg?raw=true)



Problem

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13289038_10208508050114650_320468376_n.jpg?raw=true)

I ended up having to re-solder a wire.  The pins are held by a small plastic, and I had my soldering iron too close to it.  The result was that I melted the plastic and the pin that was there fell right off!  A sad casualty.  By the time I get a new one, it'll be past the due date and I would not have it ready by then.

After talking with Zeven, I'm simply going to be using a button instead.

Also wasn't able to get a bread board small enough, so the servo motor is going to be the only thing attached to the Case I printed.



Code:

`
            #include <Servo.h>

            Servo myservo;  // create servo object to control a servo 
                             // a maximum of eight servo objects can be created 

            int pos = 0; 
            const int ledPin = 13;
            const int switchPin = 7;
            int switchRead = 0;
            boolean drunk = false;
            int counter = 0;

            void setup() {
            // put your setup code here, to run once:
               myservo.attach(9);  // attaches the servo on pin 9 to the servo object
               pinMode(pos, OUTPUT);
               pinMode(ledPin, OUTPUT);
               pinMode(switchPin, INPUT);
               Serial.begin(9600);                    //Serial read will begin at 9600 BAUD
            }

            void loop() {
            //put your main code here, to run repeatedly:
            //digitalWrite(ledPin, HIGH);            //Begin with the LED ON automatically
            switchRead = digitalRead(switchPin);

            //Serial.println(switchRead);           //This prints on the results Serial Monitor

            if (switchRead == 1) {
               drunk = true;
            }

            if (switchRead == 0 && drunk == true) {
               drunk = false;
               counter++;
               Serial.println(counter);
            }

            if (counter == 1) {
               digitalWrite(ledPin, HIGH);
               for(pos = 0; pos < 90; pos += 90)  // goes from 0 degrees to 90 degrees 
                  {                                  // in steps of  degree 
                    myservo.write(pos);              // tell servo to go to position in variable 'pos' 
                          // waits 1s for the servo to reach the position 
                  } 
            } else if (counter == 2) {
               digitalWrite(ledPin, LOW);
                for(pos = 90; pos>=90; pos-=90)     // goes from 90 degrees to 0 degrees 
                    {                                
                      myservo.write(pos);              // tell servo to go to position in variable 'pos' 
                      delay(50);                             // waits 50ms for the servo to reach the position 
                    }               
            } else {
               counter = 1;
               digitalWrite(ledPin, HIGH);
               for(pos = 0; pos < 90; pos += 90)  // goes from 0 degrees to 90 degrees 
                  {                                  // in steps of  degree 
                    myservo.write(pos);              // tell servo to go to position in variable 'pos' 
                          // waits 1s for the servo to reach the position 
                  } 

               }//END IF-ELSE
            }//END CODE
`

Product

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13281908_10208508188798117_33853574_n.jpg?raw=true)

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13275759_10208508234399257_1200027111_n.jpg?raw=true)

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13288882_10208508233039223_833611596_n.jpg?raw=true)


**Drunk**

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13293268_10208513986663060_963869362_n.jpg?raw=true)

If you're drunk, an LED lights up signaling that you're too drunk to drink.

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13282059_10208514025624034_560012945_n.jpg?raw=true)

A servo motor also moves a stopper in the way of the bottle opener, stopping any bottles from going inside.

**Not Drunk**

If you're not drunk, the LED does not light up.

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13292787_10208513986143047_1959906062_n.jpg?raw=true)

The servo motor also doesn't put the stopper in the way of the bottle opener, allowing my Stella Artois to go inside.

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13278185_10208514027224074_1197955710_n.jpg)

And it's open!  Time to enjoy a nice drink.

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13288905_10208514031424179_2096557339_n.jpg?raw=true)