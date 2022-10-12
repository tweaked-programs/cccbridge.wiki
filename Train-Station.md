## Description

<img align="left" width="128px" alt="[Image of Block]" src="https://github.com/tweaked-programs/cccbridge/blob/current/docs/preview/train_station.png?raw=true">

The Train Station is a block that already comes with Create. It basically handles *(like the name says)* train stations. But now, it has a peripheral too! It can be attatched to a Computer and this way programmed now.
  
⠀  
⠀  
⠀  
⠀  

## Index
| | |
|:----|:----|
|[assemble()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-assemble)|Assembles a train.|
|[disassemble()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-disassemble)|Disassembles a train.|
|[getStationName()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-getStationName)|Returns the current station name.|
|[getTrainName()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-getTrainName)|Returns the current trains name.|
|[setStationName(name)](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-setStationNamename)|Sets the stations name.|
|[setTrainName(name)](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-setTrainNamename)|Sets the current trains name.|
[getBogeys()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-getBogeys)|Gets the number of Bogeys attached to the current train.|
|[getPresentTrain()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-getPresentTrain)|Returns boolean whether a train os present or not.|
|[clearSchedule()](https://github.com/tweaked-programs/cccbridge/wiki/Train-Station#-clearSchedule)|Clears the schedule saved in the station.|



## Functions

### § assemble()  
Assembles a train.  

**Returns**  
1. `boolean`  Whether it was successful or not.  
2. `string`  The message *(why it didnt work for example)*.  
  
***

### § disassemble()  
Disassembles a train.  

**Returns**  
1. `boolean`  Whether it was successful or not.  
2. `string`  The message (why it didnt work for example).  
  
***

### § getStationName()  
Returns the current station name.  

**Returns**  
1. `string`  The name of the station.  
  
***

### § getTrainName()  
Returns the current trains name.  

**Returns**  
1. `string`  The name of the train.  
  
***

### § setStationName(name)  
Sets the stations name.  

**Pararmeters**  
1. `string` : The new name.

**Returns**  
1. `boolean`  Whether it was successful or not.
  
***


### § setTrainName(name)  
Sets the current trains name.  

**Pararmeters**  
1. `string` : The new name.  

**Returns**  
1. `boolean`  Whether it was successful or not.  
2. 'string'  The message (why it didnt work for example).  
  
***

### § getBogeys()  
Gets the number of Bogeys attached to the current train.  

**Returns**  
1. `number`  The number of Bogeys.  
  
***

### § getPresentTrain()  
Returns boolean whether a train os present or not.  

**Returns**  
1. `boolean`  `true` for a present train and `false` if not.  
  
***

### § clearSchedule()  
Clears the schedule saved in the station.  
  
***