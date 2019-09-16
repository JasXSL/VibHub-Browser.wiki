Represents a VibHub program. It contains VhStage objects. Can be imported by name such as `import VhProgram as Program from 'https://vibhub.io/cdn/vh-socket.js';`

## Useful members
These are useful class members.

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| port | int | 0 | Bitwise combination of ports to affect. 0 or lower means all. |
| repeats | int | 0 | How many times to repeat the program. |
| stages | array | [] | An array of VhStage objects representing the stages of the program. |

## Useful methods
These are the methods you probably want to use.

| Method | Async | Args | Description |
| --- | --- | --- | --- |
| constructor | no | array/int ports, int repeats | Creates a new program |
| setPorts | no | array/int ports | Sets the ports to target. Ports is a bitwise combination starting at 1 for port 0, 2 for port 1, 4 for port 2 etc. Ports can also be an array of the actual ports. Such as [0,1] to target the first and second port. |
| addStage | no | VhStage stageOne, VhStage stageTwo... | Accepts a variable length of arguments, each being a VhStage object that you want to add to the program. |

## Internal methods
These are used internally, they're listed here so you don't accidentally override them.

* export



