Represents a VibHub program stage. Can be imported by name such as `import VhStage as Stage from 'https://vibhub.io/cdn/vh-socket.js';`

## Useful members
These are useful class members. Please see the official API documentation for more info on what these do: https://github.com/JasXSL/VibHub-Client/wiki/REST-Program-API

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| intensity | VhRandObject/int | 0 | Vibration intensity. |
| duration | VhRandObject/int | 0 | Vibration duration in milliseconds. |
| easing | string | "Linear.None" | Easing type. |
| repeats | VhRandObject/int | 0 | Nr times to repeat the stage. |
| yoyo | boolean | false | Whether to go back and forth when repeating. |


## Useful methods
These are the methods you probably want to use.

| Method | Async | Args | Description |
| --- | --- | --- | --- |
| constructor | no | object settings | Creates a new program stage. settings is a generic object. The keys available are the members listed above. |

## Internal methods
These are used internally, they're listed here so you don't accidentally override them.

* exportIntOrRand
* export



