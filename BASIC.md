Welcome to BASIC, don't worry we're gonna keep this tutorial quite Basic.  

I've modeled this interpreter as much like the real Basic as possible,  

## Comments
To create single line comments you can do this like this:  
```
' this is a comment
' and so is this
```
This comment will persist until the end of the line, which is dictated by a \n or just multi line strings  

## Printing
Printing is done with the `PRINT` statement, it works on most data types,  
```
PRINT TRUE
PRINT FALSE
PRINT "Hello World"
PRINT 1 == 2 ' which returns FALSE accordingly
```

## Boolean operations
There's a number of boolean operations available, as of writing only `==` has been enabled
```
1 == 1
TRUE == FALSE
1 == 2
```
These are some examples