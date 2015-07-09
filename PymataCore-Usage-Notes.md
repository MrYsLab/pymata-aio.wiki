


from pymata_aio.pymata_core import PymataCore
from pymata_aio.constants import Constants

import asyncio

# set digital pin 6 as a PWM output and set its output value to 128

@asyncio.coroutine
def pin_6_pwm_128(board):
    # set the pin mode
    yield from board.set_pin_mode(6, Constants.PWM)

    # set the pin to 128
    yield from board.analog_write(6, 128)

    # let the led stay lit for 3 seconds
    yield from asyncio.sleep(3)

    # shutdown
    yield from board.shutdown()


# create a PyMataCore instance and complete the initialization with a call to start()
board = PymataCore()
board.start()

# get the loop, and execute pin6_pwm_128
loop = asyncio.get_event_loop()
loop.run_until_complete(pin_6_pwm_128(board))
