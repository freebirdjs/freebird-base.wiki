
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

**Step 2** > Use netcore commit APIs to pass messages from low-layer to freebird. These APIs are:

* nc.commitReady()
* nc.commitDevIncoming(), nc.commitDevLeaving(), nc.commitDevNetChanging(), nc.commitDevReporting()
* nc.commitGadIncoming(), nc.commitGadReporting(), nc.dangerouslyCommitGadReporting()
* [Short descriptions of these commit APIs](https://github.com/freebirdjs/freebird-base/wiki/APIs-for-Implementer#netcore-apis-for-implementers)
* Example: [commitDevIncoming](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/handlers/devIncomingHdlr.js#L15), [commitGadIncoming](https://github.com/freebirdjs/freebird-netcore-mqtt/blob/master/lib/handlers/devIncomingHdlr.js#L35)

********************************************
<br />

**Step 3** > Implement the template method nc._cookRawDev to transform the low-layer raw device into instance of the Device class.
* Use `dev.set('net', netInfoObj)` and `dev.set('attrs', devAttrsObj)` to set up the device network information and attributes.


********************************************
<br />

**Step 4** > Implement the template method nc._cookRawGad to transform the low-layer raw gadget into instance of the Gadget class.
* Use `gad.set('panel ', panelInfoObj)` and `gad.set('attrs', gadAttrsObj)` to set up the gadget application information and attributes.


********************************************
<br />

**Step 5** > Implement the network management drivers and register them with nc.registerNetDrivers().
* Mandatory drivers: start, stop, reset, permitJoin, remove, and ping
* Optional drivers: ban, unban
* If any of the mandatory drivers is missing, freebird will throw you an error at starting.


********************************************
<br />

**Step 6** > Implement the device operation drivers and register them with nc.registerDevDrivers().
* Mandatory drivers: read and write
* Optional drivers: identify
* If any of the mandatory drivers is missing, freebird will throw you an error at starting.


********************************************
<br />

**Step 7** > Implement the gadget operation drivers and register them with nc.registerGadDrivers().
* Mandatory drivers: read, write, and exec
* Optional drivers: readReportCfg and writeReportCfg


When the developer meets the above requirements. Netcore will be able to work in the freebird framework. In summary, a netcore developer must provide the following implementation:

