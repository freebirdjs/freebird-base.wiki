<a name="WHAT"></a>
<br />
## What is freebird-base?

**freebird-base** provides three base classes used by [freebird](https://github.com/freebirdjs/freebird) IoT framework. These classes are abstractions of the network controller, network device, and real appliance, respectively.  
  
| Class Description                                                                                                     | Example                                                                               |
|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [[ Netcore | Netcore Class]] is a network controller responsible for message transportation and network management. | A zigbee coordinator or a BLE central controller.                                     |
| [[ Device | Device Class]] is a wired/wireless machine in the network.                                              | A zigbee end-device, a BLE peripheral, a MQTT client, or a CoAP server(LWM2M client). |
| [[ Gadget | Gadget Class]] represents something specific and functional in our life.                                | A temperature sensor, a light switch, or a barometer.                                 |
  

<a name="WHY"></a>
<br />

## Why Netcore, Device, and Gadget?
  
<br />

> The concept of Netcore, Device, and Gadget in freebird framework well separates the machine management and application management from each other. This brings developers a more clear, convenient and flexible way in building up a IoT machine network.
  
<br />
  
To explain why we need these three base classes, let's take a wifi weather station in a machine network for example:  

* The weather station is made up of a temperature, a humidity, and a pm2.5 sensor, where **each sensor is a gadget** living on the WiFi-connected device.  
* A device, such as an Arduino(wifi-connected), ESP8266, MT7688, RaspberryPi or Beaglebone, is the carrier of applications(gadgets).  
* Now we know, this weather station has **3 gadgets** on it, but only has a **single device** in it.  

Here is another example:  

* We have a bluetooth low-energy (BLE) light switch in the network.  
* It is a simple one-device-with-one-gadget machine.  
* We can say "there is only one **gadget**(a light switch) implemented on a TI CC2540 BLE SoC **device**."

The last question here is _**who manages the machine network**_? Obviously, it's the _**Netcore**_ which starts a network, permits devices to join the network, removes a device from the network, and bans a device, like so.  

