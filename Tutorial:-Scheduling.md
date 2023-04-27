# Pausing a script
When a script is launched, all its instructions are executed in the same game tick. If you need to pause the script for a specified amount of time, you may use the `wait` instruction:
```
wait <time>;
```
`<time>` should be an expression that evaluates to an integer. Its value indicates the number of ticks the script should pause for (e.g. `wait 10;` will pause the script for 10 game ticks). If the time is less than 1 tick, an error will be raised.

This instruction is required if you have an infinite loop in your script, otherwise the game would freeze and potentially crash.

This instruction cannot be used inside functions or modules. Doing so will raise an error at runtime.

# Scheduling
Scripts can be scheduled to run again after a specific time interval after it terminated. For instance, you may want your script to run twice with a 2 seconds interval between both executions. Simply write this as the first instruction of your script:
```
schedule 40 repeat 2;
```
The `schedule` keyword specifies the wait time in game ticks between each execution while the `repeat` keyword specifies the number of times this script should run.

If you want your script to repeat indefinitely, specify `forever` instead of the amount after `repeat`:
```
schedule 40 repeat forever;
```

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).