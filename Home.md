Welcome to the microprocessor-trainer wiki!

TODO:
* Instruction/Banks/Labels to unsigned shorts
* Replace get_parameter_type with is_parameter_type()
* Create has_period() function for is_float
* Create devices.c/devices.h
* Assign string is missing end \0.
* Add %, RND with a BANK2 to define top boundary, BANK1 to store result, LOG with root in BANK1, base in BANK2, answer in BANK1 / nth root.
* Split print () function into two: one for interpreter messages that aren't debug/error (info()), one for the output of the program defined by device.
* Add VER instruction to identify what version of snowflake code is used
* Remove instruction info from program memory; load it on every call (memory expensive, cpu cheap)