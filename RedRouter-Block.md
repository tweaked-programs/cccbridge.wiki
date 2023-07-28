## Description

<img align="left" width="128px" alt="[Image of Block]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/preview/redrouter_block.png?raw=true">

The RedRouter Block is a peripheral that can interact with Redstone in the world using the same [Redstone API](https://tweaked.cc/module/redstone.html) _(except for Bundled Cable features and getSides)_.
By connecting it to a Computer, every side can be configured to send and receive redstone power.

Example: ``setOutput("left",true)`` sets the left side of the block **_(not your left)_** to maximum redstone power *(aka. 15)*.
Getting redstone power from the world as input is also possible. ``getAnalogInput("back")`` will return the current redstone power from the blocks back. _(its not the same as ``getAnalogOutput``, as this is only the configured power to send out, and not what you are receiving)_  
  
## Recipe
This is how you craft it:  
```
4x [A]ndesite Alloy               |   ARA
4x [R]edstone Torch               |   RMR
1x [M]onitor                      |   ARA
```  
<img alt="[Recipe]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/recipe/redrouter_block.png?raw=true">
  
## Metadata
| | |
|-|-|
|Peripheral|v1|
|Attach name|`redrouter`|

## Events
The RedRouter can send the following event:
| Name | Description | Parameter 1 |
|------|-------------|------------|
| `"redstone"` | Whenever a redstone signal has changed. | `string`: attatched_name |

## Functions
### Index
|                      |                                                                            |
|----------------------|----------------------------------------------------------------------------|
| [setOutput(side, on)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-setOutputside-on) | Toggles a redstone signal for a specific side.   |
| [setAnalogOutput(side, value)]( https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-setAnalogOutputside-value  )              | Set a redstone signal strength for a specific side.                                                     |
| [getOutput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getOutputside)          | Get the current redstone output of a specific side. *(see ``setOutput``)*                                      |
| [getInput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getInputside)          | Get the current redstone input of a specific side.                           |
| [getAnalogOutput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getAnalogOutputside)       | Get the redstone output signal strength for a specific side.  *(see ``setAnalogOutput``)*                               |
| [getAnalogInput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getAnalogInputside)            | Get the redstone input signal strength for a specific side.                                          |

---

### § setOutput(side, on)  
Toggles a redstone signal for a specific side.  

**Parameters**  
1. side : `string`  The side to set.  
2. on: `boolean`  The signals state true(15) / false(0)  
  
***

### § setAnalogOutput(side, value)  
Set a redstone signal strength for a specific side.  

**Parameters**  
1. side : `string`  The side to set.  
1. value : `number`  The signal strength between 0 and 15.

**Throws**
 * If `value` is not between 0 and 15.
  
***

### § getOutput(side)  
Get the current redstone output of a specific side. *(see ``setOutput``)*  

**Parameters**  
1. side : `string`  The side to get.  

**Returns**
1. `boolean`  Whether the redstone output is on or off.  
  
***

### § getInput(side)  
Get the current redstone input of a specific side.  

**Parameters**  
1. side : `string`  The side to get.  

**Returns**
1. `boolean`  Whether the redstone input is on or off.  
  
***

### § getAnalogOutput(side)  
Get the redstone output signal strength for a specific side.  *(see ``setAnalogOutput``)*  

**Parameters**  
1. side : `string`  The side to get.  

**Returns**  
1. `number`  The output signal strength, between 0 and 15.  
  
***

### § getAnalogInput(side)  
Get the redstone input signal strength for a specific side.  

**Parameters**  
1. side : `string`  The side to get.  

**Returns**  
1. `number`  The input signal strength, between 0 and 15.  
  
***