# Suffixes

| Symbol | Description |
| :----: | :---------: |
| `#` | Get length of expression |
| `:_` | Flatten array (as of version 0.5) |
| `^*` | Asserts that the expression is a perfect square |
| `:n` | Splits on newlines |
| `:s` | Splits on spaces |
| `:{` | First item in array |
| `:}` | Last item in array |
| `.{` | Behead array (return array - first element) |
| `.}` | Drop array (return array - last element) |
| `:@` | Group array based on frequency `[1 2 1 1 2 5]:@` -> `[[1 1 1] [2 2] [5]]` (not necessarily sorted) |
| `.@` | Transposes array |
| `.\|` | Get absolute value |
| `.<` | Reverse the scalar value |