## Status: Completed

### gpio_baseaddress:
* Puts GPIO_BASE in r0

## Status: Planned

### gpio_setmode:
* Sets the mode for a GPIO pin
* Inputs:
  * r0 is the pin number
  * r1 is the mode (either GPIO_IN or GPIO_OUT)
* Outputs: none