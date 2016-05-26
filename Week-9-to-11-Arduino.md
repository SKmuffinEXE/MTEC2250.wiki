![](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13285645_10208513967902591_1558033429_n.jpg?raw=true)


![Code](https://github.com/SKmuffinEXE/MTEC2250/blob/master/12939207_10208134920306638_104130624_n.jpg?raw=true)

![arduino Result 1](https://github.com/SKmuffinEXE/MTEC2250/blob/master/12959312_10208134920786650_476860512_o.jpg?raw=true)

![arduino result 2](https://github.com/SKmuffinEXE/MTEC2250/blob/master/12970562_10208134920626646_2042284390_o.jpg?raw=true)


            const int ledPin = 13;
            const int switchPin = 2;
            int switchRead = 0;

            void setup() {
            // put your setup code here, to run once:
               pinMode(ledPin, OUTPUT);
               pinMode(switchPin, INPUT);
               Serial.begin(9600);                    //Serial read will begin at 9600 BAUD
            }

            void loop() {
            // put your main code here, to run repeatedly:
            //digitalWrite(ledPin, HIGH);            //Begin with the LED ON automatically
               switchRead = digitalRead(switchPin);  
               Serial.println(switchRead);           //This prints on the results Serial Monitor

               if (switchRead == 1) {
               digitalWrite(ledPin, HIGH);           //LED will turn ON when button is pushed down

               }//END 1st IF
               if (switchRead == 0) {
               digitalWrite(ledPin, LOW);           //LED will turn OFF when button is released

               }//END 2nd IF
             }//END CODE

![Result](https://github.com/SKmuffinEXE/MTEC2250/blob/master/13274959_10208507766547561_552531316_o.jpg?raw=true)