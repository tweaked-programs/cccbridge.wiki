## Description

<img align="left" width="128px" alt="[Image of Block]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/preview/source_block.png?raw=true">

The Source Block acts as a source of data for the Display Link. It transfers the stats of the display *(i.e. the size)* to the source block, which in turn **transfers the cached content to the display**. *Data is only exchanged when the cyan lamp in the Display Link flashes!*  
> Note: This can also be forced to exchange data with a Redstone signal.  
Basically, this is more or less the **[Term API](https://tweaked.cc/module/term.html)** *(but stripped down, as restrictions currently apply)*.  
  
> Note: The Source Block will also send a "monitor_resize" event, whenever the display size of the target changes.
  
## Example
<img width="512px" alt="[Preview of linked gif]" src="https://user-images.githubusercontent.com/53350357/204658687-1082c939-37ed-4ac2-905d-a4619a19de99.png">  

This is the [code](https://gist.github.com/1Turtle/cc9414d1488489d3aff5f36a99bcc3ab), that the computer in the [gif](https://tweaked-programs.cc/content/images/size/w1000/2022/08/example-1-1.gif) uses.  
  
## Recipe  
This is how you craft it:  
```
4x Gold [S]heet                   |   SFS
2x [P]aper                        |   PBP
1x [F]loppy Disk                  |   SGS
1x Brass [C]asing                 |
1x [G]lass                        |
```  
<img alt="[Recipe]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/recipe/source_block.png?raw=true">
  
## Index
|                      |                                                                            |
|----------------------|----------------------------------------------------------------------------|
| [setCursorPos(nX, nY)](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-setcursorposnx-ny) | Sets the position of the cursor. term.write will begin from this position. |
| [write(sText)](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-writestext)         | Will write the given input to the linked display.                          |
| [scroll(yDiff)](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-scrollydiff)        | Scrolls the displays content vertically for [yDiff] lines.                 |
| [clear()]( https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-clear  )              | Clears the whole screen.                                                   |
| [clearLine()](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-clearline)          | Clears the line at the cursor position.                                    |
| [getLine(nY)](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-getlineny)          | Returns the line at the wanted display position.                           |
| [getCursorPos()](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-getcursorpos)       | Returns the current current cursor position.                               |
| [getSize()](https://github.com/tweaked-programs/cccbridge/wiki/Source-Block#-getsize)            | Returns the current display size.                                          |

## Functions

### § setCursorPos(nX, nY)  
Sets the position of the cursor. term.write will begin from this position.  

**Parameters**  
1. nX : `number`  The new x position of the cursor.  
2. nY : `number`  The new y position of the cursor.  
  
  
***

### § write(sText)  
Will write the given input to the linked display.  

**Parameters**  
1. sText : `string`  The string to be written.  
  
  
***

### § scroll(yDiff)  
Scrolls the displays content vertically for [yDiff] lines.  

**Parameters**  
1. yDiff : `number`  How many lines will the displpay scroll.  
  
  
***

### § clear()  
Clears the whole screen.  
  
  
***

### § clearLine()  
Clears the line at the cursor position.  
  
  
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

### § getCursorPos()  
Returns the current current cursor position.  

**Returns**  
1. `number`  The current x position of the cursor.  
2. `number`  The current y position of the cursor.  
  
  

***

### § getSize()  
Returns the current display size.  
> Note: only updates when the Display Link's lamp blinks aka. if it transfers data!  

**Returns**  
1. `number`  Width of display.  
2. `number`  Height of display.  