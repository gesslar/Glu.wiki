# valid

## glu.valid:type

```lua
glu.valid:type(value, expected_type, argument_index, nil_allowed)
```

Parameters:

- `value`: The value to validate. (Required)
- `expected_type`: The expected type of the value. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates the type of a value.

Example:

```lua
glu.valid:type(123, "number", 1)
```

Returns:

```lua
nil
```

## glu.valid:rgb_table

```lua
glu.valid:rgb_table(colour, argument_index, nil_allowed)
```

Parameters:

- `colour`: The RGB color table to validate. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates an RGB color table, ensuring it has three elements, and that each element is a number between 0 and 255.

Example:

```lua
glu.valid:rgb_table({255, 0, 0}, 1)
```

Returns:

```lua
nil
```

## glu.valid:not_empty

```lua
glu.valid:not_empty(value, argument_index, nil_allowed)
```

Parameters:

- `value`: The value to validate. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates that the value is not empty.

Example:

```lua
glu.valid:not_empty("Hello", 1)
```

Returns:

```lua
nil
```

## glu.valid:uniform_type

```lua
glu.valid:uniform_type(value, expected_type, argument_index, nil_allowed)
```

Parameters:

- `value`: The value to validate. (Required)
- `expected_type`: The expected type of the value. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates that all elements in the table are of the same type.

Example:

```lua
glu.valid:uniform_type({1, 2, 3}, "number", 1)
```

Returns:

```lua
nil
```

## glu.valid:regex

```lua
glu.valid:regex(value, pattern, argument_index, nil_allowed)
```

Parameters:

- `value`: The value to validate. (Required)
- `pattern`: The pattern to validate against. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates that the value matches the pattern using the rex library (PCRE).

Example:

```lua
glu.valid:regex("http://example.com", glu.regex.http_url, 1)
```

Returns:

```lua
nil
```

## glu.valid:indexed_table

```lua
glu.valid:indexed_table(value, argument_index, nil_allowed)
```

Parameters:

- `value`: The value to validate. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates that the value is an indexed table.

Example:

```lua
glu.valid:indexed_table({1, 2, 3}, 1)
```

Returns:

```lua
nil
```

## glu.valid:associative_table

```lua
glu.valid:associative_table(value, argument_index, nil_allowed)
```

Parameters:

- `value`: The value to validate. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Validates that the value is an associative table.

Example:

```lua
glu.valid:associative_table({a = 1, b = 2}, 1)
```

Returns:

```lua
nil
```

## glu.valid:test

```lua
glu.valid:test(statement, value, argument_index, nil_allowed)
```

Parameters:

- `statement`: The condition to test. (Required)
- `value`: The value to validate. (Required)
- `argument_index`: The index of the argument. (Required)
- `nil_allowed`: Whether nil is allowed (default false). (Optional)

Tests a condition and raises an error if the condition is false.

Example:

```lua
glu.valid:test(true, "Some value", 1)
```

Returns:

```lua
nil
```

## glu.valid:same

```lua
glu.valid:same(one, two)
```

Parameters:

- `one`: The first value to validate. (Required)
- `two`: The second value to validate. (Required)

Validates that the two values are identical.

Example:

```lua
glu.valid:same(1, 1)
```

Returns:

```lua
nil
```

## glu.valid:same_type

```lua
glu.valid:same_type(one, two)
```

Parameters:

- `one`: The first value to validate. (Required)
- `two`: The second value to validate. (Required)

Validates that the two values are of the same type.

Example:

```lua
glu.valid:same_type("test", "test")
```

Returns:

```lua
nil
```
