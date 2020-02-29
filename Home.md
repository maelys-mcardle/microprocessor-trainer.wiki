Welcome to the microprocessor-trainer wiki!

TODO:
* Instruction/Banks/Labels to unsigned shorts
* Replace get_parameter_type with is_parameter_type()
* Create has_period() function for is_float
* Add %, RND with a BANK2 to define top boundary, BANK1 to store result, LOG with root in BANK1, base in BANK2, answer in BANK1 / nth root.
* Make instruction codes an enum 
* Remove instruction info from program memory; load it on every call (memory expensive, cpu cheap)
* Create bank if get Bank doesn't exist.