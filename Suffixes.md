# Suffixes

| Symbol | Description |
| :----: | :---------: |
| `#` | Get length of expression |
| `:_` | Perform base operations based on format (described below). Left here for posterity, but it is more of an infix. See `;` |
| `^*` | Asserts that the expression is a perfect square |
| `:n` | Splits on newlines |
| `:s` | Splits on spaces |
| `:{` | First item in array |
| `:}` | Last item in array |
| `:@` | Group array based on frequency `[1 2 1 1 2 5]:@` -> `[[1 1 1] [2 2] [5]]` (not necessarily sorted) |
| `.@` | Transposes array |

## Format syntax
| Character | Description |
| :-------: | :---------: |
| b | To binary |
| h | To hex |
| o | To octal |
| B | From binary |
| H | From hex |
| O | From octal |
| `0-9` | Must be first character in format; describes how long the integer will be |