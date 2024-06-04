## Description
Returns the number of bytes currently in the I2C recieving buffer.
## Return
uint8_t
## Syntax
```C
pal_i2c_interface_num_of_received_bytes(interface)
```
## Parameters

| Name | Data Type | Description |
|:---|:---|:---|
|interface|pal_i2c_interface_t|I2C interface as defined in pcf_device.h|
## Return

## Example
```C
pal_i2c_interface_num_of_received_bytes(&PCFDevice.interfaces.external_i2c)
```