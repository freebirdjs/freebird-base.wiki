<a name="WHAT"></a>
<br />
## What is freebird-base?

**freebird-base** provides the base classes including [[Netcore]], [[Device]], and [[Gadget]] used by [freebird](https://github.com/freebirdjs/freebird) IoT network and application framework. These classes are abstractions of the network controller, network device, and real appliance, respectively.  

* **Netcore** is a network controller responsible for message transportation and network management. For example, a zigbee coordinator.  
* **Device** is a wired/wireless machine in the network. For example, a zigbee end-device, a BLE peripheral, a MQTT client, or a CoAP server(LWM2M client).  
* **Gadget** represents something specific and functional in our life. For example, a temperature sensor, a light switch, or a barometer.  

<a name="WHY"></a>
<br />
## Why Netcore, Device, and Gadget?

Let's take a wifi weather station in a machine network for example. The weather station is made up of temperature, humidity, and pm2.5 sensors, where each sensor is a gadget. A device, such as Arduino(with wifi connection), ESP8266, MT7688, RaspberryPi or Beaglebone, is the carrier of applications(gadgets). Now we know, this weather station has 3 gadgets on it, but only has a single device in it. Here is another example, we have a bluetooth low-energy (BLE) light switch in the network. This is a simple one-device-with-one-gadget machine, we can say "there is only one gadget, a light switch, implemented on a TI CC2540 BLE SoC device."

The concept of net, dev, and gad subsystems in freebird framework well separates the machine management and application management from each other. This brings developers a more clear, convenient and flexible way in building up a IoT machine network.

[[to topic1 | topic1]]