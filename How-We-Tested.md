Many projects use standalone unit tests for code verification. Because pymata_aio is so heavily hardware dependent, we tested with Arduino boards configured with hardware devices. Code coverage was applied while running the tests to verify that as much code as possible was exercised.

Hardware Used:

[CodeShield Board](http://codeshield.diyode.com/):
* Tested: 
     * analog and digital inputs and outputs including PWM.
     * servos.
     * rotary encoder (FirmataPlus feature).
     * piezo tone generation (FirmataPlus feature).
     
