### Setup
Since pyhomematic relies on a XML-RPC server to handle communiation, certain options should be specified to get everything up an running. Others are fully optional. Every option has a default value though, so given a certain setup, no options have to be provided at all. Omitting an option will result in the default value being used.  
Here is an overview of the available options to use when invoking the server-object:

**local**  
_Default:_ "127.0.0.1"  
Specifies the IP on which the local XML-RPC server will be listening. This IP has to be accessible from the CCU. If you are using Homegear and plan to run pyhomematic on the same machine, you can leave the default value.

**localport**  
_Default:_ 7080  
Specifies the port on which the XML-RPC server will be listening. Make sure this port does not conflict with any other service running on the machine.

**remote**  
_Default:_ "127.0.0.1"  
This is the IP address where the CCU can be reached. If you are using Homegear and plan to run pyhomematic on the same machine, you can leave the default value.

**remoteport**  
_Default:_ 2001  
2001 is the port the CCU be default is configured to listen for incoming XML-RPC connections. If for some reason this does not apply for your setup, you can change this here.

**devicefile**  
_Default:_ False  
When starting pyhomematic it exchanges information about known devices with the CCU. This process may take a while to complete. To speed up the creation of device-objects within pyhomematic, you can specify a file to which known devices will be saved.

**interface_id**  
_Default:_ "pyhomematic"  
To distinguish between recipients of events sent via XML-RPC by the CCU, you can provide a name. This would be needed if you were using multiple pyhomematic-servers that receive events. A recommended value would be the name of the application using pyhomematic.

**autostart**  
_Default:_ False  
You can enable or disable automatic starting of the XML-RPC server pyhomematic provides. It is recommended to be set to True. Otherwise you have to manually start the server by invoking its start()-method.

**eventcallback**  
_Default:_ False  
To react on events the CCU transmits to pyhomematic, you can provide a callback function which will be executed on **every** event. Its signature should be `def func(interface_id, address, value_key, value)`. Please note, that it is also possible to add callback functions for specific devices. This can be seen in [example.py](https://github.com/danielperna84/pyhomematic/blob/master/example.py).

**systemcallback**  
_Default:_ False  
The CCU makes certain XML-RPC requests to pyhomematic to notify about certain conditions (paired device removed etc.). If you need to react on such events, you can pass a callback funtion to accomplish this. See [example.py](https://github.com/danielperna84/pyhomematic/blob/master/example.py) or the usage section for an example on this. The signature of the callback should be `def func(funcname, *args)`.  
The following systemcallbacks are currently implemented:  
* **createDeviceObjects**
* **error** (positional arguments: interface_id, errorcode, msg)
* **listDevices** (positional arguments: interface_id)
* **newDevices** (positional arguments: interface_id, dev_descriptions)
* **deleteDevices** (positional arguments: interface_id, addresses)
* **updateDevice** (positional arguments: interface_id, address, hint)
* **replaceDevice** (positional arguments: interface_id, oldDeviceAddress, newDeviceAddress)
* **readdedDevice** (positional arguments: interface_id, addresses)

**resolvenames**  
_Default:_ False  
When using a CCU, you can install a XML-API Plug-In. It enables you to assign names to devices. These can be resolved by pyhomematic by setting this option to ```xml```.  
Alternatively you can assign names using the HM-Konfigurator software, which saves the name in the devices metadata. These will be resolved as well. Finally, when providing credentials (see options below), names can be resolved from the CCU via JSON-RPC.
Valid values for this parameter are:
* ```metadata```
* ```xml```
* ```json```

**rpcusername**  
_Default:_ Admin  
Username used to authenticate against the JSON-RPC of the CCU.

**rpcpassword**  
_Default:_ ''  
Password used to authenticate against the JSON-RPC of the CCU.

**resolveparamsets**  
_Default:_ False  
Whether or not to pull devices paramsets while initializing. Enabeling it allows you to parse the paramsets and do some magic with the data. Startup performance will be affected by this dramatically.