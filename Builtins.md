# Builtins
What follows are all of the builtin operations

## Variables
### pi
First 40 digits of pi
### E
First 40 digits of Euler's Number
### a
Empty array
### c
Empty string
### Fi
"Fizz"
### Bu
"Buzz"

## Functions
### Print to stdout
* `o` -> print with newline
### Factorial function
```
f := {*\~}
```
### Find mean of array
```
me := {(+\) / (#)}
```
### Get standard deviation of array
Currently broken
```
sdev := {:/(n{:*(n-.me)}\).me}
```