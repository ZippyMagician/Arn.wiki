# Flags
What follows are flags that can be used when calling the Arn interpreter in order to shorten certain tasks.
## General purpose
### `-c`
Packs the program into **Carn**, but does not run it.
### `-u <STRING>`
Runs the following string as the program instead of taking a file as input
### `-e`
Evals STDIN as Arn code before it is used
### `--cgans`
Generates a CGCC answer (make sure to use other flags required when running this too)
### `--debug`
Prints some debug information before running the program to help pinpoint bugs
## Primary
### `-p <INT>`, `--precision <INT>`
Sets the numeric precision to a certain decimal place
### `-o <INT>`, `--oprecision <INT>`
Sets the numeric precision for the outputted numbers
### `-t`
STDIN, when coerced to a sequence, must have multiple values. Instead of
```
_ := [A, ...B]
```
this will happen instead:
```
_ := A
a := ...B
```
### `-T`
STDIN, when coerced to a sequence, must have multiple values. Instead of
```
_ := [A, ...B]
```
this will happen instead:
```
a := A
_ := ...B
```
### `-d`
Set `STDIN` to the range `[1, 10]`
### `-h`
Set STDIN to the range `[1, 100]`
### `-a`
Wrap the program in `[...]`. For example:
```
[1 2]
```
Outputs
```
--WITH `-a`--
1 2
--WITHOUT `-a`--
1
2
```
### `-r`
Change STDIN from `N` to the range `[1, N]`
### `-m`
Executes the program like it's inside an anonymous block, mapped over STDIN. For example:
```sh
arn run -u "+1" -m
```
Will run as if the program was
```
{+1}\
```
### `-f`
Returns the first entry in the final value returned by the program
### `-l`
Returns the last entry in the final value returned by the program
### `-s`
Returns the length of the final value returned by the program
### `-x`
Sums the final value
### `-i`
Indexes the final value based on STDIN
### `-!`
Boolean NOTS the final value
### `-R`
Converts STDIN `N` to `[0, N)`
### `-F`
Flatten the final value
### `-I`
Gets index of STDIN within final value returned by program