When using the pymata3 API and wish to include a sleep in your application, use the pymata3 sleep method instead of time.sleep().

If your code calls a blocking method or function, you may need to convert that code to an asyncio future.
Look at the [source code for the read method](https://mryslab.github.io/pymata-aio/documentation/html/pymata_aio.pymata_serial.PymataSerial-class.html) of pymata_serial to see how to create a non-blocking future from a blocking call.

Examples:
* [Setting digital pin 6 to PWM mode and setting its value to 128](https://github.com/MrYsLab/pymata-aio/blob/master/examples/3_sample.py)

* [Controlling a Servo](https://github.com/MrYsLab/pymata-aio/blob/master/test/servo.py) 

* [A port of the Sparkun MMA8452Q Accelerometer i2c library.] (https://github.com/MrYsLab/pymata-aio/blob/master/examples/mma8452q.py) Requires the use of FirmataPlus.

* [Controlling a Stepper Motor](https://github.com/MrYsLab/pymata-aio/blob/master/test/stepper.py) Requires the use of FirmataPlus.

* [Controlling SR-04 Sonar Distance Device](https://github.com/MrYsLab/pymata-aio/blob/master/test/ping.py) Requires the use of FirmataPlus.

* [Creating a tone with a Piezo device](https://github.com/MrYsLab/pymata-aio/blob/master/test/tone_test.py) Requires the use of FirmataPlus.
