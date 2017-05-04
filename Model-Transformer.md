<br />

Freebird uses two unified data models **Device Class** and **Gadget Class** to represent the real-world device and gadget respectively. Thus, a netcore implementer has responsibility to transform any of the raw device and gadget(application) data into the unified model. Freebird leaves two tamplate methods `nc._cookRawDev()` and `nc._cookRawGad` for the implementers to provide the transform implementations.

**<\< Important \>>:**
`nc._cookRawDev()` and `nc._cookRawGad()` will be called by freebird framework internally. Implementations of them must be provided! The following descriptions describe the signature and behavior of these two methods.  

<a name ="API__cookRawDev"></a>
<br />
********************************************
### nc._cookRawDev(dev, rawDev, done)

Fill the data required by the `dev` instance with [netInfoObj and devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Unified-data-model#setter) via `dev.set()` method, where netInfoObj and devAttrsObj may be built from the `rawDev` data and some additional requests to the remote device. When transform procedure accomplishes, call `done(err, dev)` to pass the fullfilled `dev` instance to the framework.  

**Arguments:**  

1. `dev` (_Object_): Deivce instance.  
2. `rawDev` (_Object_): Raw device data. 
3. `done` (_Function_): `function (err, dev) {}`. Pass the fullfilled `dev` to the framework.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
// An simple implementation of the device model transformer

nc._cookRawDev = function (dev, rawDev, done) {
    dev.set('net', {
        role: 'router',
        maySleep: false,
        address: {  // Required
            permanent: rawDev.ieeeAddr,
            dynamic: rawDev.nwkAddr,
        }
    });

    dev.set('attrs', {
        manufacturer: rawDev.manufacturerName,
        model: rawDev.modelNum
    });

    done(null, dev);
};
```

<a name ="API__cookRawGad"></a>
<br />
********************************************
### nc._cookRawGad(gad, rawGad, done)

According to the low-level gadget data object `rawGad`, Use `gad.set('panel')` and `gad.set('attrs')` to fill the [**Gadget Instance Data**](https://github.com/freebirdjs/freebird-base/blob/master/docs/NetcoreBuild_cht.md#Info_Gad). At the end, call `done(err, gad)` return to netcore。  
    - According to `rawGad` content, ues `gad.set('panel')` and `gad.set('attrs')` fill in the gadget attributes. Then call `done(err, dev)` and fill the of the `gad` to netcore.

**Arguments:**  

1. `gad` (_Object_): gadget instance. 
2. `rawGad` (_Object_): Raw gadget data object.  
3. `done` (_Function_): `function (err, gad) {}`. Return `gad` to netcore.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
nc._cookRawGad = function (gad, rawGad, done) {
    gad.set('panel', {
        profile: 'home',
        classId: 'presence'
    });

    gad.set('attrs', {
        dInState: 5500,
        counter: 5501,
        counterReset: 5505
    });

    done(null, gad);
};
```