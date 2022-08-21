This page lists all currently available builtin functions.

# `abs`
**Signature**: `abs(float x) -> float`

Returns the absolute value of the argument.
- `x`: A number.

# `acos`
**Signature**: `acos(float x) -> float`

Returns the arc cosine of the given value.
- `x`: A value to get the arc cosine of.
- Returns: The angle in radians between 0 and π.

# `asin`
**Signature**: `asin(float x) -> float`

Returns the arc cosine of the given value.
- `x`: A value to get the arc sine of.
- Returns: The angle in radians between -π/2 and π/2.

# `atan`
**Signature**: `atan(float x) -> float`

Returns the arc tangent of the given value.
- `x`: A value to get the arc tangent of.
- Returns: The angle in radians between -π/2 and π/2.

# `atan2`
**Signature**: `atan2(float y, float x) -> float`

Returns the angle θ from the conversion of rectangular coordinates (x, y) to polar coordinates (r, θ). This method computes the phase θ by computing an arc tangent of y/x in the range of -π to π.
- `y`: The ordinate coordinate.
- `x`: The abscissa coordinate.
- Returns: The θ component of the point (r, θ) in polar coordinates that corresponds to the point (x, y) in Cartesian coordinates.

# `cbrt`
**Signature**: `cbrt(float x) -> float`

Returns the cube root of the given value ∛(x).
- `x`: A number.
- Returns: The cube root of the number.

# `ceil`
**Signature**: `ceil(float x) -> float`

Returns the smallest `int that is greater than or equal to the argument and is equal to a mathematical integer.
- `x`: A number.

# `console_log`
**Signature**: `console_log(any... message)`

Prints values to the server console.
- `message`: The values to print.

# `cos`
**Signature**: `cos(float a) -> float`

Returns the cosine of the given angle.
- `a`: An angle in radians.
- Returns: The cosine of the given angle.

# `error`
**Signature**: `error(any payload)`

Raises an error with the given value.
- `payload`: A value to send with the error.

# `escape`
**Signature**: `escape(string s) -> string`

Escapes a string by inserting a `\` character before any special character (`"`, `\` or `\n`) and surrounding the whole string with quotes (`"`).
- `s`: The string to escape.
- Returns: The escaped string.

# `exp`
**Signature**: `exp(float x) -> float`

Returns Euler’s number *e* raised to the power of the given value.
- `x`: A number.
- Returns: The value e<sup>x</sup>

# `floor`
**Signature**: `floor(float x) -> float`

Returns the largest [int](./User-Documentation:-Types#int) that is less than or equal to the argument and is equal to a mathematical integer.
- `x`: A number.

# `format_block`
**Signature**: `format_block(any block, map? state, map? tags) -> string`

Converts the given block-related objects into a string that can be used in commands.
- `block`: A block ID or block instance.
- `state`: A [map](./User-Documentation:-Types#map) object to serve as the blockstate. May be null.
- `tags`: A [map](./User-Documentation:-Types#map) object to serve as the tags. May be null.

# `format_item`
**Signature**: `format_item(any item, map? tags) -> string`

Converts the given item-related objects into a string that can be used in commands.
- `item`: An item ID.
- `tags`: A [map](./User-Documentation:-Types#map) object to serve as the tags. May be null.

# `hypot`
**Signature**: `hypot(float x, float y) -> float`

Returns √(x² + y²).
- `x`: A number.
- `y`: A number.

# `hypot3`
**Signature**: `hypot(float x, float y, float z) -> float`

Returns √(x² + y² + z²).
- `x`: A number.
- `y`: A number.
- `z`: A number.

# `is_instance`
**Signature**: `is_instance(string type_name, any? o) -> boolean`

Checks whether the given object is of the provided type.
- `type_name`: The name of the expected type.
- `o`: A value.
- Returns: True if the value is an instance of the given type, false otherwise.

# `len`
**Signature**: `len(any o) -> int`

Returns the number of elements of the given collection. Will raise an error if the argument is not iterable or has no length property.
- `o`: An iterable value ([map](./User-Documentation:-Types#map), [list](./User-Documentation:-Types#list), [set](./User-Documentation:-Types#set), [string](./User-Documentation:-Types#string), etc.).

# `log`
**Signature**: `log(float x) -> float`

Returns the natural logarithm (base *e*) of a value.
- `x`: A number.

# `log10`
**Signature**: `log10(float x) -> float`

Returns the base 10 logarithm of a value.
- `x`: A number.

# `max`
**Signature**: `max(any o) -> any`

Returns the maximum value of an iterable object. Will throw an error if the object is empty.
- `o`: An iterable object ([map](./User-Documentation:-Types#map), [list](./User-Documentation:-Types#list), [set](./User-Documentation:-Types#set), [range](./User-Documentation:-Types#range), [string](./User-Documentation:-Types#string), etc.).
- Returns: The element that has the highest value according to its natural ordering operator.

# `min`
**Signature**: `min(any o) -> any`

Returns the minimum value of an iterable object. Will throw an error if the object is empty.
- `o`: An iterable object ([map](./User-Documentation:-Types#map), [list](./User-Documentation:-Types#list), [set](./User-Documentation:-Types#set), [range](./User-Documentation:-Types#range), [string](./User-Documentation:-Types#string), etc.).
- Returns: The element that has the lowest value according to its natural ordering operator.

# `pos`
**Signature**: `pos(any x, any y, any z) -> pos`

Creates a [pos](./User-Documentation:-Types#pos) object. Each component can be either a number ([int](./User-Documentation:-Types#int)/[float](./User-Documentation:-Types#float)) or a [string](./User-Documentation:-Types#string) representing a relative component (`"~"`, `"~1"`, `"^"`, `"^-1"`, etc.).
- `x`: X component.
- `y`: Y component.
- `z`: Z component.

# `print`
**Signature**: `print(string targets, any... message)`

Prints a value in the chat. The values after the first argument are printed with a single space character between each.
- `targets`: An [entity selector](https://minecraft.fandom.com/wiki/Target_selectors) that targets the players to send the message to.
- `message`: The values to print.

# `random_float`
**Signature**: `random_float(float a, float b) -> float`

Returns a random [float](./User-Documentation:-Types#float) in the given range. RNG seed may be set by [set_random_seed](#set_random_seed) function.
- `a`: The lowest possible value (included).
- `b`: The highest possible value (excluded).
- Returns: A random [float](./User-Documentation:-Types#float) value in [a, b[.

# `random_int`
**Signature**: `random_int(float a, float b) -> float`

Returns a random [int](./User-Documentation:-Types#int) in the given range. Bounds may not be outside of range [-2147483647, 2147483647]. RNG seed may be set by [set_random_seed](#set_random_seed) function.
- `a`: The lowest possible value (included).
- `b`: The highest possible value (excluded).
- Returns: A random [int](./User-Documentation:-Types#int) value in [a, b[.

# `range`
**Signature**: `range(int start, int end, int step) -> range`

Returns a [range](./User-Documentation:-Types#range) object. Meant to be used primarily in for-loop statements. Range objects are reusable. The shortcut syntax `start:end:step` can also be used.
- `start`: The first value.
- `end`: The last value.
- `step`: The increment step. May be negative.

# `reversed`
**Signature**: `reversed(any o) -> any`

Reverses the order of the given ordered iterable object. Returns a new object of the same type as the argument.
- `o`: An ordered iterable object (`list or `string).
- Returns: A new object containing all elements of the arguments in reverse order.

# `round`
**Signature**: `round(float x) -> int`

Returns the [int](./User-Documentation:-Types#int) closest to the given value.
- `x`: The number to be rounded.
- Returns: The closest [int](./User-Documentation:-Types#int) to the argument.

# `say`
**Signature**: `say(string targets, string message)`

Prints a value in the chat after replacing any entity selector by the appropriate value. Behavior is similar to `/say` command.
- `targets`: An [entity selector](https://minecraft.fandom.com/wiki/Target_selectors) that targets the players to send the message to.
- `message`: The string to format and print.