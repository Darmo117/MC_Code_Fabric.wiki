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