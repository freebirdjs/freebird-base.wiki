
This document introduces things that you should know about how to create your own netcore for freebird framework.

<a name="Netcore"></a>
<br />
********************************************
## 1. What is netcore?

Netcore is a network controller which equips with implementation of freebird-defined methods to accomplish operations of network transportation and management.  

<a name="Developers"></a>
<br />
********************************************
## 3. Netcore Implementors Responsibilties

1. Every time when netcore start and ready, the developer should call `nc.commitReady()` to notify freebird that it is ready (When the low-level boot, reboot, soft/hard reset, the low-level must use this API to notify freebird).
2. Need to implement `nc._cookRawDev()` and `nc._cookRawGad()` two methods to tell freebird how the low-level device or gadget raw data objects into Device Class and Gadget Class objects. In the implementation of the content, the developer must use `dev.set('net', netInfoObj)`, `dev.set('attrs', devAttrsObj)`, `gad.set('panel ', panelInfoObj)` and `gad.set('attrs', gadAttrsObj)` to complete the setup of the device and the gadget.
3. Need to implement network management, device control and gadget control drivers. These three types of drivers must use the netcore methods `nc.registerNetDrivers()`, `nc.registerDevDrivers()` and `nc.registerGadDrivers()` to register the driver to netcore. When netcore starts (`start ()`), it will checks drivers to see if they are complete. If not, netcore will throw an error to remind the developer to implement the driver.
4. When a new device is incoming to the low-level network, the developer must call `nc.commitDevIncoming()` to notify the netcore that the network has a device incoming.
5. When a device is incoming to the network. The developer has the responsibility to find what the application is on the device and generate the corresponding gadget raw data based on certain rules, and then call `nc.commitGadIncoming()` to notify the netcore.
6. When a device leaves the network. The developer has the responsibility to call `nc.commitDevLeaving()` to notify the netcore which device is leaving.
7. When the low-level receives a attribute change or notification about the device. It must using `nc.commitDevReporting()` to report to the netcore. 
8. When the low-level receives a attribute change or notification about the gadget. It must using `nc.commitGadReporting()` to report to the netcore.  
9. When the low-level receives a network change about the device. It must using `nc.commitDevNetChanging()` to report to the netcore. The network change include any attributes of `{role, parent, maySleep, sleepPeriod, address: { dynamic } }`.

When the developer meets the above requirements. Netcore will be able to work in the freebird framework. In summary, a netcore developer must provide the following implementation:


### Driver 


<a name="Apis"></a>
<br />
********************************************
## 6. Apis

### Constructor
* Netcore
    - [new Netcore()](#API_new_netcore)

### Implementer provides
* Netcore
    - [_cookRawDev()](#API__cookRawDev)
    - [_cookRawGad()](#API__cookRawGad)
    - [start()](#API_start)
    - [stop()](#API_stop)
    - [reset()](#API_reset)
    - [permitJoin()](#API_permitJoin)
    - [remove()](#API_remove)
    - [ban()](#API_ban)
    - [unban()](#API_unban)
    - [ping()](#API_ping)

* Device
    - [read()](#API_read)
    - [write()](#API_write)
    - [identify()](#API_identify)

* Gadget
    - [read()](#API_read)
    - [write()](#API_write)
    - [exec()](#API_exec)
    - [readReportCfg()](#API_readReportCfg)
    - [writeReportCfg()](#API_writeReportCfg)

### Implementer calls
* Netcore
    - [registerNetDrivers()](#API_registerNetDrivers)
    - [registerDevDrivers()](#API_registerDevDrivers)
    - [registerGadDrivers()](#API_registerGadDrivers)
    - [commitReady()](#API_commitReady)
    - [commitDevNetChanging()](#API_commitDevNetChanging)
    - [commitDevIncoming()](#API_commitDevIncoming)
    - [commitDevLeaving()](#API_commitDevLeaving)
    - [commitGadIncoming()](#API_commitGadIncoming)
    - [commitDevReporting()](#API_commitDevReporting)
    - [commitGadReporting()](#API_commitGadReporting)
    - [dangerouslyCommitGadReporting()](#API_dangerouslyCommitGadReporting)

<br />
********************************************
<br />

********************************************

