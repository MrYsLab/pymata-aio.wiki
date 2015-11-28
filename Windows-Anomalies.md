If you have enabled one or more analog inputs and the data reported seems to be lagging behind the actual data changes, you may need to change sampling interval of your Arduino.

To do so, call the API method, set_sampling_interval after instantiating pymata3 or pymata_core.

For 2 enabled analog pins, a sampling interval of 30 ms was appropriate in my tests. If 5 analog inputs are enabled, changing the sampling rate to 100 ms was the correct value. You may need to experiment with these values.

To monitor the data changes, it is preferable to specify a callback function when setting the pin mode and not use a polling method to monitor the changes.