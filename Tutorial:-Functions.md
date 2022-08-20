In this tutorial you will learn how to write and use functions. This tutorial assumes you have basic knowledge of programming such as what are variables, functions and control structures.

# Declaring a function
***Notice**: functions can <u>only</u> be declared in the top scope, i.e. you cannot define functions inside control structures or other functions.*

Functions are defined as follows:
```
function name(param1, param2)
  # Function’s body
end
```
where `name` is the function’s name. Functions can take any number of parameters. Parameters are declared by listing their names within parentheses after the function’s name.

As an example, we will write a function that returns the maximum value between its two parameters. Its signature would be something like:
```
function maxi(a, b)
  # ...
end
```
We need to define a variable that will contain the highest value between a and b:
```
var m := null; # Variables must always be initialized when declared.
if a >= b then
  m := a;
else
  m := b;
end
```
We then need to return the value:
```
return m;
```
And we’re done!

Here is the full code:
```
function maxi(a, b)
  var m := null;
  if a >= b then
    m := a;
  else
    m := b;
  end
  return m;
end
```

# Calling a function
Calling a function is similar to most languages: simply write the function’s name and pass it the required parameters.

For instance, we can call the function we defined above to get the maximum between 1 and 10 as follows:
```
const m := maxi(1, 10);
```
Variable `m` should now contain the value 10.

**Important**: As with assigment operators, values passed as function parameters are copied before being assigned to the parameter variables.

# Varargs: functions with a variable number of parameters
It is possible to define functions with a variable number of parameters with a special syntax:
```
function f(p1, p2, p3...)
  # ...
end
```
The `...` after parameter `p3` indicates that this parameter is a vararg, i.e. it will collect in a list all remaining values after all previous parameters have been assigned a value.

For instance, when calling `f(1, 2, 3, 4, "a")`, parameter `p1` would be `1`, `p2` would be `2` and `p3` would be a list containing `3`, `4` and `"a"`.

Vararg parameters are optional. This means that the function above could be called as `f(1, 2)`. In this situation, `p1` and `p2` would have the same values as previously but `p3` would be an empty list as no values were provided.

**Only the last parameter of a function may be a vararg.** Putting `...` after any other parameter will result in a syntax error.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).