## Description
Returns the number of bytes currently in the I2C recieving buffer and clears the buffer
## Return
uint8_t
## Syntax
```C
pal_i2c_interface_receive_bytes(interface, data)
```
## Parameters

| Name | Data Type | Description |
|:---|:---|:---|
|interface|pal_i2c_interface_t|I2C interface as defined in pcf_device.h|
|data|unit8_t*|Array to which I2C data is moved|
## Example
```C
pal_i2c_interface_receive_bytes(&PCFDevice.interfaces.external_i2c, &external_rx_bytes)
```