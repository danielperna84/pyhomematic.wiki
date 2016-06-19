# Device support
In general, all devices paired to the CCU will be resolved to instances of the devicetypes.generic.HMGeneric-Class. This class may be subclassed to add further device-specific functionality to the device object.

**The following information is outdated since version 0.1.3. Yet it partially is still valid and useful to get some understanding about the devices.**

## HMDevice
### Properties
* ADDRESS (read) [str()]
* PARENT (read) [str()]
* TYPE (read) [str()]
* PARAMSETS (read) [list()]
* RSSI_DEVICE (read) [int()]
* NAME (read/write) [str()]
* UNREACH (read) [bool()]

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

## Thermostat (Thermostat)
__Device IDs:__ HM-CC-RT-DN, HM-CC-RT-DN-BOM
### Properties / Methods
* actual_temperature (read) [float()]
* set_temperature (read/write) [float()]
* turnoff() (write)
* mode (read/write) ['AUTO_MODE', 'MANU_MODE', 'PARTY_MODE', 'BOOST_MODE']
* automode() (read/write)
* manumode() (read/write)
* partymode() (read/write)
* boostmode() (read/write)
* battery_state (read)

## MAX! Thermostat (MAXThermostat)
__Device IDs:__ BC-RT-TRX-CyG, BC-RT-TRX-CyG-2, BC-RT-TRX-CyG-3, BC-RT-TRX-CyG-4
### Properties / Methods
* actual_temperature (read) [float()]
* set_temperature (read/write) [float()]
* turnoff() (write)
* mode (read/write) ['AUTO_MODE', 'MANU_MODE', 'PARTY_MODE', 'BOOST_MODE']
* automode() (read/write)
* manumode() (read/write)
* partymode() (read/write)
* boostmode() (read/write)
* battery_state (read)

## Open/Closed sensor (ShutterContact)
__Device IDs:__ HM-Sec-SC, HM-Sec-SC-2, ZEL STG RM FFK
### Properties
* sabotage (read) [bool()]
* low_batt (read) [bool()]
* is_open (read) [bool()]
* is_closed (read) [bool()]
* state (read) ["closed" || "open"]

## Switch (Switch)
__Device IDs:__ HM-LC-Sw1-Pl, HM-LC-Sw1-Pl-2, HM-LC-Sw1-SM, HM-LC-Sw2-SM, HM-LC-Sw4-SM, HM-LC-Sw4-PCB, HM-LC-Sw4-WM, HM-LC-Sw1-FM, 263 130, HM-LC-Sw2-FM, HM-LC-Sw1-PB-FM, HM-LC-Sw2-PB-FM, HM-LC-Sw4-DR, HM-LC-Sw2-DR, ZEL STG RM FZS, ZEL STG RM FZS-2, HM-LC-SwX
### Properties / Methods
* is_on (read) [bool()]
* is_off (read) [bool()]
* state (read,write) [bool()]
* on() (write)
* off() (write)

## Powermeter-Switch (Switch, SwitchPowermeter)
__Device IDs:__ HM-ES-PMSw1-Pl, HM-ES-PMSw1-Pl-DN-R1, HM-ES-PMSw1-Pl-DN-R2, HM-ES-PMSw1-Pl-DN-R3, HM-ES-PMSw1-Pl-DN-R4, HM-ES-PMSw1-Pl-DN-R5, HM-ES-PMSw1-DR, HM-ES-PMSw1-SM, HM-ES-PMSwX  
### Properties / Methods (excluding the ones inherited from HMSwitch)
* boot() (read) [bool()]  
* current (read) [float()]  
* energy_counter (read) [float()]  
* frequency (read) [float()]  
* power (read) [float()]  
* set_ontime() (write) [float()]  
* voltage (read) [float()]  

## Dimmer (Dimmer)
__Device IDs:__ HM-LC-Dim1L-Pl, HM-LC-Dim1L-CV, HM-LC-Dim1L-Pl-3, HM-LC-Dim1L-CV-2
### Properties / Methods
* level (read/write) [float()]
* on() (write)
* off() (write)

## Rollershutter (Blind)
__Device IDs:__ HM-LC-Bl1-SM, HM-LC-Bl1-FM, HM-LC-Bl1-PB-FM, ZEL STG RM FEP 230V, 263 146, HM-LC-BlX
### Properties / Methods
* level (read/write) [float()]
* move_up() (write)
* move_down() (write)
* stop() (write)
* working (read)