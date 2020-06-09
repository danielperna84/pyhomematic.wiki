To add support for new devices, this project relies on the help of contributors. Even though often times device support can be added just by looking at the parameter of a device, it makes a lot of sense to test the modifications in pyhomematics code to verify that it is actually working.

To make this process easier for new contributors, you can download an OVA file that contains a Virtual Linux Machine with pre-installed Home Assistant (version 0.108) and the HASS-Configurator for easy access to the files on the filesystem. You can download the OVA __[HERE](https://drive.google.com/file/d/1vhDToB2LrUIDYYr5cxDONjSxjL1769dM/view?usp=sharing)__.  
OVA files usually work fine in VMware. However, this image has been created with [VirtualBox](https://www.virtualbox.org/), which is a free Virtualization Hypervisor. Import the OVA via _File_ -> _Import appliance_, tweak the settings (network adapter etc.), and shortly after you should be ready to boot up the VM.

Once the VM has started, you can login as `root` or `user`. Both users have the password `1234`. Use the command `ip addr show` to get information about what IP address the VM has received. For this to work it iss assumed that the network adapter is set up in bridge mode and a DHCP server is running within your network. If everything went well the command above should include an IP address from within your network like `192.168.x.y`.  

There are three services installed and active by default:
1. Home Assistant on port `8123`
2. HASS-Configurator on port `3218`
3. SSH on port `22` (login only possible with the user `user`)

Hence you should get to the Home Assistant UI by heading your browser to `http://192.168.x.y:8123`, and the HASS-Configurator at `http://192.168.x.y:3218`.  
If you are logged in as `user`, you can either work with `sudo` to perform administrative tasks, or switch to `root` with the command `su - root`.

### Configurating Home Assistant
Use the HASS-Configurator to navigate to `/home/homeassistant/.homeassistant`. There you'll find the `configuration.yaml` you are already familiar with. On this VM it is already prepared with an out-commented configuration for HomeMatic. Modify it to match your setup. The `pydevccu` section is intended for testing with the included [virtual CCU](https://github.com/danielperna84/pydevccu), which you can start by executing the script `/home/user/devccu.py`. Because of this you will see _dead_ HomeMatic devices in Home Assistant with entity IDs starting with `VCU0...`. These can be ignored.

### Working with pyhomematic
You will find the source code of pyhomematic within the folder `/srv/homeassistant/lib/python3.7/site-packages/pyhomematic` on the VM. The folder structure will pretty much match what you see in this repository. You can modify the files to add support for your devices. The device-specific code can be found in the subfolder [devicetypes](https://github.com/danielperna84/pyhomematic/tree/master/pyhomematic/devicetypes). Once you have gathered the Param-Sets of an unsupported device using [this](https://github.com/danielperna84/pydevccu/blob/master/pydevccu/get_device_data.py) script, look if there is a similar supported device. If so, you may just have to adjust some channels of the relevant device-class. If not, copy and rename a device-class that is fairly similar and modify it until it represents the physical device as good as possible.

Once you are done, restart Home Assistant to let it make use of your changes. If you also have to modify the Home Assistant part of the HomeMatic integration, you will find those files in `/srv/homeassistant/lib/python3.7/site-packages/homeassistant/components/homematic`. If a new device-class has been introduced, you' have to add it in the relevant category [here](https://github.com/home-assistant/core/blob/1169ac568b9fdb87fbb30ead83fe441d5d3cef4f/homeassistant/components/homematic/const.py#L42).

### Updating the VM
As the image above won't be updated for a while, you can follow [these](https://www.home-assistant.io/docs/installation/raspberry-pi/#updating) instructions to keep Home Assistant up to date if required.