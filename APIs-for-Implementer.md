<br />
This document gives the Netcore APIs for implementers, **not for Netcore users**!

<br />
## Netcore APIs for Implementers to Call

* Create a netcore
* .registerNetDrivers()
* .registerDevDrivers()
* .registerGadDrivers()
* .commitReady()
* .commitDevNetChanging()
* .commitDevIncoming()
* .commitDevLeaving()
* .commitGadIncoming()
* .commitDevReporting()
* .commitGadReporting()
* .dangerouslyCommitGadReporting()


| API                                                 | Description                                                                                    |
|-----------------------------------------------------|------------------------------------------------------------------------------------------------|
| [Create a netcore](#API_createNetcore)              | Use `require('freebird-base').createNetcore()` to create a new instance of Netcore.            |
| [registerNetDrivers()](#API_registerNetDrivers)     | Register network drivers to the netcore.                                                       |
| [registerDevDrivers()](#API_registerDevDrivers)     | Register device drivers to the netcore.                                                        |
| [registerGadDrivers()](#API_registerGadDrivers)     | Register gadget drivers to the netcore.                                                        |
| [commitReady()](#API_commitReady)                   | Tell the netcore that the network controller is ready.                                         |
| [commitDevNetChanging()](#API_commitDevNetChanging) | When a device changes its status, tell the netcore.                                            |
| [commitDevIncoming()](#API_commitDevIncoming)       | When a device is coming into the network, tell the netcore.                                    |
| [commitDevLeaving()](#API_commitDevLeaving)         | When a device  is leaving from the network, tell the netcore.                                  |
| [commitGadIncoming()](#API_commitGadIncoming)       | When a gadget is coming into the network, tell the netcore.                                    |
| [commitDevReporting()](#API_commitDevReporting)     | When a device reports its attribtue(s), tell the netcore.                                      |
| [commitGadReporting()](#API_commitGadReporting)     | When a gadget reports its attribtue(s), tell the netcore.                                      |
| [dangerouslyCommitGadReporting()](#API_dangerouslyCommitGadReporting) | When a gadget reports its attribtue(s), tell the netcore. If attribute does not exist, netcore will append it to the gadget. |


### Create a netcore 

<a name ="API_Netcore"></a>
********************************************
### new Netcore(name, controller, protocol[, opt])

Netcore constructor. It is suggested to use freebird-base `.createNetcore()` method to create a new instance of Netcore.  
  

**Arguments:**  

1. `name` (_String_): Netcore name.  
2. `controller` (_Object_): Low-level controller. e.g., `ble-shepherd`.  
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
var BShepherd = require('ble-shepherd'),
    fbBase = require('freebird-base'),
    Netcore = fbBase.Netcore,
    controller = new BShepherd('noble');

var nc = new Netcore('freebird-netcore-ble', controller, {
    phy: 'ieee802.15.1',
    nwk: 'ble',
});

// recommended to use .createNetcore()
var nc = fbBase.createNetcore('freebird-netcore-ble', controller, {
    phy: 'ieee802.15.1',
    nwk: 'ble'
});
```

<a name="API_registerNetDrivers"></a>
********************************************
### .registerNetDrivers(netDrvs)
Register network drivers to the netcore.  
  
**Arguments:**  

1. `netDrvs` (_Object_): An object contains all network management drivers required by the netcore.  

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
    start: function (callback) {},
    stop: function (callback) {},
    reset: function (mode, callback) {},
    permitJoin: function (duration, callback) {},
    remove: function (permAddr, callback) {},
    ping: function (permAddr, callback) {}
};

nc.registerNetDrivers(netDrvs);
```

********************************************
<a name="API_registerDevDrivers"></a>
### .registerDevDrivers(devDrvs)
Register device drivers to the netcore.  
  
**Arguments:**  

1. `drvs` (_Object_): An object contains all device operation drivers required by the netcore.  

| Property   | Type     | Mandatory | Description                                                  |
|------------|----------|-----------|--------------------------------------------------------------|
| read       | Function | required  | Driver to read an attribute from a remote device             |
| write      | Function | required  | Driver to write an attribute value to a remote device        |
| identify   | Function | optional  | Driver to identify a remote device. This method is optional. If a device supoorts the identifying mode, it may, for example, start to blink a led to get users attention. |

**Returns:**  

* (_Object_): netcore 

**Examples:**  
  
```js
var devDrvs = {
    read: function (permAddr, attrName, callback) {},
    write: function (permAddr, attrName, val, callback) {},
    identify: function (permAddr, callback) {}
};

nc.registerDevDrivers(devDrvs);
```

********************************************
<a name="API_registerGadDrivers"></a>
### .registerGadDrivers(gadDrvs)
Register gadget drivers to the netcore.  
  
**Arguments:**  

1. `drvs` (_Object_): An object contains all device operation drivers required by the netcore.  

| Property       | Type     | Mandatory | Description                                                  |
|----------------|----------|-----------|--------------------------------------------------------------|
| read           | Function | required  | Driver to read an attribute from a remote gadget             |
| write          | Function | required  | Driver to write an attribute value to a remote gadget        |
| exec           | Function | optional  | Driver to invoke the procedure on a remote gadget            |
| readReportCfg  | Function | optional  | Driver to read the report configuration to a remote gadget   |
| writeReportCfg | Function | optional  | Driver to write the report configuration to a remote gadget  |

**Returns:**  

* (_Object_): netcore 

**Examples:**  
  
```js
var gadDrvs = {
    read: function (permAddr, auxId, attrName, callback) {},
    write: function (permAddr, auxId, attrName, val, callback) {},
    exec: function (permAddr, auxId, attrName, args, callback) {},
    readReportCfg: function (permAddr, auxId, attrName, callback) {},
    writeReportCfg: function (permAddr, auxId, attrName, cfg, callback) {}
};

nc.registerDevDrivers(gadDrvs);
```

********************************************
<a name="API_commitReady"></a>
### .commitReady()
Commit ready to tell the netcore that the network controller is ready. Everytime the netcore starts, reboots, or resset, it must call `nc.commitReady()` to let the netcore know.  
  
**Arguments:**  

* _none_

**Returns:**  

* _none_

**Examples:**  
  
```js
nc.commitReady();
```

********************************************
<a name="API_commitDevNetChanging"></a>
### .commitDevNetChanging(permAddr, changes)
Commit the network status when a device changes its status.  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevNetChanging('0x0123456789', { status: 'online' });
```

********************************************
<a name="API_commitDevIncoming"></a>
### .commitDevIncoming(permAddr, rawDev)
Commit a device incoming message to netcore when a device comes in.  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevIncoming('0x0123456789', rawDev);
```

********************************************
<a name="API_commitDevLeaving"></a>
### .commitDevLeaving(permAddr)
Commit a device leaving message to netcore when a device leave from the network.  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevLeaving('0x0123456789');
```

********************************************
<a name="API_commitGadIncoming"></a>
### .commitGadIncoming(permAddr, auxId, rawGad)
Commit a gadget incoming message to netcore when a gadget comes in.  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitGadIncoming('0x0123456789', 'temperature/0', rawGad);
```

********************************************
<a name="API_commitDevReporting"></a>
### .commitDevReporting(permAddr, devAttrs)
Commit a device reporting message to netcore when a device reports its attribtue(s).  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitDevReporting('0x0123456789', { manufacturer: 'xxx' });
```

********************************************
<a name="API_commitGadReporting"></a>
### .commitGadReporting(permAddr, auxId, gadAttrs)
Commit a gadget reporting message to netcore when a gadget reports its attribtue(s).  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.commitGadReporting('0x0123456789', 'temperature/0', { sensorValue: 27.8 });
```

********************************************
<a name="API_dangerouslyCommitGadReporting"></a>
### .dangerouslyCommitGadReporting(permAddr, auxId, gadAttrs)
Dangerously commit a gadget reporting message to netcore when a gadget reports its attribtue(s). This will restructure the attrs data in the gadget instance. Use this API when you do know what you are doing.  
  
**Arguments:**  

* _none_

**Returns:**  

* (_Boolean_): `true` for a success, otherwise `false` for failure.

**Examples:**  
  
```js
nc.dangerouslyCommitGadReporting('0x12345678abcde', 'dIn/6', {
    xx: 1,
    yy: 2
});
```
