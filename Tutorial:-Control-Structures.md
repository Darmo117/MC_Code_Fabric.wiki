Control structures are special blocks that may divert the script’s execution flow.

# If-then-else

# Loops

# Wait
A wait instruction pauses the script’s execution for a certain amount of time. Its syntax is:
```
wait <time>;
```
where `<time>` is an expression evaluating to an integer that corresponds to the number of ticks the script needs to pause before resuming execution.

Wait instructions are *not* allowed inside functions and modules.

For more details see the [scheduling tutorial](./Tutorial:-Scheduling).

# Error handling
See the dedicated [tutorial page](./Tutorial:-Error-Handling).