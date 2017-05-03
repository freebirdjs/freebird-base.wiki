
This document introduces things that you should know about how to create your own netcore for freebird framework.

<a name="Netcore"></a>
<br />
********************************************
## 1. What is netcore?

Netcore is a network controller which equips with implementation of freebird-defined methods to accomplish operations of network transportation and management.  

<a name="Developers"></a>
<br />
********************************************
## 3. Netcore Implementors Responsibilties

1. Every time when netcore start and ready, the developer should call `nc.commitReady()` to notify freebird that it is ready (When the low-level boot, reboot, soft/hard reset, the low-level must use this API to notify freebird).
2. Need to implement `nc._cookRawDev()` and `nc._cookRawGad()` two methods to tell freebird how the low-level device or gadget raw data objects into Device Class and Gadget Class objects. In the implementation of the content, the developer must use `dev.set('net', netInfoObj)`, `dev.set('attrs', devAttrsObj)`, `gad.set('panel ', panelInfoObj)` and `gad.set('attrs', gadAttrsObj)` to complete the setup of the device and the gadget.
3. Need to implement network management, device control and gadget control drivers. These three types of drivers must use the netcore methods `nc.registerNetDrivers()`, `nc.registerDevDrivers()` and `nc.registerGadDrivers()` to register the driver to netcore. When netcore starts (`start ()`), it will checks drivers to see if they are complete. If not, netcore will throw an error to remind the developer to implement the driver.
4. When a new device is incoming to the low-level network, the developer must call `nc.commitDevIncoming()` to notify the netcore that the network has a device incoming.
5. When a device is incoming to the network. The developer has the responsibility to find what the application is on the device and generate the corresponding gadget raw data based on certain rules, and then call `nc.commitGadIncoming()` to notify the netcore.
6. When a device leaves the network. The developer has the responsibility to call `nc.commitDevLeaving()` to notify the netcore which device is leaving.
7. When the low-level receives a attribute change or notification about the device. It must using `nc.commitDevReporting()` to report to the netcore. 
8. When the low-level receives a attribute change or notification about the gadget. It must using `nc.commitGadReporting()` to report to the netcore.  
9. When the low-level receives a network change about the device. It must using `nc.commitDevNetChanging()` to report to the netcore. The network change include any attributes of `{role, parent, maySleep, sleepPeriod, address: { dynamic } }`.

When the developer meets the above requirements. Netcore will be able to work in the freebird framework. In summary, a netcore developer must provide the following implementation:

### Transform 

* `nc._cookRawDev(dev, rawDev, done)`
    - According to `rawDev` content, ues `dev.set('net')` and `dev.set('attrs')` fill in the device attributes. Then call `done(err, dev)` and fill the of the `dev` to netcore.
* `nc._cookRawGad(gad, rawGad, done)`
    - According to `rawGad` content, ues `gad.set('panel')` and `gad.set('attrs')` fill in the gadget attributes. Then call `done(err, dev)` and fill the of the `gad` to netcore.

### Driver 


<a name="Apis"></a>
<br />
********************************************
## 6. Apis

### Constructor
* Netcore
    - [new Netcore()](#API_new_netcore)

### Implementer provides
* Netcore
    - [_cookRawDev()](#API__cookRawDev)
    - [_cookRawGad()](#API__cookRawGad)
    - [start()](#API_start)
    - [stop()](#API_stop)
    - [reset()](#API_reset)
    - [permitJoin()](#API_permitJoin)
    - [remove()](#API_remove)
    - [ban()](#API_ban)
    - [unban()](#API_unban)
    - [ping()](#API_ping)

* Device
    - [read()](#API_read)
    - [write()](#API_write)
    - [identify()](#API_identify)

* Gadget
    - [read()](#API_read)
    - [write()](#API_write)
    - [exec()](#API_exec)
    - [readReportCfg()](#API_readReportCfg)
    - [writeReportCfg()](#API_writeReportCfg)

### Implementer calls
* Netcore
    - [registerNetDrivers()](#API_registerNetDrivers)
    - [registerDevDrivers()](#API_registerDevDrivers)
    - [registerGadDrivers()](#API_registerGadDrivers)
    - [commitReady()](#API_commitReady)
    - [commitDevNetChanging()](#API_commitDevNetChanging)
    - [commitDevIncoming()](#API_commitDevIncoming)
    - [commitDevLeaving()](#API_commitDevLeaving)
    - [commitGadIncoming()](#API_commitGadIncoming)
    - [commitDevReporting()](#API_commitDevReporting)
    - [commitGadReporting()](#API_commitGadReporting)
    - [dangerouslyCommitGadReporting()](#API_dangerouslyCommitGadReporting)

<br />
********************************************
<br />
## Constructor
### Netcore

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

<br />


********************************************
<br />
### Device  


********************************************
<br />
### Gadget


********************************************
<br />
##  Implementer calls
### Netcore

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

********************************************

