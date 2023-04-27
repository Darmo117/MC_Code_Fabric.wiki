In this tutorial we will learn how to get and use command arguments.

# What are command arguments?
Command arguments are values that can be passed to scripts when running them from the game. For instance, imagine we have a script named `compare.mccode` that requires a two numbers. We would launch it by executing the command `/program run compare 1 2`, where `1` and `2` are the command arguments.

# How to use them?
There are a number of special variables that you need to know in order to handle command arguments:
- `$0`, `$1`, …: each variable `$<i>` contains the *i*-th command argument as a string.
- `$$`: contains the number of command arguments that were passed to the script.
- `$_`: a list that contains every command arguments as strings. Each element of this list has the same value as the corresponding `$<i>` variable (`$_[0] == $0`, `$_[1] == $1`, etc.).

As all command arguments are strings, you may need to convert them to usefull types within your scripts. You may want to use functions such as [`to_int`](./User-Documentation:-Builtin-Functions#to_int), [`to_float`](./User-Documentation:-Builtin-Functions#to_float), etc.

Going back to the `compare.mccode` example above, one could get the two arguments as such:
```
const P1 := to_float($0);
const P2 := to_float($1);
```
We do not really need to bother with `$_` as this script always expects only two arguments but it may be usefull in scripts that accept a variable number of arguments.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).