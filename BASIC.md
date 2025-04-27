Welcome to BASIC, don't worry we're gonna keep this tutorial quite Basic.  

I've modeled this interpreter as much like the real Basic as possible,  

# Operators
## Comments
To create single line comments you can do this like this:  
```basic
' this is a comment
' and so is this
```
This comment will persist until the end of the line, which is dictated by a \n or just multi line strings  

## Printing
Printing is done with the `PRINT` statement, it works on most data types,  
```basic
PRINT TRUE
PRINT FALSE
PRINT "Hello World"
PRINT 1 == 2 ' which returns FALSE accordingly
```

## Boolean operations
There's a number of boolean operations available, as of writing only `==` has been enabled  
Here are some examples:
```basic
1 == 1
TRUE == FALSE
1 == 2
```

## Inversion
With the `NOT` operator it's possible to invert values, as of writing this is only on boolean values.  
Here are some examples:
```basic
PRINT NOT TRUE ' this returns False
PRINT NOT FALSE ' this returns True
```

## Variables
Variables can be created by using `=`, just place the variable name on the left and the value on the right.
Here are some examples:
```basic
a = 20
b = 10
PRINT a + b ' this returns 30
PRINT a == b ' this returns False
PRINT a + 2 ' this returns 22
```

## Loops
We have 1 type of loop as of now but there are 2 ways to use it.  
To create an infinite loop you have to use `LOOP` an example would be:  
```basic
DO
   PRINT "loop"
LOOP
```
If you want a loop with an actual set end you could do this:  
```basic
DO
   PRINT "loop"
LOOP 10
```
This will loop for 10 times

## Sleep
In our basic implementation we have the amazing command sleep,  
With sleep you can make your code wait for a certain amount of milliseconds or wait until a key press.  

This code will wait for 1 second:
```basic
SLEEP 1000
```

This code will wait until any key is pressed:
```basic
SLEEP
```

## Quit
We use the standard END command to end the program  

This code will End after 1 second:  
```basic
SLEEP 1000
QUIT
SLEEP 1000 ' This wont run cause the program ended before this
```

## Pixel
With pixel it's possible to set a pixel in the app frame  
This example will set a pixel at x:10 y:15 to color 15 which is white
```basic
PIXEL 10 15 15
```
This example will set a pixel at x:10 y:16 to color 10 which is black
```basic
PIXEL 10 16 0
```
We have 256 colors, with the get_rgb() method it's possible to select one

## Rect
With rect it's possible to create a rectangle without having to set each pixel individually  
In this example a rectangle will be drawn at x:10 y:10 with width 10 on each side and color white (15)
```basic
RECT 10 10 10 10 15
```
In this example a rectangle will be drawn at x:10 y:30 with width 10 on each side and color white (15)
```basic
RECT 10 30 10 10 15
```
In this example a rectangle will be drawn at x:10 y:30 with width 50, height 10 and color white (15)
```basic
RECT 10 30 50 10 15
```

## If
With if you can check certain conditions, just like in most programming languages
```basic
IF 1 == 1
   PRINT "1 is 1"
END
```
This will work with any bool variable or condition, just like:
```basic
a = TRUE
IF a
   PRINT "a is true"
END
```

# Examples
## Small Cookie Clicker example
This is a small cookie clicker I wrote to show the current functionality  
As of now it would run forever cause there isn't a quit command yet  
```basic
PRINT "Cookie Clicker"

cookies = 0
PRINT "Press a key for a cookie"
SLEEP ' Wait for initial key press

DO
   cookies = cookies + 1
   PRINT "+1 cookie, now:"
   PRINT cookies
   SLEEP ' Wait for a key press
LOOP
```