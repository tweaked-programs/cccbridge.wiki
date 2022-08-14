## Description

<img align="left" width="128px" alt="Image of Block" src="https://github.com/tweaked-programs/cccbridge/blob/1.18.2-fabric/docs/source_block.png?raw=true">

The Source Block identifies itself as a source of data for the Display Link. It transfers the stats of the display *(i.e. the size)* to the source block, which in turn **transfers the cached content to the display**. *Data is only exchanged when the cyan lamp in the Display Link flashes!*  
> Note: This can also be forced to exchange data with a Redstone signal.  

**WARNING! The block stores the content only temporarily! If the chunks are no longer loaded, the content is lost without further intervention!**  
  
## Example
![Computer running on a Create Display](https://tweaked-programs.cc/content/images/size/w1000/2022/08/example-1-1.gif)  
This is the [code](https://devbin.dev/QmqbqzuI), that the computer in the [gif](https://tweaked-programs.cc/content/images/size/w1000/2022/08/example-1-1.gif) uses.  
  
## Peripheral
The peripheral is called `"create_source"`. It can be attatched like any other.
The temporarily stored content in the block can be manipulated via the peripheral. The commands provided for this are listed in detail below. Basically, however, this is more or less the **[Term API](https://tweaked.cc/module/term.html)** *(but stripped down, as restrictions currently apply)*.  
  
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

***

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