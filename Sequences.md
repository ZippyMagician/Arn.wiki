# Sequences
Sequences in **Arn** are very powerful. The syntax is simple. Here is an example:
```
[1 {+1} -> 10]
```
This particular sequence means the same thing as 
```
1->10
```
That is, it initializes the first index in the sequence to 1, says the length of the sequence is 10, and then calculates each item by adding `1` to the previous. Here is another example:
```
[1 1 {+}]
```
As you can see, this one does not feature `->`. Instead, this sequence is infinite. When outputted, it will keep going forever. This sequence in particular is the **Fibonacci Sequence**. It sets the first two values to `1`, and then adds the last two values for each new value.

In case it wasn't clear, each instance of `_` inside the sequence's block will be replaced by the **next newest** value. For example, if the sequence was `1 3 6` and the block was `**`, the block would be calculate as `6 * (3 * 1)`