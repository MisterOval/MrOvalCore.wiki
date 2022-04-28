# createRectButton
### Creates a rectangle button that enlarges a little bit when hovered over, it can have rounded corners, color, text color, and text size.

## Usage

**Put inside an if statement, it will return true or false when clicked on.**

## Example:

if(createRectButton(width/2-width/4,height/2+height/4,190,70,30,"Start Sort",null,null,null)){<br/>
textAlign(LEFT);<br/>
startSort = true;<br/>
}

![image](https://user-images.githubusercontent.com/67367236/161277605-ce0019c0-eb72-43b1-8057-b07b038ad37b.png)

## Syntax

### `createRectButton(x,y,width,height,cornerRadius,textWritten,textSize,textColor,rectColor);`

## Parameters

### x and y

#### expects int or float

location of button

### width and height

#### expects int or float

size of button

### cornerRadius

#### expects int or float

the radius of the corners of the button, funnily enough, I don't really know how to do the math to see what fits, or what looks best, but 50 - 70 usually does me good

### textWritten

#### expects string

what the text in the button is, **text doesn't wrap so you will have to but line breaks in manually, (may change eventually, i'll update this if it does)**

### textSize (optional, set to "null" to use default, or just leave this and the next two off for defaults)

#### expects int or float, or null

the size of the text, default is 15

### textColor (optional, set to "null" to use default, or just leave textSize, textColor, and rectColor off for the defaults)

#### expects "color()" [color() syntax](https://p5js.org/reference/#/p5/color), or null

the color of the text

### rectColor (optional, set to "null" to use default, or just leave textSize, textColor, and rectColor off for the defaults)

#### expects "color()" [color() syntax](https://p5js.org/reference/#/p5/color), or null

the color of the button

##### I just noticed how unsatisfying the word color is
##### Zack Reavis