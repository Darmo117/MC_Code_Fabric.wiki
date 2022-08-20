Modules are a way to reuse code easily. They are normal script files that are imported in other scripts.

# Definition
As said above, a module is a regular script file with some restrictions:
- you cannot use the `wait` instruction;
- you cannot use the `schedule` instruction.

In order to make functions and variables accessible to scripts that may import the module, they need to be [public](./Tutorial:-Variables#visibility). You can make a variable/function public by prefixing their declaration with the `public` keyword:
```
public var v := 1;
public const C := 2;
public function f(a, b)
  return a + b;
end
```
In order for the module’s public variables to be editable from the script that imported it, they need the `editable` keyword:
```
public var v1 := 1;
public editable var v2 := 2;
```
In this example, both `v1` and `v2` will be accessible from outside the module but only `v2` will be modifiable.

# Importing
Lets assume we have two script files: `main.mccode` and `utils.mccode`. Lets say that `utils.mccode` contains a single function and that we want to call it from `main.mccode`:
```
public function do_things(a, b)
  return a + b;
end
```

In order to import `utils.mccode` in `main.mccode` and access its function, we import it by writing the following instruction at the top of `main.mccode`:
```
import utils;
```
This imports the script file and create a variable called `utils` containing an instance of the module.

*A note on performance*: each time a module is imported, a new instance is created.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).