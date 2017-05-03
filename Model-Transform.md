### Transform 

* `nc._cookRawDev(dev, rawDev, done)`
    - According to `rawDev` content, ues `dev.set('net')` and `dev.set('attrs')` fill in the device attributes. Then call `done(err, dev)` and fill the of the `dev` to netcore.
* `nc._cookRawGad(gad, rawGad, done)`
    - According to `rawGad` content, ues `gad.set('panel')` and `gad.set('attrs')` fill in the gadget attributes. Then call `done(err, dev)` and fill the of the `gad` to netcore.


<a name ="API__cookRawDev"></a>
********************************************
### _cookRawDev(dev, rawDev, done)

According to the low-level device data object `rawDev`, use `dev.set('net')` and `dev.set('attrs')` to fill the [**Device  Instance Data**](https://github.com/freebirdjs/freebird-base/blob/master/docs/NetcoreBuild_cht.md#Info_Dev). At the end, call `done(err, dev)` return to netcore。  

**Arguments:**  

1. `dev` (_Object_): Deivce instance.  
2. `rawDev` (_Object_): Raw device data object. 
3. `done` (_Function_): `function (err, dev) {}`. Return `dev` to netcore.

**Returns:**  

* _none_  

**Examples:**  
  
```js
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
### _cookRawGad(gad, rawGad, done)

According to the low-level gadget data object `rawGad`, Use `gad.set('panel')` and `gad.set('attrs')` to fill the [**Gadget Instance Data**](https://github.com/freebirdjs/freebird-base/blob/master/docs/NetcoreBuild_cht.md#Info_Gad). At the end, call `done(err, gad)` return to netcore。  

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