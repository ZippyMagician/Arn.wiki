# Infixes
I will refer to the first expression as `F` and the second as `S`

| Symbol | Description |
| :----: | :---------: |
| `=` | Asserts `F == S` |
| `<` | Asserts `F < S` |
| `<=` | Asserts `F <= S` |
| `>` | Asserts `F > S` |
| `>=` | Asserts `F >= S` |
| `!=` | Asserts `F != S` |
| `\|\|` | Asserts `F \|\| S` |
| `&&` | Asserts `F && S` |
| `+` | Performs `F + S` |
| `-` | Performs `F - S` |
| `\*` | Performs `F * S` |
| `/` | Performs `F / S` |
| `%` | Performs `F % S` |
| `^` | Raises `F` to the power of `S` |
| `\|` | Concatenate `F` and `S` |
| `@<infix?>` | Zips `F` and `S` with infix or no infix if none provided |
| `:\|` | Joins `F` with separator `S` |
| `->` | Create range `[F, S)` |
| `=>` | Create range `[F, S]` |
| `:!` | Split `F` with separator `S` |
| `.` | Pass `F` as first argument to `S` |
| `&` | Asserts that `F` has property `S` |
| `@:` | Removes first instance of `S` from `F` |
| `?` | Get `S` index of `F` |
| `:i` | Get the index of `S` in `F` |
| `;` | Perform base operations based on format (described below). |
| `,` | Pair infix. E.G. `5, 6` returns `[5, 6]` |