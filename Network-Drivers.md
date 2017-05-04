<br />
These document describes the signature and behavior of each netowrk management driver should have.  
  
The netcore implementors have responsibility to implement these drivers. After the drivers are ready, you can put them into an object in the shape of
  
```js
var netDrvs = {
    start: function(done) {},
    stop: function(done) {},
    reset: function(mode, done) {},
    permitJoin: function(duration, done) {},
    remove: function(permAddr, done) {},
    ban: function(permAddr, done) {},
    unban: function(permAddr, done) {},
    ping: function(permAddr, done) {}
}
````
  
, and then call `nc.registerNetDrivers(netDrvs)` to register them to the netcore.
<br />
********************************************

## Network Drivers

| Driver                        | Mandatory | Signature                     | Description                                           |
|-------------------------------|-----------|-------------------------------|-------------------------------------------------------|
| [start](#API_start)           | required  | `function(done) {}`           | Start the low-layer network controller.               |
| [stop](#API_stop)             | required  | `function(done) {}`           | Stop the low-layer network controller.                |
| [reset](#API_reset)           | required  | `function(mode, done) {}`     | Reset the low-layer network controller.               |
| [permitJoin](#API_permitJoin) | required  | `function(duration, done) {}` | Let the controller allow devices to join the network. |
| [remove](#API_remove)         | required  | `function(permAddr, done) {}` | Remove a device from the network.                     |
| [ban](#API_ban)               | optional  | `function(permAddr, done) {}` | Ban a device from the network.                        |
| [unban](#API_unban)           | optional  | `function(permAddr, done) {}` | Unban a device.                                       |
| [ping](#API_ping)             | required  | `function(permAddr, done) {}` | Ping a remote device.                                 |


<a name ="API_start"></a>
<br />
********************************************
### start(done)

Start the low-layer network controller.

**Arguments:**  

1. `done` (_Function_): `function (err) {}`.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    start: function (done) {
        // your implementation here

        done(null);  // call done when accomplished
    },
    // ...
};
```

<a name ="API_stop"></a>
<br />
********************************************
### stop(done)

Stop the low-layer network controller.

**Arguments:**  

1. `done` (_Function_): `function (err) {}`.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    stop: function (done) {
        // your implementation here

        done(null);  // call done when accomplished
    },
    // ...
};
```

<a name ="API_reset"></a>
<br />
********************************************
### reset(mode, done)

Reset the low-layer controller.

**Arguments:**  

1. `mode` (_Number_): `0` for a soft reset and `1` for a hard reset. It will perform the soft reset if `mode` is not given.
2. `done` (_Function_): `function (err) {}`.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    reset: function (mode, done) {
        // your implementation here

        done(null);  // call done when accomplished
    },
    ...
};
```

<a name ="API_permitJoin"></a>
<br />
********************************************
### permitJoin(duration, done)

Let the controller allow devices to join its network. 

**Arguments:**  

1. `duration` (_Number_): Duration in seconds for the netcore to allow devices to join the network. Set it to `0` will immediately close the admission.
2. `done` (_Function_): `function (err, timeLeft) {}`. `timeLeft` (_Number_) is a number that indicates time left for device joining in seconds. 

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    permitJoin: function (duration, done) {
        // your implementation here

        done(null, timeLeft);  // call done with timeLeft when accomplished
    },
    // ...
};
```

<a name ="API_remove"></a>
<br />
********************************************
### remove(permAddr, done)

Remove a remote device from the network.

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `done` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permananet address of that device.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    remove: function (permAddr, done) {
        // your implementation here

        // call done with device permanent address when accomplished
        done(null, permAddr);
    },
    // ...
};
```

<a name ="API_ban"></a>
<br />
********************************************
### ban(permAddr, done)

Ban a device from the network. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `done` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permananet address of that device.

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    ban: function (permAddr, done) {
        // your implementation here

        // call done with device permanent address when accomplished
        done(null, permAddr);
    },
    // ...
};
```

<a name ="API_unban"></a>
<br />
********************************************
### unban(permAddr, done)

Unban a device. This driver is optional. 

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `done` (_Function_): `function (err, permAddr) {}`. `permAddr` (_String_) is the permananet address of that device.   

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    unban: function (permAddr, done) {
        // your implementation here

        // call done with device permanent address when accomplished
        done(null, permAddr);
    },
    // ...
};
```

<a name ="API_ping"></a>
<br />
********************************************
### ping(permAddr, done)

Ping a remote device.  

**Arguments:**  

1. `permAddr` (_String_): Device permanent address.
2. `done` (_Function_): `function (err, time) {}`. `time` (_Number_) is the round-trip time in milliseconds, e.g., 16.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
var netDrvs = {
    ping: function (permAddr, done) {
        // your implementation here

        // call done with the round-trip time when accomplished
        done(null, time);
    }
};
```

<br />