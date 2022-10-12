## Description

<img align="left" width="128px" alt="[Image of Block]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/preview/redrouter_block.png?raw=true">

The RedRouter Block is a Peripheral with the same features as the [Redstone API](https://tweaked.cc/module/redstone.html) *(except for Bundled Cable features and getSides)*.
By attatching it to a Computer, every side can be configured.  
Example: ``setOutput("left",true)`` sets the left side of the block *(not your left)* to redstone power 15 *(max)*.
Getting input is also possible. ``getAnalogInput("back")`` will return the current redstone power from the blocks back. *(its not the same as ``getAnalogOutput``, as this is only the theoretical wanted power, that can be set)*  
  
## Recipe
This is how you craft it:  
```
4x [A]ndesite Alloy               |   ARA
4x [R]edstone Torch               |   RMR
1x [M]onitor                      |   ARA
```  
<img alt="[Recipe]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/recipe/redrouter_block.png?raw=true">
  
## Index
|                      |                                                                            |
|----------------------|----------------------------------------------------------------------------|
| [setOutput(side, on)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-setOutputside-on) | Toggles a redstone signal for a specific side.   |
| [setAnalogOutput(side, value)]( https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-setAnalogOutputside-value  )              | Set a redstone signal strength for a specific side.                                                     |
| [getOutput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getOutputside)          | Get the current redstone output of a specific side. *(see ``setOutput``)*                                      |
| [getInput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getInputside)          | Get the current redstone input of a specific side.                           |
| [getAnalogOutput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getAnalogOutputside)       | Get the redstone output signal strength for a specific side.  *(see ``setAnalogOutput``)*                               |
| [getAnalogInput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getAnalogInputside)            | Get the redstone input signal strength for a specific side.                                          |

## Functions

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