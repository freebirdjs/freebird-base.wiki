Freebird uses two unified data models to represent the real **device** and **gadget**. The definition of a device is a communication device, such as a zigbee module. The definition of a gadget is a single and small application implemented on the device, for example, a zigbee module has two bulbs, so we will say that this package, it uses a device (zigbee module), in its There are 2 gadgets(bulb).

* Device Class
    - About the information in a device, the most important is the network information. You can use the device's method `dev.set('net', netInfoObj)` to set its network information. 
    - Device has another additional information, such as manufacturer, hardware version, etc. You can use device's method `dev.set('attrs', devAttrsObj)` to set it. 
    - The format of `netInfoObj` and `devAttrsObj` is listed in [section 4](#Info_Dev). 
<br />

* Gadget Class
    - About the information in a gadget, the most important is the application information. You can use the gadget's method `gad.set('panel', panelInfoObj)` to set its basic information.
    - The gadget must have attributes associated with its application. As for what attributes should a gadget have, it is determined by the `classId` that defined by `panelInfoObj`.
    - `classId` should follow the 51 kinds of Objects provided by IPSO to define its name. [This document](https://github.com/PeterEB/smartobject/blob/master/docs/templates.md) of smartobject lists the supported Object Ids, which also indicates the attributes that a gadget must have. 
    - After the developer decides the `classId`, the developer also has the responsibility to fill the gadget attribute. You can use gadget's method `gad.set('attrs', gadAttrsObj)` to fill the attributes. 
    - The format of `panelInfoObj` and `gadAttrsObj` is listed in [section 5](#Info_Gad). 

<a name="Info_Dev"></a>
<br />
********************************************
## 4. Unified Device Data Model: device instance data settings

To set network information for a device, use its method `dev.set('net', netInfoObj)` to do this; To set attributes for a device, use its method `dev.set('attrs', devAttrsObj)` to do this.

### dev.set('net', netInfoObj)

* The object `netInfoObj` accepts the fields as follows. Where only `address` is required. `address` is an object with permanent address (`permanent`) and dynamic address (`dynamic`).

| Property     | Type    | Mandatory | Description                                   |
|--------------|---------|-----------|-----------------------------------------------|
| address      | Object  | required  | Device address record object `{ permanent, dynamic }`. `permanent` is  permanent address and `dynamic` is dynamic address, these are required. `permanent` address can only be a string, and `dynamic` address can be a string or a number.                        |
| role         | String  | optional  | The network role of the device. Depending on the protocol may have a different string to represent its role. e.g., zigbee may use 'router', 'end-device', and BLE may use 'central', 'peripheral'               |
| parent       | String  | optional  | The permanent address of the parent node of the device. If not a mesh network, all devices may be centralized to the netcore. Which means that the netcore is the parent node of all nodes. Then this field should be filled with '0', The default is '0'.                            |
| maySleep     | Boolean | optional  | If you are sure your device might sleep. Please set this field `true`. It will be related to Freebird how to confirm whether the device online algorithm. The default is `false`.            |
| sleepPeriod  | Number  | optional  | This field is valid when `maySleep` is `true`. If you know the device sleep cycle. Please set the number of seconds for the cycle. Freebird will use this to adjust its current status checking algorithm.                           |


### dev.set('attrs', devAttrsObj)

* All of the propertys in `devAttrsObj` are optional. But should be filled in as much as possible. In order to meet these fields, you may need to remotely read the device attribute a few times.

| Property     | Type    | Mandatory | Description                                   |
|--------------|---------|-----------|-----------------------------------------------|
| manufacturer | String  | optional  | Manufacturer name or identifier               |
| model        | String  | optional  | Hardware module model                         |
| serial       | String  | optional  | Hardware serial or serial number              |
| version      | Object  | optional  | The attributes of this object `{ hw, sw, fw }` are used to record the version number of the hardware (`hw`), software (`sw`), and firmware (`fw`). The version number must be a string.                             |
| power        | Object  | optional  | This object `{ type, voltage }` is used to record the power supply type of the hardware. Where the `type` attribute accepts the `'line'`, `'battery'`, or `'harvester'` three strings to represent the power supply type, and the voltage is filled with the string containing the unit. e.g., `'5 V'`                        |

<a name="Info_Gad"></a>
<br />
********************************************
## 5. Unified Gadget Data Model: gadget instance data settings

To set panel information for a gadget, use its method `gad.set('panel', panelInfoObj)` to do this.

### gad.set('panel', panelInfoObj)

* Panel information means that an object seems to have a brand to show what it is. The object `panelInfoObj` currently has only two fields. One is `classId`  and the other is `profile`. `classId` is optional. Because it will show what the gadget is. e.g., a lamp, a temperature sensor, or a power switch.

| Property     | Type    | Mandatory | Description                                   |
|--------------|---------|-----------|-----------------------------------------------|
| classId      | String  | required  | The class identifier of this object. Currently accept only 51 kinds of smart objects defined by IPSO. Please use the string value of Object Id to fill in `classId`. e.g., `'dIn'`, `'aIn'`, `'generic'`, `'temperature'`, `'humidity'`, etc.                           |
| profile      | String  | optional  | The profile of this object. e.g., `'HA'`                                   |

* Currently accepted `classId` a total of 51 (IPSO definition), they are strings
    - 'dIn', 'dOut'  
    - 'aIn', 'aOut'  
    - 'generic', 'illuminance', 'presence', 'temperature', 'humidity'  
    - 'pwrMea' 
    - 'actuation', 'setPoint', 'loadCtrl', 'lightCtrl', 'pwrCtrl'  
    - 'accelerometer', 'magnetometer', 'barometer'
    - 'voltage', 'current', 'frequency', 'depth', 'percentage', 'altitude', 'load', 'pressure'
    - 'loudness', 'concentration', 'acidity', 'conductivity', 'power', 'powerFactor', 'distance'
    - 'energy', 'direction', 'time', 'gyrometer', 'colour', 'gpsLocation', 'positioner', 'buzzer'
    - 'audioClip', 'timer', 'addressableTextDisplay', 'onOffSwitch', 'levelControl'
    - 'upDownControl', 'multipleAxisJoystick', 'rate', 'pushButton', 'multistateSelector'

<a name="Apis"></a>