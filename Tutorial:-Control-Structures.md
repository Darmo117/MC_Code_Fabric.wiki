Control structures are special blocks that may divert the script’s execution flow.

# Conditions
A conditonal structure that executes instructions depending on its condition.

## `if` block
The simplest form is:
```
if cond then
  # Code
end
```
where `cond` is an expression that evaluates to a boolean. If this condition evaluates to `true`, the code inside the `if` block is executed; otherwise it is not.

## `else` block
If you want to also execute something when the condition is false, you can add an `else` block:
```
if cond then
  # Code 1
else
  # Code 2
end
```
The `else` block is only executed if the condition evaluates to `false`.

## `elseif` block
You can chain if-else blocks in a condensed form:
```
if cond1 then
  # Code 1
elseif cond2 then
  # Code 2
elseif cond3 then
  # Code 4
else
  # Code 5
end
```

# Loops
Loops are structures that repeat instructions until some criterion is met. There are two kinds of loops: `while` and `for` loops.

## `while` loop
This type of loop repeats its instructions while the condition evaluates to `true`.
```
while cond do
  # Code
end
```
The condition is evaluated before each iteration. If the condition is false, the loop exits immediately.

## `for` loop
This type of loop iterates over a collection of values until there are no more values to iterate over.
```
for v in values do
  # Code
end
```
At the start of each iteration, the next value in the variable `values` is assigned to the variable `v`. If the `values` variable is empty, the loop is not executed. If the value to iterate over is not iterable, an error will be raised.

This loop can be used to iterate over [lists](./User-Documentation:-Types#list), [sets](./User-Documentation:-Types#set), [maps](./User-Documentation:-Types#map) or [range](./User-Documentation:-Types#range) objects.

## `break` and `continue` statements
These two statements can only be used inside loops.

The `break` statement is used to exit the loop that contains it.
```
for i in [1, 2, 3, 4] do
  if i == 3 then
    break;
  end
  print("@a", i);
end
```
The code above will print 1 then 2 in the chat then exit when `i` reaches 3, without executing the following `print` function.

The `continue` statement skips to the next loop iteration, ignoring any following statement.
```
for i in [1, 2, 3, 4] do
  if i % 2 == 1 then
    continue;
  end
  print("@a", i);
end
```
The code above will skip the `print` function when `i` is odd and only print 2 and 4 to the chat.

# Wait
See the [scheduling tutorial](./Tutorial:-Scheduling).

# Error handling
See the dedicated [tutorial page](./Tutorial:-Error-Handling).

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).