# Syntax
What follows is a run-down of the entire base-syntax of **Arn**

## Data types
| Type | Syntax |
| :--: | :----: |
| String | `" text "` |
| Int | 1, 35, 7e6, _54, etc |
| Array | [5 "hello" _4] |
| Boolean | 1 -> true, 0 -> false |

## Important punctuation
Any bracket, parenthesis, or quotations don't have to be terminated if they go to the end of the program. Most spaces in programs can be removed without issues due to Arn's method of parsing punctuation and other scalars.
### a := b
**TODO**
Declares entry named a with stored node b. Can be run as a function or passed normally
### (a, b, c)
Evaluates expressions a, b, and c as one expression, return c.

## Tips/Information
### Prefixes, Infixes, and Suffixes
Similar to **Raku's** system
These will greatly shorten different operations that would otherwise be much longer
### Tips for golfing
#### Variable assumptions
Naming a variable/arg \_ will result in the following: it is assumed in any op where it is missing. Take this example:
```
a := 14 
_ := 3 
out + a 
```
You can see that the \_ does not need to be explicitly passed to the infix `+`, it is assumed.
#### Blocks
You can precede a block with a character; this character will automatically be assigned the next value in the iteration (provide nothing for \_ to be assumed, recommended in most circumstances).
#### STDIN
The input will automatically be assigned to variable \_ on run. If there is only one line of input, in is a string. Otherwise, it is an array.
#### Casting
Using a prefix, suffix, or infix that takes in a string/int and providing an array works. It will automatically use the first element of the array for the calculation. Inversely, using a string/int instead of a string will result in the string being split every space if there are some and every character if there is no space(s).
### Printing
The final value of a program is automatically printed to stdout on termination of a program.
Users may also manually print to stdout using the builtin `o` function

## Precedence
Arn features 11 different precedence levels. You can view them on the [Commands](https://github.com/ZippyMagician/Arn/wiki/Commands) page.
Fixes with a higher precedence are evaluated before lower precedence. For instance:
```
3 + 4 . f
```
Will parse as
```
3 + (4 . f)
```
Because the `.` has a higher precedence then the `+`.