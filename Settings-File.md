The settings file is named ```settings.ini``` and will be generated using defaults if it is not found. Its location is either inside of *My Documents/My Games/Art of the Rail* or wherever the ```-localFolder "{path}"``` [[parameter|Startup Parameters]] is set. Some settings will only be properly applied after a restart of the game. Most settings can be changed in the game console using the ```set {name} {value}``` [[console command|Console Commands]].

## List of Key Settings

### System

| Setting | Type | Description |
| ------------------------------ |:-----------------:|-----------------------------------------------------------------------------------|
| VehicleWorkerThreads | integer | How many thread workers can be created to move vehicles. Defaults to 75% of the available [logical processors](https://unix.stackexchange.com/questions/88283/so-what-are-logical-cpu-cores-as-opposed-to-physical-cpu-cores) on the machine. Setting this to values higher than the number of logical processors is inefficient. |
| AutosaveInterval | string | Ingame period during which an autosave should occur, can be: *Never, Daily, Weekly, Monthly, HalfYearly, Yearly*. |
| TrafficSide | string | Which side of the road traffic will drive on, can be: *RightHand* or *LeftHand*. |


### Server

| Setting | Type | Description |
| ------------------------------ |:-----------------:|-----------------------------------------------------------------------------------|
| HostName | string | Name of the host, and can be overwritten or directly set instead using a provided startup parameter. This is shown in the server browser. |
| HostAddress | string | The address where the server will be connected. If blank, the master server will use the address it receives messages from. This can be a url or Ip Address. Useful to set if you have a domain name for your server, or it is mapped differently locally. For now it must be resolvable as an ipV4 |
| HostPort | integer | The external port, utilizing UDP, which the server will communicate with. All messages are set using UDP. |
| NetworkTick | integer | The time between packaging and sending of server state to clients, in miliseconds. So if set to ```100``` then the server will send the packaged state update every 100ms, in other words ten times per second. Lower numbers have an impact on bandwidth. There is little use in values below 50ms, above 100ms players may notice lag. The network update is heavily compressed and optimized in an attempt to send as little information as possible, but the amount of data will steadily increase over time as more vehicles are made in the world. |
| FragmentSize | integer | The maximum size of a fragment the server will send in bytes. This should not exceed the [MTU](https://en.wikipedia.org/wiki/Maximum_transmission_unit) for the connection with typical clients. For most connections a value of ```1200 bytes``` (default value) is recommended. A value of ```1400 bytes``` might be better for non-public games with friends where you all have reliable connections. Unreliable ipv4 only connections should use a value of around ```500 bytes```. Lower values are more inefficient to send, but more efficient to resend if packets are lost. The game technically supports [Jumbo Frames](https://en.wikipedia.org/wiki/Jumbo_frame) but all clients would need to be able to utilize this to receive the benefit. If you exceed the local MTU, packets will be rejected and you will have a lot of error spam in the log warning you. |