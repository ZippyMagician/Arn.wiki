# Arn tutorial
What follows is my best attempt at a tutorial for Arn. I'll try and cover everything that you'll need to actually write programs. For reference, see [this page](https://github.com/ZippyMagician/Arn/wiki/Commands) for a list of all commands, their precedence, arg count, and description. In my opinion, everything is explained well in other pages, but I admit this goes a lot more thorough.

## Basic types
Arn is composed of 3 basic types; strings, numbers, and sequences. Strings are composed simply by wrapping text in `"`. 

Numbers are a little more complicated in Arn. They can be found in any of the following forms: `5`, `5e3`, `e3`, `_5`, `_5e3`, `_5e_3`, `_e3`. The `_` attached to a number denotes a negative sign, and `e{number}` is how you write `* 10 ^ {number}` (the same as javascript). 

Finally, sequences
### Sequences
The most basic sequence in Arn is something such as this: `[1 2 3 4]`. This is a sequence with length of 4 that contains 4 numbers. For now, this is the only type that will be explained, as other concepts are required before showing the other forms sequences take
## Groups
The term group is used in Arn to mark expression(s) wrapped in either `[ ]`, `{ }`, or `( )`. We will ignore the first, and instead focus on `( )` first. After talking about expressions.
### Expressions
An expression is a chain of fixes, such as `4 + 3 + 2 / 4`. Due to how Arn parses expressions, if you want multiple expressions THAT INVOLVE OPERATIONS adjacent to one another, a `,` will do just that. For instance, `4 + 3, 2 + 1` will correctly evaluate to `7, 3`, which just yields the last expression, `3`.
### Moving on
`( )` is (also) called a group (sorry couldn't think of a better name). It works exactly as you expect. Take this math expression: `4 * 3 + 2`. If you want to multiply 4 by 3 + 2, you would write `4 * (3 + 2)` instead. These are very simple.

The next is `{ }`, which are called blocks. The most basic block looks almost identical to a group, in that it wraps some number of expressions. So what's the purpose? 
 * Firstly (this will be implemented once Arn 1.1 releases) you can call these as functions, (will be elaborated on later). 
 * Secondly, these can have a specific **key** attached to them. 

When a block is evaluated, for example `{ + 3 }`, it defaults to having a key of `_` (this is the implied **variable** in Arn, we will talk about this in the next section). You can, however, provide it it's own key, which will allow you to prevent `_` from being overriden by the block. This will allow referencing some value passed into the block *as well as* the global `_`.
## Variables
### `_`
This is the primary variable in Arn, implied. It is initialized to STDIN, and is implied whenever a value is missing from an operation. For instance, `+3` is the same as `_+3`.
### Other variables
To see other defined variables, see [this page](https://github.com/ZippyMagician/Arn/wiki/Builtins). (Once 1.1 arrives) you will be able to define variables with this syntax:
```
a := b
```
where `a` is the variable name and `b` is the value it will hold.
## Again, Sequences
Now we can explain the other two types of sequences. The first is finite, and is written like so:
```
[<EXPRESSION>? {BLOCK} -> <EXPRESSION>]
```
For example, the first 10 numbers in the Fibonacci sequence: `[1, 1, {+} -> 10]`. TODO: Explain how `{+}` works
## Fixes
TODO, they will be explained