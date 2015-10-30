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
  * _r1_ is the duration in microseconds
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
**`st_sleep`:**
* Wait for _r0_ microseconds
* Inputs:
  * _r0_ is the number of microseconds to sleep
* Registers not conserved: _r0_, _r1_, _r2_

**`st_get_timestamp`:**
* Get the current timestamp (from ST_CS) and put it in r0 and r1
* Inputs: none
* Outputs: timestamp in r0 and r1
* Registers not conserved: _r0_, _r1_

## Status: Planned