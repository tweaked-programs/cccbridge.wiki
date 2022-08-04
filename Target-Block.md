## Description

<img align="left" width="128px" alt="Image of Block" src="https://github.com/tweaked-programs/cccbridge/blob/1.18.2-fabric/docs/target_block.png?raw=true">

The Target Block **pretends to be a display** *(aka. target)* for the Display Link. This way, the **content of Source Blocks can be collected** and then processed as desired. The principle here is the same as with the [Source Block](https://github.com/tweaked-programs/cccbridge/wiki/Source-Target-Block#source-block): *Data is always transmitted when the lamp flashes. both that of Source Blocks and the stats of the emulated screen, the Target Block provides.*

A emulated screen has **16 lines**, which could be divided into different sources. However, a source block can also use several. To define on which line a Source Block starts, this can be configured in the related display link.

**WARNING! Like a real Terminial would, the data is lost when the chunks are unloaded.**
## Peripheral
The periphal is called `"create_target"` and can be attatched like any other.
The provided commands are detailed descriped bellow.
|              |                                                  |
|--------------|--------------------------------------------------|
| [clear()](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-clear)      | Clears the whole screen.                         |
| [clearLine()](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-clearline)  | Clears the line at the given y position.         |
| [getLine(nY)](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-getlineny)  | Returns the line at the wanted display position. |
| [getSize()](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-getsize)    | Returns the current display size.                |
| [setWidth(nW)](https://github.com/tweaked-programs/cccbridge/wiki/Target-Block#-setwidthnw) | Sets the new width of the display.               |

***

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