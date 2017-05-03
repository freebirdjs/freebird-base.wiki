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

