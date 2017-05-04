<br />

Freebird uses two unified data models **Device Class** and **Gadget Class** to represent the real-world **device** and **gadget** respectively.  
  
<br />
  

## Device Class
  
The instance of this class contains the device network information and attributes, such as its network address, manufacturer name, and hardware version. The network data and attributes are described by [netInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#netinfoobj-network-information) and [devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devattrsobj-attributes-on-the-remote-device) objects, respectively.

### Getter

* Use API [dev.get()](https://github.com/freebirdjs/freebird-base/wiki/Device-Class#API_get) to get the interested information about the device.
* Example: `dev.get('net')`, `dev.get('attrs')`, `dev.get('permAddr')`, `dev.get('status')`, .etc

### Setter

* Use API [dev.set()](https://github.com/freebirdjs/freebird-base/wiki/Device-Class#API_set) to set data to the device.
* Use `dev.set('net', netInfoObj)` to set network information of the device. The `address` property is a must.  


| Property     | Type    | Mandatory | Description                                   |
|--------------|---------|-----------|-----------------------------------------------|
| address      | Object  | required  | Device address object `{ permanent, dynamic }`, where `permanent` is the permanent address and `dynamic` is dynamic address for the device. Noted that `permanent` address must be a string and `dynamic` address can be either a string or a number. |
| role         | String  | optional  | The network role of the device which depends on the protocol, e.g., zigbee may use 'router', 'end-device', and BLE may use 'central', 'peripheral'               |
| parent       | String  | optional  | The permanent address of the device's parent node. If a device is directly centralized to the netcore (star topology), then this field must be '0'. The default value is '0'.                            |
| maySleep     | Boolean | optional  | Set this field to `true` if the device may enter sleep mode. The default value is `false`.            |
| sleepPeriod  | Number  | optional  | This field is valid when `maySleep` is `true`. Set the number of seconds if you know the sleeping duraiton of the device. Freebird uses this value for device status checking algorithm.                           |


* Use `dev.set('attrs', devAttrsObj)` to set device attributes. All propertys in `devAttrsObj` are optional but you should fill then as much as you can. You may need to remotely read the device attributes to get all data you need.  

| Property     | Type    | Mandatory | Description                                   |
|--------------|---------|-----------|-----------------------------------------------|
| manufacturer | String  | optional  | Manufacturer name or identifier               |
| model        | String  | optional  | Model name                                    |
| serial       | String  | optional  | Serial number                                 |
| version      | Object  | optional  | This object in shape of `{ hw, sw, fw }` is to record the hardware (hw), software (sw), and firmware (fw) verions. The version must be a string.                             |
| power        | Object  | optional  | This object in shape of `{ type, voltage }` is to record the power supply type, where `type` can be 'line', 'battery', or 'harvester', and `voltage` is a string with an unit. e.g., '5 V'                        |


<br />
<br />
  

## Gadget Class
  
The instance of this class contains the application information and attributes of a gadget, such as its classId, manufacturer name, and hardware version. The network data and attributes are described by [netInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#netinfoobj-network-information) and [devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devattrsobj-attributes-on-the-remote-device) objects, respectively.


https://github.com/freebirdjs/freebird-base/wiki/Gadget-Class#API_get
https://github.com/freebirdjs/freebird-base/wiki/Gadget-Class#API_set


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


### dev.set('attrs', devAttrsObj)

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