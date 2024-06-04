## Syntax
```C
pal_gpio_interface_initInterface(*interface, pinNumber, direction, mode, activePolarity, *ancestryVerbose)
```
## Return
Void
## Parameters

| Name | Data Type | Description |
|:---|:---|:---|
|interface|pal_gpio_interface_t|GPIO interface as defined in pcf_device.h|
|pinNumber|pal_platform_pin_number_t|MCU pin allocation|
|direction|pal_gpio_interface_direction_t|GPIO direction i.e. input/output|
|mode|pal_gpio_interface_mode_t|GPIO mode e.g. input open drain|
|activePolarity|pal_gpio_interface_active_polarity_t| GPIO polarity i.e active high/ active low|
|ancestryVerbose|char|Verbose naming|

## Example
```C
pal_gpio_interface_initInterface(&PCFDevice.interfaces.GPIOSVDD3Enable, PAL_PIC32MM0256GPM048_I_PT_PORT_C_PIN_0, PAL_GPIO_INTERFACE_DIRECTION_OUTPUT, PAL_GPIO_INTERFACE_MODE_OUTPUT_PUSH_PULL, PAL_GPIO_INTERFACE_ACTIVE_POLARITY_LOW, NULL);
```