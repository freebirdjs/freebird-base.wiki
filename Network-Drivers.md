* Network Drivers, package the driver with Object `{start, stop, reset, permitJoin, remove, ban, unban, ping}`, then use `nc.registerNetDrivers(netDrvs)` to register with netcore.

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

