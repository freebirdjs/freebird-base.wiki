<br />
  
This document gives the Netcore APIs for implementers to call, **not for Netcore users**!
  
## Netcore APIs for Implementers
  
| API                                                 | Description                                                                                    |
|-----------------------------------------------------|------------------------------------------------------------------------------------------------|
| [Create a netcore](#API_createNetcore)              | Use `require('freebird-base').createNetcore()` to create a new instance of Netcore.            |
| [registerNetDrivers()](#API_registerNetDrivers)     | Register network drivers to the netcore.                                                       |
| [registerDevDrivers()](#API_registerDevDrivers)     | Register device drivers to the netcore.                                                        |
| [registerGadDrivers()](#API_registerGadDrivers)     | Register gadget drivers to the netcore.                                                        |
| [commitReady()](#API_commitReady)                   | Tell the netcore that the network controller is ready.                                         |
| [commitDevNetChanging()](#API_commitDevNetChanging) | When a device changes any of its network information, tell the netcore.                        |
| [commitDevIncoming()](#API_commitDevIncoming)       | When a device is coming into the network, tell the netcore.                                    |
| [commitDevLeaving()](#API_commitDevLeaving)         | When a device  is leaving from the network, tell the netcore.                                  |
| [commitGadIncoming()](#API_commitGadIncoming)       | When a gadget is coming into the network, tell the netcore.                                    |
| [commitDevReporting()](#API_commitDevReporting)     | When a device reports its attribtue(s), tell the netcore.                                      |
| [commitGadReporting()](#API_commitGadReporting)     | When a gadget reports its attribtue(s), tell the netcore.                                      |
| [dangerouslyCommitGadReporting()](#API_dangerouslyCommitGadReporting) | When a gadget reports its attribtue(s), tell the netcore. If attribute does not exist, netcore will append it to the gadget. |

<br />

<a name ="API_createNetcore"></a>
<br />
********************************************
### Create a netcore: require('freebird-base').createNetcore(name, controller, protocol[, opt])

Create a new instance of Netcore.  

**Arguments:**  

1. `name` (_String_): Netcore name.  
2. `controller` (_Object_): Low-level controller. e.g., [ble-shepherd](https://github.com/bluetoother/ble-shepherd).  
3. `protocol` (_Object_): Information of the used protocol

    | Property | Type    | Mandatory | Description          |
    |----------|---------|-----------|----------------------|
    | phy      | String  | Required  | Physic layer         |
    | dll      | String  | Optional  | Data link layer      |
    | nwk      | String  | Required  | Network layer        |
    | tl       | String  | Optional  | Transportation layer |
    | sl       | String  | Optional  | Session layer        |
    | pl       | String  | Optional  | Presentation layer   |
    | apl      | String  | Optional  | Application layer    |

4. `opt` (_Object_): Reserved.  

**Returns:**  

* (_Object_): netcore  

**Examples:**  
  
```js
// Network raw controller
var BShepherd = require('ble-shepherd'),
    controller = new BShepherd('noble');

// Freebird netcore
var fbBase = require('freebird-base'),
    nc;

var nc = fbBase.createNetcore('freebird-netcore-ble', controller, {
    phy: 'bluetooth smart',
    nwk: 'ble'
});
```

<a name="API_registerNetDrivers"></a>
<br />
********************************************
### .registerNetDrivers(netDrvs)
Register network drivers to the netcore.  
  
**Arguments:**  

1. `netDrvs` (_Object_): An object contains all network management drivers required by the netcore. Please see [Network Driver Section](https://github.com/freebirdjs/freebird-base/wiki/Network-Drivers) for more details on signature and behavior of each driver.  

| Property   | Type     | Mandatory | Description                                 |
|------------|----------|-----------|---------------------------------------------|
| start      | Function | required  | Driver to start the network controller      |
| stop       | Function | required  | Driver to stop the network controller       |
| reset      | Function | required  | Driver to reset the network controller      |
| permitJoin | Function | required  | Driver to allow devices to join the network |
| remove     | Function | required  | Driver to remove a device from the network  |
| ping       | Function | required  | Driver to ping a device in the network      |
| ban        | Function | optional  | Driver to ban a device from the network     |
| unban      | Function | optional  | Driver to unban a device from the network   |

**Returns:**  

* (_Object_): netcore 

**Examples:**  
  
```js
var netDrvs = {
    start: function (done) {
        // your implementation
    },
    stop: function (done) {
        // your implementation
    },
    reset: function (mode, done) {
        // your implementation
    },
    permitJoin: function (duration, done) {
        // your implementation
    },
    remove: function (permAddr, done) {
        // your implementation
    },
    ping: function (permAddr, done) {
        // your implementation
    }
};

nc.registerNetDrivers(netDrvs);
```

<a name="API_registerDevDrivers"></a>
<br />
********************************************
### .registerDevDrivers(devDrvs)
Register device drivers to the netcore.  
  
**Arguments:**  

1. `drvs` (_Object_): An object contains all device operation drivers required by the netcore. Please see [Device Driver Section](https://github.com/freebirdjs/freebird-base/wiki/Device-Drivers) for more details on signature and behavior of each driver.  

| Property   | Type     | Mandatory | Description                                                  |
|------------|----------|-----------|--------------------------------------------------------------|
| read       | Function | required  | Driver to read an attribute from a remote device             |
| write      | Function | required  | Driver to write an attribute value to a remote device        |
| identify   | Function | optional  | Driver to identify a remote device. This method is optional. If the device supoorts _identifying mode_, it may, for example, start to blink a led to get users attention. |

**Returns:**  

* (_Object_): netcore 

**Examples:**  
  
```js
var devDrvs = {
    read: function (permAddr, attrName, done) {
        // your implementation
    },
    write: function (permAddr, attrName, val, done) {
        // your implementation
    },
    identify: function (permAddr, done) {
        // your implementation
    }
};

nc.registerDevDrivers(devDrvs);
```


<a name="API_registerGadDrivers"></a>
<br />
********************************************
### .registerGadDrivers(gadDrvs)
Register gadget drivers to the netcore.  
  
**Arguments:**  

1. `drvs` (_Object_): An object contains all gadget operation drivers required by the netcore. Please see [Gadget Driver Section](https://github.com/freebirdjs/freebird-base/wiki/Gadget-Drivers) for more details on signature and behavior of each driver. 

| Property       | Type     | Mandatory | Description                                                  |
|----------------|----------|-----------|--------------------------------------------------------------|
| read           | Function | required  | Driver to read an attribute from a remote gadget             |
| write          | Function | required  | Driver to write an attribute value to a remote gadget        |
| exec           | Function | optional  | Driver to invoke a procedure on a remote gadget              |
| readReportCfg  | Function | optional  | Driver to read the report configuration of a remote gadget   |
| writeReportCfg | Function | optional  | Driver to write the report configuration to a remote gadget  |

**Returns:**  

* (_Object_): netcore 

**Examples:**  
  
```js
var gadDrvs = {
    read: function (permAddr, auxId, attrName, done) {
        // your implementation
    },
    write: function (permAddr, auxId, attrName, val, done) {
        // your implementation
    },
    exec: function (permAddr, auxId, attrName, args, done) {
        // your implementation
    },
    readReportCfg: function (permAddr, auxId, attrName, done) {
        // your implementation
    },
    writeReportCfg: function (permAddr, auxId, attrName, cfg, done) {
        // your implementation
    }
};

nc.registerDevDrivers(gadDrvs);
```


<a name="API_commitReady"></a>
<br />
********************************************
### .commitReady()
Call commitReady to tell netcore that the network controller is ready. Everytime when netcore starts, reboots, or resets, it must call `nc.commitReady()` to let the netcore know if it is ready.  
  
**Arguments:**  

* _none_

**Returns:**  

* _none_

**Examples:**  
  
```js
nc.commitReady();
```

<a name="API_commitDevNetChanging"></a>
<br />
********************************************
### .commitDevNetChanging(permAddr, changes)
Commit the device network information changes.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of the device.  
2. `changes` (_Object_): Network information changes, which is an object in the shape of `{ role, parent, maySleep, sleepPeriod, status, address: { dynamic } }` and partial changes is acceptable.  

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
// commit a status change
nc.commitDevNetChanging('0x0123456789', { status: 'online' });

// commit some changes at once
nc.commitDevNetChanging('0x0123456789', {
    status: 'online',
    parent: '0xabcd12345',
    role: 'end-device'
});
```

<a name="API_commitDevIncoming"></a>
<br />
********************************************
### .commitDevIncoming(permAddr, rawDev)
Commit a device incoming message to netcore when a device is coming in.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of the device.  
2. `rawDev` (_Object_): Raw device data given by the low-layer controller.  

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevIncoming('0x0123456789', rawDev);   // rawDev is an object from the controller
```

<a name="API_commitDevLeaving"></a>
<br />
********************************************
### .commitDevLeaving(permAddr)
Commit a device leaving message to netcore when a device is leaving from the network.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of the device.  

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevLeaving('0x0123456789');
```

<a name="API_commitGadIncoming"></a>
<br />
********************************************
### .commitGadIncoming(permAddr, auxId, rawGad)
Commit a gadget incoming message to netcore when a gadget is coming in.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of which device is the gadget hosted on.  
2. `auxId` (_String_ | _Number_): Auxiliary id of the gadget. This id is to uniquely identify a gadget on the device.  
3. `rawGad` (_Object_): Raw gadget data given by the low-layer controller.  


**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitGadIncoming('0x0123456789', 'temperature/0', rawGad);
```

<a name="API_commitDevReporting"></a>
<br />
********************************************
### .commitDevReporting(permAddr, devAttrs)
Commit a device reporting message to netcore when a device attribtue(s) report is received.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of the device.  
2. `devAttrs` (_Object_): Attribtue(s) report from the remote device.  

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevReporting('0x0123456789', { manufacturer: 'xxx' });
```

<a name="API_commitGadReporting"></a>
<br />
********************************************
### .commitGadReporting(permAddr, auxId, gadAttrs)
Commit a gadget reporting message to netcore when a gadget attribtue(s) report is received.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of which device is the gadget hosted on.  
2. `auxId` (_String_ | _Number_): Auxiliary id of the gadget. This id is to uniquely identify a gadget on the device.  
3. `gadAttrs` (_Object_): Attribtue(s) report from the remote gadget.  

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitGadReporting('0x0123456789', 'temperature/0', { sensorValue: 27.8 });
```


<a name="API_dangerouslyCommitGadReporting"></a>
<br />
********************************************
### .dangerouslyCommitGadReporting(permAddr, auxId, gadAttrs)
Dangerously commit a gadget reporting message to netcore when a gadget attribtue(s) report is received. This will append new attribute(s) to the gadget if the reported attribute(s) does not exist. Use this API as you do know what you are doing.  
  
**Arguments:**  

1. `permAddr` (_String_): Permanent address of which device is the gadget hosted on.  
2. `auxId` (_String_ | _Number_): Auxiliary id of the gadget. This id is to uniquely identify a gadget on the device.  
3. `gadAttrs` (_Object_): Attribtue(s) report from the remote gadget.  

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.dangerouslyCommitGadReporting('0x12345678abcde', 'dIn/6', {
    xx: 1,
    yy: 2
});
```
  
<br />
  
<br />
