This is the default export. You can import it like `import VhLib from 'https://vibhub.io/cdn/vh-socket.js';`
The point of this script is to be extended, such as: `class App extends VhLib{}`
Then you override some of the methods by defining them in your extended class. See Overridable Methods below.

## Built in methods
These are methods you probably don't want to redefine.

| Method | Async | Args | Description |
| --- | --- | --- | --- |
| constructor | no | string appName, string server = "https://vibhub.io", int port = 443, int fps = 30 | Class constructor. appName is the name of your app, server is the VibHub server to use, port is the server port to connect to, fps is the refresh rate for automated intensity sending. |
| begin | yes |  | Call to add the socket.io script and connect to the server. Wait for it to finish before adding any devices. |
| addDevice | yes | string deviceID | Adds a new device to your app. Returns a VhDevice object with your device. |
| wipeDevices | yes | | Removes all devices from your app |
| getDevice | no | string deviceID | Searches for a device added to this app, returns a VhDevice if found, or undefined if not found |
| sendCustomMessage | no | VhDevice device, var data | Sends a custom message to a homebrew VibHub device. Official devices don't support this feature |


## Overridable Methods
These are methods you want to redefine in the extending class.

| Method | Args | Description |
| --- | --- | --- |
| onDeviceOnline | VhDevice device | A device has come online. |
| onDeviceOffline | VhDevice device | A device has gone offline. Note that this device may be a new empty VhDevice with only id set on it. |
| onCustomMessage | string deviceID, string socketID, var data | A custom message has been received (modified VibHubs only) |
| onTick |  | Raised before a new frame is triggered (based on FPS set in constructor). |


## Internal methods
These are used internally, they're listed here so you don't accidentally override them.

* setName
* handleNewIndex
* sendPWM
* sendProgram
* remDevice
* tick
* _addScript



