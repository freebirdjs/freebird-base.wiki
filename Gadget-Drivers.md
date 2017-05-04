<br />
These document describes the signature and behavior of each gadget operation driver should have.  
  
The netcore implementors have responsibility to implement these drivers. After the drivers are ready, you can put them into an object in the shape of
  
```js
var gadDrvs = {
    read: function(permAddr, auxId, attrName, done) {},
    write: function(permAddr, auxId, attrName, val, done) {},
    exec: function(permAddr, auxId, attrName, args, done) {},
    readReportCfg: function(permAddr, auxId, attrName, done) {},
    writeReportCfg: function(permAddr, auxId, attrName, cfg, done) {}
}
````
  
, and then call `nc.registerGadDrivers(gadDrvs)` to register them to the netcore.

<br />

********************************************

## Device Operation Drivers

| Driver                               | Mandatory | Signature                                            | Description                                           |
|--------------------------------------|-----------|------------------------------------------------------|-------------------------------------------------------|
| [read](#API_read)                    | required  | `function(permAddr, auxId, attrName, done) {}`       | Read gadget attribute from the remote device.         |
| [write](#API_write)                  | required  | `function(permAddr, auxId, attrName, val, done) {}`  | Remotely write a value to an attribute on the gadget. |
| [exec](#API_exec)                    | optional  | `function(permAddr, auxId, attrName, args, done) {}` | Remotely invoke the procedure on the gadget.          |
| [readReportCfg](#API_readReportCfg)  | optional  | `function(permAddr, auxId, attrName, done) {}`       | Get the report settings of the gadget.                |
| [writeReportCfg](#API_writeReportCfg)| optional  | `function(permAddr, auxId, attrName, cfg, done) {}`  | Set the report settings to the gadget.                |

  

<a name ="API_read"></a>
<br />
********************************************
### read(permAddr, auxId, attrName, done)

Read an attribute from a gadget on the remote device.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id which identifies the gadget on the device.
3. `attrName` (_String_): Attribute name.  
4. `done` (_Function_): `function (err, val) {}`. `val` (_Depends_) is the attribute value.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    read: function (permAddr, auxId, attrName, done) {
        // your implementation here

        // call done with the read data when operation accomplished
        done(null, data);
    },
    ...
};
```

<a name ="API_write"></a>
<br />
********************************************
### write(permAddr, auxId, attrName, val, done)

Remotely write the value to an attribute on the gadget.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id which identifies the gadget on the device.
3. `attrName` (_String_): Attribute name.  
4. `val` (_Depends_): Attribute value to write to the gadget.
5. `done` (_Function_): `function (err[, val]) {}`. `val` (_Depends_) is the written value. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    write: function (permAddr, auxId, attrName, val, done) {
        // your implementation here

        // call done (with the written data) when operation accomplished
        done(null[, data]);  // data is optional but highly recommended to pass it
    },
    ...
};
```

<a name ="API_exec"></a>
<br />
********************************************
### exec(permAddr, auxId, attrName, args, done)

Remotely invoke the procedure on this gadget. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id which identifies the gadget on the device.
3. `attrName` (_String_): Attribute name.  
4. `args` (_Array_): Arguments to invoke with.
5. `done` (_Function_): `function (err, result) {}`. `result` (_Depends_) is the data returned by the procedure. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    exec: function (permAddr, auxId, attrName, args, done) {
        // your implementation here

        // call done with the result of execution when operation accomplished
        done(null, result);
    },
    ...
};
```

<a name ="API_readReportCfg"></a>
<br />
********************************************
### readReportCfg(permAddr, auxId, attrName, done)

Get the report settings of a gadget. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id which identifies the gadget on the device.  
3. `attrName` (_String_): Name of which attribute you'd like to read its reporting configuration.  
4. `done` (_Function_): `function (err, cfg) {}`. `cfg` (_Object_) is the attribute report config object

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    readReportCfg: function (permAddr, auxId, attrName, done) {
        // your implementation here

        // call done with the config when operation accomplished
        done(null, cfg);
    },
    ...
};
```

<a name ="API_writeReportCfg"></a>
<br />
********************************************
### writeReportCfg(permAddr, auxId, attrName, cfg, callback)

Write the attribute report configuration to a gadget. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `auxId` (_String_ | _Number_): Auxiliary id which identifies the gadget on the device.  
3. `attrName` (_String_): Name of which attribute you'd like to set its reporting behavior.
4. `cfg` (_Object_): Report configuration.
5. `callback` (_Function_): `function (err, result) {}`. `result` (_Boolean_) show if the reporting configuration is successfully written. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var gadDrvs = {
    writeReportCfg: function (permAddr, auxId, attrName, cfg, callback) {
        // your implementation here

        // call done with the result when operation accomplished
        callback(null, result);
    },
    ...
};
```

<br />

<br />
  
