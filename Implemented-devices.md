# Device support
In general, all devices paired to the CCU will be resolved to instances of the _devices.HMDevice-Class. This class may be subclassed to add further device-specific functionality to the device object.

## HMDevice
### Properties
* ADDRESS (read)
* PARENT (read)
* TYPE (read)
* PARAMSETS (read)
* RSSI_DEVICE (read)
* NAME (read/write)
* UNREACH (read)

### Methods
 
**getParamsetDescription(paramset)**  
Descriptions for paramsets are available to determine what can be don with the device.  

**updateParamset(paramset)**  
Devices should not update their own paramsets. They rely on the state of the server. Hence we pull the specified paramset.  

**updateParamsets()**  
Devices should update their own paramsets. They rely on the state of the server. Hence we pull all paramsets.  

**putParamset(paramset, data = {})**  
Some devices act upon changes to paramsets.
A "putted" paramset must not contain all keys available in the specified paramset, just the ones which are writable and  should be changed.  

**setValue(key, value)**  
Some devices allow to directly set values to perform a specific task.  

**getValue(key)**  
Some devices allow to directly get values for specific parameters.  

**setEventCallback(callback, bequeath = True)**  
Set additional event callbacks for the device.  
Set the callback for specific channels or use the device itself and let it bequeath the callback to all of its children.  
Signature for callback-functions: foo(address, interface_id, key, value).

***

## Implemented devices

The following devices have been implemented to provide easier usability. This list may grow as contributers implement devices they are able to test. Please note, that there are devices from different manufacturers with different IDs, but are 100% compatible. We will list all IDs we know for implemented devices, but don't guarantee any completeness.  
We will also implement devices we don't own by specification. In that case they may not work as planned. If you encounter a failed implementation, please create an Issue, or better: fix it and create a pull request so we can merge it into the project.