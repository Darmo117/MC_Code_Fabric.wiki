This page lists all currently available operators.

If the assignment operator is not specified along with its standalone equivalent,
it means that it does not behave differently appart from assigning the result to the lefthand variable.

The operators’s signatures feature the following special characters:
- `|` between types: Indicates that the property value or method argument/return value may be of one of the listed
  types.
- `->`: Indicates the type of the resulting value.

The following generic types are used:
- `number ::= int|float`
- `number_like ::= number|boolean`*
- `int_like ::= int|boolean`*
- `container ::= list|set|map|string`

&#42; in all arithmetic operations, [booleans](./User-Documentation:-Types#boolean) are implicitly converted to [ints](./User-Documentation:-Types#int).

# Precedence
The table below lists all available operators along with their number of operands. Operators are sorted from highest to lowest precedence. Operators on the same line have the same precedence.

<table>
  <thead>
    <tr>
      <th>Operators</th>
      <th>Number of operands</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-top-width: 3px">
      <td><code>-</code> <code>~</code> <code>not</code></td>
      <td>1</td>
    </tr>
    <tr style="border-top-width: 3px">
      <td><code>**</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>*</code> <code>/</code> <code>//</code> <code>%</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>+</code> <code>-</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>&amp;</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>|</code> <code>^</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>&lt;&lt;</code> <code>&gt;&gt;</code> <code>&gt;&gt;&gt;</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>in</code> <code>not in</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>==</code> <code>!=</code> <code>&lt;</code> <code>&lt;=</code> <code>&gt;</code> <code>&gt;=</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>and</code></td>
      <td>2</td>
    </tr>
    <tr>
      <td><code>or</code></td>
      <td>2</td>
    </tr>
  </tbody>
</table>

The assignment opertor is <code>:=</code>. There also exist shorthand assigment operators for most arithmetic operators:
<code>**=</code> <code>*=</code> <code>/=</code> <code>//=</code> <code>%=</code> <code>+=</code> <code>-=</code> <code>&=</code> <code>|=</code> <code>^=</code> <code>&lt;&lt;=</code> <code>&gt;&gt;=</code> <code>&gt;&gt;&gt;=</code>

**Notice**: All assigment operators perform a *copy* of the right-hand value before assigning it to the left-hand variable.

# Unary Operators
## `-` (minus)
`-number_like -> number_like`<br>
Returns the opposite of the given number. If the value is a [boolean](./User-Documentation:-Types#float), the result will be an [int](./User-Documentation:-Types#int).

`-pos -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object with all components multiplied by -1.

## `~` (bitwise negation)
`~int_like -> int_like`<br>
Inverts all bits of the given [int](./User-Documentation:-Types#int).

## `not`
`not any -> bool`<br>
Returns the [boolean](./User-Documentation:-Types#boolean) negation of the value after it has been evaluated as a boolean.

# Binary Operators

## `+` (sum)
`number_like + number_like -> number`<br>
Returns the sum of two numbers. If one of the values is a [float](./User-Documentation:-Types#float), the result will be too.

`string + any -> string`/`any + string -> string`<br>
Returns the concatenation of the two values after converting them to [strings](./User-Documentation:-Types#string).

`pos + pos -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object that is the sum of both operands.

`list + list -> list`<br>
Returns a new [list](./User-Documentation:-Types#list) which contains all values of both lists in the same order.<br>
`list += list;`<br>
Appends all values (copies) of the righthand [list](./User-Documentation:-Types#list) to the one on the left.

`map + map -> map`<br>
Returns a new [map](./User-Documentation:-Types#map) which contains all entries of both maps.<br>
`map += map;`<br>
Adds all entries (copies) of the righthand [map](./User-Documentation:-Types#map) to the one on the left.
If an entry of the left map exists in the right one, it is replaced by the latter.

## `-` (difference)
`number_like - number_like -> number`<br>
Returns the difference of two numbers. If one of the values is a [float](./User-Documentation:-Types#float), the result will be too.

`pos - pos -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object that is the difference of both operands.

`list - list -> list`<br>
Returns a new [list](./User-Documentation:-Types#list) which contains all values of the left list except all values that are present in the right one.<br>
`list -= list;`<br>
Removes all values of the left [list](./User-Documentation:-Types#list) that are contained in the right one.

`map - map -> map`<br>
Returns a new [map](./User-Documentation:-Types#map) which contains all entries of the left map except all those whose key is present in the right map.<br>
`map -= map;`<br>
Removes all entries of the left [map](./User-Documentation:-Types#map) whose key is in the right one.

`set - set -> set`<br>
Returns a new [set](./User-Documentation:-Types#set) which contains all values of the left set except all values that are present in the right one. All values of both sets are copied.<br>
`set -= set;`<br>
Removes all entries of the left [set](./User-Documentation:-Types#set) that are contained in the right one.

## `*` (product)
`number_like * number_like -> number`<br>
Returns the product of two numbers. If one of the values is a [float](./User-Documentation:-Types#float), the result will be too.

`pos * number_like -> pos`/`number_like * pos -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object whose components have all been multiplied by the given number.

`list * int_like -> list`/`int_like * list -> list`<br>
Returns a new [list](./User-Documentation:-Types#list) which contains all values of the original list duplicated a certain number of times, keeping the original order.<br>
`list *= int_like;`<br>
Duplicates all elements of this [list](./User-Documentation:-Types#list) a certain number of times, keeping the original order.<br>
In both cases, if the number is ≤ 0, the resulting list will be empty.<br>
Example: `[0, 1, 2] * 2 == [0, 1, 2, 0, 1, 2]`

`string * int_like -> string`/`int_like * string -> string`<br>
Returns a new [string](./User-Documentation:-Types#string) which is the concatenation of the original one repeated a certain number of times.<br>
`string *= int_like;`<br>
Duplicates this [string](./User-Documentation:-Types#string) a certain number of times.<br>
In both cases, if the number is ≤ 0, the resulting list will be empty.<br>
Example: `"ab" * 2 == "abab"`

## `/` (division)
`number_like / number_like -> number`<br>
Returns the result of the division of two numbers. If the right operand is 0, an error will be raised. If one of the values is a [float](./User-Documentation:-Types#float), the result will be too.

`pos / number_like -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object whose components have all been divided by the given number. If the right operand is 0, an error will be raised.

## `//` (integer division)
`number_like // number_like -> number`<br>
Returns the result of the division of two numbers, truncated to an [int](./User-Documentation:-Types#int). If the right operand is 0, an error will be raised. If one of the values is a [float](./User-Documentation:-Types#float), the result will be too.

`pos // number_like -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object whose components have all been divided by the given number then truncated to an [int](./User-Documentation:-Types#int). If the right operand is 0, an error will be raised.

## `%` (modulo)
`number_like % number_like -> number`<br>
Returns the remainder of the division of two numbers. If the right operand is 0, an error will be raised. If one of the values is a [float](./User-Documentation:-Types#float), the result will be too.

`pos % number_like -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object whose components are the remainder of the division by the number. If the right operand is 0, an error will be raised.

## `**` (power)
`number_like ** number_like -> number`<br>
Returns the result of left<sup>right</sup>. If any of the two operands is a [float](./User-Documentation:-Types#float), the result will be too.

`pos ** number_like -> pos`<br>
Returns a new [pos](./User-Documentation:-Types#pos) object whose operands have be elevated to the given power.

## `&` (bitwise and)
`int_like & int_like -> int`<br>
Returns an [int](./User-Documentation:-Types#int) that is the result of applying a bitwise “and” operation to both operands.

`set & set -> set`<br>
Returns a new [set](./User-Documentation:-Types#set) that is the intersection of both operands. All values of both sets are copied.<br>
`set &= set;`<br>
Removes all elements of the left [set](./User-Documentation:-Types#set) that are present in the right one.

## `|` (bitwise or)
`int_like | int_like -> int`<br>
Returns an [int](./User-Documentation:-Types#int) that is the result of applying a bitwise “or” operation to both operands.

`set | set -> set`<br>
Returns a new [set](./User-Documentation:-Types#set) that is the union of both operands. All values of both sets are copied.<br>
`set |= set;`<br>
Adds to the left [set](./User-Documentation:-Types#set) all the values of the right one. All values of the right set are copied before being inserted.

## `^` (bitwise xor)
`int_like ^ int_like -> int`<br>
Returns an [int](./User-Documentation:-Types#int) that is the result of applying a bitwise “exclusive or” operation to both operands.

`set ^ set -> set`<br>
Returns a new [set](./User-Documentation:-Types#set) that is the symmetric difference of both operands,
i.e. retains only values that are contained in both sets. All values of both sets are copied.<br>
`set ^= set;`<br>
Retains only values that are contained in both [sets](./User-Documentation:-Types#set). All values of the right set are copied before being inserted.<br>
Both operations are equivalent to `(left | right) - (left & right)`.

## `<<` (left bit shift)
`int_like << int_like -> int`<br>
Returns an [int](./User-Documentation:-Types#int) that is the result of shifting the bits of the left operand by the right operand amount.

## `>>` (right bit shift)
`int_like >> int_like -> int`<br>
Returns an [int](./User-Documentation:-Types#int) that is the result of shifting the bits of the left operand by the right operand amount and keeping the sign.

## `>>>` (unsigned right bit shift)
`int_like >>> int_like -> int`<br>
Returns an [int](./User-Documentation:-Types#int) that is the result of shifting the bits of the left operand by the right operand amount but not keeping the sign.

## `==` (equality)
`any == any -> boolean`<br>
Checks if two values are equal.

## `!=` (inequality)
`any != any -> boolean`<br>
This is the opposite operation as `==` above. If `a == b` is true (resp. false) then `a != b` is false (resp. true).

## `>` (greater than)
`number_like > number_like -> boolean`<br>
Returns true if the left number is greater than the right one.

`set > set -> boolean`<br>
Returns true if the left [set](./User-Documentation:-Types#set) is a proper superset of the right one, false otherwise.
It is equivalent to `left >= right and left != right`.

## `>=` (greater than or equal to)
`number_like >= number_like -> boolean`<br>
Returns true if the left number is greater than or equal to the right one.

`set >= set -> boolean`<br>
Returns true if every element in the right [set](./User-Documentation:-Types#set) are in the left one, false otherwise.

## `<` (less than)
`number_like < number_like -> boolean`<br>
Returns true if the left number is less than the right one.

`set > set -> boolean`<br>
Returns true if the left [set](./User-Documentation:-Types#set) is a proper subset of the right one, false otherwise.
It is equivalent to `left <= right and left != right`.

## `<=` (less than or equal to)
`number_like <= number_like -> boolean`<br>
Returns true if the left number is less than or equal to the right one.

`set <= set -> boolean`<br>
Returns true if every element in the left [set](./User-Documentation:-Types#set) are in the right one, false otherwise.

## `and`
`any and any -> any`<br>
Checks whether both operands evaluate to true. The actual returned values are: left operand if it evaluates to false, right one otherwise.

## `or`
`any or any -> any`<br>
Checks whether one of the operands evaluate to true. The actual returned values are: left operand if it evaluates to true, right one otherwise.

## `in`
`any in container -> boolean`<br>
Returns true if the left value is contained in the container object on the right, false it is not.

Values are compared using the [`==`](#-equality) operator.

## `not in`
`any not in container -> boolean`<br>
Returns true if the left value is _not_ contained in the container object on the right, false if it is.

Values are compared using the [`==`](#-equality) operator.
