
<br />

This document introduces the workflow of how to design your own netcore for freebird framework to manage your machine network.  

<br />


## The workflow of designing your own netcore

<br />

**Step 1** > Create a netcore from freebird-base

* [API: fbBase.createNetcore()](https://github.com/freebirdjs/freebird-base/wiki/APIs-for-Implementer#API_createNetcore)
* [Example](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/netcore-mqtt.js#L30)

********************************************
<br />

**Step 2** > Use netcore commit APIs to pass messages from low-layer to freebird.  

* These APIs include:
    - nc.commitReady()
    - nc.commitDevIncoming(), nc.commitDevLeaving(), nc.commitDevNetChanging(), nc.commitDevReporting()
    - nc.commitGadIncoming(), nc.commitGadReporting(), nc.dangerouslyCommitGadReporting()
    - [Short descriptions of these commit APIs](https://github.com/freebirdjs/freebird-base/wiki/APIs-for-Implementer#netcore-apis-for-implementers)
* Example: [commitDevIncoming](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/handlers/devIncomingHdlr.js#L15), [commitGadIncoming](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/handlers/devIncomingHdlr.js#L35)

********************************************
<br />

**Step 3** > Implement the template method [**nc._cookRawDev**](https://github.com/freebirdjs/freebird-base/wiki/Model-Transformer#API__cookRawDev)

* This method is called by freebird to transform the low-layer raw device into instance of the Device class.
* You have to use [dev.set('net', netInfoObj) and dev.set('attrs', devAttrsObj)](https://github.com/freebirdjs/freebird-base/wiki/Unified-data-model#setter) to set up the device network information and attributes.
* [Example](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/components/cookRawDev.js)


********************************************
<br />

**Step 4** > Implement the template method [**nc._cookRawGad**](https://github.com/freebirdjs/freebird-base/wiki/Model-Transformer#API__cookRawGad)

* This method is called by freebird to transform the low-layer raw gadget into instance of the Gadget class.
* You have to use [gad.set('panel ', panelInfoObj) and gad.set('attrs', gadAttrsObj)](https://github.com/freebirdjs/freebird-base/wiki/Unified-data-model#setter-1) to set up the gadget application information and attributes.
* [Example](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/components/cookRawGad.js)


********************************************
<br />

**Step 5** > Implement the [network management drivers](https://github.com/freebirdjs/freebird-base/wiki/Network-Drivers) and register them with nc.registerNetDrivers().

* Mandatory drivers: start, stop, reset, permitJoin, remove, and ping
* Optional drivers: ban, unban
* If any of the mandatory drivers is missing, freebird will throw you an error at starting.
* [Example](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/drivers/netDrivers.js)


********************************************
<br />

**Step 6** > Implement the [device operation drivers](https://github.com/freebirdjs/freebird-base/wiki/Device-Drivers) and register them with nc.registerDevDrivers().

* Mandatory drivers: read and write
* Optional drivers: identify
* If any of the mandatory drivers is missing, freebird will throw you an error at starting.
* [Example](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/drivers/devDrivers.js)


********************************************
<br />

**Step 7** > Implement the [gadget operation drivers](https://github.com/freebirdjs/freebird-base/wiki/Gadget-Drivers) and register them with nc.registerGadDrivers().

* Mandatory drivers: read, write, and exec
* Optional drivers: readReportCfg and writeReportCfg
* [Example](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/drivers/gadDrivers.js)

********************************************
<br />

When the developer meets the above requirements. Netcore will be able to work in the freebird framework.  

  
<br />

<br />

