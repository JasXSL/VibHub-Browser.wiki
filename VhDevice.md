An object representing a physical VibHub device. This is not exported, but is returned from VhSocket.addDevice

## Useful members
These are useful class members.

| Name | Type | Description |
| --- | --- | --- |
| id | string | Device id |
| index | int | Index on the server (you select devices when making calls with this index, but the library abstracts it away so you don't have to worry about it)
| pwm | array | An array of integers between 0 and 255. Representing the PWM on each VibHub port. Use the `set` method to change this. Note that this is only for setting via set or sendPWM. This will not track the current intensity when sending a program instead of direct values. |

## Useful methods
These are the methods you probably want to use.

| Method | Async | Args | Description |
| --- | --- | --- | --- |
| sendPWM | no | | Force-sends a PWM update of your device. This is handled automatically by the ticker in the app. But can be useful if you want to enforce a refresh. Especially handy if a device disconnects and reconnects. Then you probably want to refresh the PWMs. |
| sendProgram | no | VhProgram program | Sends a program to the device. |
| changed | no | stash = false | Checks if the pwm member has changed. This is primarily used by the ticker to only send PWM updates when a change occurs. But it might come in handy in other places. Setting stash to true will stash the changes if detected, and calling `changed` directly after will return false. |
| set | no | integer val = 0, integer channel = -1 | Sets the PWM value of one or all device channels. Val is an intensity value between 0 and 255, and channel is the channel to set between 0 and 3. Setting it to -1 will target all channels. |
| remove | yes |  | Removes this device from the app. |




## Internal methods
These are used internally, they're listed here so you don't accidentally override them.

* stashChange



