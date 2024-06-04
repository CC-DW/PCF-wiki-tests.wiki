## Description
Initialises an I2C interface in MCU slave mode.
## Return
Void
## Syntax
```C
pal_i2c_interface_initInterfaceSlave( *interface, index, slaveAddress, *ancestryVerbose)
```
## Parameters

| Name | Data Type | Description |
|:---|:---|:---|
|interface|pal_i2c_interface_t|I2C interface as defined in pcf_device.h|
|index|pal_i2c_interface_index_t|MCU I2C interface index|
|slaveAddress|uint8_t|MCU I2C slave address|
|ancestryVerbose|char|Verbose naming|

## Example
```C
pal_i2c_interface_initInterfaceSlave(&PCFDevice.interfaces.external_i2c, PAL_I2C_INTERFACE_I2C3, 0x0F, NULL)
```