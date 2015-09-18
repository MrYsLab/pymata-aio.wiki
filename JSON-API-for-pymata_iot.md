| Method                    | JSON Parameters to pymata_iot | JSON Return Paramaters |                           
| ------------------------- |:-------------------  | ------------------------------- |
| analog_read               | [ANALOG_PIN]         |  [PIN, ANALOG_DATA_VALUE] |                                 
| analog_write              | [PIN, WRITE_VALUE] | No Return Message |
| digital_read              | [PIN] | [PIN, DIGITAL_DATA_VALUE]
| digital_write             | [PIN, DIGITAL_DATA_VALUE] | No Return Message |
| disable_analog_reporting  | [PIN] | No Return Message |
| disable_digital_reporting | [PIN] | No Return Message |
| enable_analog_reporting   | [PIN] | [PIN, ANALOG_DATA_VALUE] |
| enable_digital_reporting  | [PIN] | [PIN, DIGITAL_DATA_VALUE] |
| encoder_config            | [PIN_A, PIN_B] | [ENCODER_DATA] |
| encoder_read              | [PIN_A] | [PIN_A, ENCODER_VALUE] |
| get_analog_latch_data     | [ANALOG_PIN] | [ANALOG_PIN, LATCHED_STATE, THRESHOLD_TYPE,THRESHOLD_TARGET, DATA_VALUE, TIME_STAMP ]
| get_analog_map            |
| get_capability_report     |