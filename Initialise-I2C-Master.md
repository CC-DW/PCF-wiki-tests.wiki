## Description
Initialises an I2C interface in MCU master mode.
## Return
Void
## Syntax
```C
pal_i2c_interface_initInterface(*interface, index, *ancestryVerbose)
```
## Parameters

| Name | Data Type | Description |
|:---|:---|:---|
|interface|pal_i2c_interface_t|I2C interface as defined in pcf_device.h|
|index|pal_i2c_interface_index_t|MCU I2C interface index|
|ancestryVerbose|char|Verbose naming|
## Return

## Example
```C
pal_i2c_interface_initInterface(&PCFDevice.interfaces.I2CBusEEPROM, PAL_I2C_INTERFACE_I2C2, NULL)
```