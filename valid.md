# valid

## valid.associative

Asserts that the value is an associative table. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.


```lua
valid.associative(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`table`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(values)
  -- values must be an associative table
  valid.associative(values, 1, false)
end
```

## valid.colour_name

Asserts that the value is a valid colour name. A valid colour name is a
string that matches the pattern `<colour>` or `colour` and is present
in Mudlet's `color_table` table. No return value, but an error is thrown
if the assertion fails. No error is thrown if the value is nil and nil is
allowed.



```lua
valid.colour_name(colour, argument_index, nil_allowed)
```

**Parameters**

- `colour` (`string`) - The colour name to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(colour)
  valid.colour_name(colour, 1, false)
end

my_function("green")
-- OK
my_function("<green>")
-- OK
my_function("<unknown>")
-- Error: Invalid value to argument 1. Expected <unknown>, got unknown in
```

## valid.dir

Asserts that the value is a directory. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.dir(path, argument_index)
```

**Parameters**

- `path` (`string`) - The path to validate.

- `argument_index` (`number`) - The index of the argument.


## valid.file

Asserts that the value is a file. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.file(path, argument_index)
```

**Parameters**

- `path` (`string`) - The path to validate.

- `argument_index` (`number`) - The index of the argument.


## valid.hsl_table

Asserts that the table is an HSL color table. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.


```lua
valid.hsl_table(hsl, argument_index, nil_allowed)
```

**Parameters**

- `hsl` (`table`) - The HSL color table to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid.indexed

Asserts that the value is an indexed table. No return value, but an error
is thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.

```lua
valid.indexed(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`table`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(values)
  -- values must be an indexed table
  valid.indexed(values, 1, false)
end
```

## valid.n_uniform

Asserts that all elements in the table are of the same type. No return
value, but an error is thrown if the assertion fails. No error is thrown
if the value is nil and nil is allowed.


```lua
valid.n_uniform(value, expected_type, argument_index, nil_allowed)
```

**Parameters**

- `value` (`table`) - The value to validate.

- `expected_type` (`string`) - The expected type of the value.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(values)
  -- values must be a table containing only numbers
  valid.n_uniform(values, "number", 1, false)
end
```

## valid.not_empty

Asserts that the table is not empty. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.not_empty(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`table`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(name)
  -- name must not be empty (mandatory)
  valid.not_empty(name, 1, false)
end
```

## valid.object

Asserts that the value is an object. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.object(value, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(name)
  valid.object(name, 1, false)
end
```

## valid.option

Asserts that the value is one of the options. No return value, but an
error is thrown if the assertion fails.


```lua
valid.option(value, options, argument_index)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `options` (`table`) - The options to validate against.

- `argument_index` (`number`) - The index of the argument.


## valid.range

Asserts that the value is within the range. No return value, but an error
is thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.range(value, min, max, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `min` (`number`) - The minimum value.

- `max` (`number`) - The maximum value.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


## valid.regex

Asserts that the value matches the pattern using the rex library (PCRE).
No return value, but an error is thrown if the assertion fails. No error
is thrown if the value is nil and nil is allowed.


```lua
valid.regex(value, pattern, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `pattern` (`string`) - The pattern to match the value against.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(name)
  -- name must match the pattern
  valid.regex(name, "^[A-Za-z]+$", 1, false)
end
```

## valid.rgb_table

Asserts that the table is an RGB color table. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.


```lua
valid.rgb_table(colour, argument_index, nil_allowed)
```

**Parameters**

- `colour` (`table`) - The RGB color table to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(colour)
  -- colour must be a table containing three numbers, each between 0 and
  -- 255 (mandatory)
  valid.rgb_table(colour, 1, false)
end
```

## valid.same

Asserts that the two values are identical. No return value, but an error
is thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.same(one, two)
```

**Parameters**

- `one` (`any`) - The first value to validate.

- `two` (`any`) - The second value to validate.


**Examples**

```lua
function my_function(name)
  valid.same(name, "John")
end
```

## valid.same_type

Asserts that the two values are of the same type. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed.


```lua
valid.same_type(one, two)
```

**Parameters**

- `one` (`any`) - The first value to validate.

- `two` (`any`) - The second value to validate.


**Examples**

```lua
function my_function(name)
  valid.same_type(name, "John")
end
```

## valid.test

Asserts that the statement is true. No return value, but an error is
thrown if the assertion fails. No error is thrown if the value is nil
and nil is allowed.


```lua
valid.test(statement, value, argument_index, nil_allowed)
```

**Parameters**

- `statement` (`boolean`) - The statement to validate.

- `value` (`any`) - The value to validate.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(name)
  -- name must not be empty (mandatory)
  valid.test(not table.is_empty(name), name, 1, false)
end
```

## valid.type

Asserts that the value is of the expected type. No return value, but an
error is thrown if the assertion fails. No error is thrown if the value
is nil and nil is allowed, or otherwise if the value is of the expected
type.


```lua
valid.type(value, expected_type, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `expected_type` (`string`) - The expected type of the value.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default false)


**Examples**

```lua
function my_function(name, age)
  -- name must be a string (mandatory)
  valid.type(name, "string", 1, false)
  -- age must be a number or nil (optional)
  valid.type(age, "number", 2, true)
end
```

## valid.type_or_nil

Asserts that the value is of the expected type or nil. No return value,
but an error is thrown if the assertion fails. No error is thrown if the
value is nil and nil is allowed.


```lua
valid.type_or_nil(value, expected_type, argument_index, nil_allowed)
```

**Parameters**

- `value` (`any`) - The value to validate.

- `expected_type` (`string`) - The expected type of the value.

- `argument_index` (`number`) - The index of the argument.

- `nil_allowed` (`boolean`) - Whether nil is allowed (default true)


**Examples**

```lua
function my_function(name, age)
  valid.type_or_nil(name, "string", 1, false)
  valid.type_or_nil(age, "number", 2, true)
end
```

