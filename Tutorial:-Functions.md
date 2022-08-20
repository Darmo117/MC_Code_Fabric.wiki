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
function max(a, b)
  # ...
end
```
We need to define a variable that will contain the highest value between a and b:
```
var maxi := null; # Variables must always be initialized when declared.
if a >= b then
  maxi := a;
else
  maxi := b;
end
```
We then need to return the value:
```
return maxi;
```
And we’re done!

Here is the full code:
```
function max(a, b)
  var maxi := null;
  if a >= b then
    maxi := a;
  else
    maxi := b;
  end
  return maxi;
end
```

# Calling a function
Calling a function is similar to most languages: simply write the function’s name and pass it the required parameters.

For instance, we can call the function we defined above to get the maximum between 1 and 10 as follows:
```
const maxi := max(1, 10);
```
Variable `maxi` should now contain the value 10.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).