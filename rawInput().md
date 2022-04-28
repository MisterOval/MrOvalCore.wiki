# rawInput

### takes input based on set parameters and returns a string.

## Usage

**returns string, can be used in if statements, or set to a variable, or just used as a string.**

## Example

if(rawInput(ints, 3, 10)){  

}  

print(rawInput(ints, 3, 10));  

variable = rawInput(ints, 3, 10);

## Syntax

### rawInput(acceptedValues, maxLength, maxValue);

## Parameters

### acceptedValues

#### expects array of values, I recommend using the constants in this library, can be an array of just 1 value, but why would you do that.

what values can be accepted to be use

### maxLength

#### expects an int

how many characters until it resets

### maxValue

#### expects an int

largest value the input can be, not optional, only works if the acceptedValues = ints

##### I just noticed that when I first made this function, I made it way to complicated.
##### Zack Reavis
