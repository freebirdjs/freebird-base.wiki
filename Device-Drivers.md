* Device Drivers, package the driver with Object `{ read, write, identify }`, then use `nc.registerDevDrivers(devDrvs)` to register with netcore.

#### Arguments and Description for each Method of the Device Drivers 
* read: `function(permAddr, attrName, done) {}`
    - Read device attribute from the remote device. Where `permAddr` is the device permanent address and `attrName` is attribute name. Called `done(err, val)` after done.
* write: `function(permAddr, attrName, val, done) {}, ),`
    - Remotely write a value to an attribute on the device. Where `permAddr` is the device permanent address, `attrName` is attribute name and `val` is attribute value to write to the device. Called `done(err, val)` after done.
* identify: `function(permAddr, done) {}`
    - Identify a device in the network. Where `permAddr` is the device permanent address. Called `done(err)` after done. This method is optional.
