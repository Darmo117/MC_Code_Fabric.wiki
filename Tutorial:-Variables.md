# Declaration
There are two types of variables: constants and variables. Constants are defined using the keyword `const` and their value cannot be changed once assigned while variables use the keyword `var` and may be re-assigned anytime:
```
const a := 1;
var b := 2;
```
You must always specify an initial value when declaring a variable, i.e. you cannot write `const a;` or `var a;`.

Declaring an already declared variable will raise an error.

As MC Code is a dynamically typed language, variables may take values of any type at any time.

## Visibility
It is possible to change the visibility of a variable. By default, variables are only accessible from within the script but it is possible to render them accessible through commands by using the keyword `public`:
```
public var a := 1;
```
In the example above, the variable `a` will be accessible but not editable through in-game commands. For instance, if this line is written in a script named `test.mccode`, you may run `/program get test a` to print the value of `a` in the chat when the script is running.

## Editability
If you want to edit a variable’s value through commands while a script is running you may use the `editable` keyword:
```
public editable var a := 1;
```
In the example above, the variable `a` will be accessible and editable through in-game commands. For instance, if this line is written in a script named `test.mccode`, you may run `/program set test a 2` to set the value of `a` to 2 when the script is running.

In order to use the `editable` keyword, the variable must be public and not constant.

## Life-cycle
Any variable declared within a [control structure](./Tutorial:-Control-Structures) or [function](./Tutorial:-Functions) will be deleted when the execution reaches the end of the block/function.

For instance, in the following code, when the execution reaches the end of the if block, the variable `a` will be deleted and thus not accessible outside of it:
```
if cond then
  var a := 1;
  print("@a", a);
end
```

You can use the instruction `del` to delete a variable whenever you want:
- `del a;`: deletes the variable `a`
- `del a[b];`: deletes the entry with key `b` from `a`

If the variable to delete does not exist, an error will be raised.

# Operators
One important aspect of the language is that all assigment operators perform a *copy* of the value before assigning it to the variable.

There exist three types of operators: unary, binary and ternary. *Notice*: operators followed by <sup>†</sup> may have a different meaning or may not be available for some types. The definitions given in the following lists are generic and may vary for some types. See the [doc](./User-Documentation:-Types) for more details

One important aspect of the language is that all assigment operators perform a *copy* of the value before assigning it to the variable.

There are 2 unary operators:
- `-a`<sup>†</sup>: opposite of `a`
- `not a`<sup>†</sup>: negation of `a`

16 binary operators + 8 assigment operators:
- `a := b`: assign a copy of `b` to `a`
- `a + b`<sup>†</sup>: sum of `a` and `b` (assigment operator: `+=`)
- `a - b`<sup>†</sup>: difference of `a` and `b` (assigment operator: `-=`)
- `a * b`<sup>†</sup>: product of `a` and `b` (assigment operator: `*=`)
- `a / b`<sup>†</sup>: division of `a` by `b` (assigment operator: `/=`)
- `a // b`<sup>†</sup>: integer division of `a` by `b` (assigment operator: `//=`)
- `a % b`<sup>†</sup>: remainder of the integer divison of `a` by `b` (assigment operator: `%=`)
- `a ^ b`<sup>†</sup>: `a` to the power of `b` (assigment operator: `^=`)
- `a == b`: check whether `a` is equal to `b`
- `a != b`: check whether `a` is not equal to `b`
- `a > b`<sup>†</sup>: check whether `a` is greater than `b`
- `a >= b`<sup>†</sup>: check whether `a` is greater than or equal to `b`
- `a < b`<sup>†</sup>: check whether `a` is less than `b`
- `a <= b`<sup>†</sup>: check whether `a` is less than or equal to `b`
- `a in b`<sup>†</sup>: check whether `b` contains `a`
- `a and b`: check whether both `a` and `b` evaluate to true
- `a or b`: check whether `a` or `b` or both evaluate to true
- `a[b]`<sup>†</sup>: return the value of `a` for the key `b`

1 ternary operator:
- `a[b] <op> c`<sup>†</sup>: assign the value `c` to the key `b` of `a`. `<op>` may be any of the assigment operators defined above.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).