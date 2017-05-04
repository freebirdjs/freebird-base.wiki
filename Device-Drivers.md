<br />
These document describes the signature and behavior of each device operation driver should have.  
  
The netcore implementors have responsibility to implement these drivers. After the drivers are ready, you can put them into an object in the shape of
  
```js
var devDrvs = {
    read: function(done) {},
    write: function(done) {},
    identify: function(mode, done) {}
}
````
  
, and then call `nc.registerDevDrivers(devDrvs)` to register them to the netcore.
<br />
********************************************

## Device Operation Drivers

| Driver                     | Mandatory | Signature                                    | Description                                           |
|----------------------------|-----------|----------------------------------------------|-------------------------------------------------------|
| [read](#API_read)          | required  | `function(permAddr, attrName, done) {}`      | Read device attribute from the remote device.         |
| [write](#API_write)        | required  | `function(permAddr, attrName, val, done) {}` | Remotely write a value to an attribute on the device. |
| [identify](#API_identify)  | optional  | `function(permAddr, done) {}`                | Identify a device in the network.                     |

  
<a name ="API_read"></a>
<br />
********************************************
### read(permAddr, attrName, done)

Read device attribute from the remote device.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `attrName` (_String_): Attribute name. 
3. `done` (_Function_): `function (err, val) {}`. `val` (_Depends_) is the attribute value.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var devDrvs = {
    read: function (permAddr, attrName, done) {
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
### write(permAddr, attrName, val, done)

Remotely write a value to an attribute on the device.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `attrName` (_String_): Attribute name.  
3. `val` (_Depends_): Attribute value to write to the device.  
4. `done` (_Function_): `function (err[, val]) {}`. `val` (_Depends_) is the written value. 
**Returns:**  

* _none_  

**Examples:**  
  
```js
var devDrvs = {
    write: function (permAddr, attrName, val, done) {
        // your implementation here

        // call done (with the written data) when operation accomplished
        done(null[, data]);  // data is optional but highly recommanded
    },
    ...
};
```

<a name ="API_identify"></a>
<br />
********************************************
### identify(permAddr, done)

Identify a device in the network. If remote device does not implement this feature, it would be inapplicable.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `done` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permanent address which device to be identified.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var devDrvs = {
    identify: function (permAddr, done) {
        // your implementation here

        // call done with the device permAddr when operation accomplished
        done(null, permAddr);
    },
    ...
};
```

<br />
  
<br />
  