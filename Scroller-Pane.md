## Description

<img align="left" width="128px" alt="[Image of Pane]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/preview/scroller_pane.png?raw=true">

The Scroller Pane is a peripheral that acts as a HID *(Human Interface Device)*. When a player is looking at it, they see the current selected number from -15 to 15 and can select a different number by scrolling with the mouse wheel on it, if it is not locked.
It can only be attatched from behind (😏) and can be placed from any angle.  

> 👉 Tipp: Holding shift while scrolling will scroll in 0.1 steps!  
  
⠀  
⠀  
⠀  
## Recipe  
This is how you craft it:  
```
6x [B]rass Nugget                 |   BPB
1x [P]recision Mechanism          |   BCB
1x Brass [C]asing                 |   BWB
1x [W]ired Modem                  |
```  
<img alt="[Recipe]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/recipe/scroller_pane.png?raw=true">
  
## Index
|                      |                                                                            |
|----------------------|----------------------------------------------------------------------------|
| [getValue()](https://github.com/tweaked-programs/cccbridge/wiki/Scroller-Pane#-getValue) | Returns the current value of the Scroller Pane.   |
| [setValue(value)]( https://github.com/tweaked-programs/cccbridge/wiki/Scroller-Pane#-setValuevalue  )              | Sets a new value for the Scroller Pane.                                                     |
| [isLocked()](https://github.com/tweaked-programs/cccbridge/wiki/Scroller-Pane#-isLocked)          | Returns whether the Scroller Pane is locked or not.                                       |
| [setLock(state)](https://github.com/tweaked-programs/cccbridge/wiki/Scroller-Pane#-setLockstate)          | Unlocks the Scroller Pane with state=``false`` *(default)* or locks it with state=``true``.                           |

## Functions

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