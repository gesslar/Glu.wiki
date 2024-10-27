# valid

## valid:associative_table

Asserts that the value is an associative table. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.

```lua
valid:associative_table(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:indexed_table

Asserts that the value is an indexed table. No return value, but an error
is thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.

```lua
valid:indexed_table(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:not_empty

Asserts that the value is not empty. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.

```lua
valid:not_empty(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:regex

Asserts that the value matches the pattern using the rex library (PCRE).
No return value, but an error is thrown if the assertion fails. No error
is thrown if the value is nil and nil is allowed.

```lua
valid:regex(value, pattern, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `pattern` (`string`) - The pattern to match the value against.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:rgb_table

Asserts that the table is an RGB color table. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.

```lua
valid:rgb_table(colour, argument_index, nil_allowed)
```

**Parameters**

- `colour` (`table`) - The RGB color table to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:same

Asserts that the two values are identical. No return value, but an error
is thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.

```lua
valid:same(one, two)
```

**Parameters**

- `one` (`any`) - The first value to validate.

- `two` (`any`) - The second value to validate.


## valid:same_type

Asserts that the two values are of the same type. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.

```lua
valid:same_type(one, two)
```

**Parameters**

- `one` (`any`) - The first value to validate.

- `two` (`any`) - The second value to validate.


## valid:test

Asserts that the statement is true. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.

```lua
valid:test(statement, value, argument_index, nil_allowed)
```

**Parameters**

- `statement` (`boolean`) - The statement to validate.

- `value` (`any`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:type

Asserts that the value is of the expected type. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed, or otherwise if the value is of the expected
type.

```lua
valid:type(value, expected_type, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `expected_type` (`string`) - The expected type of the value.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid:uniform_type

Asserts that all elements in the table are of the same type. No return
value, but an error is thrown if the assertion fails. No error is thrown
if the value is nil and nil is allowed.

```lua
valid:uniform_type(value, expected_type, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `expected_type` (`string`) - The expected type of the value.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


