Many projects use standalone unit tests for code verification. Because pymata_aio is so heavily hardware dependent, we tested with Arduino boards configured with hardware devices. Code coverage was applied while running the tests to verify that as much code as possible was exercised. The tests used are located in the [_**test**_](https://github.com/MrYsLab/pymata-aio/tree/master/test) directory of the Github distribution.

Hardware Used:

[CodeShield Board](http://codeshield.diyode.com/):
* Tested: 
     * analog and digital inputs and outputs including PWM.
     * servos.
     * rotary encoder (FirmataPlus feature).
     * piezo tone generation (FirmataPlus feature).

Standalone Devices:
* Tested:
     * i2c read with the [Sparkfun TMP-102](https://www.sparkfun.com/products/11931)
     * i2c write with the [Adafruit 8x8 Bicolor LED Display](https://www.adafruit.com/products/902)
     * [HC-SR04 Sonar Device](http://www.amazon.com/gp/product/B0089VA3AY?psc=1&redirect=true&ref_=oh_aui_detailpage_o06_s00) (FirmataPlus Feature)
     * [Stepper Motors](http://www.amazon.com/gp/product/B00JB22IQC? psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00) (FirmataPlus Feature)
    
     
