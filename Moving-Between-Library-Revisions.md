### Moving Between Library Revisions Instructions

The following page outlines the changes between library revisions and the impact these will have on application code. The changes between library revisions will largely be very minor. The earlier library revision changes have greater impact due to the imaturity of the PCF library.

### Generic Changes
When moving to a newer library revision. Getting the correct/latest from GitHub will result in the different folder naming. The symbolic link shall need to be updated to link the correct revision of the library for the requirements of the change.

### Moving between V0-V1

> [!IMPORTANT] 
> Configuration Flag added to the Optical Trackball object. Must be set to true else update functionality shall not run. 'Optical Trackball Object'.configured. (e.g. ```c PCFDevice.objects.opticalTrackball.configured```).

> [!TIP]
> Suggestion is for this to be completed within the ```pcf_device_configure()``` function that is called once on start up as this only has to happen once during runtime (unless the trackball object is reconfigured for any reason).

- Host controller object added for communication with multi host devices and USB cleaner interface

    - Within pcf_device_configure where ```mol_optical_trackball_configure_sensor(&PCFDevice.objects.optical_trackball, &PCFDevice.interfaces.USB0Device);``` is called should now be PCFDevice.objects.optical_trackball.configured = ```mol_optical_trackball_configure_sensor(&PCFDevice.objects.optical_trackball, &PCFDevice.interfaces.USB0Device);``` - This shall be called within the if statement validating the product IDs within the sensor(s). This flag should not be set should this check fail.

    - USB Devices should no longer call the pal layer for the pic32. There is now a USB Host controller object and also a generic host controller object as well. These should be objects within the PCFDevice structure within the communications section ```(hcl_usb_controller_t & hcl_host_controller_t)```, and these should be configured within the pcf_device_init function. ```hcl_usb_controller_init(controller_object, usb_interface/device, buffer_size, max_counts (works for both +/-), verbose) && hcl_host_controller_init(host_controller_object, controller_object, controller_type (host_cntrl_type_t), verbose)``` - The host controller supports USB and Quad currently, Quad devices should add in a Host controller and update the application layer to run that as host. Not totally required as not a multi host devices.

    - Should applications require ballistics and this is currently done in the application layer. The trackball object now handles this. Trackball init, now requires the ballistics object to be passed in, trackball update now requires a boolean value for the enable of the ballistics (interface should be null/enable should be false for applications that do not require ballistics). The trackball object now handles everything regarding this, so update returns values that are processed fully and ready to be passed to the host. The application layer just needs to connect the dots.

### Moving between V1-V2

- Timer has now been added to the trackball object

- There is now a timer applied to the top level trackball object. The inline timer needs to be removed from the application layer. A timer needs to be selected (Hardware timer) e.g. TIMER_ONE init and the delay must be passed to the function in ms.

> [!IMPORTANT]
The application layer then needs to have an if statement calling `mol_trackball_has_timer_elapsed()` and passing the trackball as a parameter. If this is true then the sensor is to be polled and the host is to then be updated.

> [!IMPORTANT]
> Post update of the host layer `mol_trackball_clear_timer_flag()` needs to be called to clear the flag within the trackball object.