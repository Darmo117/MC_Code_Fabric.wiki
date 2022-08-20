There are two types of variables: constant and variable. Constant variables are defined using the keyword `const` while normal variables use the keyword `var`:
```js
const a := 1;
var b := 2;
```
You must always specify an initial value when declaring a variable, i.e. you cannot write `const a;` or `var a;`.

As MC Code is a dynamically typed language, variables may take values of any type at any time.

There are several assignment operators available: `:=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=` and `^=`. *Notice*: operators other than `:=` are not available for all data types, see the [doc](./User-Documentation:-Types) for more details.

One important aspect of the language is that all assigment operators perform a *copy* of the value before assigning it to the variable.

There exist three types of operators: unary, binary and ternary. *Notice*: operators followed by <sup>†</sup> may have a different meaning or may not be available for some types. The definitions given in the following lists are generic and may vary for some types. See the [doc](./User-Documentation:-Types) for more details

There are two unary operators:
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