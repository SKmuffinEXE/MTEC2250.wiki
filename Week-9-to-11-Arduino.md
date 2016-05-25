![Code](https://github.com/SKmuffinEXE/MTEC2250/blob/master/12939207_10208134920306638_104130624_n.jpg?raw=true)

![arduino Result 1](https://github.com/SKmuffinEXE/MTEC2250/blob/master/12959312_10208134920786650_476860512_o.jpg?raw=true)

![arduino result 2](https://github.com/SKmuffinEXE/MTEC2250/blob/master/12970562_10208134920626646_2042284390_o.jpg?raw=true)



>  const int ledPin = 13;
            const int ledPin2 = 12;
            const int switchPin = 2;
            int switchRead = 0;
            boolean pressing = false;
            int counter = 0;

            void setup() {
            // put your setup code here, to run once:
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
               pressing = true;
            }

            if (switchRead == 0 && pressing == true) {
               pressing = false;
               counter++;
               Serial.println(counter);
            }

            if (counter == 1) {
               digitalWrite(ledPin, HIGH);
               digitalWrite(ledPin2, LOW);
            } else if (counter == 2) {
               digitalWrite(ledPin, LOW);
               digitalWrite(ledPin2, HIGH);
            } else {
               counter = 0;
               digitalWrite(ledPin, LOW);
               digitalWrite(ledPin2, LOW);
               }//END IF-ELSE
            }//END CODE

![Result](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13274959_10208507766547561_552531316_o.jpg?raw=true)