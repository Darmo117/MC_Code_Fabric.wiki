This page lists all currently available builtin functions.

The functions’ signatures feature the following special characters:
- `|` between types: Indicates that the argument/return value may be of one of the listed types.
- `?` after the type: The parameter/return value may be null.
- `...` after the parameter name: The parameter is a [vararg](./Tutorial:-Functions#varargs-functions-with-a-variable-number-of-parameters).
- `->`: Indicates the return type. A function with no specified return type always returns `null`. It is roughly equivalent to `void` in C-like languages.

# `abs`
**Signature**: `abs(float x) -> float`

Returns the absolute value of the argument.
- `x`: A number.

# `acos`
**Signature**: `acos(float x) -> float`

Returns the arc cosine of the given value.
- `x`: A value to get the arc cosine of.
- Returns: The angle in radians between 0 and π.

# `all`
**Signature**: `all(any it, function p) -> boolean`

Returns true if the provided function returns a truthy value for all values of the given iterable or if the iterable is empty; false otherwise.
- `it`: An iterable object.
- `p`: A predicate function that returns true or false for a given value.

# `any`
**Signature**: `any(any it, function p) -> boolean`

Returns true if the provided function returns a truthy value for any value of the given iterable; false otherwise or if the iterable is empty.
- `it`: An iterable object.
- `p`: A predicate function that returns true or false for a given value.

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

Returns the cube root ∛(x) of the given value.
- `x`: A number.
- Returns: The cube root of the number.

# `ceil`
**Signature**: `ceil(float x) -> float`

Returns the smallest `int that is greater than or equal to the argument and is equal to a mathematical integer.
- `x`: A number.

# `console_log`
**Signature**: `console_log(any message...)`

Prints values to the server console. The values are printed with a single space character between each.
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

Escapes a string by inserting a `\` character before any special character (`"`, `\` or `\n`) and surrounding the whole string with quotes (`"`). See [`unescape`](#unescape) function for the reverse operation.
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
**Signature**: `format_block(block|string block, map? state, map? tags) -> string`

Converts the given block-related objects into a string that can be used in commands.
- `block`: A [block](./User-Documentation:-Types#block) object or block ID.
- `state`: A [map](./User-Documentation:-Types#map) object to serve as the blockstate. May be null.
- `tags`: A [map](./User-Documentation:-Types#map) object to serve as the tags. May be null.

# `format_item`
**Signature**: `format_item(item|string item, map? tags) -> string`

Converts the given item-related objects into a string that can be used in commands.
- `item`: An [item](./User-Documentation:-Types#item) object or item ID.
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

# `map`
**Signature**: `map(any it, function f) -> list`

Applies the given function to each element of the given iterable object.
- `it`: An iterable object.
- `f`: A function that takes in a value and returns a value.
- Returns: A new list object containing the transformed elements.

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
**Signature**: `pos(float|int|string x, float|int|string y, float|int|string z) -> pos`

Creates a [pos](./User-Documentation:-Types#pos) object. It is equivalent as calling `to_pos([x, y, z])`. For more info about the accepted values, see the [to_pos](#to_pos) function.
- `x`: X component.
- `y`: Y component.
- `z`: Z component.

# `print`
**Signature**: `print(string targets, any message...)`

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
- `start`: The first value (included).
- `end`: The last value (excluded).
- `step`: The increment step. May be negative.

# `reduce`
**Signature**: `reduce(any it, function f, any init) -> any`

Applies the given reduce operation on an iterable object starting with the given accumulator value.
- `it`: An iterable object.
- `f`: A function that combines the accumulator (1st arg.) with a value from the iterable (2nd arg.).
- `init`: Initial value of the accumulator.

# `reversed`
**Signature**: `reversed(list|string o) -> any`

Reverses the order of the given ordered iterable object. Returns a new object of the same type as the argument.
- `o`: An ordered iterable object ([list](./User-Documentation:-Types#list) or [string](./User-Documentation:-Types#string)).
- Returns: A new object containing all elements of the arguments in reverse order.

# `round`
**Signature**: `round(float x) -> int`

Returns the [int](./User-Documentation:-Types#int) closest to the given value.
- `x`: The number to be rounded.
- Returns: The closest [int](./User-Documentation:-Types#int) to the argument.

# `say`
**Signature**: `say(string targets, string message)`

Prints a value in the chat after replacing any entity selector by the appropriate value. Behavior is similar to [`/say`](https://minecraft.fandom.com/wiki/Commands/say) command.
- `targets`: An [entity selector](https://minecraft.fandom.com/wiki/Target_selectors) that targets the players to send the message to.
- `message`: The string to format and print.

# `set_random_seed`
**Signature**: `set_random_seed(int seed)`

Sets the seed of the random number generator of the current script/module. **Important: Seed will be lost if the world is unloaded while the script is running and may thus cause unexpected behavior. As such, *it is strongly discouraged to rely on this function outside of debugging purposes***.
- `seed`: The new seed of the random number generator.

# `sin`
**Signature**: `sin(float a) -> float`

Returns the sine of the given angle.
- `a`: An angle in radians.
- Returns: The sine of the given angle.

# `sorted`
**Signature**: `sorted(list|set|string o, boolean reversed) -> list|string`

Sorts the given iterable object. Returns a new object.
- `o`: An iterable object ([list](./User-Documentation:-Types#list), [set](./User-Documentation:-Types#set) or [string](./User-Documentation:-Types#string)) to be sorted.
- `reversed`: If true, values will be sorted in reverse order, otherwise natural order will be used.
- Returns: A new [list](./User-Documentation:-Types#list) or [string](./User-Documentation:-Types#string) containing all elements of the arguments sorted in natural or reverse order.

# `sqrt`
**Signature**: `sqrt(float x) -> float`

Returns the square root √(x) of the given value.
- `x`: A number.
- Return: The square root of the number.

# `tan`
**Signature**: `tan(float a) -> float`

Returns the tangent of the given angle.
- `a`: An angle in radians.
- Returns: The tangent of the given angle.

# `tell`
**Signature**: `tell(string targets, any? message)`

Prints text into the chat, formatted from the given object interpreted as a JSON-like value. Behavior is similar to [`/tellraw`](https://minecraft.fandom.com/wiki/Commands/tellraw) command.
- `targets`: An [entity selector](https://minecraft.fandom.com/wiki/Target_selectors) that targets the players to send the message to.
- `message`: A value that will be interpreted as JSON data. May be null.

# `to_block`
**Signature**: `to_block(string id) -> block`

Returns the [block](./User-Documentation:-Types#block) object that corresponds to the given ID. An error will be raised if the ID does not exist.
- `id`: The ID of the block.
- Returns: The block corresponding to the ID.

# `to_boolean`
**Signature**: `to_boolean(any o) -> boolean`

Converts an object to a [boolean](./User-Documentation:-Types#boolean) value.
- `o`: The object to convert.

# `to_degrees`
**Signature**: `to_degrees(float radians) -> float`

Converts the given angle from radians to degrees. The conversion from radians to degrees is generally inexact; users should not expect `cos(to_radians(90))` to exactly equal 0.
- `radians`: An angle in radians.
- Returns: The angle in degrees.

# `to_float`
**Signature**: `to_float(any o) -> float`

Converts an object to a [float](./User-Documentation:-Types#float) value.
- `o`: The object to convert.

# `to_int`
**Signature**: `to_int(any o) -> int`

Converts an object to an [int](./User-Documentation:-Types#int) value.
- `o`: The object to convert.

# `to_item`
**Signature**: `to_item(string|block o) -> item`

Returns the [item](./User-Documentation:-Types#item) object that corresponds to the given [block](./User-Documentation:-Types#block) object or ID. An error will be raised if the ID does not exist or the block does not have an item.
- `id`: The ID of the item or the block object to get the item of.
- Returns: The item corresponding to the given ID or block.

# `to_json_string`
**Signature**: `to_json_string(any? v) -> string`

Converts a value into a JSON string.
- `v`: The value to serialize. May be null.
- Returns: The JSON representation of the given value.

# `to_list`
**Signature**: `to_list(any o) -> list`

Converts any iterable value (except for [maps](./User-Documentation:-Types#map)) to a [list](./User-Documentation:-Types#list) object.
- `o`: The object to convert.
- Returns: A new [list](./User-Documentation:-Types#list) object containing all elements of `o`.

# `to_map`
**Signature**: `to_map(any o) -> map`

Converts any object to a [map](./User-Documentation:-Types#map) object. If the argument is already a [map](./User-Documentation:-Types#map) object, a copy will be returned. For any other value that is not a number or boolean, the resulting map will contain an entry for each of the object’s properties.
- `o`: The object to convert.
- Returns: A new [map](./User-Documentation:-Types#map) object containing all properties of `o`.

# `to_pos`
**Signature**: `to_pos(pos|list|map o) -> pos`

Converts an object to a [pos](./User-Documentation:-Types#pos) object.
- `o`: The object to convert. Must be either a list containing three values or a map with three entries with keys `"x"`, `"y"` and `"z"`. Each component can be either a number ([int](./User-Documentation:-Types#int)/[float](./User-Documentation:-Types#float)) or a [string](./User-Documentation:-Types#string) representing a relative component (`"~"`, `"~1"`, `"^"`, `"^-1"`, etc.).
- Returns: A new [pos](./User-Documentation:-Types#pos) object.

# `to_radians`
**Signature**: `to_radians(float degrees) -> float`

Converts the given angle from degrees to radians. The conversion from degrees to radians is generally inexact.
- `degrees`: An angle in degrees.
- Returns: The angle in radians.

# `to_relative_pos`
**Signature**: `to_relative_pos(any pos, string? x_prefix, string? y_prefix, string? z_prefix) -> pos`

Converts an absolute [position](./User-Documentation:-Types#pos) into a relative position.
- `pos`: The absolute position to make relative. May be any object that can be converted to a [pos](./User-Documentation:-Types#pos) object by [`to_pos`](#to_pos) function.
- `x_prefix`: The prefix to apply to the x coordinate. May be null.
- `y_prefix`: The prefix to apply to the y coordinate. May be null.
- `z_prefix`: The prefix to apply to the z coordinate. May be null.
- Returns: A new [pos](./User-Documentation:-Types#pos) object.

# `to_set`
**Signature**: `to_set(any o) -> set`

Converts an iterable object into a [set](./User-Documentation:-Types#set). If the argument is a [map](./User-Documentation:-Types#map) object, the resulting [set](./User-Documentation:-Types#set) will contain its keys.
- `o`: The object to convert.
- Returns: A new [set](./User-Documentation:-Types#set) object containing all elements of `o`.

# `to_string`
**Signature**: `to_string(any? o) -> string`

Returns the string representation of an object.
- `o`: The object to convert.
- Returns: The representation of the object.

# `type_of`
**Signature**: `type_of(any? o) -> string`

Returns a string that corresponds to the type of the given value.
- `o`: The value to get the type of.

# `unescape`
**Signature**: `unescape(string s) -> string`

Unescapes a string by removing any `\` character before a special character (`"`, `\` or `\n`) and removing the surrounding quotes (`"`). See [`escape`](#escape) function for the reverse operation.
- `s`: The string to unescape.