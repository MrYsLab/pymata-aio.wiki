If you have enabled one or more analog inputs and wish to display the data periodically within a forever loop, the data reported may appear to be lagging behind the actual data changes. This behavior has only been seen when running Windows and is not exhibited when using Linux or Mac, so it is my belief that the problem lies within Windows. To workaround this issue, you may need to change the sampling interval of your Arduino, or disabling analog monitoring while waiting and re-enabling to retrieve the latest values.

NOTE: This behavior is not exhibited when running either [pytmata_iot](https://github.com/MrYsLab/pymata-aio/wiki/pymata_iot-Usage-Notes) or [s2aio](https://github.com/MrYsLab/s2aio/wiki) with Windows. No lagging is exhibited when using these applications.

The first example illustrates how to modify the sampling interval, and the second example shows how to disable analog monitoring while in the wait loop.

NOTE: To monitor the data changes, it is always preferable to specify a callback function when setting the pin mode and not use a polling method to monitor the changes.


Example 1.
```
from pymata_aio.pymata3 import PyMata3
from pymata_aio.constants import Constants

'''
This example illustrates modifying the Arduino sample time
'''

value = {}

def my_callback(data):
    global value
    pin = data[0]
    value[pin] = (data[1])


board = PyMata3(5)

# the sampling interval is being set to 100 ms here.
# the default is 17 ms.
board.set_sampling_interval(100)

# potentiometer
board.set_pin_mode(2, Constants.ANALOG, my_callback)

# light sensor
board.set_pin_mode(5, Constants.ANALOG, my_callback)

# push button switch
board.set_pin_mode(12, Constants.INPUT, my_callback)

# slide switch
board.set_pin_mode(13, Constants.INPUT, my_callback)

while True:
    print(value)
    board.sleep(0.5)
```

Example 2
```
from pymata_aio.pymata3 import PyMata3
from pymata_aio.constants import Constants

'''
This example illustrates disabling analog input while
waiting in a sleep loop.

When the sleep expires, analog pin reporting is re-enabled, and the
data is retrieved and printed.
'''

value = {}


def my_callback(data):
    global value
    pin = data[0]
    value[pin] = (data[1])


board = PyMata3(5)

# potentiometer
board.set_pin_mode(2, Constants.ANALOG, my_callback)

# light sensor
board.set_pin_mode(5, Constants.ANALOG, my_callback)

# push button switch
board.set_pin_mode(12, Constants.INPUT, my_callback)

# slide switch
board.set_pin_mode(13, Constants.INPUT, my_callback)

while True:
    # disable reporting during the sleep
    board.disable_analog_reporting(2)
    board.disable_analog_reporting(5)
    board.sleep(0.5)

    # re-enable reporting and read the current value
    board.enable_analog_reporting(2)
    board.enable_analog_reporting(5)
    print(value)
```
