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

## End
We use the standard END command to end the program  

This code will End after 1 second:  
```basic
SLEEP 1000
END
SLEEP 1000 ' This wont run cause the program ended before this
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