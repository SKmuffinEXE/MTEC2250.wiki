Code Plan for Automatic Beer Opener/Breathalyzer.

Components:

Arduino Nano

LED/LCD Screen <br>
Alcohol Gas Sensor<br>
Switch<br>
Button<br>
Servo Motor

The way my mechanism will work is you flip a switch and it’ll turn on the mechanism which will lock the magnets in place from opening bottle.  There will be a boolean waiting for the breath sensor to wait for it to be used, where it’ll unlock the device.  However, if the sensor gets an input higher than a number, it’ll keep the device locked.

This will be done through a boolean, once again, as well as an if statement.  As for the locking mechanism, a servo motor will be used to lock the magnets in place unless the sensor not only detects breath, but also gets a lower value than what the if statement has.

Otherwise, the device will always open bottles if it’s off, which allows the user to still be able to go crazy drinking bottles if he/she knows that they won’t be driving anytime soon, reducing the chance of car related incidents.