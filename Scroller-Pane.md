## Description

<img align="left" width="128px" alt="[Image of Pane]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/scroller_block.png?raw=true">

The Scroller Pane is a peripheral that acts as a HID *(Human Interface Device)*. When a player is looking at it, they see the current selected number from -15 to 15 and can select a different number by scrolling with the mouse wheel on it, if it is not locked.
It can only be attatched from behind (😏) and can be placed from any angle.  

> 👉 Tipp: Holding shift while scrolling will scroll in 0.1 steps!
  
|                      |                                                                            |
|----------------------|----------------------------------------------------------------------------|
| [setOutput(side, on)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-setOutputside-on) | Toggles a redstone signal for a specific side.   |
| [setAnalogOutput(side, value)]( https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-setAnalogOutputside-value  )              | Set a redstone signal strength for a specific side.                                                     |
| [getOutput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getOutputside)          | Get the current redstone output of a specific side. *(see ``setOutput``)*                                      |
| [getInput(side)](https://github.com/tweaked-programs/cccbridge/wiki/RedRouter-Block#-getInputside)          | Get the current redstone input of a specific side.                           |

***

### § getValue()  
Returns the current value of the Scroller Pane.  

**Returns**  
1. `number`  The value *(from -15.0 to 15.0)*  
  
***

### § setValue(value)
Sets a new value for the Scroller Pane.  

**Parameters**  
1. value : `number`  The new value *(Must be in between -15.0 - 15.0; will take the nearest number if not)*  
  
***

### § isLocked()
Returns whether the Scroller Pane is locked or not.  

**Returns**
1. `boolean`  The state  
  
***

### § setLock(state)  
Unlocks the Scroller Pane with state=``false`` *(default)* or locks it with state=``true``.

**Parameters**  
1. state : `boolean`  The new state for lock  

***