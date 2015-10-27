General information:
* r0 and r1 are outputs
* r0 .. r3 are arguments
* r4 .. r12 are preserved

## Status: Completed

### gpio_set_function:
* Select function for a GPIO pin
* Inputs:
  * _r0_ is the pin number
  * _r1_ is the function (either `GPIO_IN` or `GPIO_OUT`)
* Outputs: none

### gpio_output:
* Toggle a pin's output
* Inputs:
  * _r0_ is the pin number
  * _r1_ is the state (1:set, 0:clr)
* Outputs: none

## Status: Planned
