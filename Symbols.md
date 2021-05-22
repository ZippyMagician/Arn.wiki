Every symbol currently available in Arn.

| `Symbol` | `Prec` | `Rank` | `About` |
| :---: | :---: | :---: | :---: |
| `.` | `11` | `_ . _` | **\<right\>(\<left\>)** |
| `^` | `10` | `_ ^ _` | **\<left\> pow \<right\>** |
| `<>` | `10` | `_ <> _` | **[\<left\>, \<right\>]** |
| `*` | `9` | `_ * _` | **\<left\> × \<right\>** |
| `/` | `9` | `_ / _` | **\<left\> ÷ \<right\>** |
| `%` | `8` | `_ % _` | **\<left\> mod \<right\>** |
| `:\|` | `7` | `_ :\| _` | **\<left\>.join(\<right\>)** |
| `:!` | `7` | `_ :! _` | **\<left\>.split(\<right\>)** |
| `+` | `6` | `_ + _` | **\<left\> + \<right\>** |
| `-` | `6` | `_ - _` | **\<left\> - \<right\>** |
| `.$` | `6` | `_ .$ _` | **\<left\> ==\> [\<left\>[..\<right\>], \<left\>[\<right\>..]]** |
| `.~` | `5` | `_ .~` | **Descending range [\<left\>, 1]** |
| `=>` | `5` | `_ => _` | **[\<left\>, \<right\>]** |
| `->` | `5` | `_ -> _` | **[\<left\>, \<right\>)** |
| `~` | `5` | `~ _` | **[1, \<right\>]** |
| `#` | `5` | `_ #` | **\<left\>.length** |
| `;` | `5` | `_ ; _` | **Base conversion of \<left\> based on \<right\>** |
| `:_` | `5` | `_ :_` | **Flatten \<left\>** |
| `:%` | `5` | `_ :%` | **Transpose \<left\>** |
| `.\|` | `5` | `_ .\|` | **\|\<left\>\|** |
| `.<` | `5` | `_ .<` | **Reverse \<left\>** |
| `..` | `5` | `_ ..` | **Rangify \<left\>** |
| `.=` | `5` | `_ .=` | **exclusive or inclusive** |
| `:n` | `4` | `_ :n` | **Split \<left\> on newlines** |
| `:s` | `4` | `_ :s` | **Split \<left\> on spaces** |
| `:}` | `4` | `_ :}` | **Tail of \<left\>** |
| `:{` | `4` | `_ :{` | **Head of \<left\>** |
| `.}` | `4` | `_ .}` | **Drop \<left\>** |
| `.{` | `4` | `_ .{` | **Behead \<left\>** |
| `:@` | `4` | `_ :@` | **Group entries in \<left\> based on frequencies** |
| `^*` | `4` | `_ ^*` | **is \<left\> perfect square?** |
| `&.` | `4` | `&. _  _  _` | **Repeat \<r1\> \<r3\> times with initial value \<r2\>** |
| `:i` | `4` | `_ :i _` | **Index of \<right\> in \<left\>** |
| `!` | `4` | `! _` | **not \<right\>** |
| `:v` | `4` | `:v _` | **Floor \<right\>** |
| `:^` | `4` | `:^ _` | **Ceil \<right\>** |
| `++` | `4` | `++ _` | **Inc \<right\>** |
| `--` | `4` | `-- _` | **Dec \<right\>** |
| `:*` | `4` | `:* _` | **\<right\> ^ 2** |
| `:/` | `4` | `:/ _` | **√\<right\>** |
| `:+` | `4` | `:+ _` | **2\<right\>** |
| `:-` | `4` | `:- _` | **½\<right\>** |
| `:>` | `4` | `:> _` | **Sort \<right\> in descending order** |
| `:<` | `4` | `:< _` | **Sort \<right\> in ascending order** |
| `\|:` | `4` | `\|: _` | **Bifurcate \<right\>** |
| `?.` | `4` | `?. _` | **Get random item within \<right\>** |
| `#.` | `4` | `#. _` | **All primes up to \<right\>** |
| `*.` | `4` | `*. _` | **All factors of \<right\>** |
| `$.` | `4` | `$. _` | **Split array at mid** |
| `z` | `4` | `_ z _` | **Zip \<left\> and \<right\>** |
| `#>` | `4` | `#> _` | **Dedup \<right\>** |
| `#:` | `4` | `#: _` | **Dedup sieve** |
| `?` | `4` | `_ ? _` | **\<left\>.nth(\<right\>)** |
| `!.` | `4` | `!. _` | **Evaluate \<right\> as arn code** |
| `\|` | `3` | `_ \| _` | **Concat \<left\> and \<right\>, special case for arrays** |
| `=` | `2` | `_ = _` | **\<left\> == \<right\>** |
| `!=` | `2` | `_ != _` | **\<left\> != \<right\>** |
| `<` | `2` | `_ < _` | **\<left\> \< \<right\>** |
| `<=` | `2` | `_ <= _` | **\<left\> \<= \<right\>** |
| `>` | `2` | `_ > _` | **\<left\> \> \<right\>** |
| `>=` | `2` | `_ >= _` | **\<left\> \>= \<right\>** |
| `&&` | `1` | `_ && _` | **\<left\> && \<right\> yields \<right\> if both truthy** |
| `\|\|` | `1` | `_ \|\| _` | **\<left\> \|\| \<right\> Yields \<left\> if truthy and \<right\> otherwise** |
| `:` | `0` | `_ : _` | **Do \<left\> while \<right\> (left & right take previous left value as arg), yields final mutated value** |
| `::` | `0` | `_ :: _` | **Compare adjacent values in array \<left\> and, if \<right\> evaluates to true, groups them** |
| `??` | `0` | `_ ?? _  _` | **If \<r1\> then bind \<r2\> to \<left\>, else yield \<left\>** |
| `@` | `0` | `_ @ _` | **Bind \<right\> to each value in \<left\>** |
| `&` | `0` | `_ & _` | **Bind \<right\> to \<left\>** |
| `$` | `0` | `$ _  _` | **Filter \<r2\> with condition \<r1\>** |
| `$:` | `0` | `$: _  _` | **\<r2\>.any(\<r1\>)** |
| `/:` | `0` | `/: _  _` | **Count of entries in \<r2\> that, when bound by \<r1\>, yield a truthy value** |
| `\` | `0` | `_ \ _` | **Fold + map op** |
| `:\` | `0` | `_ :\ _` | **Cumulative fold + map op** |
| `:=` | `-1` | `_ := _` | **Assign expression \<right\> to \<left\>** |