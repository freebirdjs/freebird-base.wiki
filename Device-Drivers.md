* Device Drivers, package the driver with Object `{ read, write, identify }`, then use `nc.registerDevDrivers(devDrvs)` to register with netcore.

#### Arguments and Description for each Method of the Device Drivers 
* read: `function(permAddr, attrName, done) {}`
    - Read device attribute from the remote device. Where `permAddr` is the device permanent address and `attrName` is attribute name. Called `done(err, val)` after done.
* write: `function(permAddr, attrName, val, done) {}, ),`
    - Remotely write a value to an attribute on the device. Where `permAddr` is the device permanent address, `attrName` is attribute name and `val` is attribute value to write to the device. Called `done(err, val)` after done.
* identify: `function(permAddr, done) {}`
    - Identify a device in the network. Where `permAddr` is the device permanent address. Called `done(err)` after done. This method is optional.


<a name ="API_read"></a>
********************************************
### read(permAddr, attrName, callback)

Read device attribute from the remote device.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `attrName` (_String_): Attribute name. 
3. `callback` (_Function_): `function (err, val) {}`. `val` (_Depends_) is the attribute value.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var devDrvs = {
    read: function (permAddr, attrName, callback) {
        // your implementation

        callback(null, data);  // call at the end
    },
    ...
};
```

<a name ="API_write"></a>
<br />
********************************************
### write(permAddr, attrName, val, callback)

Remotely write a value to an attribute on the device.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `attrName` (_String_): Attribute name.  
3. `val` (_Depends_): Attribute value to write to the device.  
4. `callback` (_Function_): `function (err[, val]) {}`. `val` (_Depends_) is the written value. 
**Returns:**  

* _none_  

**Examples:**  
  
```js
var devDrvs = {
    write: function (permAddr, attrName, val, callback) {
        // your implementation

        callback(null[, data]);  // call at the end
    },
    ...
};
```

<a name ="API_identify"></a>
<br />
********************************************
### identify(permAddr, callback)

Identify a device in the network. If remote device does not implement this feature, it would be inapplicable.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `callback` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permanent address which device to be identified.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var devDrvs = {
    identify: function (permAddr, callback) {
        // your implementation

        callback(null, permAddr);  // call at the end
    },
    ...
};
```

<br />