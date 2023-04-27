This page lists all currently available data types with their properties and methods.
For operators, see the [dedicated page](./User-Documentation:-Operators).

The properties’ types and methods’ signatures feature the following special characters:

- `|` between types: Indicates that the property value or method argument/return value may be of one of the listed
  types.
- `?` after the type: The property value or method parameter/return value may be null.
- `...` after the parameter name: The parameter is
  a [vararg](./Tutorial:-Functions#varargs-functions-with-a-variable-number-of-parameters).
- `->`: Indicates the return type. A method with no specified return type always returns [`null`](#null). It is roughly
  equivalent to `void` in C-like languages.

# `any`

The base type. It is a placeholder used to denote that a method/function may accept/return values of any type.

# `block`

Represents a Minecraft block.

## Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="block.id"><code>id</code></td>
    <td><code><a href="#string">string</a></code></td>
    <td>The ID of the block.</td>
  </tr>
</table>

## Methods

None

# `boolean`

Represents a value that can either be `true` or `false`.

Can be implicitly converted to an [`int`](#int) or [`float`](#float).

## Properties

None

## Methods

None

# `float`

Represents a decimal number ranging from -(2-2<sup>-52</sup>)·2<sup>1023</sup> to (2-2<sup>-52</sup>)·2<sup>1023</sup>.

Cannot be converted implicitly to an [`int`](#int). When evaluated as a [`boolean`](#boolean), a value of 0
yields `false` while any other value yields `true`.

## Properties

None

## Methods

None

# `function`

Represents a function. A function is a callable object that takes arguments and returns a value.

## Properties

None

## Methods

None

# `int`

Represents an integer ranging from -2<sup>63</sup> to 2<sup>63</sup>-1.

Can be implicitly converted to a [`float`](#float). When evaluated as a [`boolean`](#boolean), a value of 0
yields `false` while any other value yields `true`.

## Properties

None

## Methods

None

# `item`

Represents a Minecraft item.

## Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="item.id"><code>id</code></td>
    <td><code><a href="#string">string</a></code></td>
    <td>The ID of the item.</td>
  </tr>
  <tr>
    <td id="item.max_stack_size"><code>max_stack_size</code></td>
    <td><code><a href="#int">int</a></code></td>
    <td>The max stack size of the item.</td>
  </tr>
  <tr>
    <td id="item.max_damage"><code>max_damage</code></td>
    <td><code><a href="#int">int</a></code></td>
    <td>The max damage of the item.</td>
  </tr>
</table>

## Methods

None

# `list`

A list is an ordered sequence of values.

Lists can be iterated over in `for` loops and are accepted by the [`len`](./User-Documention:-Functions#len) function.
When evaluated as a [`boolean`](#boolean), an empty list yields `false` while non-empty lists yield `true`.

Items can be accessed/updated through the `[]` syntax: `l[i];` will return the value at index `i`, `l[i] := x;` will set the value at index `i`. Indices may be negative, from -1 for the last item to `-len(l)` for the first item.
If index `i` does not exist, an error will be raised.
Several items can be accessed/updated at the same time by passing a [range](#range) object instead of a single [int](#int):
```
const l := [1, 2, 3, 4];
print("@a", l[0:2] == [1, 2]); # prints true
l[0:2] := [6, 7]; # replaces the first two elements with the ones of the right list
print("@a", l == [6, 7, 3, 4]); # prints true
```

Items may be deleted by using the `del` keyword: `del l[i];` will delete the value at index `i` from list `l` and shift all elements at its right towards the left.
If index `i` does not exist, an error will be raised.
Several items may be deleted at the same time by passing a [range](#range) object instead of a single [int](#int):
```
const l := [1, 2, 3, 4];
del l[0:2]; # deletes the first two elements
print("@a", l == [3, 4]); # prints true
```

## Properties

None

## Methods

<table>
  <tr>
    <th>Signature</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="list.clear"><code>clear()</code></td>
    <td>Removes all values from this list.</td>
  </tr>
  <tr>
    <td id="list.add"><code>add(any? value)</code></td>
    <td>
      Adds a value at the end of this list.
      <ul>
        <li><code>value</code>: The value to add to this list.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="list.insert"><code>insert(int index, any? value)</code></td>
    <td>
      Adds a value at the specified index of this list.
      <ul>
        <li><code>index</code>: Index at which to insert the value.</li>
        <li><code>value</code>: The value to add to this list.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="list.extend"><code>extend(list other)</code></td>
    <td>
      Appends the values of the given list to the end of this one. Modifies this list.<br>
      This is strictly equivalent to <code>this += other;</code>.<br>
      All elements of the provided list will be copied before being inserted.
      <ul>
        <li><code>other</code>: The list to append.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="list.count"><code>count(any? value) -> int</code></td>
    <td>
      Counts the number of times the given value occurs in this list.
      <ul>
        <li><code>value</code>: The value to count the occurences of.</li>
        <li>Returns: The number of occurences of the value.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="list.index"><code>index(any? value) -> int</code></td>
    <td>
      Returns the index of the first occurence of the given value in this list.
      Returns -1 if the value is not present in this list.
      <ul>
        <li><code>value</code>: The value to get the index of.</li>
        <li>Returns: The index of the first occurence or -1 if the value was not found.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="list.sort"><code>sort(boolean reversed)</code></td>
    <td>
      Sorts this list using natural ordering of its elements.
      <ul>
        <li><code>reversed</code>: If true this list will be sorted in reverse order.</li>
      </ul>
    </td>
  </tr>
</table>

# `map`

A map is a data structure that contains key-value pairs where keys cannot appear multiple times.

Maps can be iterated over in `for` loops and are accepted by the [`len`](./User-Documention:-Functions#len) function.
`for` loops will iterate over the keys.
When evaluated as a [`boolean`](#boolean), an empty map yields `false` while non-empty maps yield `true`.

Items can be accessed/updated through the `[]` syntax: `m[k];` will return the value for key `k`, `m[k] := x;` will set the value for key `k`.
If key `k` does not exist when querying, an error will be raised; it will be created if updating.

Entries may be deleted by using the `del` keyword: `del m[k];` will delete the value for key `k` from map `m`.
If key `k` does not exist, an error will be raised.

## Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="map.keys"><code>keys</code></td>
    <td><code><a href="#set">set</a></code></td>
    <td>The <a href="#set">set</a> of all keys of this map.</td>
  </tr>
  <tr>
    <td id="map.values"><code>values</code></td>
    <td><code><a href="#list">list</a></code></td>
    <td>The <a href="#list">list</a> of all values of this map. Order of values in the returned list is not guaranteed.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <th>Signature</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="map.clear"><code>clear()</code></td>
    <td>Removes all values from this map.</td>
  </tr>
  <tr>
    <td id="list.extend"><code>extend(list other)</code></td>
    <td>
      Adds all the entries of the given map into this one. Modifies this map.<br>
      If this map already contains an entry for a key of the argument map, 
      its value will be replaced by the one from the latter.<br>
      This is strictly equivalent to <code>this += other;</code>.<br>
      All values of the provided `map will be copied before being inserted.
      <ul>
        <li><code>other</code>: The list to append.</li>
      </ul>
    </td>
  </tr>
</table>

# `module`

A module is a script that was imported using the `import` instruction.
Its public variables and functions can be accessed using the `.` operator like a regular object property.

# `null`

This type has a single value, `null` which represents the absence of any value.

When evaluated as a [`boolean`](#boolean), it always yields `false`.

# `pos`

Represents a 3D position. Its components are [`floats`](#float) or [`ints`](#int).

When converted to a [`string`](#string), the resulting representation is parsable by in-game commands.

## Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="pos.x"><code>x</code></td>
    <td><code><a href="#float">float</a>|<a href="#int">int</a></code></td>
    <td>The x component of this position.</td>
  </tr>
  <tr>
    <td id="pos.y"><code>y</code></td>
    <td><code><a href="#float">float</a>|<a href="#int">int</a></code></td>
    <td>The y component of this position.</td>
  </tr>
  <tr>
    <td id="pos.z"><code>z</code></td>
    <td><code><a href="#float">float</a>|<a href="#int">int</a></code></td>
    <td>The z component of this position.</td>
  </tr>
  <tr>
    <td id="pos.x_relative"><code>x_relative</code></td>
    <td><code><a href="#boolean">boolean</a></code></td>
    <td>Indicates whether the x component is relative (tilde or caret notation).</td>
  </tr>
  <tr>
    <td id="pos.y_relative"><code>y_relative</code></td>
    <td><code><a href="#boolean">boolean</a></code></td>
    <td>Indicates whether the y component is relative (tilde or caret notation).</td>
  </tr>
  <tr>
    <td id="pos.z_relative"><code>z_relative</code></td>
    <td><code><a href="#boolean">boolean</a></code></td>
    <td>Indicates whether the z component is relative (tilde or caret notation).</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <th>Signature</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="pos.up"><code>up(int offset) -> pos</code></td>
    <td>
      Returns a position that is a certain amount of blocks above.
      <ul>
        <li><code>offset</code>: The number of blocks up.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.down"><code>down(int offset) -> pos</code></td>
    <td>
      Returns a position that is a certain amount of blocks below.
      <ul>
        <li><code>offset</code>: The number of blocks down.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.north"><code>north(int offset) -> pos</code></td>
    <td>
      Returns a position that is a certain amount of blocks north.
      <ul>
        <li><code>offset</code>: The number of blocks to the north.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.south"><code>south(int offset) -> pos</code></td>
    <td>
      Returns a position that is a certain amount of blocks south.
      <ul>
        <li><code>offset</code>: The number of blocks to the south.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.west"><code>west(int offset) -> pos</code></td>
    <td>
      Returns a position that is a certain amount of blocks west.
      <ul>
        <li><code>offset</code>: The number of blocks to the west.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.east"><code>east(int offset) -> pos</code></td>
    <td>
      Returns a position that is a certain amount of blocks east.
      <ul>
        <li><code>offset</code>: The number of blocks to the east.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.rotate"><code>rotate(int quadrant) -> pos</code></td>
    <td>
      Rotates a position by 0°, 90°, 180° or 270°.
      <ul>
        <li><code>quadrant</code>: 0 for 0°, 1 for 90°, 2 for 180°, 3 for 270°.</li>
        <li>Returns: A new <code>pos</code> object.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.distance"><code>distance(pos p) -> float</code></td>
    <td>
      Returns the distance between two positions.
      <ul>
        <li><code>p</code>: The position to get the distance to.</li>
        <li>Returns: The euclidian distance between the two positions.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="pos.distance_sq"><code>distance_sq(pos p) -> float</code></td>
    <td>
      Returns the squared distance between two positions.
      <ul>
        <li><code>p</code>: The position to get the distance to.</li>
        <li>Returns: The squared euclidian distance between the two positions.</li>
      </ul>
    </td>
  </tr>
</table>

# `range`

A range is an iterable object that returns values in between two bounds with a certain step.

Their main use is within `for` loops. They are accepted by the [`len`](./User-Documention:-Functions#len) function.
When evaluated as a [`boolean`](#boolean), an empty range yields `false` while non-empty range yield `true`.

There are two ways to create a range object: through the [`range`](./User-Documention:-Functions#range) function or with
a dedicated syntax:
- `start:end` creates a range object from `start` (inclusive) to `end` (exclusive) with a step of 1.
- `start:end:step` creates a range object from `start` (inclusive) to `end` (exclusive) with a step of `step`.

## Properties

None

## Methods

None

# `set`

A set is an unordered collection of unique values.

Sets can be iterated over in `for` loops and are accepted by the [`len`](./User-Documention:-Functions#len) function.
The order in which elements are iterated over is not guaranteed.
When evaluated as a [`boolean`](#boolean), an empty set yields `false` while non-empty sets yield `true`.

## Properties

None

## Methods

<table>
  <tr>
    <th>Signature</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="set.clear"><code>clear()</code></td>
    <td>Removes all values from this set. Modifies this set.</td>
  </tr>
  <tr>
    <td id="set.add"><code>add(any? value)</code></td>
    <td>
      Adds a value to a set. Modifies this set.
      <ul>
        <li><code>value</code>: The value to add to this set.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="set.is_disjoint"><code>is_disjoint(set other) -> boolean</code></td>
    <td>
      Checks whether this set and the provided one have no elements in common.
      <ul>
        <li><code>other</code>: A set.</li>
        <li>Returns: True if both sets share no elements, false if they have at least one in common.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="set.union"><code>union(set other)</code></td>
    <td>
      Performs the union of values of two set objects, i.e. adds all values of the provided set into this one.
      Modifies this set.<br>
      This is strictly equivalent to <code>this |= other;</code>.<br>
      All elements of the provided set will be copied before being inserted.
      <ul>
        <li><code>other</code>: The set perform the union with.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="set.intersection"><code>intersection(set other)</code></td>
    <td>
      Performs the intersection of values of two set objects,
      i.e. removes all values from this set that are not contained in the provided set.
      Modifies this set.<br>
      This is strictly equivalent to <code>this &= other;</code>.
      <ul>
        <li><code>other</code>: The set to perform the intersection with.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="set.difference"><code>difference(set other)</code></td>
    <td>
      Performs the difference of values of two set objects,
      i.e. removes all values from this set that are contained in the provided set.
      Modifies this set.<br>
      This is strictly equivalent to <code>this -= other;</code>.
      <ul>
        <li><code>other</code>: The set to perform the difference with.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="set.symmetric_difference"><code>symmetric_difference(set other)</code></td>
    <td>
      Performs the symetric difference of values of two set objects,
      i.e. retains all values that are contained in both this set and the provided one.
      Modifies this set.<br>
      This is strictly equivalent to <code>this ^= other;</code> or <code>this := (this | other) - (this & other);</code>
      (note: the latter may be less memory efficient as intermediate copies of this set may be made).<br>
      All elements of the provided set will be copied before being inserted.
      <ul>
        <li><code>other</code>: The set to perform the symmetric difference with.</li>
      </ul>
    </td>
  </tr>
</table>

# `string`

A string is a sequence of characters that represents text. Strings are immutable objects.

Strings can be iterated over in `for` loops.
The [`len`](./User-Documention:-Functions#len) function returns the number
of [Unicode code units](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Character.html#unicode).
When evaluated as a [`boolean`](#boolean), an empty string yields `false` while non-empty strings yield `true`.

Characters can be accessed through the `[]` syntax: `s[i];` will return the character at index `i`.
If index `i` does not exist, an error will be raised. Indices may be negative, from -1 for the last character to `-len(s)` for the first character.
Several characters can be accessed at the same time by passing a [range](#range) object instead of a single [int](#int):
```
const s := "abcd";
print("@a", s[0:2] == "ab"); # prints true
```

As strings are immutable, characters cannot be replaced nor deleted.

## Properties

None

## Methods

<table>
  <tr>
    <th>Signature</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="string.lower"><code>lower() -> string</code></td>
    <td>
      Converts a string to lower case.
      <ul>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.upper"><code>upper() -> string</code></td>
    <td>
      Converts a string to upper case.
      <ul>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.title"><code>title() -> string</code></td>
    <td>
      Converts a string to title case, i.e. sets the first letter of every word to upper case and all other letters to lower case.
      <ul>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.starts_with"><code>starts_with(string prefix) -> boolean</code></td>
    <td>
      Returns whether a string starts with the given string.
      <ul>
        <li><code>prefix</code>: The string to search for.</li>
        <li>Returns: True if the string begins with the given prefix, false otherwise.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.ends_with"><code>ends_with(string suffix) -> boolean</code></td>
    <td>
      Returns whether a string ends with the given string.
      <ul>
        <li><code>prefix</code>: The string to search for.</li>
        <li>Returns: True if the string ends with the given suffix, false otherwise.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.count"><code>count(string needle) -> int</code></td>
    <td>
      Returns the number of times a string is present in another.
      <ul>
        <li><code>prefix</code>: The string to get the number of occurences of.</li>
        <li>Returns: The number of occurences of the needle.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.index"><code>index(string needle) -> int</code></td>
    <td>
      Returns the index of the first occurence of the given string this string, or -1 if no occurence were found.
      <ul>
        <li><code>prefix</code>: The string to get the index of.</li>
        <li>Returns: The index of the first occurence of the needle or -1 if it was not found.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.strip"><code>strip() -> string</code></td>
    <td>
      Removes all leading and trailing whitespace from a string.
      <ul>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.left_strip"><code>left_strip() -> string</code></td>
    <td>
      Removes all leading whitespace from a string.
      <ul>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.right_strip"><code>right_strip() -> string</code></td>
    <td>
      Removes all trailing whitespace from a string.
      <ul>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.replace"><code>replace(string target, string replacement) -> string</code></td>
    <td>
      Replaces each substring of this string that matches the target string with the specified replacement sequence.
      <ul>
        <li><code>target</code>: The substring to replace.</li>
        <li><code>replacement</code>: The replacement string.</li>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.replace_regex"><code>replace_regex(string target, string replacement) -> string</code></td>
    <td>
      Replaces each substring of this string that matches the regex string with the specified literal replacement sequence.
      <ul>
        <li><code>target</code>: The regex.</li>
        <li><code>replacement</code>: The replacement string.</li>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.split"><code>split(string separator) -> list</code></td>
    <td>
      Splits a string around matches of the given regular expression.
      <ul>
        <li><code>separator</code>: The delimiting regular expression.</li>
        <li>Returns: The <a href="#list">list</a> of string objects computed by splitting the string around matches of the given regular expression.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.join"><code>join(list collection) -> list</code></td>
    <td>
      Joins all values from the given <a href="#list">list</a> using the string as a delimiter.
      <ul>
        <li><code>collection</code>: A list containing the values to join.</li>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="string.format"><code>format(any? args...) -> list</code></td>
    <td>
      Formats a string using the specified values.
      <ul>
        <li><code>args</code>: The values to insert into the string.</li>
        <li>Returns: A new string.</li>
      </ul>
    </td>
  </tr>
</table>

# `world`

Represents a world dimension (overworld, nether, end, etc.).
They are the objects through which scripts can interact with blocks, entities, etc.

World instances may be accessed through various global variables:
- `OVERWORLD`: The overworld dimension.
- `THE_NETHER`: The nether dimension.
- `THE_END`: The end dimensionn.
- `DIM`: The dimension the script is running in.
- `DIMS`: A [map](#map) object containing all loaded dimensions, i.e. all vanilla dimensions as well as the ones defined by enabled datapacks and active mods, if any. Each [map](#map) entry associates the dimension’s ID (e.g.: `minecraft:overworld`) to the world dimension object itself.

## Properties

[Game rules](https://minecraft.fandom.com/wiki/Game_rule) can be accessed and set through properties bearing the exact
same name as the rule, prefixed with `gr_`.

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="world.dimension"><code>dimension</code></td>
    <td><code><a href="#string">string</a></code></td>
    <td>Name of the dimension this world object represents.</td>
  </tr>
  <tr>
    <td id="world.dimension_type"><code>dimension_type</code></td>
    <td><code><a href="#string">string</a></code></td>
    <td>Name of the dimension type this world object represents.</td>
  </tr>
  <tr>
    <td id="world.seed"><code>seed</code></td>
    <td><code><a href="#int">int</a></code></td>
    <td>The seed of the world.</td>
  </tr>
  <tr>
    <td id="world.day"><code>day</code></td>
    <td><code><a href="#int">int</a></code></td>
    <td>The current day of the world.</td>
  </tr>
  <tr>
    <td id="world.day_time"><code>day_time</code></td>
    <td><code><a href="#int">int</a></code></td>
    <td>The current time of day of the world.</td>
  </tr>
  <tr>
    <td id="world.game_time"><code>game_time</code></td>
    <td><code><a href="#int">int</a></code></td>
    <td>The current game time (number of ticks) of the world.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <th>Signature</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td id="world.players_have_advancement"><code>players_have_advancement(string targets, string advancement, string? criterion) -> boolean</code></td>
    <td>
      Returns whether the selected players have the given advancement.
      <ul>
        <li><code>targets</code>: An entity selector that targets players.</li>
        <li><code>advancement</code>: The advancement to check.</li>
        <li><code>criterion</code>: An optional criterion for the advancement.</li>
        <li>Returns: True if all the targetted players have the specified advancement, false otherwise, null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_entity_data"><code>get_entity_data(string target, string? target_nbt_path) -> list?</code></td>
    <td>
      Returns NBT data from the targetted entity.
      <ul>
        <li><code>target</code>: An entity selector that targets a single entity.</li>
        <li><code>target_nbt_path</code>: The path to the data to query. If null, all data is returned.</li>
        <li>Returns: The queried data or null if none or more than one entity were targetted or the specified path is invalid.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_block_entity_data"><code>get_block_entity_data(pos position, string? target_nbt_path) -> list?</code></td>
    <td>
      Returns NBT data from the block entity at the given position.
      <ul>
        <li><code>position</code>: A block position.</li>
        <li><code>target_nbt_path</code>: The path to the data to query. If null, all data is returned.</li>
        <li>Returns: The queried data or null if the targetted block does not have a block entity or the specified path is invalid.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_storage_data"><code>get_storage_data(string identifier, string? target_nbt_path) -> list?</code></td>
    <td>
      Returns NBT data from the specified storage.
      <ul>
        <li><code>position</code>: A storage identifier.</li>
        <li><code>target_nbt_path</code>: The path to the data to query. If null, all data is returned.</li>
        <li>Returns: The queried data or null if the specified storage does not exist or the specified path is invalid.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.list_all_datapacks"><code>list_all_datapacks() -> list?</code></td>
    <td>
      Returns the <a href="#list">list</a> of names of all available and/or enabled datapacks.
      <ul>
        <li>Returns: The <a href="#list">list</a> of names of all available and/or enabled datapacks, null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.list_available_datapacks"><code>list_available_datapacks() -> list?</code></td>
    <td>
      Returns the <a href="#list">list</a> of names of all available but non-enabled datapacks.
      <ul>
        <li>Returns: The <a href="#list">list</a> of names of all available datapacks excluding those enabled, null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.list_enabled_datapacks"><code>list_enabled_datapacks() -> list?</code></td>
    <td>
      Returns the <a href="#list">list</a> of names of all enabled datapacks.
      <ul>
        <li>Returns: The <a href="#list">list</a> of names of all enabled datapacks, null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.reload_datapacks"><code>reload_datapacks()</code></td>
    <td>Reloads all datapacks.</td>
  </tr>
  <tr>
    <td id="world.get_force_loaded_chunks"><code>get_force_loaded_chunks() -> list</code></td>
    <td>
      Queries all force loaded chunks.
      <ul>
        <li>Returns: The <a href="#list">list</a> of force loaded chunks’ positions.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.is_chunk_force_loaded"><code>is_chunk_force_loaded(pos p) -> boolean</code></td>
    <td>
      Checks whether the chunk at the given position is force loaded.
      <ul>
        <li><code>p</code>: A block position inside the chunk to test.</li>
        <li>Returns: True if the chunk is force loaded, false otherwise.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_block"><code>get_block(pos p) -> block</code></td>
    <td>
      Returns the <a href="#block">block</a> at the given position.
      <ul>
        <li><code>p</code>: Position of the block.</li>
        <li>Returns: The <a href="#block">block</a> at the given position.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_block_state"><code>get_block_state(pos p) -> map</code></td>
    <td>
      Returns the block state at the given position in this world.
      <ul>
        <li><code>p</code>: Position of the block.</li>
        <li>Returns: A <a href="#map">map</a> containing all properties of the <a href="#block">block</a>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.is_block_loaded"><code>is_block_loaded(pos p) -> boolean</code></td>
    <td>
      Returns whether the <a href="#block">block</a> at the given position is currently loaded.
      <ul>
        <li><code>p</code>: Position of the block to check.</li>
        <li>Returns: True if the <a href="#block">block</a> is loaded, false otherwise.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_players_list"><code>get_players_list() -> map</code></td>
    <td>
      Fetches profile data for all connected players.
      <ul>
        <li>Returns: A <a href="#map">map</a> containing data for all connected players.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_scoreboard_objectives"><code>get_scoreboard_objectives() -> list</code></td>
    <td>
      Returns the list of defined scoreboard objectives.<br>
      <strong>Structure</strong>:<br>
      <em>name</em>: Objective’s name.<br>
      <em>display_name</em>: Objective’s display name.<br>
      <em>render_type</em>: How the objective is rendered: either <code>"hearts"</code> or <code>"integer"</code>.<br>
      <em>criteria</em>: Objective’s criteria.<br>
      <em>read_only</em>: True if the objective is read-only, false otherwise.
      <ul>
        <li>Returns: A <a href="#list">list</a> of <a href="#map">map</a> objects that each contain data of a single objective.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_players_tracked_by_scoreboard"><code>get_players_tracked_by_scoreboard() -> list</code></td>
    <td>
      Returns the names of all players tracked by the scoreboard.
      <ul>
        <li>Returns: A sorted <a href="#list">list</a> of the names of all players tracked by the scoreboard.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_player_scores"><code>get_player_scores(string player_name) -> map</code></td>
    <td>
      Returns the scoreboard scores for the given player.
      <ul>
        <li><code>player_name</code>: The name of the player.</li>
        <li>Returns: A <a href="#map">map</a> containing the scores of each objective.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_scoreboard_tags_for_players"><code>get_scoreboard_tags_for_players(string targets) -> map?</code></td>
    <td>
      Returns the tags of selected players.
      <ul>
        <li><code>targets</code>: An entity selector that targets players.</li>
        <li>Returns: A <a href="#map">map</a> that contains the tags of each targetted player or null if an error occurs. Keys correspond to player entities IDs.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.is_players_score_within_range"><code>is_players_score_within_range(string targets, string objective, int min, int max) -> boolean?</code></td>
    <td>
      Checks whether the score of the selected players is within the given range.
      <ul>
        <li><code>targets</code>: An entity selector that targets players.</li>
        <li><code>objective</code>: Name of the objective to check.</li>
        <li><code>min</code>: Lower bound of the range (inclusive).</li>
        <li><code>max</code>: Upper bound of the range (inclusive).</li>
        <li>Returns: True if the score of all targetted players is within the range, false otherwise, null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.entities_match"><code>entities_match(string targets) -> int?</code></td>
    <td>
      Returns the number of entities that matched the selector or null if an error occured.
      <ul>
        <li><code>targets</code>: An entity selector.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.get_entities_data"><code>get_entities_data(string targets) -> list?</code></td>
    <td>
      Fetches the data of all entities that matched the given selector.
      <ul>
        <li><code>targets</code>: An entity selector.</li>
        <li>Returns: A <a href="#list">list</a> of <a href="#map">map</a> objects that each contain the data of an entity that matched the selector or null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.locate_structure"><code>locate_structure(string structure_id, pos around, int radius, boolean skip_already_discovered) -> pos?</code></td>
    <td>
      Returns the coordinates of the closest structure around the given point.
      <ul>
        <li><code>structure_id</code>: ID of the structure to find.</li>
        <li><code>around</code>: Position to look around of.</li>
        <li><code>radius</code>: Search radius around the position.</li>
        <li><code>skip_already_discovered</code>: Whether to skip structures that were previously discovered.</li>
        <li>Returns: The position of the nearest structure of desired type or null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.locate_biome"><code>locate_biome(string biome_id, pos around, int radius) -> pos?</code></td>
    <td>
      Returns the coordinates of the closest biome around the given point.
      <ul>
        <li><code>biome_id</code>: ID of the biome to find.</li>
        <li><code>around</code>: Position to look around of.</li>
        <li><code>radius</code>: Search radius around the position.</li>
        <li>Returns: A position in the nearest biome of desired type or null if an error occured.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td id="world.execute"><code>execute(string name, any args...) -> int?</code></td>
    <td>
      Executes a command and returns its result value. See the <a href="https://minecraft.fandom.com/wiki/Minecraft_Wiki">Minecraft Wiki</a> for more information.
      The `/trigger` command is not accepted and will raise an error.
      <ul>
        <li><code>name</code>: Name of the command to execute. Must not include the / character.</li>
        <li><code>args</code>: The command’s arguments. All values will be converted to strings.</li>
        <li>Returns: The result of the command or null if an error occured.</li>
      </ul>
    </td>
  </tr>
</table>
