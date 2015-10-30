General information:
* r0 and r1 are outputs
* r0 .. r3 are arguments
* r4 .. r12 are preserved

## Status: Completed

### GPIO
**`gpio_blink`:**
* Blink a pin for a given duration
* Inputs:
  * _r0_ is the pin number
  * _r1_ is the duration (will be in useconds once `sleep` is done properly)
* Outputs: none
* Registers not conserved: _r0_, _r1_, _r2_, _r3_

**`gpio_output`:**
* Toggle a pin's output
* Inputs:
  * _r0_ is the pin number
  * _r1_ is the state (1:set, 0:clr)
* Outputs: none
* Registers not conserved: _r0_, _r1_, _r2_

**`gpio_set_function`:**
* Select function for a GPIO pin
* Inputs:
  * _r0_ is the pin number
  * _r1_ is the function (either `GPIO_IN` or `GPIO_OUT`)
* Outputs: none
* Registers not conserved: _r0_, _r1_, _r2_, _r3_

### System Timer
**`sleep`:**
* Wait for a bit.
* Inputs:
  * _r0_ is the number to count down from (TODO: change this to seconds)

**`st_get_timestamp`:**
* Get the current timestamp (from ST_CS) and put it in r0 and r1
* Inputs: none
* Outputs: timestamp in r0 and r1
* Registers not conserved: _r0_, _r1_

## Status: Planned
* A better sleep function that sleeps for *n* microseconds