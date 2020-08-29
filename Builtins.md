# Builtins
What follows are all of the builtin operations

## Variables
### pi
First 40 digits of pi
### e
First 40 digits of Euler's Number
### phi
First 40 digits of the Golden Ratio
### c
An empty string

## Functions
### Maximum function
```
max(_) := (:<):{
```
### Minimum function
```
min(_) := (:>):{
```
### Print to stdout
* `out` -> print with newline
### Read stdin
* `in` -> separated by line
### Interleave string
```
intr(_, sep) := (|\ (@| sep))
```
### Factorial function
```
fact(_) := (*\ 1=>)
```
### Find mean of array
```
mean(_) := (+\) / #
```
### Find mode of array
```
mode(_) := (:> :@) :{:{
```
### Get standard deviation of array
```
sdev(_) := :/mean (n{:*n - .mean}\)
```