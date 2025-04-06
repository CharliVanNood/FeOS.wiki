Welcome, this is a quick introduction to FemC!
FemC is my custom programming language to get started with system calls and other features.
Right now the easiest way to interact with anything like printing, text color and other feature is via FemC.

The FemC syntax is quite unique, it does have some elements from lua, but overall quite different.
I initially made it as a joke which is why the syntax is so weird but I'm working on improving it.

As of now the interpreter can only handle 32 lines of code, this is cause I made it before heap allocation, I am working on a new interpreter and I will carry it over to FemC once done.
This new interpreter is BASIC and lives in it's own branch, for now it's better to use FemC as it has more functions for now.

## Comments
To create single line comments you can do this like this:  
```python
# this is a comment
#and so is this
```
This comment will persist until the end of the line, which is dictated by a \n or just multi line strings  

## Printing
Printing is quite easy, you just write print and then the condition after:
```python
print true
print 1 + 1
print 10 + 10 * 10
print 1 == 1
```

## Color
Changing the color of the console can be done with the color operator:
```python
color 15 0
```
In this code example the text color is set to 15, which is white and background color to 0 which is black.

The available colors are:
```python
Black = 0
Blue = 1
Green = 2
Cyan = 3
Red = 4
Magenta = 5
Brown = 6
LightGray = 7
DarkGray = 8
LightBlue = 9
LightGreen = 10
LightCyan = 11
LightRed = 12
Pink = 13
Yellow = 14
White = 15
```

## Loops
A loop is created like so:
```python
do
  print true
repeat 10
```
