When using the pymata3 API and wish to include a sleep in your application, use the pymata3 sleep method instead of time.sleep().

If your code calls a blocking method or function, you may need to convert that code to an asyncio future.
Look at the [source code for the read method](https://mryslab.github.io/pymata-aio/documentation/html/pymata_aio.pymata_serial.PymataSerial-class.html) of pymata_serial to see how to create a non-blocking future from a blocking call.

Examples:
* [Setting digital pin 6 to PWM mode and setting its value to 128](https://github.com/MrYsLab/pymata-aio/blob/master/examples/3_sample.py)

* [Controlling a Servo](https://github.com/MrYsLab/pymata-aio/blob/master/test/servo.py) 
[Click here](https://gist.github.com/MrYsLab/8b735813e413bf62b455) to see an example of setting a pin for PWM mode and then setting its output value to 128.

