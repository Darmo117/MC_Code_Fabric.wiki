This page lists all currently available data types with their properties and methods.
For operators, see the [dedicated page](./User-Documentation:-Operators).

The properties’ types and methods’ signatures feature the following special characters:
- `?` after the type: The property/parameter/return value may be null.
- `...` after the type: The parameter is a [vararg](./Tutorial:-Functions#varargs-functions-with-a-variable-number-of-parameters).
- `->`: Indicates the return type. A method with no specified return type always returns [`null`](#null). It is roughly equivalent to `void` in C-like languages.

# `any`
The base type. Objects of this type have no properties nor methods. Equivalent to the `Object` class in Java.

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
    <td><code>id</code></td>
    <td><code><a href="#string">string</a></code></td>
    <td>The ID of the block.</td>
  </tr>
</table>

## Methods
None

# `null`
This type has a single value, `null`. This type represents the absence of value.
