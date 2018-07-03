# Javascript Files

## Non-Speech
### [index](https://github.com/hcrlab/se2_interfaces/blob/master/scripts/index.js)
The loadInterface() function is called when the body of the page is loaded, and it created the first end effector (ee) setting up the goal and the controls used to move the ee. Because the ee is created in this file, the ee can also be destroyed and recreated to change the control of the ee. 

### [ee](https://github.com/hcrlab/se2_interfaces/blob/master/scripts/ee.js)
Currently, most of the code for this repo resides within this file. EE (end effector) is responsible for creating the end effector with the desired control and creating the target pose. There are 9 possible controls, which come from the 6 found in the controlTypes array, and the fact that the 3 cursor controls can be activated by either mouseclick events, or mouseup/mousedown events. Which mode the cursor controls will use is determined by the inOneTouch boolean. 



### [grid](https://github.com/hcrlab/se2_interfaces/blob/master/scripts/grid.js)

## Speech
### [cardinalSpeech](https://github.com/hcrlab/se2_interfaces/blob/master/scripts/cardinalSpeech.js)

### [trajSpeech](https://github.com/hcrlab/se2_interfaces/blob/master/scripts/trajSpeech.js)

### [gridSpeech](https://github.com/hcrlab/se2_interfaces/blob/master/scripts/gridSpeech.js)
