When using the pymata3 API and wish to include a sleep in your application, use the pymata3 sleep method instead of time.sleep().

If your code calls a blocking method or function, you may need to convert that code to an asyncio future.
Look at

[Click here](https://gist.github.com/MrYsLab/8b735813e413bf62b455) to see an example of setting a pin for PWM mode and then setting its output value to 128..