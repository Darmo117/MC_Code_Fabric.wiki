Modules are a way to reuse code easily. They are normal script files that can be imported from other scripts.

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
In order for the module’s public variables to be [editable](./Tutorial:-Variables#editability) from the script that imported it, they need the `editable` keyword:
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

In order to import `utils.mccode` in `main.mccode` and access its function, we put an `import` instruction at the top of `main.mccode` referencing the name of the module to import:
```
import utils;
```
This imports the script file and create a variable called `utils` containing an instance of the module. As a module is an object, in order to access its public functions/variables, we need to use the dot `.` syntax:
```
print("@a", utils.do_things(1, 2));
```
In this example the `do_things` function of module `utils` is called and its result is printed to the chat.

**A note on performance**: there is no caching, each time a module is imported, a new instance is created.

## Modules inside sub-folders
If your module is in a sub-directory, you need to specify the full path to the file in order to import it. For instance, if we want to import the script located at `subfolder/module.mccode`, we would write:
```
import subfolder.module;
```
The module object will be accessible from a variable named `subfolder_module`: the name of the module variable is simply the module’s path with all `.` replaced by `_`.

## Aliases
Using the full module name may be cumbersome in some circumstances. Fortunately, there is a way to specify the name of the generated variable by using the `as` keyword:
```
import subfolder.module as sm;
```
This will create a variable named `sm` instead of `subfolder_module`.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).