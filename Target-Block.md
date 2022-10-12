## Description

<img align="left" width="128px" alt="[Image of Block]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/preview/target_block.png?raw=true">

The Target Block **pretends to be a display** *(aka. target)* for the Display Link. This way, the **content of Source Blocks can be collected** and then processed as desired. The principle here is the same as with the [Source Block](https://github.com/tweaked-programs/cccbridge/wiki/Source-Target-Block#source-block): *Data is always transmitted when the lamp flashes. both that of Source Blocks and the stats of the emulated screen, the Target Block provides.*

A emulated screen has **24 lines**, which could be divided into different sources. However, a source can also use several ones. To define on which line a Source Block starts, this can be configured in the related display link.
  
## Recipe  
This is how you craft it:  
```
1x [S]ource Block                 |   S..
                                  |   ...
                                  |   ...
```  
> Note: It is shapeless and reversable to a [Source Block](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#recipe) again by placing back the Target Block in a Crafting Table.
<img alt="[Recipe]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/recipe/target_block.png?raw=true">
  
## Index
|              |                                                  |
|--------------|--------------------------------------------------|
| [clear()](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-clear)      | Clears the whole screen.                         |
| [clearLine()](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-clearline)  | Clears the line at the given y position.         |
| [getLine(nY)](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-getlineny)  | Returns the line at the wanted display position. |
| [getSize()](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-getsize)    | Returns the current display size.                |
| [setWidth(nW)](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-setwidthnw) | Sets the new width of the display.               |

## Functions

### § clear()  
Clears the whole screen.  
  
  
***

### § clearLine(nY)  
Clears the line at the cursor position.  
  
**Parameters**
1. nY : number  Y position of the to be cleared line.
  
  
***

### § getLine(nY)  
Returns the line at the wanted display position.  

**Parameters**  
1. nY : `number`  the y position on the display.  

**Returns**  
1. `string`  The line at n> position.  

**Throws**  
* If the given line position is out of bounds.  
  
  
***

### § getSize()  
Returns the current display size.  
> Note: only updates when the Display Link's lamp blinks aka. if it transfers data!  

**Returns**  
1. `number`  Width of display.  
2. `number`  Height of display.  
  
  
***

### § setWidth(nW)
Sets the new width of the display. Cannot be larger than `164` chars.  

**Parameters**
1. nWidth : `number`  The new width of the display.

**Returns**
1. `boolean`  true if the change got applied; false if not.
2. `?string`  May give more details when failed.

**Throws**
* When the given width is invalid.