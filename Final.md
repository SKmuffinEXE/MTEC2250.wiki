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

    int pos = 0;    // variable to store the servo position 
    int button = 2;  // The button will be on Pin 7 

    void setup() 
    { 
    myservo.attach(9);  // attaches the servo on pin 9 to the servo object
    pinMode(pos, OUTPUT);
    pinMode(button, INPUT); 
    digitalWrite (button, LOW);
    } 

    void loop() 
    { 
  
    if (digitalRead(button) == LOW)
    
        for(pos = 0; pos < 90; pos += 90)  // goes from 0 degrees to 90 degrees 
          {                                  // in steps of  degree 
            myservo.write(pos);              // tell servo to go to position in variable 'pos' 
           } 
    if (digitalRead(button) == HIGH) 
      
        for(pos = 90; pos>=90; pos-=90)     // goes from 90 degrees to 0 degrees 
          {                                
             myservo.write(pos);              // tell servo to go to position in variable 'pos' 
             delay(50);                             // waits 50ms for the servo to reach the position 
          }
  
    }
`

Product

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13281908_10208508188798117_33853574_n.jpg?raw=true)

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13275759_10208508234399257_1200027111_n.jpg?raw=true)

![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13288882_10208508233039223_833611596_n.jpg?raw=true)