Represents a VibHub RandObject, these are used to create randomness in your programs. Can be imported by name such as `import VhRandObject as RandObject from 'https://vibhub.io/cdn/vh-socket.js';`

## Useful members
These are useful class members. Please see the official API documentation for more info on what these do: https://github.com/JasXSL/VibHub-Client/wiki/REST-Program-API

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| min | int | 0 | Min value to randomize. |
| max | int | 0 | Max value to randomize. |
| offset | int | 0 | Gets added to the output. Useful when you're using multi to create odd numbers for an instance. |
| multi | int | 0 | Multiplier for the base random number. |


## Useful methods
These are the methods you probably want to use.

| Method | Async | Args | Description |
| --- | --- | --- | --- |
| constructor | no | object settings | Creates a new randobject. settings is a generic object. The keys available are the members listed above. |

## Internal methods
These are used internally, they're listed here so you don't accidentally override them.

* export



