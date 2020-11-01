# Syntax
What follows is a run-down of the entire base-syntax of **Arn**

## Data types
| Type | Syntax |
| :--: | :----: |
| String | `" text "` |
| Compressed String | <code>\` text \`</code> -> Capitalize first word<br>`' text '` -> Capitalize all words |
| Int | 1, 35, 7e6, etc |
| Float | 1.345 |
| Array | [5 "hello" 36.5] |
| Boolean | t, f |

## Important punctuation
Any bracket, parenthesis, or quotations don't have to be terminated if they go to the end of the program. Most spaces in programs can be removed without issues due to Arn's method of parsing punctuation and other scalars.
### func(args) := body
Declares a function called func with args that runs body.
### a : b
Declares variable a with value of variable b
### (a b c)
Evaluates expressions a, b, and c as one expression, return c.

## Tips/Information
### Functions
Defined in a manner similar to: `zip(_, y) := @ y` and called like this: `zip [1 2] [3 4]
### Prefixes, Infixes, and Suffixes
Similar to **Raku's** system
These will greatly shorten different operations that would otherwise be much longer
### Tips for golfing
#### Variable assumptions
Naming a variable/arg \_ will result in the following: it is assumed in any op where it is missing. Take this example:
```
a : 14 
_ : 3 
out + a 
```
You can see that the \_ does not need to be explicitly passed to the infix `+`, it is assumed.
#### Blocks
You can precede a block with a character; this character will automatically be assigned the next value in the iteration (provide nothing for \_ to be assumed, recommended in most circumstances).
#### STDIN
The input will automatically be assigned to variable \_ on run.You can also explicitly use `in`. If there is only one line of input, in is a string. Otherwise, it is an array.
#### Casting
Using a prefix, suffix, or infix that takes in a string/int and providing an array works. It will automatically use the first element of the array for the calculation. Inversely, using a string/int instead of a string will result in the string being split every space if there are some and every character if there is no space(s).
### Printing
The final value of a program is automatically printed to stdout on termination of a program unless the final expression is followed by a semicolon.
Users may also manually print to stdout using the builtin `out`/`outl` functions

## Precedence
Arn features 11 different precedence levels (if that sounds like a lot, keep in mind Javascript has 20 and Python has 18).
| `A` | `B` | `C` | `D` | `E` | `F` | `G` | `H` | `I` | `J` | `K` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `.` | `^` | `*`, `/` | `%`, `z` | `:\|`, `:!` | `+`, `-`, `,` | `=>`, `->`, `~`, `#`, `;`, `:_`, `.@`, `.\|`, `.<` | `:n`, `:s`, `:}`, `:{`, `.}`, `.{`, `:@`, `^*`, `\|`, `&.`, `:i`, `!`, `n_`, `$`, `\`, `!!`, `:v`, `:^`, `++`, `--`, `:*`, `:/`, `:+`, `:-`, `:>`, `:<`, `\|:`, `$:`, `?.`, `#.`, `*.` | `=`, `!=`, `<`, `<=`, `>`, `>=` | `&&`, `\|\|` | `:`, `:=`, `@`|

Fixes that come first in this table will take priority over a different fix. For example
```
3 + 4 . fact
```
Will parse as
```
3 + (4 . fact)
```
Because the `.` has a higher precedence then the `+`.