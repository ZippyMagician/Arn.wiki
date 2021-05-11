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
*Note: the commas in the definitions are invalid syntax, they are merely there to show you that each function has a shortened and full name*
### Print to stdout
* `o`, `out` -> print with newline
### Factorial function
```
f, fact := ~||[1]&*\
```
### Find mean of array
```
me, mean := (+\)/(#
```
### Get max of array
```
ma, max := :>&:{
```
### Get min of array
```
mi, min := :<&:{
```
### Get median of array
Uses a direct numerical method
```
med, median := !#%2&&:-((:<&?--:-#)+{:<&?:-#)||:<&?:v:-#
```
### Get standard deviation of array
```
sdev := :/((@v{:*(v-me)).me
```
### Take the cartesian product of [A, B]
```
crt, cartesian := :{@a{:}@a<>}&:_
```
### Check if all items in an array are equal
```
eq, equal := :@#=1
```