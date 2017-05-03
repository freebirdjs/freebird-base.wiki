* Gadget Drivers, package the driver with Object `{ read, write, exec, writeReportCfg, readReportCfg }`, then use `nc.registerGadDrivers(gadDrvs)` to register with netcore.

#### Arguments and Description for each Method of the Gadget Drivers 
* read: `function(permAddr, auxId, attrName, done) {}`
    - Read an attribute from a gadget on the remote device. Where `permAddr` is the device permanent address, `auxId` is auxiliary id to identify a gadget on the device and `attrName` is attribute name. Called `done(err, val)` after done.
* write: `function(permAddr, auxId, attrName, val, done) {}`
    - Remotely write the value to an attribute on the gadget. Where `permAddr` is the device permanent address, `auxId` is auxiliary id to identify a gadget on the device, `attrName` is attribute name and `val` is attribute value to write to the gadget.. Called `done(err, val)` after done.
* exec: `function(permAddr, auxId, attrName, args, done) {}`
    - Remotely invoke the procedure on this gadget. Where `permAddr` is the device permanent address, `auxId` is auxiliary id to identify a gadget on the device, `attrName` is attribute name and `args` is arguments to invoke with. Called `done(err, result)` after done. This method is optional.
* writeReportCfg: `function(permAddr, auxId, attrName, cfg, done) {}`
    - Remotely get the report settings from the gadget. Where `permAddr` is the device permanent address, `auxId` is auxiliary id to identify a gadget on the device, `attrName` is attribute name and `cfg` is report configuration. Called `done(err, result)` after done. This method is optional.
* readReportCfg: `function(permAddr, auxId, attrName, done) {}`
    - Write the report configuration to a gadget on the remote device. Where `permAddr` is the device permanent address, `auxId` is auxiliary id to identify a gadget on the device and `attrName` is attribute name. Called `done(err, cfg)` after done. This method is optional.

<a name ="API_read"></a>
********************************************
### read(permAddr, auxId, attrName, callback)

Read an attribute from a gadget on the remote device.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id to identify a gadget on the device.
3. `attrName` (_String_): Attribute name.  
4. `callback` (_Function_): `function (err, val) {}`. `val` (_Depends_) is the attribute value.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    read: function (permAddr, auxId, attrName, callback) {
        // your implementation

        callback(null, data);  // call at the end
    },
    ...
};
```

<a name ="API_write"></a>
<br />
********************************************
### write(permAddr, auxId, attrName, val, callback)

Remotely write the value to an attribute on the gadget.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id to identify a gadget on the device.
3. `attrName` (_String_): Attribute name.  
4. `val` (_Depends_): Attribute value to write to the gadget.
5. `callback` (_Function_): `function (err[, val]) {}`. `val` (_Depends_) is the written value. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    write: function (permAddr, auxId, attrName, val, callback) {
        // your implementation

        callback(null[, data]);  // call at the end
    },
    ...
};
```

<a name ="API_exec"></a>
<br />
********************************************
### exec(permAddr, auxId, attrName, args, callback)

Remotely invoke the procedure on this gadget. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id to identify a gadget on the device.
3. `attrName` (_String_): Attribute name.  
4. `args` (_Array_): Arguments to invoke with.
5. `callback` (_Function_): `function (err, result) {}`. `result` (_Depends_) is the data returned by the procedure. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    exec: function (permAddr, auxId, attrName, args, callback) {
        // your implementation

        callback(null, result);  // call at the end
    },
    ...
};
```

<a name ="API_readReportCfg"></a>
<br />
********************************************
### readReportCfg(permAddr, auxId, attrName, callback)

Remotely get the report settings from the gadget. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id to identify a gadget on the device.  
3. `attrName` (_String_): Name of which attribute you'd like to read its reporting configuration.  
4. `callback` (_Function_): `function (err, cfg) {}`. `cfg` (_Object_) is the attribute settings object。

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    readReportCfg: function (permAddr, auxId, attrName, callback) {
        // your implementation

        callback(null, cfg);  // call at the end
    },
    ...
};
```

<a name ="API_writeReportCfg"></a>
<br />
********************************************
### writeReportCfg(permAddr, auxId, attrName, cfg, callback)

Write the report configuration to a gadget on the remote device. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id to identify a gadget on the device.  
3. `attrName` (_String_): Name of which attribute you'd like to set its reporting behavior.
4. `cfg` (_Object_): Report configuration.
5. `callback` (_Function_): `function (err, result) {}`. `result` (_Boolean_) show if the reporting configuration is written. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    writeReportCfg: function (permAddr, auxId, attrName, cfg, callback) {
        // your implementation

        callback(null, result);  // call at the end
    },
    ...
};
```

<br />