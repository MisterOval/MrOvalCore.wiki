# Getting Started
## First off this requires p5.js, [Online Editor Here](https://editor.p5js.org/), or just use these cdns in your html file: 
###  https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.0/p5.js
###  https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.0/addons/p5.sound.min.js

## To use MOC you can either put the "Core.js" file into your folder with your sketch file, or make a file in p5.js and copy the code in there. Or put this cdn into your html file, if it doesn't work check [Adding MrOvalCore to your projects!](https://github.com/MisterOval/MrOvalCore/wiki/Adding-MrOvalCore-to-your-projects!).
### https://cdn.jsdelivr.net/gh/MisterOval/MrOvalCore@master/Core.js

## In your setup function put `mOCSetup();`
### this makes basically everything work. 

## less projects use this but for safety do `mOCContinue();` in your draw function

## To make sure that it loaded just do:
### `if(createRectButton(width/2,height/2,190,70,30,"Test"){console.log("Working!");}`
### Then click it.