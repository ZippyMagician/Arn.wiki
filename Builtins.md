# Builtins
What follows are all of the builtin operations

## Variables
### pi
First 20 digits of pi
### e
First 20 digits of Euler's Number
### c
An empty string

## Functions
### Maximum function
```
max(_) := :<(?0
```
### Minimum function
```
min(_) := :>(?0
```
### Print to stdout
* `out` -> print with space
* `outl` -> print with newline
### Read stdin
* `in` -> separated by line
### Interleave string
```
intr(_, sep) := |{|sep}\ :! c
```
### Factorial function
```
fact(_) := *\ 1=>
```
### Find mean of array
```
mean(_) := (+\) / #
```
### Find mode of array
```
mode(_) := :> :@ :{:{