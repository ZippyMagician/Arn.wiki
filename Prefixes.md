# Prefixes
Prefixes are placed before an expression in an Arn program.

| Symbol | Description |
| :----: | :---------: |
| `\` | Folds based on passed infix, or maps based on passed block. Can map and then fold by providing an(some) infix(es) followed by the block. Example fold: `-3+\ [1,2,5,9]` -> `1 -3+ 2 -3+ 5 -3+ 9` -> `8` |
| `!!` | Reverse expression |
| `n_` | Negate; `-1 * expr` |
| `!` | Boolean negate |
| `:v` | Floor; `:v 4.75` yields `4` |
| `:^` | Ceiling; `:^ 4.75` yields `5` |
| `++` | Increment by 1 |
| `--` | Decrement by 1 |
| `:*` | Square expression |
| `:/` | Square root of expression |
| `:+` | Double |
| `:-` | Halve |
| `:>` | Sort list in ascending order |
| `:<` | Sort list in descending order |
| `$<block>` | Filter based on block |
| `$:<block>` | Any operation; `(${})# > 0` |
| `&.<block> N K` | Can also be called as `&.<block> [N K]`. Mutates `N` `K` times via the block |
| `\|:` | Bifurcate string; `"hello!"` -> `["hel" "!ol"]` |
| `~` | 1-range |
| `?.` | Get random item in array |
| `#.` | Returns the first `n` primes |
| `*.` | Factorizes the number, returns an array (sorted) |