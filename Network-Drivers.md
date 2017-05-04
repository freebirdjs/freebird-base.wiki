<br />
These document describes the signature and behavior of each netowrk management driver should have. The netcore implementors have responsibility to implement these drivers.  

After the drivers are ready, you can put them into an object in the shape of `{ start, stop, reset, permitJoin, remove, ban, unban, ping }`, and then call `nc.registerNetDrivers(netDrvs)` to register then to the netcore.  


| Driver     | Mandatory | Signature                     | Description                                   |
|------------|-----------|-------------------------------|-----------------------------------------------|
| start      | required  | `function(done) {}`           | Device address object `{ permanent, dynamic }`, where `permanent` is the permanent address and `dynamic` is dynamic address for the device. Noted that `permanent` address must be a string and `dynamic` address can be either a string or a number. |
| stop       | required  | `function(done) {}`           | The network role of the device which depends on the protocol, e.g., zigbee may use 'router', 'end-device', and BLE may use 'central', 'peripheral'               |
| reset      | required  | `function(mode, done) {}`     | The permanent address of the device's parent node. If a device is directly centralized to the netcore (star topology), then this field must be '0'. The default value is '0'.                            |
| permitJoin | required  | `function(duration, done) {}` | Set this field to `true` if the device may enter sleep mode. The default value is `false`.            |
| remove     | required  | `function(permAddr, done) {}` | This field is valid when `maySleep` is `true`. Set the number of seconds if you know the sleeping duraiton of the device. Freebird uses this value for device status checking algorithm.                           |
| ban        | optional  | `function(permAddr, done) {}` | This field is valid when `maySleep` is `true`. Set the number of seconds if you know the sleeping duraiton of the device. Freebird uses this value for device status checking algorithm.                           |
| unban      | optional  | `function(permAddr, done) {}` | This field is valid when `maySleep` is `true`. Set the number of seconds if you know the sleeping duraiton of the device. Freebird uses this value for device status checking algorithm.                           |
| ping       | required  | `function(permAddr, done) {}` | This field is valid when `maySleep` is `true`. Set the number of seconds if you know the sleeping duraiton of the device. Freebird uses this value for device status checking algorithm.                           |




#### Arguments and Description for each Method of the Network Drivers 
* start: `function(done) {}`
    - Start low-level controller. Called `done(err)` after done.
* stop: `function(done) {}`
    - Stop low-level controller. Called `done(err)` after done.
* reset: `function(mode, done) {}`
    - Reset low-level controller. Given `mode` with `0` for a soft reset and `1` for a hard reset. Called `done(err)` after done.
* permitJoin: `function(duration, done) {}`
    - Let low-level controller allow devices to join its network. Where `duration` is duration in seconds for the netcore to allow devices to join the network. Set it to 0 will immediately close the admission. Called `done(err, timeLeft)` after done. Where `timeLeft` is time left for joining in seconds.
* remove: `function(permAddr, done) {}`
    - Remove device from the network. Where `permAddr` is the device permanent address. Called `done(err, permAddr)` after done. 
* ban: `function(permAddr, done) {}`
    - Ban the device from the network. Where `permAddr` is the device permanent address. Called `done(err, permAddr)` after done. This method is optional.
* unban: `function(permAddr, done) {}` 
    - Unban the device. Where `permAddr` is the device permanent address. Called `done(err, permAddr)` after done. This method is optional.
* ping: `function(permAddr, done) {}`
    - Ping the remote device. Where `permAddr` is the device permanent address. Called `done(err, time)` after done. Where `time` is the round-trip time in milliseconds.


<a name ="API_start"></a>
<br />
********************************************
### start(callback)

Start low-level controller.

**Arguments:**  

1. `callback` (_Function_): `function (err) {}`.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    start: function (callback) {
        // your implementation

        callback(null);  // call at the end
    },
    ...
};
```

<a name ="API_stop"></a>
<br />
********************************************
### stop(callback)

Stop low-level controller.

**Arguments:**  

1. `callback` (_Function_): `function (err) {}`.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    stop: function (callback) {
        // your implementation

        callback(null);  // call at the end
    },
    ...
};
```

<a name ="API_reset"></a>
<br />
********************************************
### reset(mode, callback)

Reset low-level controller.

**Arguments:**  

1. `mode` (_Number_): `0` for a soft reset and `1` for a hard reset. It will perform the soft reset if `mode` is not given.
2. `callback` (_Function_): `function (err) {}`.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    reset: function (mode, callback) {
        // your implementation

        callback(null);  // call at the end
    },
    ...
};
```

<a name ="API_permitJoin"></a>
<br />
********************************************
### permitJoin(duration, callback)

Let low-level controller allow devices to join its network. 

**Arguments:**  

1. `duration` (_Number_): Duration in seconds for the netcore to allow devices to join the network. Set it to `0` can immediately close the admission.
2. `callback` (_Function_): `function (err, timeLeft) {}`. `timeLeft` (_Number_) is a number that indicates time left for device joining in seconds. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    permitJoin: function (duration, callback) {
        // your implementation

        callback(null, timeLeft);  // call at the end
    },
    ...
};
```

<a name ="API_remove"></a>
<br />
********************************************
### remove(permAddr, callback)

Remove a remote device from the network.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `callback` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permananet address of that device.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    remove: function (permAddr, callback) {
        // your implementation

        callback(null, permAddr);  // call at the end
    },
    ...
};
```

<a name ="API_ban"></a>
<br />
********************************************
### ban(permAddr, callback)

Ban a device from the network. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `callback` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permananet address of that device.

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    ban: function (permAddr, callback) {
        // your implementation

        callback(null, permAddr);  // call at the end
    },
    ...
};
```

<a name ="API_unban"></a>
<br />
********************************************
### unban(permAddr, callback)

Unban a device. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `callback` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permananet address of that device.   

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    unban: function (permAddr, callback) {
        // your implementation

        callback(null, permAddr);  // call at the end
    },
    ...
};
```

<a name ="API_ping"></a>
<br />
********************************************
### ping(permAddr, callback)

Ping a remote device.  

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `callback` (_Function_): `function (err, time) {}`. `time` (_Number_) is the round-trip time in milliseconds, e.g., 16.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    ping: function (permAddr, callback) {
        // your implementation

        callback(null, time);  // call at the end
    },
    ...
};
```

<br />